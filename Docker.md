# Retour d'expérience 

## David Intégrateur

Docker a été, au début, une façon de mettre à jour automatiquement le serveur démonstration.
Il ne m’a pas fallu beaucoup de temps pour comprendre comment fonctionnait Docker grâce à une bonne documentation sur leur site. J'ai donc réussi très vite à lancer mes 1ers dockers qui n'étaient pas liés ensemble.
Les 1res implémentations avec docker étaient très simples (tout était dans le même conteneur) et fonctionnaient correctement, mais, celle-ci n'avait pas beaucoup d'intérêt. 
J'ai commencé alors à séparer le code dans différents conteneurs, mais à cette période le code que j'avais produit n'était pas suffisamment découpé. Il a donc fallu que je le sépare. Une fois séparé ou presque, les 1ers testent avec docker n’ont pas été un franc succès, car mon code avait des bugs et qu’il était difficile de débugé une fois avec docker. Il était donc important de travailler avec une version stable du code.
Une fois ceci terminé, mes 1res versions avec docker fonctionnaient, mais elles étaient très lourdes et longues à se mettre en place.
La seconde chose que j'aurais dû faire avant, aurait été de comprendre un peut mieux comment crée une belle image docker.
J’avais tendance au début à mettre tout ce dont j'avais besoin dedans (java, curl,...) sous un Ubuntu.
Finalement, j'ai vu qu'il y avait soit, des images préfabriquées avec java et dans ce cas la l'image était plus légère, car je lui rajoutais juste mon code, ou bien soit qu’il fallait que je crée une image docker avec mes dépendances (le minimum de dépendance possible) puis une autre qui appelle se base sur sa soeur avec les partit qui peuvent changer à cause d'un commit. 