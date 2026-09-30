> **Note :** support de cours réalisé par Yannick Kuhn, formateur à l'École O'clock. Je le conserve ici comme référence, et parce qu'il peut servir à d'autres apprenants.

# DMZ, Pare-feu & NAT avec pfSense sur Proxmox

Mise en place d'une zone DMZ isolée avec un serveur web, règles de pare-feu et redirection de port NAT.

---

## Architecture du lab

```
                          [Internet]
                              │
                           vmbr1
                        (WAN pfSense)
                     192.168.42.254/24
                              │
                     ┌────────┴────────┐
                     │    pfSense       │
                     │                  │
                     │  WAN: vmbr1      │
                     │  LAN: vmbr2      │
                     │  DMZ: vmbr99     │
                     └──┬──────────┬────┘
                        │          │
                     vmbr2      vmbr99
                   LAN            DMZ
                 10.0.0.0/16    10.10.10.0/24
                        │          │
               ┌────────┤          │
               │        │          │
           [Win11]  [Autres]   [SRV-WEB]
          10.0.x.x              LXC
                              10.10.10.10
```

| Élément | Bridge | Réseau | IP pfSense |
|---|---|---|---|
| WAN | vmbr1 | 192.168.42.0/24 | 192.168.42.254 |
| LAN | vmbr2 | 10.0.0.0/16 | 10.0.0.1 |
| **DMZ** | **vmbr99** | **10.10.10.0/24** | **10.10.10.1** |

| Machine | Type | Bridge | IP | Rôle |
|---|---|---|---|---|
| pfSense | VM (existante) | vmbr1 + vmbr2 + vmbr99 | 192.168.42.254 / 10.0.0.1 / 10.10.10.1 | Firewall, routeur, NAT |
| SRV-WEB | LXC (nouveau) | vmbr99 | 10.10.10.10 | Serveur web Nginx en DMZ |

---

## Qu'est-ce qu'une DMZ ?

Une **DMZ** (zone démilitarisée) est un réseau intermédiaire entre le LAN interne (de confiance) et le WAN/Internet (non fiable). On y place les serveurs qui doivent être accessibles depuis Internet (serveurs web, mail, DNS public…) tout en les **isolant du LAN**.

**Principe de sécurité :**

```
Internet ──── peut accéder ────> DMZ (serveur web)
DMZ     ──── NE PEUT PAS ─────> LAN (postes, données)
LAN     ──── peut accéder ────> DMZ (pour administrer)
LAN     ──── peut accéder ────> Internet
```

Si un attaquant compromet le serveur web en DMZ, il **ne peut pas** pivoter vers le LAN car le pare-feu l'en empêche. C'est tout l'intérêt de la séparation.

---

## Étape 1 — Créer le bridge DMZ sur Proxmox

### 1.1 Ajouter vmbr99

Connectez-vous à l'interface web de Proxmox, puis :

1. Cliquez sur votre **nœud** (à gauche) → onglet **Système** → **Réseau**.
2. Cliquez **Créer** → **Linux Bridge**.
3. Renseignez :

| Champ | Valeur |
|---|---|
| Nom | vmbr99 |
| Adresse IPv4/CIDR | (laisser vide) |
| Passerelle | (laisser vide) |
| Pont vers ports | (laisser vide) |
| Commentaire | DMZ |

4. Cliquez **Créer**.
5. Cliquez **Appliquer la configuration** (bouton en haut).

> **Pourquoi laisser l'IP vide ?** Ce bridge est uniquement un « câble virtuel » entre la pfSense et les machines DMZ. Proxmox n'a pas besoin d'y avoir une IP. C'est pfSense qui sera la passerelle (10.10.10.1).

### 1.2 Vérification

Dans le terminal Proxmox (ou SSH) :

```bash
ip link show vmbr99
```

Le bridge doit apparaître en état **UP** (ou UNKNOWN, c'est normal tant qu'aucune VM n'y est connectée).

---

## Étape 2 — Ajouter l'interface DMZ à pfSense

### 2.1 Ajouter une carte réseau à la VM pfSense

1. Dans Proxmox, sélectionnez la VM pfSense → **Matériel** (Hardware).
2. Cliquez **Ajouter** → **Carte réseau** (Network Device).
3. Renseignez :

| Champ | Valeur |
|---|---|
| Bridge | vmbr99 |
| Modèle | VirtIO (paravirtualized) |

4. Cliquez **Ajouter**.
5. **Redémarrez la pfSense** pour que la nouvelle carte soit détectée.

### 2.2 Assigner l'interface dans pfSense

Après le redémarrage, connectez-vous à l'interface web de pfSense (https://10.0.0.1).

1. Allez dans **Interfaces** → **Assignments** (Assignation d'interfaces).
2. Vous devriez voir une nouvelle interface réseau disponible (probablement `vtnet2` ou `em2`).
3. Cliquez sur **+ Add** à côté de cette interface.
4. Cliquez **Save**.

### 2.3 Configurer l'interface DMZ

1. Cliquez sur le nom de la nouvelle interface (probablement **OPT1**).
2. Configurez :

| Champ | Valeur |
|---|---|
| Activer | ✅ Cocher « Enable interface » |
| Description | **DMZ** |
| Type de configuration IPv4 | Static IPv4 |
| Adresse IPv4 | 10.10.10.1 |
| Masque | /24 |

3. Cliquez **Save** puis **Apply Changes**.

> **💡 Astuce :** Renommer l'interface en « DMZ » plutôt que laisser « OPT1 » rend les règles de pare-feu beaucoup plus lisibles. Dans chaque règle, vous verrez « DMZ » au lieu de « OPT1 ».

### 2.4 Vérification

Dans pfSense, allez dans **Interfaces** → **Assignments**. Vous devez voir 3 interfaces :

| Interface | Réseau | IP |
|---|---|---|
| WAN | vmbr1 / 192.168.42.0/24 | 192.168.42.254 |
| LAN | vmbr2 / 10.0.0.0/16 | 10.0.0.1 |
| DMZ | vmbr99 / 10.10.10.0/24 | 10.10.10.1 |

---

## Étape 3 — Créer le serveur web en DMZ (LXC)

### 3.1 Télécharger un template LXC

Dans Proxmox :

1. Cliquez sur votre **stockage local** (local) → **CT Templates**.
2. Cliquez **Templates** → téléchargez **debian-13-standard** ou **ubuntu-24.04-standard** (au choix).

### 3.2 Créer le conteneur LXC

1. Cliquez **Créer CT** (en haut à droite).
2. Renseignez :

| Onglet | Champ | Valeur |
|---|---|---|
| Général | CT ID | 200 (ou autre libre) |
| Général | Hostname | SRV-WEB |
| Général | Mot de passe | Un mot de passe de votre choix |
| Template | Template | debian-13-standard (ou ubuntu-24.04) |
| Disque | Taille | 4 Go |
| CPU | Cœurs | 1 |
| Mémoire | RAM | 256 Mo |
| Mémoire | Swap | 256 Mo |
| Réseau | Bridge | **vmbr99** |
| Réseau | IPv4 | **Static** |
| Réseau | Adresse IPv4/CIDR | **10.10.10.10/24** |
| Réseau | Passerelle | **10.10.10.1** |
| DNS | Serveur DNS | 8.8.8.8 |

3. Cliquez **Terminer** → **Démarrer** le conteneur.

### 3.3 Vérification

Connectez-vous au conteneur (console Proxmox ou `pct enter 200`) :

```bash
ping 10.10.10.1
```

Le ping vers la passerelle pfSense doit fonctionner. En revanche, le conteneur **n'a pas encore accès à Internet** — c'est normal. pfSense bloque tout par défaut sur les nouvelles interfaces. Il faut d'abord configurer les règles de pare-feu (étape 4) et le NAT (étape 5) avant de pouvoir installer Nginx (étape 6).

---

## Étape 4 — Règles de pare-feu pfSense

### 4.1 Comprendre la logique

pfSense applique les règles de pare-feu **sur l'interface d'entrée** du trafic. C'est la même logique que les ACL `in` qu'on a vues avec Cisco. On crée donc les règles sur l'interface d'où **part** le trafic.

**Matrice de flux à implémenter :**

| Source → Destination | Autorisé ? | Où créer la règle ? |
|---|---|---|
| LAN → DMZ | ✅ Oui | Interface LAN |
| LAN → Internet | ✅ Oui | Interface LAN (déjà fait normalement) |
| DMZ → Internet | ✅ Oui | Interface DMZ |
| DMZ → LAN | ❌ Non | Interface DMZ (bloquer) |
| Internet → DMZ (port 80/443) | ✅ Oui (via NAT) | Interface WAN |
| Internet → LAN | ❌ Non | Interface WAN (bloqué par défaut) |

### 4.2 Règles sur l'interface DMZ

Allez dans **Firewall** → **Rules** → onglet **DMZ**.

Par défaut, pfSense **bloque tout** sur les nouvelles interfaces. Il faut ajouter les règles nécessaires.

**Règle 1 — Bloquer DMZ vers LAN :**

1. Cliquez **⬆ Add** (ajouter en haut).
2. Renseignez :

| Champ | Valeur |
|---|---|
| Action | **Block** |
| Interface | DMZ |
| Protocole | Any |
| Source | DMZ subnets |
| Destination | LAN subnets |
| Description | Bloquer DMZ vers LAN |

3. Cliquez **Save**.

> **⚠️ Important :** Cette règle doit être **en premier** (tout en haut). Comme les ACL, pfSense évalue les règles de haut en bas et s'arrête à la première correspondance.

**Règle 2 — Autoriser DMZ vers Internet :**

1. Cliquez **⬇ Add** (ajouter en bas, après la règle de blocage).
2. Renseignez :

| Champ | Valeur |
|---|---|
| Action | **Pass** |
| Interface | DMZ |
| Protocole | Any |
| Source | DMZ subnets |
| Destination | **any** |
| Description | Autoriser DMZ vers Internet |

3. Cliquez **Save**.

> **Pourquoi cet ordre ?** La règle 1 bloque d'abord le trafic vers le LAN. La règle 2 autorise tout le reste (= Internet). Si on inversait, la règle « any » autoriserait aussi le LAN avant d'atteindre le blocage. L'ordre est crucial.

4. Cliquez **Apply Changes** en haut.

**Résultat sur l'interface DMZ :**

| # | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | ❌ Block | DMZ subnets | LAN subnets | Bloquer DMZ vers LAN |
| 2 | ✅ Pass | DMZ subnets | any | Autoriser DMZ vers Internet |

### 4.3 Règles sur l'interface LAN

Allez dans **Firewall** → **Rules** → onglet **LAN**.

Il y a probablement déjà une règle « Default allow LAN to any ». Si c'est le cas, le LAN peut déjà accéder à la DMZ et à Internet, et il n'y a rien à changer.

Si vous voulez être **plus restrictif** (bonne pratique), vous pouvez créer des règles explicites :

**Règle — Autoriser LAN vers DMZ :**

| Champ | Valeur |
|---|---|
| Action | Pass |
| Interface | LAN |
| Protocole | Any |
| Source | LAN subnets |
| Destination | DMZ subnets |
| Description | Autoriser LAN vers DMZ |

> **💡 Note :** Dans un environnement de production, on serait encore plus restrictif : on n'autoriserait le LAN vers la DMZ que sur certains ports (SSH pour l'administration par exemple), pas sur « Any ».

### 4.4 Vérification des règles

**Test depuis le LAN** — sur une machine connectée à vmbr2 :

```bash
curl http://10.10.10.10
```

Doit afficher la page « Serveur Web en DMZ ». Le LAN peut accéder à la DMZ ✅.

**Test depuis la DMZ** — sur SRV-WEB :

```bash
ping 10.0.0.1
```

Doit être **bloqué** (timeout ou pas de réponse). La DMZ ne peut pas accéder au LAN ❌.

```bash
ping 8.8.8.8
```

Doit fonctionner si la règle « DMZ vers Internet » est en place ✅.

> **⚠️ Si le ping vers 8.8.8.8 échoue :** Il faut ajouter une règle NAT outbound pour la DMZ (voir étape 5.1).

---

## Étape 5 — NAT (Network Address Translation)

### 5.1 NAT Outbound — Permettre à la DMZ de sortir sur Internet

pfSense fait du NAT outbound automatiquement pour le LAN, mais pas forcément pour les nouvelles interfaces comme la DMZ.

1. Allez dans **Firewall** → **NAT** → onglet **Outbound**.
2. Vérifiez le mode :
   - Si **Automatic outbound NAT** : pfSense devrait gérer automatiquement. Si la DMZ ne sort pas sur Internet, passez en mode **Hybrid** et ajoutez une règle manuellement.
   - Si **Manual** ou **Hybrid** : ajoutez une règle.

**Ajouter une règle NAT outbound pour la DMZ (si nécessaire) :**

1. Cliquez **⬇ Add**.
2. Renseignez :

| Champ | Valeur |
|---|---|
| Interface | WAN |
| Source | 10.10.10.0/24 |
| Destination | any |
| Translation / Address | Interface Address |
| Description | NAT sortant DMZ |

3. Cliquez **Save** → **Apply Changes**.

> **Explication du NAT outbound :** Quand SRV-WEB (10.10.10.10) veut accéder à Internet, ses paquets ont une IP source privée (10.10.10.10) qui n'est pas routable sur Internet. Le NAT outbound remplace cette IP par l'IP publique de l'interface WAN, ce qui permet la communication. C'est le même principe que le NAT de votre box Internet.

### 5.2 NAT Port Forwarding — Rendre le serveur web accessible depuis le WAN

C'est le cœur de la DMZ : rendre le serveur web accessible depuis l'extérieur sans exposer le LAN.

1. Allez dans **Firewall** → **NAT** → onglet **Port Forward**.
2. Cliquez **⬆ Add**.
3. Renseignez :

**Redirection HTTP (port 80) :**

| Champ | Valeur |
|---|---|
| Interface | WAN |
| Protocole | TCP |
| Destination | WAN Address |
| Port de destination (range) | HTTP (80) |
| IP cible de redirection | 10.10.10.10 |
| Port cible de redirection | 80 |
| Description | NAT HTTP vers SRV-WEB |

4. Cochez **⬜ Filter rule association: Add associated filter rule** (crée automatiquement la règle de pare-feu WAN correspondante).
5. Cliquez **Save** → **Apply Changes**.

> **Ce qui se passe :** Quand quelqu'un accède à l'IP WAN de votre pfSense sur le port 80, pfSense redirige le trafic vers 10.10.10.10:80 (SRV-WEB en DMZ). L'utilisateur externe voit le site web sans jamais savoir que le serveur est sur un réseau privé.

**Redirection HTTPS (port 443) — optionnel :**

Répétez la même procédure avec le port **443 (HTTPS)** si vous configurez SSL sur le serveur web.

### 5.3 Vérification du NAT

> **💡 Note :** Les tests de port forwarding avec `curl` ne fonctionneront qu'après l'installation de Nginx (étape 6). Pour l'instant, vérifiez simplement que les règles sont en place.

**Vérifier les règles NAT dans pfSense :**

Allez dans **Firewall** → **NAT** → **Port Forward**. Vous devez voir votre règle de redirection HTTP.

Allez dans **Firewall** → **Rules** → **WAN**. Une règle automatique a été créée pour autoriser le trafic entrant sur le port 80 vers 10.10.10.10.

---

## Étape 6 — Installer le serveur web (SRV-WEB)

Maintenant que la DMZ a accès à Internet (grâce aux règles pare-feu et au NAT outbound), on peut installer Nginx.

### 6.1 Vérifier l'accès Internet

Connectez-vous au conteneur (console Proxmox ou `pct enter 200`) :

```bash
ping 8.8.8.8
ping google.com
```

Les deux doivent fonctionner. Si ce n'est pas le cas, revérifiez l'étape 4 (règle Pass DMZ → any) et l'étape 5.1 (NAT outbound).

### 6.2 Installer Nginx

```bash
apt update && apt install -y nginx
```

Vérifiez que Nginx tourne :

```bash
systemctl status nginx
```

### 6.3 Créer une page de test personnalisée

```bash
cat > /var/www/html/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>DMZ - SRV-WEB</title></head>
<body>
<h1>Serveur Web en DMZ</h1>
<p>Si vous voyez cette page, la DMZ fonctionne !</p>
<p>IP du serveur : 10.10.10.10</p>
</body>
</html>
EOF
```

### 6.4 Vérification locale

```bash
curl http://localhost
```

Vous devez voir le HTML de la page de test.

---

## Étape 7 — Tests de validation complets

### Test 1 — LAN vers DMZ (serveur web) ✅

Depuis une machine LAN :

```bash
curl http://10.10.10.10
```

**Résultat attendu :** La page « Serveur Web en DMZ » s'affiche.

**Pourquoi ça marche :** La règle LAN par défaut (ou votre règle explicite) autorise le trafic LAN → DMZ. pfSense route le paquet vers l'interface DMZ.

### Test 2 — DMZ vers LAN ❌

Depuis SRV-WEB (10.10.10.10) :

```bash
ping 10.0.0.1
```

**Résultat attendu :** Timeout, aucune réponse.

**Pourquoi c'est bloqué :** La règle « Block DMZ subnets → LAN subnets » en haut de la liste DMZ bloque ce trafic. C'est l'isolation de la DMZ : même si le serveur web est compromis, il ne peut pas attaquer le LAN.

### Test 3 — DMZ vers Internet ✅

Depuis SRV-WEB :

```bash
ping 8.8.8.8
curl http://example.com
```

**Résultat attendu :** Le ping et le curl fonctionnent.

**Pourquoi ça marche :** La règle « Pass DMZ subnets → any » autorise le trafic sortant, et le NAT outbound traduit l'IP privée en IP WAN.

### Test 4 — WAN vers DMZ (port forwarding) ✅

Depuis l'extérieur (ou une machine sur le réseau WAN) :

```bash
curl http://192.168.42.254
```

**Résultat attendu :** La page « Serveur Web en DMZ » s'affiche.

**Pourquoi ça marche :** Le NAT port forwarding redirige le port 80 du WAN vers 10.10.10.10:80. La règle WAN associée autorise ce trafic entrant.

### Test 5 — WAN vers LAN ❌

Depuis l'extérieur :

```bash
ping 192.168.42.254
```

**Résultat attendu :** Pas de réponse (ou juste l'interface WAN, jamais le LAN).

**Pourquoi c'est bloqué :** pfSense bloque par défaut tout le trafic entrant sur le WAN qui n'a pas de règle NAT/pare-feu associée. Le LAN est totalement invisible depuis Internet.

---

## Récapitulatif des flux

```
   Internet                pfSense                   DMZ                    LAN
       │                      │                        │                     │
       │── HTTP :80 ─────────>│── NAT Forward ────────>│ SRV-WEB ✅         │
       │                      │                        │                     │
       │                      │                        │── vers LAN ────────>│ ❌ BLOQUÉ
       │                      │                        │                     │
       │                      │                        │── vers Internet ──> ✅ (NAT outbound)
       │                      │                        │                     │
       │                      │                  LAN ──│── vers DMZ ────────>│ ✅
       │                      │                        │                     │
       │── vers LAN ─────────>│ ❌ BLOQUÉ (pas de NAT)│                     │
```

---

## Récapitulatif de la configuration

### Proxmox

- **vmbr99** créé, sans IP, commentaire « DMZ »
- **LXC SRV-WEB** (CT 200) : Debian 13 ou Ubuntu 24.04, 256 Mo RAM, 4 Go disque, sur vmbr99, IP 10.10.10.10/24, passerelle 10.10.10.1

### pfSense — Interface DMZ

- Interface ajoutée sur vmbr99, nommée **DMZ**, IP **10.10.10.1/24**, activée

### pfSense — Règles de pare-feu

**Interface DMZ :**

| # | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | ❌ Block | DMZ subnets | LAN subnets | Bloquer DMZ vers LAN |
| 2 | ✅ Pass | DMZ subnets | any | Autoriser DMZ vers Internet |

**Interface LAN :**

| # | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | ✅ Pass | LAN subnets | any | Autoriser LAN (règle par défaut) |

**Interface WAN :**

| # | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | ✅ Pass | any | 10.10.10.10 port 80 | NAT HTTP vers SRV-WEB (auto-créée) |

### pfSense — NAT

**Outbound :** Automatique ou règle manuelle pour 10.10.10.0/24 → WAN

**Port Forward :**

| Interface | Protocole | Port WAN | Cible | Port cible | Description |
|---|---|---|---|---|---|
| WAN | TCP | 80 | 10.10.10.10 | 80 | HTTP vers SRV-WEB |

### SRV-WEB (LXC)

- Nginx installé, page de test personnalisée sur le port 80

---

## Dépannage

### Le LAN ne peut pas accéder à la DMZ

| Vérification | Action |
|---|---|
| L'interface DMZ est-elle activée ? | pfSense → Interfaces → DMZ → Enable coché |
| La pfSense a-t-elle une IP sur la DMZ ? | pfSense → Interfaces → DMZ → 10.10.10.1/24 |
| Le LXC a-t-il la bonne passerelle ? | SRV-WEB → `ip route` → default via 10.10.10.1 |
| Une règle LAN bloque-t-elle ? | Firewall → Rules → LAN → vérifiez l'ordre |

### La DMZ accède au LAN (elle ne devrait pas)

| Vérification | Action |
|---|---|
| La règle Block est-elle en premier ? | Firewall → Rules → DMZ → Block DMZ→LAN doit être au-dessus de Pass DMZ→any |
| Avez-vous appliqué les changements ? | Cliquez « Apply Changes » après chaque modification |

### Le port forwarding ne fonctionne pas

| Vérification | Action |
|---|---|
| La règle NAT est-elle créée ? | Firewall → NAT → Port Forward → vérifiez la ligne HTTP |
| La règle WAN associée existe ? | Firewall → Rules → WAN → une règle vers 10.10.10.10:80 |
| Nginx tourne-t-il ? | Sur SRV-WEB : `systemctl status nginx` |
| Le LXC est-il sur vmbr99 ? | Proxmox → CT 200 → Network → Bridge = vmbr99 |

### La DMZ ne sort pas sur Internet

| Vérification | Action |
|---|---|
| Le NAT outbound est-il configuré ? | Firewall → NAT → Outbound → vérifiez qu'une règle couvre 10.10.10.0/24 |
| Le DNS fonctionne-t-il ? | `ping 8.8.8.8` (IP) fonctionne mais `curl example.com` non → problème DNS → ajoutez `nameserver 8.8.8.8` dans `/etc/resolv.conf` |
| La règle « Pass DMZ → any » existe ? | Firewall → Rules → DMZ → la règle Pass doit être présente |
