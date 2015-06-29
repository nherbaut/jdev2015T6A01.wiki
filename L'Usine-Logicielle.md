Build
=====

Nous avons utilisé [Maven](<https://maven.apache.org/>) pour créer nos build
Java et testé le code via des tests unitaires sur nos machines de développement.

Puis ce build était aussi généré dans [Jenkins](<https://jenkins-ci.org/>).
Jenkins build aussi le code Python avec python-egg, FFmpeg et GPAC lors de ses
mises a jour de stabilité et de même pour (avec l’aide de make).

Intégration Continue
====================

Nous avons utilisé Jenkins pour l’intégration continue. Il nous a servi à
générer les build et à lancer les tests unitaires, de service et d’intégration.

En cas d’échec, il était configuré pour alerter le développeur.

En cas de réussite des tests, le code compilé était poussé sur notre serveur
[Nexus,](<www.sonatype.org/nexus/>) et Jenkins générait alors une nouvelle image
qu’il poussait sur [DockerHub](<https://hub.docker.com/>).

Productivité
============

Chaque nuit, nos serveurs de production vont regarder si de nouvelles images ont
été poussées sur DockerHub. Ils vont alors se mettre à jours tout seuls et la
nouvelle version est prête à être testé par nous s’il s’agit de snapshot ou par
nos clients s’il s’agit de version release.

Traçabilité
===========

 

 

Qualité
=======

Cette façon des faires crée une grande qualité de code, car chaque partie de
code est testée à 3 niveaux :

-   Le 1er est les tests unitaires. Ils permettent de tester chaque petite
    fonction et d’envisager tous les cas de figure (Pointeur nul, mauvaise
    valeur...)

-   Le 2d est les tests de service. il permet de test un service de bout en bout
    et, de vérifié que la sortie correspond bien à nos attentes

-   La 3e est les tests d’intégration. Il permet de simuler une utilisation plus
    ou moins classique d’un utilisateur et de vérifier que tous les endpoints
    répondent correctement à tous les types d’entrées qu’un utilisateur (ou un
    hacker) pourrait faire.

Avec ses 3 niveaux de test bien implémenté, il est rare de rencontrer un bug.

Méthodologie
============

Pour notre projet nous utilisons une méthode agile avec 1 démo tous les 15 jours
qui amènent à réaliser une nouvelle release.  
Nous utilisons également l’architecture Micro-Service afin de pouvoir séparer
simplement le travaille et travailler dans le langage que l’on souhaite ou bien
changer complément un des services qui pose problème.


