# Vektor Uhren

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In dieser Aufgabe sollen sie eine Knoten in einem Verteilten System implementieren, welches mit Vektor Uhren arbeitet. Ihr Knoten soll Nachrichten empfangen können, die einen Vektor Zeitstempel enthalten, und dann mit einer Antwort antworten, die wiederum einen korrekten Zeitstemple enthalten. Die eigentlichen Nachrichten selbst sind dabe nicht von bedeutung: In dieser Aufgabe werden nur leere (bis auf den Zeitstemple) Nachrichten mit `"type": "msg"` ausgetauscht. Dazu implementieren sie folgenden Ablauf:

- Nach der üblichen Initialisierungs-Nachricht bekommen Sie eine Nachricht mit `"type": "all_servers"`, und einem Feld `servers`: Ein Array, in welchem die Namen der einzelnen Teilnehmer stehen. Ihre Implementierung ist nicht immer der erste Eintrag in diesem Array, also merken Sie sich welchen Index Sie in diesem Array belegen. Bei `"servers": ["s1", "s2", "s3"]` und `"own_name": "s2"` sind Sie also der Knoten an Index 1.
- danach müssen Sie auf jede Nachricht (die immer `"type": "msg"` haben wird) mit einer Antwort (auch `"type": "msg"`) und der korrekten Vektor-Zeit Antworten
- Vektor-Zeitstempel werden als Arrays von Ganzzahlen im Feld `clock` übertragen. Die Zuordnung der einzelnen Stempel zu den jeweiligen Teilnehmer bezieht sich auf das in `all_servers` Array. Bei `"servers": ["s1", "s2", "s3"]` und `"clock": [0, 2, 1]` hat der Knoten `"s2"` also den Zeitstempel `2`.


## Hinweise: 
- Die ersten Nachrichten `init` und `all_servers` haben noch keinen Zeitstempel, und sollten auch nicht eingerechnet werden (Ihr Zeitstemple soll also bei `[0, 0, ... 0]` _nach_ diesen beiden Nachrichten beginnen)
- Wenn Sie eine Nachricht empfangen und beantworten müssen Sie Ihren Zeitstempel zwei mal hochzählen: Ein mal für den Empfang und ein mal für den Versand.

## Beispiel

Zunächst erhalten Sie die Nachrichten `init` (wie immer) und `all_servers`:
```json
{"src": "core", "dest": "s3", "body": {"type": "init", "own_name": "s3"}}
```
```json
{"src": "core", "dest": "s3", "body": {"type": "all_servers", "servers": ["s1", "s2", "s3"]}}
```

Ihr Knoten ist also `s3` mit Index `2`. Sei danach die erste Nachricht
```json
{
    "src": "s1",
    "dest": "s3",
    "body": {
        "type": "msg",
        "clock": [2, 1, 0]
    }
}
```
dann wird die folgende Antwort erwartet
```json
{
    "src": "s3",
    "dest": "s1",
    "body": {
        "type": "msg",
        "clock": [2, 1, 2]
    }
}
```
Und Ihr gespeicherter Zeitstempel ist nun `[2, 1, 2]`. Folgt darauf eine Nachricht
```json
{
    "src": "s1",
    "dest": "s3",
    "body": {
        "type": "msg",
        "clock": [5, 2, 2]
    }
}
```
dann wird die folgende Antwort erwartet
```json
{
    "src": "s3",
    "dest": "s2",
    "body": {
        "type": "msg",
        "clock": [5, 2, 4]
    }
}
```