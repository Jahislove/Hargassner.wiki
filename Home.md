site web permettant la visualisation en temps réel d'une chaudière Hargassner 
(english at bottom)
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
 
le remplissage de la base se fait en utilisant le script php stockBDD.php fourni (voir le fichier installation.txt)
 

Voici ma configuration:

* -site web sur NAS synology DS916
* -BDD MariaDB 10 sur NAS synology DS916



pour l'installation voir https://github.com/Jahislove/Hargassner/wiki/installation

***

website allowing the real-time visualization of a Hargassner boiler

This website allows you to monitor a Hargassner pellet boiler. 

In its simple version (real time only) it only requires an apache / php server on your local network. 

To use the additional menus and navigate in the history, you need an additional MySQL database.

The Boiler dialogues by telnet, this protocol is not secure at all. 

It is for this reason that it is necessary to host the website locally, in order to avoid broadcasting the telnet on the internet.

This site is initially developed for a NanoPK. But it is compatible with a Classic or HSV model


necessary conditions:
1. simple version (real time only, aka main page only):

` -hargassner boiler on local network`

` -this web site hosted on apache/PHP server on same local network`

2. advanced version (real time + history):

` -same as above + `

` -MySQL or MariaDB database`

filling the database is done using the php script stockBDD.php provided (see the installation wiki)

Here is my configuration:

* -website on NAS synology DS916 (apache 2.2 , php7.4)
* -BDD MariaDB 10 on same synology DS916 NAS

for installation see [https://github.com/Jahislove/Hargassner/wiki/Installation-english](https://github.com/Jahislove/Hargassner/wiki/Installation-english)