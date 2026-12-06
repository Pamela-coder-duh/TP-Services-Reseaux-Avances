# TP : Configuration et utilisation de VNC et noVNC

**Cours :** Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
**Enseignant :** Dr Gueye
**Étudiante :** Pamela

---

## 1. Objectif

Mettre en place un accès graphique à distance à un serveur Linux :

1. avec **VNC** (TigerVNC côté serveur, RealVNC Viewer côté client) ;
2. en **sécurisant** cet accès avec un tunnel SSH ;
3. avec **noVNC**, qui permet d'utiliser le bureau distant depuis un simple navigateur web ;
4. en rendant le tout **persistant** au redémarrage (services systemd).

## 2. Environnement

| Élément | Valeur |
|---|---|
| Serveur | VM Ubuntu Server (VirtualBox), hostname `pamela-server`, utilisateur `pamela` |
| Client | PC Windows (cmd, RealVNC Viewer, navigateur) |
| Bureau distant | XFCE |
| Réseau de la VM | Mode pont au début, puis **NAT** avec redirection de ports (voir section 8.3) |

Les adresses IP changent d'une capture à l'autre : `192.168.43.151` (pont, partage de connexion), `10.7.14.9` (pont, réseau public) et `10.0.2.15` (NAT). Les raisons sont expliquées dans la section 8.3.

**Note de sécurité :** le sujet utilise le compte `root`. J'ai travaillé avec un utilisateur normal (`pamela`), car lancer un serveur graphique accessible par le réseau en root est une mauvaise pratique.

## 3. Comprendre l'architecture

```
Partie 1 et 2 :  RealVNC --TCP:5901--> TigerVNC --> bureau XFCE
Partie 3      :  RealVNC --> localhost:5901 ==[tunnel SSH chiffré]==> serveur --> TigerVNC
noVNC         :  Navigateur --HTTP/WebSocket:6080--> websockify --TCP:5901--> TigerVNC
```

- **VNC** transmet l'écran d'un bureau Linux et renvoie les actions de la souris et du clavier. Il faut donc un environnement de bureau.
- Le **numéro d'écran** `:1` correspond au port **5901** (5900 + 1).
- **noVNC** est un client VNC écrit en JavaScript, qui s'exécute dans le navigateur.
- **websockify** fait le lien : un navigateur ne parle pas le VNC brut (TCP), seulement HTTP et WebSocket. Websockify traduit entre les deux et sert aussi les fichiers web de noVNC.
- VNC ne chiffre pas le trafic. Le **tunnel SSH** enveloppe donc la connexion dans un canal chiffré.

---

## 4. Partie 1 : installation et configuration du serveur VNC

### 4.1 Mise à jour du système
```bash
sudo apt update && sudo apt upgrade -y
```
`update` rafraîchit la liste des paquets, `upgrade` installe les nouvelles versions. On évite ainsi d'installer sur une base périmée.
À la fin, Ubuntu affiche l'écran `needrestart` (services à redémarrer après la mise à jour des bibliothèques). J'ai validé les choix par défaut.

![Mise à jour](screenshots/01-apt-update.png.png)
![needrestart](screenshots/15-needrestart.png.png)

### 4.2 Installation de TigerVNC
```bash
sudo apt install tigervnc-standalone-server -y
```
La version "standalone" crée son propre écran virtuel, indépendant de l'écran physique.

![Installation de TigerVNC](screenshots/02-install-tigervnc.png.png)

### 4.3 Installation du bureau XFCE
```bash
sudo apt install xfce4 xfce4-goodies -y
```
Ubuntu Server n'a pas d'interface graphique : sans bureau, VNC afficherait un écran vide. XFCE est léger, donc adapté à une VM.

![Installation de XFCE](screenshots/03-install-xfce.png.png)

### 4.4 Premier lancement
```bash
vncserver :1
```
La commande demande un **mot de passe VNC** (8 caractères utiles au maximum, c'est une limite du protocole) et propose un mot de passe "view-only" (lecture seule). Elle crée le dossier `~/.vnc/`. Le `:1` correspond au port 5901.

![Premier lancement de vncserver](screenshots/04-vncserver-first-run.png.png)

### 4.5 Arrêt de la session
```bash
vncserver -kill :1
```
Le fichier `xstartup` n'est lu qu'au démarrage d'une session : pour le modifier, il faut arrêter la session puis la relancer.

### 4.6 Configuration de `xstartup`
```bash
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
```
Contenu du fichier :
```bash
#!/bin/bash
xrdb $HOME/.Xresources
exec startxfce4
```
- `xrdb` charge les réglages d'apparence X.
- `exec startxfce4` lance le bureau.
- `chmod +x` rend le fichier exécutable : le serveur le lance comme un programme.

![Édition de xstartup](screenshots/05-edit-xstartup.png.png)
![Vérification de xstartup](screenshots/06-verify-xstartup.png.png)

> **Problème rencontré (voir section 8.1)** : avec la ligne du sujet `startxfce4 &`, la session se fermait immédiatement. J'ai remplacé par `exec startxfce4`.

### 4.7 Relance de la session
```bash
vncserver :1
ss -tlnp | grep 590
```
`ss` permet de vérifier que le port 5901 est en écoute.

![Relance de vncserver](screenshots/07-vncserver-restart.png.png)
![Port 5901 en écoute](screenshots/16-ss-port-5901.png.png)

---

## 5. Partie 2 : connexion directe depuis le client

Sur Ubuntu récent, TigerVNC n'écoute par défaut que sur `127.0.0.1` (sécurité : VNC n'est pas chiffré). Pour tester la connexion directe, il faut donc relancer la session en autorisant le réseau :

```bash
vncserver -kill :1
vncserver -localhost no :1
ss -tlnp | grep 590
```
`ss` affiche alors `0.0.0.0:5901`, c'est-à-dire que le port est accessible depuis le réseau.

Dans **RealVNC Viewer**, connexion à `<IP du serveur>:1` avec le mot de passe VNC. Le bureau XFCE s'affiche, et j'ai testé quelques actions dedans.

![Bureau XFCE via RealVNC](screenshots/17-realvnc-desktop.png.png)
![Tests dans le bureau distant](screenshots/18-realvnc-tests.png.png)

RealVNC signale **"Unencrypted connection"** : c'est le problème que la Partie 3 résout.

---

## 6. Partie 3 : sécurisation avec un tunnel SSH

### 6.1 Retour en écoute locale uniquement
```bash
vncserver -kill :1
vncserver :1
ss -tlnp | grep 590
```
`ss` affiche `127.0.0.1:5901` : VNC n'est plus accessible directement depuis le réseau. **La seule porte d'entrée devient SSH.** C'est ce qui rend le tunnel utile.

![Écoute locale](screenshots/19-ss-listen-local.png.png)

### 6.2 Preuve : la connexion directe échoue
La connexion directe à l'adresse du serveur échoue (RealVNC : délai d'attente dépassé).

![Échec en direct](screenshots/20-direct-fails.png.png)

### 6.3 Surveillance des journaux SSH
```bash
sudo tail -f /var/log/auth.log
```
Lancé **avant** de créer le tunnel, pour voir la connexion apparaître en direct.

### 6.4 Création du tunnel (depuis Windows)
```
ssh -L 5901:localhost:5901 pamela@<IP du serveur>
```
- `-L` : tunnel local.
- Premier `5901` : port ouvert **sur le PC**.
- `localhost:5901` : destination, vue **depuis le serveur**.

Dans `auth.log`, la ligne `Accepted password for pamela from ...` prouve que la connexion passe par SSH.

![Création du tunnel SSH](screenshots/08-ssh-tunnel.png.png)
![Journal auth.log](screenshots/21-auth-log.png.png)
![Connexion SSH acceptée](screenshots/22-auth-log-accepted.png.png)

### 6.5 Connexion à travers le tunnel
Dans RealVNC, connexion à **`localhost:5901`**. Le bureau s'affiche.

![Connexion RealVNC](screenshots/09-realvnc-connect.png.png)
![Bureau via tunnel](screenshots/23-desktop-via-tunnel.png.png)

RealVNC affiche toujours "Unencrypted connection" : c'est normal, VNC ne sait pas qu'il est dans un tunnel. Le chiffrement est assuré par SSH, en dessous.

### 6.6 Vérification côté PC
```
netstat -an | findstr 5901
```
![netstat](screenshots/24-netstat-5901.png.png)

- Les lignes `LISTENING` sur `127.0.0.1:5901` : le PC écoute en local, c'est l'**entrée du tunnel**.
- Les lignes `ESTABLISHED` : RealVNC est connecté à cette entrée locale. Le trafic part ensuite dans SSH, chiffré.

---

## 7. TP noVNC : accès par navigateur

### 7.1 Installation de noVNC et websockify
```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC && ls
sudo apt install python3-pip -y
sudo pip3 install websockify
```
`/opt` est le dossier habituel des logiciels installés à la main.

![Clonage de noVNC](screenshots/10-clone-novnc.png.png)
![Installation de websockify](screenshots/11-install-websockify.png.png)

### 7.2 Lancement du proxy
```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
```
Le proxy écoute par défaut sur le port **6080**. L'avertissement `could not find self.pem` signifie qu'il n'y a pas de certificat : le service fonctionne en HTTP, non chiffré.

![Proxy noVNC](screenshots/12-novnc-proxy.png.png)

### 7.3 Accès depuis le navigateur
Page `http://<adresse du serveur>:6080/vnc.html`, bouton **Connecter**, mot de passe VNC : le bureau s'affiche dans le navigateur, **sans rien installer** côté client.

![Page noVNC](screenshots/25-novnc-page.png.png)
![Bureau dans le navigateur](screenshots/26-novnc-desktop.png.png)

### 7.4 Sécurisation par tunnel SSH
Pour que le tunnel protège réellement, websockify ne doit plus être accessible directement. Je le lie donc à la boucle locale :
```bash
./utils/novnc_proxy --listen 127.0.0.1:6080 --vnc localhost:5901
```
L'accès direct depuis le navigateur échoue désormais.

![Accès direct refusé](screenshots/27-novnc-direct-refused.png.png)

Tunnel depuis Windows :
```
ssh -L 6080:localhost:6080 pamela@<IP du serveur>
```
Puis `http://localhost:6080/vnc.html` : le bureau s'affiche, cette fois à travers SSH.

### 7.5 Stabilité : démarrage automatique après redémarrage

**Avant :** après un `sudo reboot`, rien n'écoute sur 5901 ni 6080 et `vncserver -list` est vide. Les services ne repartent pas seuls, car rien ne le leur demande.

![Après reboot, rien n'est lancé](screenshots/28-reboot-nothing-running.png.png)

**Solution :** deux services systemd.

`/etc/systemd/system/vncserver@.service`
```ini
[Unit]
Description=TigerVNC sur l'ecran %i
After=network.target

[Service]
Type=forking
User=pamela
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/novnc.service`
```ini
[Unit]
Description=noVNC via websockify
After=network.target vncserver@1.service

[Service]
User=pamela
ExecStart=/usr/local/bin/websockify --web /opt/noVNC 127.0.0.1:6080 localhost:5901
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
- `User=pamela` : le service tourne sous un compte normal.
- `%i` : numéro d'écran passé dans le nom (`vncserver@1` donne `:1`).
- `After=` : ordre de démarrage (réseau, puis VNC, puis noVNC).
- `Restart=on-failure` : relance automatique en cas de plantage.

![Fichier de service systemd](screenshots/13-systemd-service.png.png)

Activation :
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@1 novnc
systemctl status vncserver@1 novnc
```
`enable` fait démarrer le service au boot, `--now` le lance immédiatement.

![Statut des services](screenshots/14-systemd-status.png.png)

---

## 8. Problèmes rencontrés et solutions

### 8.1 La session VNC se fermait aussitôt
Le journal indiquait `Session startup via xstartup cleanly exited too early`.
- **Cause :** avec `startxfce4 &`, le script se termine immédiatement. Or la session VNC s'arrête dès que `xstartup` se termine.
- **Solution :** `exec startxfce4`, qui remplace le script par le bureau. J'ai aussi créé `~/.Xresources` (`touch`) pour supprimer l'erreur `xrdb`.

![Erreur exited too early](screenshots/29-error-exited-too-early.png.png)

### 8.2 RealVNC : "Expiration du délai d'attente"
- **Diagnostic :** `vncserver -list` vide (aucune session), `ufw` inactif (pas de pare-feu en cause), et l'IP de la VM (`10.0.2.15`) ne correspondait pas à celle utilisée.
- **Cause :** session non lancée **et** VM en mode NAT, donc non joignable directement depuis le réseau.

### 8.3 Réseau : du pont au NAT
- J'ai d'abord passé la VM en **mode pont** pour qu'elle ait une adresse sur le réseau local (`192.168.43.151` sur un partage de connexion).
- Sur un **réseau public** (`10.7.14.9`), la connexion SSH vers la VM échouait (délai d'attente dépassé) et le `ping` restait sans réponse. Le réseau n'accepte pas un second appareil (la VM) alors qu'il accepte le PC.

![SSH : délai d'attente dépassé](screenshots/30-ssh-timeout.png.png)
![Ping sans réponse](screenshots/31-ping-timeout.png.png)

- **Solution :** repasser en **NAT**, où la VM sort par la connexion du PC. Redirections de ports VirtualBox : `2222 -> 22` (SSH) et `6081 -> 6080` (noVNC en accès direct). Connexion SSH : `ssh -p 2222 pamela@127.0.0.1`. Tant que la redirection n'était pas en place, la connexion était refusée :

![SSH : connexion refusée](screenshots/32-ssh-refused.png.png)

### 8.4 VNC écoute en local par défaut
Sur cette version d'Ubuntu, TigerVNC n'écoute que sur `127.0.0.1` (`ss` montre `127.0.0.1:5901`). La connexion directe de la Partie 2 a donc nécessité `-localhost no`. C'est un choix de sécurité raisonnable : VNC n'étant pas chiffré, il vaut mieux ne l'exposer qu'à travers SSH.

---

## 9. Réponses aux questions de réflexion

**Quelle est l'utilité de websockify dans l'architecture de noVNC ?**
Le navigateur ne sait parler qu'HTTP et WebSocket, alors que le serveur VNC parle un protocole TCP brut. Websockify traduit entre les deux, et sert aussi les fichiers web de noVNC. Sans lui, le navigateur ne peut pas joindre le serveur VNC.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**
noVNC est écrit en JavaScript et s'exécute dans le navigateur, sans installation. Il passe par un proxy WebSocket. Un client standard (RealVNC, TigerVNC Viewer) est un programme natif à installer, qui parle VNC directement avec le serveur.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**
- *Avantages :* aucune installation côté client, fonctionne sur tout système avec un navigateur, pratique pour un dépannage rapide.
- *Inconvénients :* un composant de plus à maintenir et à sécuriser (websockify), HTTP non chiffré par défaut, performances et fonctionnalités plus limitées.

---

## 10. Conclusion et points de sécurité

- VNC seul transmet l'image et les saisies **en clair** : à ne pas exposer sur un réseau. Le tunnel SSH règle ce problème, à condition que le service VNC (et websockify) n'écoute plus que sur `127.0.0.1`. Sans cela, le tunnel est contournable.
- Le mot de passe VNC est limité à 8 caractères, un autre argument pour ne pas exposer le service directement.
- Pour une vraie utilisation, il faudrait en plus du HTTPS pour noVNC (certificat), une authentification SSH par clé, et un pare-feu.
- Ce TP m'a permis de comprendre le rôle de chaque brique : serveur VNC, bureau, client, proxy WebSocket, tunnel SSH et services systemd. Il m'a aussi appris à diagnostiquer des pannes réseau avec une méthode précise (`ss`, `ping`, journaux).
