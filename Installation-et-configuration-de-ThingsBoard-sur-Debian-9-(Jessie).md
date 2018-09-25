## Installation
### Java Oracle 8
    sudo apt install software-properties-common
    sudo add-apt-repository ppa:webupd8team/java
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C2518248EEA14886
    sudo apt update
    sudo apt install oracle-java8-installer

### ThingsBoard
    cd tmp
    wget https://github.com/thingsboard/thingsboard/releases/download/v2.1/thingsboard-2.1.deb
    sudo dpkg -i thingsboard-2.1.deb
    sudo /usr/share/thingsboard/bin/install/install.sh --loadDemo
    sudo service thingsboard start

## Configuration
Voir https://thingsboard.io/docs/user-guide/install/config/ pour configurer le port du site web.