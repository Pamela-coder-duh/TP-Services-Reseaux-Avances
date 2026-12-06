# TP : DHCP

**Université Cheikh Anta Diop de Dakar**
**École Supérieure Polytechnique** : Département Informatique

- **Par :** Paméla Magrastéfie AZONNOUDO
- **Classe :** L3-GLSI-C
- **Cours :** Services Réseaux Avancés
- **Professeur :** Kéba GUEYE

---

## Sommaire
- [TP : DHCP](#tp--dhcp)
  - [Sommaire](#sommaire)
  - [1. Environnement et test réseau](#1-environnement-et-test-réseau)
  - [2. Partie 1 :Créer 3 machines (host-only,reseaux internes)](#2-partie-1-créer-3-machines-host-onlyreseaux-internes)
  - [3. Partie 2 :Configurer le serveur DHCP](#3-partie-2-configurer-le-serveur-dhcp)
  - [4.Partie 3 :Configurer la base de données](#4partie-3-configurer-la-base-de-données)
  - [5. Difficultés rencontrées](#5-difficultés-rencontrées)

---

## 1. Environnement et test réseau

1ere VM : Ubuntu Server : C'est le serveur
 Nom : Pamela Server; utilisateur : pamela-server

2e VM : Debian avec interface graphique : C'est le premier client
 Nom : Pamela Debian, utilisateur : pamela-debian

3e VM :  Debian avec interface graphique : C'est le deuxieme client 
 Nom : Dhcp Pamela Debian, utilisateur : client2

Les trois machines sont sur réseau interne.


---

## 2. Partie 1 :Créer 3 machines (host-only,reseaux internes)

**1-Création des trois machines :** 
J'ai bien trois machines virtuelles en réseau interne

![machine serveur en réseau interne](images/01-serveurenreseauinterne.png)

![premiere machine cliente en réseau interne](images/02-1erclientenreseauinterne.png)

![deuxieme machine serveur en réseau interne](images/03-2emeclientenreseauinterne.png)

**2-IP fixe sur Ubuntu Server :** 
L'adresse IP est : 192.168.10.1

![adresse ip du serveur](images/04-ipserveur.png)



## 3. Partie 2 :Configurer le serveur DHCP

**1-Installation de Kea :** 
J'ai installé kea 
![Installation de Kea](images/05-installationkea.png)

**2-Configurer Kea :**
je l'ai ensuite configuré : 
![Configuration de Kea](images/06-configurationkea.png)

![nano](images/07-nanoconfigkea.png)

**3-Test de Kea :**
Kea est maintenant actif : 

![Keaisrunning](images/08-keaestactif.png)


**4-Tester sur chaque client Debian:**
Ça marche sur les deux clients :
Client 1 (Pamela Debian) :
![Premier client](images/09-testclient1.png)

CLient 2 (Dhcp Pamela Debian) :
![Deuxième client](images/10-testclient2.png)

Le DHCP marche bien : 
![DHCP marche](images/1101-dhcpmarche.png)

## 4.Partie 3 :Configurer la base de données

**1. Installation deMariaDB et l'outil Kea:**

J'ai bien fait l'installation 

![Installation](images/11-installationmariadbkea.png)

**2. Création de la base et de l'utilisateur :**
 

![Création de la base de donnée et de l'utilisateur](images/12-mariadb.png)


**3. Création des tables :**
 

![Création des tables](images/13-tables.png)

La liste des tables: 

![Les tables](images/14-listetables.png)

**4.Branchement Kea sur la base:**


![Kea sur la base](images/15-keasurbase.png)

**5.Vérifiecation si la demande d'IP aux clients marche toujours :**
Ça marche chez les deux clients

Client 1 : ![Demande Ip client 1](images/16-client1ipok.png)

Client 2 : ![Demande Ip client 2](images/17-client2ipok.png)


**6.Vérification du contenu de la base:**
Ça fonctionne, il y a bien les adresses IP, MAC ainsi que le début et la fin du bail de chaque client 

![Le contenu de la base](images/18-contenubase.png)

**7.Preuve que le bail st suivi:**

20 minutes après, fin_bail a effectivement avancé

![fin_bail a avance](images/19-finbailaavance.png)


## 5. Difficultés rencontrées

- **Disque plein pendant les installations :** pendant que j'installais deux VMs en même temps, VirtualBox a mis l'une d'elles en pause avec l'erreur `DrvVD_DISKFULL` (« Host system reported disk full »). C'est le disque C: de mon PC qui était plein, pas celui de la VM : les disques virtuels grossissent pendant l'installation et deux installs en parallèle remplissent l'espace deux fois plus vite. L'erreur était non fatale, donc la VM n'était pas perdue. J'ai libéré de la place sur C:, fini une installation à la fois, et réutilisé mes VMs existantes (Ubuntu Server et Debian) au lieu d'en créer de nouvelles.
- **Impossible de copier-coller dans la console du serveur :** la console de la VM Ubuntu Server est en mode texte et ne gère pas le copier-coller, ce qui rendait les longues commandes et les fichiers de configuration pénibles à taper. J'ai ajouté une redirection de port dans VirtualBox (adaptateur 1 en NAT, port hôte 2222 vers port invité 22) et je me suis connectée en SSH depuis PowerShell avec `ssh pamela@127.0.0.1 -p 2222`. Là, le copier-coller marche normalement.
- **L'adresse IP fixe du serveur disparaissait après un redémarrage :** après avoir redémarré les machines, `enp0s8` n'avait plus que son adresse `inet6 fe80::...` et plus de `192.168.10.1/24`. En ouvrant `/etc/netplan/50-cloud-init.yaml`, j'ai vu que ma configuration avait été effacée : cloud-init réécrit ce fichier à chaque démarrage. J'ai désactivé sa gestion du réseau avec `network: {config: disabled}` dans `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`, puis j'ai réécrit le fichier netplan et fait `sudo netplan apply`. J'ai ensuite redémarré le serveur pour vérifier que l'adresse restait bien en place.
- **Les clients ne recevaient pas d'IP alors que Kea était « active (running) » :** les Debian affichaient « l'activation du réseau a échoué » et n'avaient que l'adresse `fe80::...`, sans IPv4. Le journal de Kea (`sudo journalctl -u kea-dhcp4-server`) montrait `DHCPSRV_OPEN_SOCKET_FAIL` puis `DHCPSRV_NO_SOCKETS_OPEN` : Kea avait démarré alors que `enp0s8` était éteinte ou sans adresse IPv4, donc il n'écoutait sur aucune interface. Il fallait d'abord que `enp0s8` ait bien `192.168.10.1/24`, puis relancer Kea avec `sudo systemctl restart kea-dhcp4-server`, et relire le journal après quelques secondes pour vérifier que ces deux erreurs avaient disparu. J'ai aussi appris que la ligne `listening on interface enp0s8` apparaît même quand ça échoue : le vrai signe de réussite, c'est l'absence de `OPEN_SOCKET_FAIL`.
