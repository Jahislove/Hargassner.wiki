problème de mise a jour automatique

si vous avez une erreur du style "Erreur de telechargement : annulation de l'installation"  
=> vérifiez les droits de votre répertoire d'installation :  
.../web/hargassner  ou .../www/hargassner  
sur synology /volume1/web/hargassner 

soit vous modifiez le proprietaire du répertoire en http   
soit vous modifiez juste le groupe en http  
puis l'utilisateur ou le groupe http doit avoir les droits en écriture sur ce répertoire  
ex : rwxrwx...
