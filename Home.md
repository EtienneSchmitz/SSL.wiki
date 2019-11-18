Installation des coposants du projet
====================================
SSL
---
[GitHub EtienneSchmitz SSL](https://github.com/EtienneSchmitz/SSL)

grSim
-----
[GitHub RoboCup-SSL grSim](https://github.com/RoboCup-SSL/grSim)

Viewer
------
[Gitlab Namec SSL/Viewer](https://gitlab.namec.fr/ssl/viewer)

Exécution des composants
========================

SSL
---
cd SSL/

./loopback.sh

(Lors de l’utilisation d’un réseau tel que celui de l’université, car SSL fait un broadcast dessus)

./bin/ai -s -y

-s : simulation | -y : équipe jaune

grSim
-----
cd grSim/

./bin grSim

Il faut le laisser ouvert (non minimiser dans la barre des tâches) pour que cela fonctionne

Viewer
------
Possibilité n°1
###

Possibilité n°2
###
cd viewer/

firefox dist/index.html

