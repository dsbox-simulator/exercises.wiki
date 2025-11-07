# Uhren Synchronisation

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In dieser Übung sollen Sie eine Uhr über Cristians Algorithmus synchronisieren. Dazu gibt es einen Knoten `clock`, mit dem Sie sich synchronisieren sollen. Um zu Prüfen, ob Ihre synchronisation (zumindest einmalig) funktioniert, sendet `clock` danach regelmäßige Anfragen, auf die Sie mit Ihrer eigenen Uhrzeit antworten sollen. Es ist also folgender Ablauf zu implementieren:

- Zu Anfang wartet `clock` auf eine Anfrage mit `"type": "sync"` (ohne weiteren Inhalt)
- `clock` antwortet darauf mit einer Antwort mit `"type": "sync"` und einem Feld `"time"`, welches seine aktuelle Uhrzeit enthält
    - hiernach müssen Sie Ihre Uhr mit Cristians Algorithmus stellen
- danach sendet `clock` regelmäßige Anfragen mit `"type": "time"`
    - hierauf müssen Sie mit einer Antwort mit `"type": "time"` und einem Feld `"time"` mit Ihrer aktuellen Uhrzeit antworten

Der Test läuft so lange bis die Uhren der beiden Knoten zu weit auseinander driften (100ms). Da die genauen Parameter zum Uhren-Drift zufällig vom Test gewählt werden, wird der Test unterschiedliche Ergebnisse liefern. Im Schnitt sollte Ihre Implementierung 5-10 erfolgreiche Versuche produzieren, before die Uhren zu weit driften.

## Hinweise
- Alle Uhrzeiten in diesem Test sind dargestellt in Sekunden seit dem 1. Januar 1970 um 0:00 Uhr, als Gelitkommazahl mindestens bis auf die Millisekunde genau. Praktischerweise bietet Python mit dem [`time`](https://docs.python.org/3/library/time.html) modul eine Funktion `time()` die genau diese Zahl liefert
- Python bietet keine möglichkeit die Uhr zu "stellen". Sie müssen die ausgabe der `time.time()` Funktion manuell korrigieren. Wenn Sie nach Cristians Methode die Aktuelle Uhrzeit berechnet haben, bestimmen Sie differenz zur aktuellen Uhrzeit von `time.time()` und rechnen Sie diese für folgende Anfragen immer auf den Wert von `time.time()`.
- Führen Sie diesen Test immer über den "Resume" Knopf aus. Wenn Sie versuchen die Simulation Schritt für Schritt auszuführen, wird es keine Erfolgreichen Versuche nach der Synchronisation geben. Der Grund dafür ist natürlich, dass die Uhren weiter laufen, während Sie in der Benutzerobefläche die Simulation angehalten haben. Dementsprechend werden die Uhren schon bei der ersten `time` Anfrage wahrscheinlich zu weit gedriftet sein