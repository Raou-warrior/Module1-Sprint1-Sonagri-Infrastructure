Procédure complète d'installation d'ubuntu server 2022

Ce document présente les différentes étapes suivies pour installer Ubuntu Server dans une machine virtuelle à l'aide du logiciel Oracle VM VirtualBox.
L'objectif est de disposer d'un environnement Linux permettant de réaliser des exercices d'administration système et de configuration d'infrastructure avec des commandes linux

1- LES ELEMENTS NECESSAIRES

Avant de commencer l'installation, les éléments suivants sont nécessaires :

- Un ordinateur fonctionnel

- Le logiciel Oracle VM VirtualBox à télécharger et installer

- Le fichier ISO d'installation d'Ubuntu Server 2022

- Une connexion Internet

- Un espace disque disponible sur notre ordinateur pour la machine virtuelle.


2- Création de la machine virtuelle

Etape1 : Ouvrir VirtualBox

Lancer Oracle VM VirtualBox

Cliquer sur « Nouvelle » pour créer une machine virtuelle

Donner le nom suivant à la machine : srv-ubuntu-cotonou

Sélectionner Linux comme type de système

Sélectionner Ubuntu (64-bit) comme version


Étape 2 : Configurer les ressources

Les paramètres de mémoire et de processeur sont définis pour permettre le fonctionnement de la machine virtuelle

Mémoire vive (RAM) : 2048 Mo (2 Go)

Processeur : nombre de processeurs configuré dans VirtualBox

Architecture : 64 bits


Étape 3 : Créer le disque dur virtuel

Choisir l'option de création d'un nouveau disque dur virtuel

Sélectionner le format de disque proposé par VirtualBox (VDI, si utilisé)

Choisir un disque à allocation dynamique, si cette option a été sélectionnée

Définir la taille du disque virtuel


3- Installation d'Ubuntu Server

Étape 4 : Charger le fichier ISO

Ouvrir les paramètres de la machine virtuelle

Accéder à la rubrique « Stockage »

Sélectionner le lecteur optique virtuel

Charger le fichier ISO d'Ubuntu Server


Étape 5 : Démarrer la machine virtuelle

Sélectionner la machine srv-ubuntu-cotonou

Cliquer sur « Démarrer ».

Attendre le chargement de l'installateur Ubuntu Server.


Étape 6 : Suivre l'installation

Dans l'installateur Ubuntu Server : Sélectionner la langue, Configurer le clavier, Configurer le réseau, Définir les paramètres du proxy si nécessaire, Configurer le miroir de téléchargement des paquets, définir le stockage et confirmer l'utilisation du disque virtuel, réer le profil utilisateur.

Définir le nom du serveur : srv-ubuntu-cotonou, Définir le nom d'utilisateur : karim, Définir un mot de passe sécurisé, Sélectionner les options supplémentaires proposées par l'installateur, Lancer l'installation du système.


Étape 7 : Redémarrer la machine

À la fin de l'installation

Redémarrer la machine virtuelle

Attendre le démarrage d'Ubuntu Server

Se connecter avec le compte utilisateur créé pendant l'installation.


4- Vérification de l'installation

Après l'installation, plusieurs commandes permettent de vérifier le bon fonctionnement du système.

Commande               Fonction

hostname               Affiche le nom de la machine

hostnamectl            Affiche les informations sur le nom d'hôte

ip addr                Affiche l'adresse ip réseau. Mettre la configuration Réseau en NAT

df -h                  Vérifier l'espace disque disponible

free -h                Vérifier l'utilisation de la mémoire

whoami                 Afficher l'utilisateur connecté

Etc.....

5- Configuration de la connexion SSH

Pour permettre l'administration du serveur depuis Windows (l'hôte), le service SSH a été installé et configuré.

Étape 1 : Mettre à jour les paquets

sudo apt update

Étape 2 : Installer le serveur SSH

sudo apt install openssh-server -y

Étape 3 : Activer le service SSH

sudo systemctl enable --now ssh

Étape 4 : Vérifier le service

sudo systemctl status ssh

Le service doit apparaître comme actif (active/running) en vert

Étape 5 : Récupérer l'adresse IP

ip addr

Étape 6 : Se connecter depuis Windows

Depuis PowerShell, utiliser la commande :

ssh karim@ADRESSE_IP_DU_SERVEUR pour se connecter au serveur à distance  ,remplacer ADRESSE_IP_DU_SERVEUR par l'adresse IPv4 réelle de la machine virtuelle

Une connexion SSH a été testée avec succès depuis Windows et effectuer des action a distance.


6- Résultat final à vérifier à la fin de l'installation et de la configuration :

1. Ubuntu Server est installé dans VirtualBox, la machine fonctionne

2. La machine virtuelle porte le nom srv-ubuntu-cotonou à vérifier en voyant karim@srv-ubuntu-cotonou

3. Le compte utilisateur karim est disponible, taper commande id karim

4. Le réseau permet l'accès à la machine virtuelle, mettre le réseau en NAT dans configuration

5. Le service SSH permet une connexion distante depuis Windows.