Build
=====

Nous avons utilisé [Maven](<https://maven.apache.org/>) pour 
* développer, tester et builder le code java sur nos postes
* tester le code via des tests unitaires sur nos postes
* générer des jar finaux auto suffisants
* générer les sources, la java doc, les rapports de test et les rapports de couverture de code avec le pluging maven surefire et cobertura
* déployer les jar de release sur notre repository manager http://www.sonatype.org/nexus/


Intégration Continue
====================

Nous avons utilisé  [Jenkins](<https://jenkins-ci.org/>) pour l'intégration continue, notemment pour:
* executer les tests unitaires à chaque push
* déployer les jar de SNAPSHOT sur notre repository manager
* Créer les unités de déploiement Python python-egg
* Créer les packages systèmes .deb pour FFmpeg et GPAC *uniquement pour les MAJ de sécurité*, afin qu'ils soient injecté dans nos build Docker
* Prévenir les développeurs par mail en cas de régression ou casse du build
* En cas de réussite des tests, le code compilé était poussé sur notre serveur de pré-production.
* [Nexus,](<www.sonatype.org/nexus/>) et Jenkins générait alors une nouvelle image qu’il poussait sur [DockerHub](<https://hub.docker.com/>).

Productivité
============

Chaque nuit, nos serveurs de production vont regarder si de nouvelles images ont été poussées sur DockerHub. Ils vont alors se mettre à jours tout seuls et la nouvelle version est prête à être testée par nous s’il s’agit de snapshot ou par nos clients s’il s’agit de version release.

Traçabilité
===========
Nous avons utilisé un modèle cohérent de branchage avec Git.
![git model](https://raw.githubusercontent.com/wiki/nherbaut/jdev2015T6A01/data/git-model.png)

Qualité
=======

### Revues de codes
Le modèle de branchage est particulièrement bien adapté aux revues de code systématiques. Pour qu'une feature branche rejoingne develop ou master, l'intégrateur doit manuellement accepter la pull request ouverte par le développeur. 
De la même manière, un expert peut intervenir à chaque publication de release afin de pouvoir planifier les activités de refactoring en début de sprint.

### Utilisation des tests

Cette façon des faires crée une grande qualité de code, car chaque partie de
code est testée à 3 niveaux :

-   Le 1er est les tests unitaires. Ils permettent de tester chaque petite
    fonction et d’envisager tous les cas de figure (Pointeur nul, mauvaise
    valeur...)

-   Le 2d est les tests de service. ils permettent de test un service indépendamment des autres et  de vérifier que la sortie correspond bien à nos attentes.

-   La 3e est les tests d’intégration. Ils permettent de simuler une utilisation plus ou moins classique d’un utilisateur et de vérifier que tous les endpoints répondent correctement à tous les types d’entrées qu’un utilisateur (ou un hacker) pourrait faire.

Avec ses 3 niveaux de test bien implémentés, les régressions sont détectées très en amont.

Méthodologie
============

Pour notre projet nous utilisons une méthode agile avec 1 démo tous les 15 jours qui amènent à réaliser une nouvelle release.   
Nous utilisons également l’architecture Micro-Service afin de pouvoir séparer simplement le travail et travailler dans le langage que l’on souhaite ou bien changer complétement un des services qui pose problème.


