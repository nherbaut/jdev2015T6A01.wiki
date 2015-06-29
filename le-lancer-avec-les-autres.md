Docker Compose
==============

<https://docs.docker.com/compose/>

Docker-Compose est un outil qui permet de remplacer les longues lignes de docker
par exemple

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sudo docker run -d --name broker -P rabbitmq:3.5.3
sudo docker run -d --name worker1 --link broker:amqp nherbaut/worker
sudo docker run -d --name worker2 --link broker:amqp nherbaut/worker
sudo docker run -d --name box -P --link broker:amqp nherbaut/dvd2c-box
sudo docker run -d --name frontend -p 8080:8080 --link box:box nherbaut/frontend 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

par simplement ça

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sudo docker-compose up
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

et à l’aide d’un fichier « docker-compose.yml »

Comment traduire les lignes de code
-----------------------------------

docker-compose.yml

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
broker:                      # le nom que vous donnez a votre conteneur
  image: "rabbitmq:3.5.3"    # Répertoire de l'image sur Docker Hub
  expose:                    # Port exposer à tous les conteneurs 
    - "5672"                 #   lié avec celui-ci
  ports:                     # Port accessible depuis l’host
    - "5672:5672"            # HOST:CONTAINER
worker1:
  image: nherbaut/worker
  links:                     # Lien avec les autres dockers
    - "broker:amqp"          # hostname:port
worker2:
  image: nherbaut/worker
  links:
    - "broker:amqp"
box:                              
  image: nherbaut/dvd2c-box 
  links:                    
    - "broker:amqp"         
  name: box
  ports:
    - "8081:8081"
frontend:
  image: nherbaut/frontend
  links:
    - "box:box"
  ports:
    - "8080:8080"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

La liste complète des fonctions est accessible ici
<https://docs.docker.com/compose/yml/>

Utiliser Docker-Compose
-----------------------

Une fois le docker-compose.yml crée, on va pouvoir l’exécuter très simplement
avec la commande

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sudo docker-compose up
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

il va se lancer sans le mode démon et donc pour l’arrêter un simple $Ctrl + c$
fonctionne, mais on pourrait aussi utiliser

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sudo docker-compose stop
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il y a d’autres fonctions ici qui pourront vous servir

<https://docs.docker.com/compose/cli/>

dont :

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sudo docker-compose up -d # qui permet de lancer les dockers en mode démon
sudo docker-compose logs  # qui permet de voir les log des dockers
sudo docker-compose pull  # qui mets a jour votre docker 
sudo docker-compose help  # qui affiche l'aide :)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 
