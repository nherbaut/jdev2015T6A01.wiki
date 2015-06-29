Retour d'expérience
===================

David Intégrateur
-----------------

Au début, Docker a été pour moi une façon de mettre à jour automatiquement le
serveur de démonstration.

Il ne m’a pas fallu beaucoup de temps pour comprendre comment fonctionnait
Docker, grâce à une bonne documentation sur leur site. J'ai donc réussi très
vite à lancer mes 1ers dockers.

Les 1res implémentations avec docker étaient très simples (tout était dans le
même conteneur) et fonctionnaient correctement :), mais, celle-ci n'avait pas
beaucoup d’intérêt :(.

J'ai commencé alors à vouloir** séparer le code **dans différents conteneurs
comme j’avais pu apprendre avec **Docker-Compose** (qui est beaucoup plus simple
à utiliser que les simples lignes à rallonge de docker), mais à cette période le
code que j'avais produit n'était pas suffisamment découpé.

Une fois bien séparé, les testent avec plusieurs dockers n’ont pas été un franc
succès :( , car mon code avait encore des bugs** **et qu’il était **difficile de
débugé **une fois **avec docker**. Il était donc important de travailler avec
une version stable du code.

Une fois ceci terminé, mes 1res versions avec docker fonctionnaient :) , mais
elles étaient très lourdes et longues à se mettre en place :(.

La seconde chose que j'aurais dû faire avant, aurait été de comprendre un peut
mieux comment crée une belle image docker. J’avais tendance au début à mettre
tout ce dont j'avais besoin dedans (java, curl,...) sous un Ubuntu.

Finalement pour **faire une belle image docker** il fallait utilisé :

-   soit des images préfabriquées avec java et dans ce cas la l'image était plus
    légère, car je lui rajoutais juste mon code,

-   ou bien il fallait que je crée une image docker avec mes dépendances (le
    minimum de dépendance possible) puis une autre qui se base sur sa soeur avec
    seulement les parties qui peuvent changer à cause d'un commit.

Une fois tout ceci terminer, l’**intégration avec Jenkins était simple** et a
permis d’avoir à tout moment le code qui fonctionne et seulement celui-ci sur
les machines de démonstration ce qui est **un gain de temps** non négligeable
quelque heures avant la future démo.

 

Si je devais de nouveau apprendre Docker, je conseillerais de faire des images
simples avec docker, puis des images plus compliquées avec Docker-Compose. Après
ça, utiliser son propre code sur une version avec le moins de bugs possible et
dont les différentes parties (DB, Service, stockage…) sont déjà séparées.

Vous deviez comme ça ne pas vous sentir frustré.

 
