SmartQueue se base sur les permissions pour permettre aux joueurs d'exécuter différentes commandes, d'accéder à différentes queues, de définir leur priorités.

* `smartqueue.bypass.*`
  * `smartqueue.bypass.<queuename>` Permet d'utiliser la commande `/bypass <queue>` qui met automatiquement le joueur qui l'exécute au début de la file
* `smartqueue.<queuename>.priority.<integer>` Définit la priorité d'un joueur sur une queue et l'autorise à la rejoindre
* `smartqueue.toggle.*`
  * `smartqueue.toggle.<queuename>` Permet de changer l'état de la file (activée ou désactivée)

Attention, les permissions doivent être mises au niveau du serveur Bungeecord !