In this document, we will talk about the Bungeecord configuration file.

The default configuration file is as shown below :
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

* **lang** (string) Language file used for displaying text (located inside the _lang_ directory)
* **queues** (list) List of queues available in the server
   * **name** (string) Queue name
   * **destination** (string) Server name destination of the queue
   * **waiting** (int) Waiting time in milliseconds between sending multiple players to the server
   * **need-priority** (bool) The queue needs a permission in order to be joined