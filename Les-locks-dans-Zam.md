Il y a quatre types de *locks* (verrous) dans l'application Zam.

Les locks servent à synchroniser les accès concurrents à une donnée par différents processus ou threads.

1. les locks de la base de données
2. les locks pour les tâches Huey
3. le lock pour le cache de données (*data repository*)
4. les locks du cache HTTP (`cachecontrol`)
