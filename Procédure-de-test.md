## Pré-requis : 
* Docker (https://www.docker.com/what-docker)
* Windows, OSX: https://kitematic.com/ 
* GNU/Linux: Docker et Docker compose (documentation officielle:
http://docs.docker.com/engine/installation/ubuntulinux/, http://docs.docker.com/compose/install/) 

## Etape 1 : Installation
* Cloner le projet Flipero et y ajouter le fichier YAML décrivant l'environnement (https://gist.github.com/greut/8268bee00c23908df0db)
* cd ~\Desktop\flipero
* docker-compose.exe up -d
* docker-machine.exe ip default
* docker.exe exec -it flipero_web_1 /bin/bash
* su ruby
* cd /usr/src/app

## Etape 2 : Ouvrir le site en local
* bundle install
* rake db:create
* rake db:migrate
* rails server --bind 0.0.0.0
* dans le navigateur : 192.168.99.100:3000 (adresse obtenu avec "docker-machine.exe ip default" dans l'étape 1)