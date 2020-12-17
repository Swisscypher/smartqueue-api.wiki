Dans ce document, nous allons parler de comment configurer le plugin du côté de Bungeecord.

Le fichier de base que vous trouverez se compose comme suit : 
```yml
lang: 'en.yml'
queues:
  - name: 'queue1'
    destination: 'srv'
    waiting: 1000
    need-priority: true
  - name: 'queue2'
    destination: 'srv2'
    waiting: 2000
    need-priority: false`
```

* **lang** (string) Définit le fichier de langue à utiliser (qui se trouve dans le dossier _lang_)
* **queues** (list) Définit une liste des files d'attente disponibles sur le serveur
   * **name** (string) Définit le nom de la file d'attente
   * **destination** (string) Définit le nom du serveur de destination de la file d'attente
   * **waiting** (int) Définit le temps d'attente en millisecondes entre l'envoi de plusieurs personnes sur le serveur
   * **need-priority** (bool) Définit si la file d'attente nécessite forcément une permission pour être rejointe