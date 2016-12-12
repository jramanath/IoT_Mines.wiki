Django est un framework web Python qui permet de faire énormément de choses (des sites web, des API). Nous l'utiliserons pour encapsuler nos scripts d'extraction et de traitement des données et nos scripts de visualisation.

Nous l'utiliserons en combinaison avec `Celery`, un package Python qui permet de gérer des requêtes asynchrones et des tâches récurrentes.

Tutoriels:
* pour démarrer sur Django, le [tuto](https://docs.djangoproject.com/en/1.10/intro/tutorial01/) officiel est un bon choix
* pour Celery, idem voir la [doc](http://docs.celeryproject.org/en/latest/getting-started/first-steps-with-celery.html) du package et la partie sur les tâches [récurrentes](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html)

Celery nécessite l'installation d'un broker : nous utiliserons pour ce projet `Redis`