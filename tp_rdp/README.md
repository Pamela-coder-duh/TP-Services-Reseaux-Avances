# TP : Configuration et Utilisation de Remote Desktop Protocol (RDP) 

**Université Cheikh Anta Diop de Dakar**
**École Supérieure Polytechnique** : Département Informatique

- **Par :** Paméla Magrastéfie AZONNOUDO
- **Classe :** L3-GLSI-C
- **Cours :** Services Réseaux Avancés
- **Professeur :** Kéba GUEYE

---

## Sommaire

1. [Introduction](#1-introduction)
2. [Environnement et test réseau](#2-environnement-et-test-réseau)
3. [Partie 1 :  Activer le Bureau à Distance sur le Serveur Windows](#3-Partie-1--Activer-le-Bureau-à-Distance-sur-le-Serveur-Windows)
4. [Partie 2 : Connexion au Serveur RDP depuis un Client Windows](#4-étape-2--connexion-au-serveur-rdp-depuis--client-windows)
5. [Étape 3 : Connexion au Serveur RDP depuis un Client Linux ](#5-étape-3--Connexion-au-Serveur-RDP-depuis-un-Client-Linux)
6. [Étape 4 :Activation du service RDP sous virtualbox pour accès à une machine ](#6-étape-4--Activation-du-service-RDP-sous-virtualbox-pour-accès-à-une-machine)
7. [Difficultés rencontrées](#7-difficultés-rencontrées)
8. [Conclusion](#8-conclusion)

---

## 1. Introduction

**Objectif du TP :** configurer et utiliser RDP (Remote Desktop Protocol) pour accéder à un ordinateur Windows à distance, de manière sécurisée.

RDP est un protocole de Microsoft qui permet de prendre le contrôle du **bureau graphique** d'une machine à distance : l'écran du serveur est envoyé au client, et le clavier et la souris du client sont envoyés au serveur. Le serveur écoute sur le **port TCP 3389**, la connexion est chiffrée et elle demande une authentification : le nom d'utilisateur et le mot de passe d'un compte autorisé **sur la machine distante**. Contrairement à SSH, qui donne accès à un terminal, RDP donne accès au bureau complet.

Le TP suit une progression :
1. activer le Bureau à distance sur le serveur Windows et le préparer (version de Windows, utilisateurs autorisés, pare-feu) ;
2. se connecter depuis un client Windows avec `mstsc` ;
3. se connecter depuis un client Linux avec Remmina ;
4. activer le serveur d'affichage distant de VirtualBox pour accéder à l'écran d'une machine virtuelle en RDP.

---

## 2. Environnement et test réseau

| Machine | Rôle | Système | Adresse IP |
|---|---|---|---|
| Mon PC  DESKTOP-0042S0U | Seerveur RDP (parties 1, 2 et 3) | Windows en mode Pro | 192.168.1.4 |
| PC Windows de ma sœur | Client RDP (partie 2 et partie 4) | Windows |         |
| Machine virtuelle « Pamela Debian » (VirtualBox) | Client Linux avec Remmina (partie 3) et machine dont l'écran est diffusé par VirtualBox (partie 4) | Debian |           |

Comptes utilisés sur le serveur :
- `hp` : mon compte habituel, qui a déjà accès au Bureau à distance ;
- `testrdp` : compte local avec mot de passe, ajouté à la liste des utilisateurs du Bureau à distance.

Les deux machines Windows sont sur le même réseau local. Le serveur RDP de Windows écoute sur le port **3389**.


---

## 3. Partie 1 : Activer le Bureau à Distance sur le Serveur Windows

**1-Vérification de la Version de Windows :** Faite

![version windows](images/01-windowspro.png)

**2-Activation du bureau à ddistance :** Faite
![activation bureau à distance](images/02-activation.png)

Le nom de mon pc est : DESKTOP-0042S0U et mon adresse IP est : 192.168.1.4

**3. Configurer l'Accès des Utilisateurs :**
Mon utilisateur est hp et il a déjà accès mais j'ai ajouté un autre : testrdp
![ajout d'utilisateur](images/03-testrdp.png)


**4. Vérifier les Paramètres du Pare-feu :**
J'ai bien coché ce qu'il faut
![paramètres du pare-feu ](images/04-parametresparefeu.png)


## 4. Partie 2 : Connexion au Serveur RDP depuis un Client Windows

J'ai essayé de  me connecter depuis ma machine mais ça marche alors j'essaie avec une autre machine Windows qui est sur le meme réseau que moi.

![Connexion à distance tout en ayant configuré les options de connexion](images/05-connexionadistance.jpeg)

![Infos de connexion](images/06-infosconnexion.jpeg)

J'ai pu me connecter à mon pc depuis un autre et je constate que les application s'affichent et envoient des notifications comme sur mon pc. Mais, certainesn applications ne marchent pas très bien.

![Vue sur le bureau de mon pc depuis un autre pc](images/07-bureaudemonpcdepuisunautrepc.png)


## 5.Partie 3 :  Connexion au Serveur RDP depuis un Client Linux 


**1. Installer un Client RDP (Remmina ou FreeRDP) :**

J'ai bien installé Remmina 

![Installation de Remmina](images/08-installationremmina.png)

**2. Lancer Remmina et Configurer la Connexion :**
Nouvelle connexion : 

![Nouvelle connexion](images/09-nouvelleconnexionremmina.png)

Le certificat : 

![Le certificat reçu](images/10-certificat.png)

Test de la Connexion :


![Test de la connexion](images/11-testdelaconnexion.png)


## 6.Partie 4 : Activation du service RDP sous virtualbox pour accès à une machine 

Configuration de RDP dans Virtual Box :

![rdp sous virtual box](images/12-rdpsousvirtualbox.png)

Connexion à distance grace à l'adresse IP et le protocole : 

![connexion à distance](images/13-connexiondistance.png)

La connexion est réussie : 

![connexion réussie](images/14-connexionreussie.png)

## 7. Difficultés rencontrées

- **Se connecter à sa propre machine :** mon premier essai avec `mstsc` depuis mon propre PC a échoué (message : impossible de se connecter à une autre session de la console car une session est en cours). Windows n'accepte pas qu'on se connecte en RDP à la machine sur laquelle on est déjà connecté. Il faut donc deux machines, d'où l'utilisation du PC de ma sœur comme client.
- **Compte Microsoft refusé :** mon compte `hp` est lié à un compte Microsoft, et la connexion RDP avec mon adresse e-mail et mon mot de passe Microsoft a été refusée. J'ai créé un compte local `testrdp` avec un mot de passe (obligatoire pour le RDP), puis je l'ai ajouté dans « Utilisateurs du Bureau à distance ». La connexion a alors fonctionné. Au passage, j'ai compris que les identifiants demandés sont ceux de la **machine distante** (le serveur), pas ceux du client.
- **Identifiants et ajout d'utilisateur :** mon compte `hp` avait déjà accès (compte administrateur), donc l'étape « ajouter un utilisateur » ne changeait rien pour lui. J'ai ajouté `testrdp` pour illustrer l'étape.
- **Conflit de port avec VirtualBox (partie 4) :** le serveur d'affichage distant de VirtualBox utilise lui aussi le port 3389, déjà occupé par le serveur RDP de Windows. La commande `netstat -an | findstr 3390` n'affichait rien, et `VBoxManage showvminfo "Pamela Debian"` montrait que VRDE était bien activé mais sur le port 3389. Un port ne peut être utilisé que par un seul service à la fois. J'ai désactivé le Bureau à distance de Windows pour libérer le port 3389 (une fois les parties 1 à 3 terminées), puis redémarré la VM, et la connexion à la VM a fonctionné.
- **Performances :** une fois connecté à mon PC depuis l'autre machine, certaines applications ne fonctionnent pas très bien à distance.

---

## 8. Conclusion

Ce TP m'a permis de mettre en place RDP de bout en bout : préparer le serveur Windows, s'y connecter depuis un client Windows et depuis un client Linux, puis accéder à l'écran d'une machine virtuelle grâce au serveur d'affichage distant de VirtualBox.

J'en retiens que :
- RDP donne accès au **bureau graphique** d'une machine distante, via le port TCP 3389 ;
- il faut deux machines : une pour le serveur, une pour le client ;
- on s'authentifie toujours auprès de la **machine distante**, avec un compte autorisé qui possède un mot de passe ;
- Windows Home ne peut pas servir de serveur RDP, et sur Windows Pro une seule session est possible à la fois ;
- le certificat présenté à la première connexion est auto-signé : en production, il faut vérifier l'identité du serveur avant de l'accepter ;
- un port ne peut être utilisé que par un seul service, d'où le conflit entre Windows et VirtualBox sur le port 3389 ;
- avec VirtualBox, on voit l'écran de la machine virtuelle elle-même, sans serveur RDP dans la VM. La méthode d'authentification « Null » du sujet n'impose aucun mot de passe : acceptable en laboratoire, risqué sur un vrai réseau.

Côté sécurité, il ne faut pas exposer le port 3389 directement sur Internet : on passe par un VPN, avec des mots de passe robustes et des comptes limités aux utilisateurs qui en ont besoin.
