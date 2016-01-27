# Protocole de communication avec le serveur SCADA

## Connexion au serveur

Se connecter au serveur via [son adresse IP et son port défini à l'installation](ServerInstall).

### Exemple en python 3

    import socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.connect(("147.99.14.30", 443))

### Exemple en Scilab

L'utilisation des connexions réseau (socket) nécessite sous Scilab l'installation du [module ATOMS "socket_toolbox"](http://atoms.scilab.org/toolboxes/socket_toolbox). Il peut être installé et chargé automatiquement avec le code ci-dessous : 

    if ~atomsIsInstalled("socket_toolbox") then
        atomsInstall("socket_toolbox");
    end
    if ~atomsIsLoaded("socket_toolbox") then
        atomsLoad("socket_toolbox");
    end

Ensuite, pour établir une connexion, utiliser la commande suivante : 

    SOCKET_open(1,"147.99.14.30", 443);

## Interrogation des capteurs

Pour récupérer les données brutes des capteurs sur le TES, il faut envoyer une commande `GET n1,n2,n3...` avec `n1,n2,n3...` les numéros des registres du TES à interroger. En retour, on récupère les valeurs des capteurs (entiers entre 0 et 1023) séparés par un espace. 

Par exemple, l'envoi de `GET 3,4,5,6` permettra d'interroger les entrées analogiques n°0,1,2,3 du TES et pourra renvoyer `60 199 260 359`

### Exemple en Python

    sock.sendall(bytes("GET 3,4,5,6\n", "utf-8"))
    received = str(sock.recv(1024), "utf-8")

### Exemple en Scilab

    SOCKET_query(1,"GET 3,4,5,6")
    sResp = []
    while sResp==[]
        sResp = SOCKET_read(cfg.socket.number)
    end

L'appel à `SOCKET_read` s'il est effectué trop tôt, ne renvoie aucune valeur. C'est pourquoi il y a une boucle `while` pour s'assurer que les valeurs ont bien été transmises.