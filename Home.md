site web permettant la visualisation en temps réel d'une chaudière Hargassner + touchtronic
![demo1](https://github.com/Jahislove/Hargassner/blob/master/img/demo1.jpg)
![demo2](https://github.com/Jahislove/Hargassner/blob/master/img/demo2.jpg)
![demo3](https://github.com/Jahislove/Hargassner/blob/master/img/demo3.jpg)
Ce site web permet de monitorer une chaudière à granulés Hargassner . Dans sa version simple (temps réel uniquement) il ne nécessite qu'un serveur apache/php impérativement sur votre réseau local. Pour utiliser les menus supplémentaires et naviguer dans l'historique , il faut une base MySQL en plus.

La Chaudière dialogue par telnet , ce protocole n'est pas du tout sécurisé . C'est pour cette raison qu'il est nécessaire d'héberger le site web en local , afin d'éviter de diffuser le telnet sur internet.

Ce site est développé initialement pour une NanoPK. Mais il est compatible avec un modèle Classic ou HSV

le fichier qui m'a servit de réference pour la Nano PK est channel-nanoPK-v14.0d.txt situé dans /conf

conditions nécessaire :

1 - version simple (temps réel uniquement):

*     -chaudière hargassner avec régulation touchtronic branchée sur le réseau local
*     -ce site web hébergé sur un serveur web/PHP sur le même réseau local

2 - version avancé (temps réel + historique):

*     -même chose +
*     -base MySQL ou MariaDB, celle ci peut être hébergée n'importe ou
 
le remplissage de la base peut se faire de 2 manières :
 * la manière simple : en utilisant le script php stockBDD.php fourni (voir le fichier installation.txt)
 * la manière compliquée : un script python tournant sur un raspberry pi , cette methode offre toutefois l'avantage de disposer d'une base SQlite de secours pour stocker temporairement les données en cas d'indispo de MySQL
   voir ici  https://github.com/Jahislove/hargassner-python

Voici ma configuration:

* -site web sur NAS synology DS411J
* -BDD MariaDB sur NAS synology DS411J
* -script python sur Raspberry pi (j'aurais pu utiliser le NAS , mais je centralise tous mes script python domotique sur le pi)


pour l'installation voir https://github.com/Jahislove/Hargassner/wiki/installation