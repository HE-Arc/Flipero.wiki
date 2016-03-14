Pré-requis : Docker (https://www.docker.com/what-docker)
       •    Windows, OSX: https://kitematic.com/ 
       •    GNU/Linux: Docker et Docker compose (documentation officielle:            http://docs.docker.com/engine/installation/ubuntulinux/, http://docs.docker.com/compose/install/) 

Etape 1 : Installation
* Cloner le projet Flipero et y ajouter le fichier YAML décrivant l'environnement (https://gist.github.com/greut/8268bee00c23908df0db)
* cd ~\Desktop\flipero
* docker-compose.exe up -d
* docker-machine.exe ip default
* docker.exe exec -it flipero_web_1 /bin/bash
* su ruby
* cd /usr/src/app
