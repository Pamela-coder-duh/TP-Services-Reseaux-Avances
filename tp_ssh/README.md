# TP : Mise en place du protocole SSH

**Université Cheikh Anta Diop de Dakar**
**École Supérieure Polytechnique** : Département Informatique

- **Par :** Paméla Magrastéfie AZONNOUDO et Khady FALL
- **Classe :** L3-GLSI-A
- **Cours :** Services Réseaux Avancés
- **Professeur :** Keba GUEYE

---

## Sommaire

1. [Introduction](#1-introduction)
2. [Environnement et test réseau](#2-environnement-et-test-réseau)
3. [Étape 1 : Installation du serveur SSH](#3-étape-1--installation-du-serveur-ssh)
4. [Étape 2 : Connexion SSH depuis le client](#4-étape-2--connexion-ssh-depuis-le-client)
5. [Étape 3 : Configuration des clés SSH](#5-étape-3--configuration-des-clés-ssh)
6. [Étape 4 : Tunnel SSH](#6-étape-4--tunnel-ssh)
7. [Difficultés rencontrées](#7-difficultés-rencontrées)
8. [Conclusion](#8-conclusion)

---

## 1. Introduction

**Objectif du TP :** comprendre comment utiliser SSH (Secure Shell) pour sécuriser l'accès à une machine distante.

SSH permet de prendre le contrôle d'une machine à distance avec une connexion **chiffrée**. Avec des protocoles plus anciens comme Telnet, le mot de passe et les commandes circulent en clair sur le réseau ; avec SSH, ils sont protégés.

Le TP suit une progression : installer le serveur SSH, s'y connecter avec un mot de passe, remplacer le mot de passe par une paire de clés, puis faire passer d'autres services (web et base de données) à l'intérieur d'un tunnel SSH.

---

## 2. Environnement et test réseau

| Machine | Rôle | Système | Adresse IP |
|---|---|---|---|
| PC portable | Client | Windows 11 | 192.168.1.9 |
| Machine virtuelle (VirtualBox) | Serveur | Ubuntu Server 22.04.5 LTS | 192.168.1.14 |


Le serveur utilise l'utilisateur `pamela`.


**Test de connectivité (ping depuis Windows vers la VM) :**

![Ping vers la VM](images/03-ping.png.png)

4 paquets envoyés, 4 reçus, 0 % de perte : le PC et la VM communiquent. Le TTL de 64 est typique d'une machine Linux (Windows répond avec 128).

---

## 3. Étape 1 : Installation du serveur SSH

**Objectif :** installer et démarrer le serveur OpenSSH sur la VM.

Commandes exécutées sur la VM :

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
apt policy openssh-server
sudo systemctl start ssh
```

- `enable` fait démarrer SSH automatiquement à chaque démarrage de la machine.
- `start` le démarre immédiatement.

**Vérification de l'installation du paquet :**

![apt policy openssh-server](images/04-aptpolicy.png.png)

La ligne `Installé` indique une version, donc le paquet est bien installé.

**Démarrage et état du service :**

![Démarrage et statut du service ssh](images/05-start-status-ssh.png.png)

Le service est `active (running)` et écoute sur le port 22 (`Server listening on 0.0.0.0 port 22`).

**Vérification que le port 22 est ouvert :**

![Port 22 en écoute](images/06-port-22.png.png)

Le port 22 est en état `LISTEN`, en IPv4 et en IPv6.

---

## 4. Étape 2 : Connexion SSH depuis le client

**Objectif :** se connecter au serveur depuis le PC Windows avec un mot de passe.

Commande exécutée sur Windows :

```bash
ssh pamela@192.168.1.14
```

À la première connexion, SSH ne connaît pas encore le serveur et demande de confirmer son empreinte (*fingerprint*). Après avoir répondu `yes`, elle est enregistrée dans le fichier `known_hosts`, et SSH préviendra si elle change un jour.

![Confirmation de l'empreinte du serveur](images/07-ssh-fingerprint.png.png)

Le mot de passe de `pamela` est ensuite demandé, puis le message de bienvenue d'Ubuntu s'affiche :

![Message de bienvenue](images/08-ssh-bienvenue.png.png)

![Prompt sur le serveur](images/09-ssh-prompt.png.png)

Le prompt `pamela@pamela-server:~$` montre que je suis connectée au serveur depuis mon PC Windows.

---

## 5. Étape 3 : Configuration des clés SSH

**Objectif :** remplacer le mot de passe par une authentification par clé.

### Principe

On génère une **paire de clés** :
- la **clé publique** peut être copiée sur le serveur, c'est un « cadenas » ;
- la **clé privée** reste sur le client, c'est la seule « clé » qui ouvre ce cadenas.

Le client prouve son identité avec sa clé privée, sans qu'aucun mot de passe ne circule sur le réseau.

### Différence avec le sujet

Le sujet demande de générer les clés **sur le serveur** et d'envoyer la clé publique **au client**. On a fait l'inverse : on a généré la paire de clés **sur le client** (Windows) et copié la clé publique **sur le serveur**. C'est le client qui doit prouver son identité, donc c'est sur lui que la clé privée doit se trouver. De plus, pour que la connexion se fasse sans mot de passe, la clé publique doit être enregistrée dans le fichier `~/.ssh/authorized_keys` du serveur, et pas seulement déposée dans le dossier `/home`.

### 5.1 Génération de la paire de clés (sur Windows)

```bash
ssh-keygen -t ed25519
```

J'ai choisi l'algorithme **Ed25519**, plus moderne et plus court que RSA. L'emplacement par défaut a été gardé et la passphrase laissée vide (pour les besoins du TP).

![Génération de la paire de clés](images/10-keygen.png.png)

### 5.2 Vérification de la présence des fichiers et de leur contenu

```bash
dir %USERPROFILE%\.ssh
type %USERPROFILE%\.ssh\id_ed25519.pub
```

![Fichiers du dossier .ssh](images/11-dir-ssh.png.png)

On y trouve `id_ed25519` (clé privée) et `id_ed25519.pub` (clé publique).

![Contenu de la clé publique](images/12-type-pub.png.png)

La clé publique tient sur une seule ligne qui commence par `ssh-ed25519`. Elle peut être partagée sans risque, contrairement à la clé privée.

### 5.3 Copie de la clé publique sur le serveur

```bash
scp C:\Users\hp\.ssh\id_ed25519.pub pamela@192.168.1.14:/home/pamela
```

`scp` copie un fichier à travers une connexion SSH (donc chiffrée). Le mot de passe est encore demandé à ce stade, car la clé n'est pas encore en place.

![Copie avec scp](images/13-scp.png.png)

### 5.4 Enregistrement de la clé sur le serveur

Commandes exécutées sur la VM :

```bash
mkdir -p ~/.ssh
cat id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys
```

- `mkdir -p` crée le dossier `.ssh` s'il n'existe pas.
- `>>` **ajoute** la clé à la fin du fichier `authorized_keys` sans effacer les clés déjà présentes (`>` écraserait le fichier).
- Les droits `700` et `600` réservent l'accès au propriétaire. Sans eux, SSH ignore la clé par sécurité.

![Enregistrement de la clé](images/14-authorized-keys.png.png)

### 5.5 Test de connexion

```bash
ssh pamela@192.168.1.14
```

![Connexion sans mot de passe](images/15-connexion-sans-mdp.png.png)

La connexion s'ouvre directement, **sans demander de mot de passe** : l'authentification par clé fonctionne. Le message `Last login ... from 192.168.1.9` confirme que la connexion vient bien de mon PC Windows.

---

## 6. Étape 4 : Tunnel SSH

**Objectif :** faire passer un autre protocole (HTTP, puis MySQL/MariaDB) à travers la connexion SSH, donc dans un canal chiffré qui n'utilise que le port 22.

### La commande du tunnel

```bash
ssh -L <port_local>:<destination>:<port_destination> utilisateur@ip_serveur
```

- `<port_local>` : un port de mon PC, libre de choix.
- `<destination>` et `<port_destination>` : l'adresse et le port du service visé, **vus depuis le serveur**. `127.0.0.1` désigne donc la VM elle-même.

Tout ce qui est envoyé sur le port local du PC est transporté chiffré par SSH jusqu'au serveur, qui le transmet au service.

### 6.1 Tunnel vers un serveur web (Apache)

On a installé Apache sur la VM (`sudo apt install apache2`) et vérifié qu'il tourne :

![Statut d'Apache](images/16-apache-status.png.png)

Puis vérifié qu'il écoute sur le port 80 :

```bash
ss -tlnp
```

![Port 80 en écoute](images/17-port-80.png.png)

Ouverture du tunnel depuis Windows :

```bash
ssh -L 1024:127.0.0.1:80 pamela@192.168.1.14
```

![Ouverture du tunnel web](images/18-tunnel-web.png.png)

Le port 1024 de mon PC est redirigé vers le port 80 de la VM. La fenêtre doit rester ouverte, sinon le tunnel se ferme.

**Test dans le navigateur** (`http://localhost:1024`) :

![Page Apache via le tunnel](images/19-page-apache.png.png)

La page d'accueil d'Apache s'affiche : la requête web est bien passée par le tunnel.

**Preuve que c'est le tunnel qui fonctionne :** On a fermé la session avec `exit`, puis rechargé la page.

![Fermeture du tunnel](images/20-exit-tunnel.png.png)

![Page inaccessible après la fermeture](images/21-page-inaccessible.png.png)

La page n'est plus accessible (`ERR_CONNECTION_REFUSED`) : plus rien n'écoute sur le port 1024.

### 6.2 Tunnel vers la base de données (MariaDB)

J'ai installé MariaDB et vérifié son état :

![Statut de MariaDB](images/22-mariadb-status.png.png)

Le service est `active (running)`.

J'ai ensuite créé une base, un utilisateur et ses droits :

![Création de la base et de l'utilisateur](images/23-mariadb-sql.png.png)

- Un utilisateur dédié est nécessaire, car `root` de MariaDB utilise une authentification locale et ne peut pas se connecter par le réseau.
- L'utilisateur est défini avec `@'localhost'`, car à travers le tunnel la connexion arrive sur le serveur comme venant de lui-même.

Ouverture du tunnel vers MariaDB :

```bash
ssh -L 1025:127.0.0.1:3306 pamela@192.168.1.14
```

![Ouverture du tunnel MariaDB](images/24-tunnel-mariadb.png.png)

Le port de destination **3306** est le port par défaut de MariaDB. J'ai pris le port local **1025**, différent de celui du tunnel web (1024), pour distinguer les deux tunnels et pouvoir les garder ouverts en même temps.

**Vérification :**

![Vérification du port local](images/25-netstat-test.png.png)

`netstat` montre que mon PC écoute sur `127.0.0.1:1025` et `Test-NetConnection` répond `TcpTestSucceeded : True` : le tunnel vers MariaDB est opérationnel.

Ce premier test prouve que le tunnel est actif et répond, mais pas qu'une connexion à la base fonctionne. J'ai donc fait un test complet avec un client MariaDB/MySQL.

**Test de connexion à la base depuis Windows :** j'ai utilisé le client **HeidiSQL**, configuré avec l'hôte `127.0.0.1` et le port `1025` (le port local du tunnel), avec l'utilisateur créé précédemment.


La connexion réussit et la base `tp_ssh` apparaît dans la liste :

![Base tp_ssh dans HeidiSQL](images/28-heidisql-tp-ssh.png.png)


Le client se connecte à `127.0.0.1` sur mon PC, et non à l'adresse de la VM : la requête passe donc bien par le tunnel SSH. Ce test prouve qu'une vraie connexion MariaDB, avec identifiants, traverse le tunnel, et pas seulement que le port répond.

L'utilisateur n'a de droits que sur sa base : seules les bases `information_schema` et `tp_ssh` sont visibles, contrairement à la session administrateur (`sudo mariadb`) qui montrait aussi `mysql`, `performance_schema` et `sys`.


### Remarque sur l'accès direct

Apache écoute sur toutes les interfaces (`*:80`) et je n'ai configuré aucun pare-feu sur la VM : la page est donc en principe aussi accessible directement via `http://192.168.1.14`, sans tunnel. Dans cette configuration, le tunnel n'est pas indispensable pour atteindre le service ; son intérêt est de **chiffrer** le trafic (qui circulerait sinon en clair) et de le faire passer par le seul port 22.

---

## 7. Difficultés rencontrées

- **Sens des clés SSH :** le sujet génère les clés sur le serveur, ce qui ne permet pas la connexion sans mot de passe. J'ai inversé le sens (voir étape 3).
- **Terminal de la VM :** Ubuntu Server n'a pas d'interface graphique et le copier-coller avec Windows ne fonctionne pas dans la console de la VM. Passer par SSH depuis Windows a résolu ce problème.
- **Commandes MariaDB :** mes premières commandes `CREATE USER` et `GRANT` ont donné une erreur de syntaxe (ERROR 1064), car je n'avais pas écrit les commandes SQL complètes (nom d'utilisateur, mot de passe, base cible). Une fois la syntaxe complète utilisée, elles ont fonctionné.
- **Utilisateur MariaDB dédié :** `root` s'authentifie localement sur la VM, d'où la création d'un utilisateur `@'localhost'` pour la connexion à travers le tunnel.

---

## 8. Conclusion

Ce TP m'a permis de mettre en place SSH de bout en bout : installation du serveur, connexion avec mot de passe, authentification par clé, puis tunnels pour le web et la base de données.

J'en retiens que :
- SSH chiffre la connexion et protège les mots de passe ;
- l'authentification par clé est plus sûre qu'un mot de passe, car la clé privée ne quitte jamais le client ;
- un tunnel SSH permet de protéger un autre service en le faisant passer dans une connexion chiffrée.
