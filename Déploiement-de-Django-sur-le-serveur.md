Une liste des étapes pour déployer le projet 

1. Créer un environnement virtuel python sur le home et installer les packages nécessaires listés sur le fichier `requirements.txt` dans le dossier sensors_manager 
    * pour l'environnement virtuel voir le paragraphe dédié sur le tuto django girls  https://tutorial.djangogirls.org/fr/installation/
    * pour installer des packages avec un fichier requirements voir : http://stackoverflow.com/questions/7225900/how-to-pip-install-packages-according-to-requirements-txt-from-a-local-directory

2. Cloner le projet sur le serveur, faire un git pull puis basculer sur la bonne branche

3. Copier coller le fichier `setting_env_template.py` le renommer en `settings_env.py` puis compléter les paramètres, définir le dossier accueillant les logs `LOGS_DIR` dans le home, exemple : `/home/jacques/log/`

4. Activer l'environnement virtuel, se placer dans le dossier contenant le fichier `manage.py` de Django puis créer la base de donnée à l'aide de la commande `python manage.py migrate`

