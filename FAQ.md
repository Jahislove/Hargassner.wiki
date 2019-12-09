# problème de mise a jour automatique

si vous avez une erreur  "Erreur de téléchargement : annulation de l'installation"  
=> vérifiez les droits de votre répertoire d'installation :  
.../web/hargassner  ou .../www/hargassner  
sur synology /volume1/web/hargassner 

soit vous modifiez le propriétaire du répertoire en http   
soit vous modifiez juste le groupe en http  
puis l'utilisateur ou le groupe http doit avoir les droits en écriture sur ce répertoire  
ex : rwxrwx...

# BDD ne se rempli plus 
a partir de la version 2.9 et si vous êtes en firmware 14.0 D, E ou F  
si votre BDD ne se rempli plus : il faut agrandir le nombre de colonne dans votre BDD  
pour cela exécutez simplement la requête conf/ajout_colonne_bdd.sql dans votre phpmyadmin