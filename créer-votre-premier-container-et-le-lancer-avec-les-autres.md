# Concevoir votre première image Docker

[[Présentation Docker|https://github.com/nherbaut/jdev2015T6A01/wiki/data/Docker.pdf]]

## Commencez par créer votre dockerfile

~~~~~~~
%> touch Dockerfile
~~~~~~~

## choix de l'image de base

choisir dans le [[dockerhub|https://hub.docker.com/]] l'image de base qui correspond à ce que vous désirez.
exemples:

* Pour java utilisez https://registry.hub.docker.com/_/java/
* Pour Python https://registry.hub.docker.com/_/python/
* Vous pouvez aussi utiliser votre disto Linux préférée (debian:stable, ubuntu:stable)


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
FROM ubuntu:trusty
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## indiquer les maintainers

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
MAINTAINER SvenDowideit@home.org.au
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


## Exposez les ports que vous souhaitez partager

~~~~~~~~~~~~~~~~
EXPOSE 8080
~~~~~~~~~~~~~~~~

## Installation des dépendances supplémentaires

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
RUN apt-get update
RUN apt-get install python-dev build-essential
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## Copie de fichiers à partir du Host

peut être utilisé pour inclure un binaire fraichement générés lors du packaging

~~~~~~~~~~~~~~~~~~
COPY ./box.jar /opt/mediahome/box.jar
~~~~~~~~~~~~~~~~~~

## Inscrivez la commande qui sera executée au lancement

~~~~~~~~~~~~~~~~~~
CMD java -jar box.jar --port 8080 
~~~~~~~~~~~~~~~~~~

## Vous pouvez générer l'image

~~~~~~~~~~~~~~~~~~
%> sudo docker build . 
~~~~~~~~~~~~~~~~~~

## Vous pouvez appliquer un tag à votre image

~~~~~~~~~~~~~~~~~~
%> sudo docker build -t storage . 
~~~~~~~~~~~~~~~~~~

## Vous pouvez démarrer votre image

### lancer l'image en utilisant la commande spécifiée dans le Dockerfile


~~~~~~~~~~~~~~~~~~
%> sudo docker run storage
~~~~~~~~~~~~~~~~~~

### obtenir un shell sans exécuter la commande:
~~~~~~~~~~~~~~~~~~
%> sudo docker run -ti storage bash
~~~~~~~~~~~~~~~~~~
