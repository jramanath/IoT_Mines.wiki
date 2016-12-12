# changer la date#

     date - s "12 dec 206 17:22"

# NTP server configuration 

Pour verifier que ca marche : 

    service ntp status

Si ok (vert)

    ntpq –p

Si non ok : 

    sudo service status retart 

Et regardez la tete de l’erreur retrounée. 

Vous pouvez faire une mise une à jour : 

    sudo apt-get update 
    sudo apt-get install ntp

https://www.system-linux.eu/index.php?post/2010/01/05/Mettre-vos-serveurs-%C3%A0-la-bonne-heure-avec-NTP

