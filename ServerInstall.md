# Installation du serveur

## Matériel utilisé

Le serveur est un PC embarqué avec les caractéristiques suivantes:
* AMD Geode LX 800, 500MHz without fan, inkl. 512MB DDR SoDIMM, VGA on board
* 80 Go 2,5' HDD 
* 1 x LAN / 2 x USB 2.0
* 2x RS232
* Power Supply AC-DC 24W or DC 12-24V terminal block
* Dimensions 123.0mm x 120.0mm x 44mm
* Keyboard/Mouse connector

Le modèle utilisé est disponible chez ce fournisseur : http://www.visionsystems.de/produkte/emrunner-5202-din-rail.html

## Installation des logiciels

Le système d'exploitation choisi est Debian Jessy 32 bits car contrairement à Ubuntu, cette distribution gère encore nativement les processeurs NON-PAE comme les AMD GEODE. L'image du système d'exploitation est disponible à l'adresse suivante : http://cdimage.debian.org/debian-cd/8.2.0/i386/iso-cd/debian-8.2.0-i386-netinst.iso 
A partir de ce fichier, il faut créer une clé USB bootable avec un logiciel comme : 
* Sous Windows, LinuxLive USB Creator : http://www.linuxliveusb.com/fr/home 
* Sous Ubuntu, le créateur de disque de démarrage : https://doc.ubuntu-fr.org/usb-creator

Ensuite, il faut démarrer le PC et éventuellement modifier le BIOS en appuyant sur [DEL] au démarrage afin de changer l'ordre des périphériques utilisés pour le boot. 

Procéder à l'installation de Debian en n'installant aucune interface graphique, ni aucun programme spécifique.

Une fois le système d'exploitation installé, il y plusieurs programmes à installer avec l'utilisateur root :

### Le serveur SSH

Pour accéder à la machine sans clavier ni écran, nous avons besoin d'une accès à la console via le réseau ethernet.

Pour l'installer : `apt-get install ssh`

Par défaut, il n'est pas possible d'accéder à SSH via l'utilisateur root. Il faut modifier la configuration du serveur selon les instructions disponibles ici : http://linuxconfig.org/enable-ssh-root-login-on-debian-linux-server

### Python 3 et MinimalModBus

Pour installer Python 3 : `apt-get install python3-pip`

Pour installer MinimalModBus : `pip3 install minimalmodbus`

### Git

Pour installer git : `apt-get install git`

## Installer et configurer le serveur SCADA

### Cloner le dépôt GIT

Se placer dans le dossier de son choix (j'ai choisi `/root`), et cloner le code source du dépôt GitHub dans un sous dossier (ici j'ai choisi `scada`): `git clone https://github.com/DDorch/Scada_DDorch.git scada`

### Configuration du serveur

Editer le fichier `TES_Server.ini` : 

* Renseigner le paramètre `serial_port` pour le port série utilisé (`/dev/ttyS0` pour le COM1, `/dev/ttyS1` pour le COM2)
* Remplacer l'adresse IP renseignée dans la ligne commençant par `host=` par l'adresse `0.0.0.0` pour écouter sur tous les périphériques réseau ou par IP d'une carte réseau spécifique (lancer `ifconfig` pour identifier celle-ci si nécessaire)
* Modifier le paramètre `port` si on veut utiliser un port différent du port proposé par défaut (5011)
* Modifier le paramètre `test` : si `test=1` aucune communication n'est tenté avec le périphérique MODBUS et des valeurs bidons sont renvoyées par le serveur, si la ligne est absente ou si `test=0` le serveur communique avec le
périphérique MODBUS.

### Création d'un script d'exécution

Pour que le système accepte que le serveur écoute le port défini dans le fichier de configuration (port 5011 par défaut), il faut utiliser l'utilitaire `netcat`. Pour installer netcat : `apt-get install netcat`

Ensuite, le script de lancement du serveur contiendra les lignes suivantes : 

	#!/bin/sh
	nc -l 5011 &
	cd /root/scada/server
	python3 TES_Server.py >> /var/log/scada.log 2>&1 &

Explications : La commande nc lance netcat qui ouvre le port 5011. Le port est ouvert tant que netcat est exécuté d'où l'esperluette pour que nc s'exécute indépendamment du script en cours. Le script python est exécuté avec python3 et les sorties (standard et erreur) sont redirigées vers un fichier de log.

### Exécution du script au démarrage du système

Pour que le serveur démarre automatiquement au démarrage de l'OS, il faut ajouter l'appel à notre script dans le fichier `/etc/rc.local` de préférence suivi d'une esperluette pour ne pas bloquer l'exécution de rc.local : 
`/root/scada/server/start_debian_server &`


### Gestion des journaux d'exécution

Les messages générés par le serveur sont envoyés dans un fichier de log : `/var/log/scada.log`

Nous utiliserons logrotate pour gérer la taille et l'archivage du journal d'exécution. Pour ajouter le journal à ceux gérés par logrotate, il suffit de créer un fichier `scada` dans le dossier `/etc/logrotate.d/` avec le contenu suivant : 

	/var/log/scada.log {
		size 1M
		monthly
		rotate 10
		compress
		delaycompress
		missingok
		notifempty
		create 644 root root
	}

Pour le détail des commandes, on pourra se référer à https://doc.ubuntu-fr.org/logrotate

Logrotate est exécuté par défaut une fois par jour. La taille des logs pouvant évoluer très vite, une exécution toutes les heures peut paraître nécessaire. Cela est réalisable avec la commande suivante : 

    sudo ln -s /etc/cron.daily/logrotate /etc/cron.hourly/logrotate