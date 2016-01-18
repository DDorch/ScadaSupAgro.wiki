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

Se placer dans le dossier de son choix (j'ai choisi `/root`), et cloner le code source du dépôt GitHub dans un sous dossier (ici j'ai choisi `scada`): `git clone https://github.com/DDorch/Scada_DDorch.git scada`

### Exécution du script au démarrage du système

Pour que le serveur démarre automatiquement au démarrage de l'OS, il faut ajouter l'appel à notre script dans le fichier `/etc/rc.local` de préférence suivi d'une esperluette pour ne pas bloquer l'exécution de rc.local : 
`/root/scada/server/start_debian_server &`


## Gestion des journaux d'exécution

Les messages générés par le serveur sont envoyés dans un fichier de log : `/var/log/scada.log`

Nous utiliserons logrotate pour gérer la taille et l'archivage du journal d'exécution. Pour ajouter le journal à ceux gérés par logrotate, il suffit de créer un fichier `scada` dans le dossier `/etc/logrotate.d/` avec le contenu suivant : 

	/var/log/scada.log {
		size 1M
		rotate 10
		compress
		delaycompress
		missingok
		notifempty
		create 644 root root
	}

Pour le détail des commandes, on pourra se référer à https://doc.ubuntu-fr.org/logrotate