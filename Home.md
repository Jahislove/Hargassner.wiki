site web permettant la visualisation en temps réel d'une chaudière Hargassner + touchtronic
Il fonctionne sous Firefox et Chrome mais pas sous internet explorer et Edge (peut etre qu'un jour microsoft se décidera à respecter les standards)

Ce site web permet de monitorer une chaudière à granulés Hargassner . Dans sa version simple (temps réel uniquement) il ne nécessite qu'un serveur apache/php impérativement sur votre réseau local. Pour utiliser les menus supplémentaires et naviguer dans l'historique , il faut une base MySQL en plus.

La Chaudière dialogue par telnet , ce protocole n'est pas du tout sécurisé . C'est pour cette raison qu'il est nécessaire d'héberger le site web en local , afin d'éviter de diffuser le telnet sur internet.

Ce site est développé initialement pour une NanoPK. Si vous disposez d'un modèle Classic ou HSV, des modifications légères seront à apporter. les paramètres diffusés par la chaudière ne portent pas les mêmes numéros en fonction du modèle de chaudière.

le fichier qui m'a servit de réference pour la Nano PK est channel-nanoPK-v14.0d.txt situé dans /conf

conditions nécessaire :

1 - version simple (temps réel uniquement):

*     -chaudière hargassner avec régulation touchtronic branchée sur le réseau local
*     -ce site web hébergé sur un serveur web/PHP sur le même réseau local

2 - version avancé (temps réel + historique):

*     -même chose +
*     -base MySQL ou MariaDB, celle ci peut être hébergée n'importe ou
*     -script python pour enregistrer les données https://github.com/Jahislove/hargassner-python, peut être hébergé n'importe ou du moment que python est installé sur la machine

Voici ma configuration:

* -site web sur NAS synology DS411J
* -BDD MariaDB sur NAS synology DS411J
* -script python sur Raspberry pi (j'aurais pu utiliser le NAS , mais je centralise tous mes script python domotique sur le pi)