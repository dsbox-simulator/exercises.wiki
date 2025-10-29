# Hello, World!

In dieser ersten Übung sollen Sie sich eigenständig mit dem Simulator vertraut machen, und die Grundsteine für die nächsten Aufgaben setzen. Dazu gibt es eine kleine Aufgabe zu lösen: Schreiben Sie eien Knoten, der auf Nachrichten mit dem typ `echo` mit einer entsprechenden Antwort reagiert. Jede Nachricht enthält außerdem eine `id` und eine `message`. Für jede Antwork muss folgendes gelten:

- der Nachrichtentyp `type` muss `echo_ok` sein
- in der Antwort muss das `in_reply_to` Feld auf die `id` der empfangenen Nachricht gesetzt werden
- wenn `message` `"Hello"` enthält, muss in der Antwort das Feld `message` auf `"World"` gesetzt werden
- ansonsten muss in der Antwort das Feld `message` den selben Wert wie in der empfangenen Nachricht haben

Hierzu müssen Sie also nicht nur Nachrichten empfangen, sondern auch lesen und manipulieren können. Python bietet dazu ein modul `json` an, welches Sie benutzen können um eine Nachricht von einem JSON String in ein Objekt zu parsen und um ein Objekt wiederum zu einem JSON String zu serialisieren. Damit lassen sich Nachrichten dann einfach manipulieren, ohne manuell Strings bearbeiten zu müssen. Schauen Sie sich dazu die [Dokumentation](https://docs.python.org/3/library/json.html) an, und recherchieren Sie, wie man in Python JSON Objekte (De-) Kodiert.

Der Test schickt eine zufällige Anzahl an Nachrichten von zufälligen Quellen mit zufälligem Inhalt. Sie müssen also darauf vorbereitet sein, dass eventuell beliebig viele Nachrichten zu beantworten sind. Wenn der Test beendet ist, wird die Funktion `sys.stdin.readline` in ihrem Programm einen leeren String (`""`) oder `None` zurück geben. Damit wissen Sie, dass die "Verbindung" unterbrochen wurde, und Sie keine weiteren Nachrichten mehr verarbeiten müssen.

## Hinweise:
- Sie werden in den nächsten Übungen immer Nachrichten dekodieren und manipulieren müssen. Lagern Sie am besten den Code den Sie dazu für diese erste Übung verwenden in eine Datei aus, und schreiben Sie ihn so, dass er einfach wieder verwendbar ist. Besonders das Empfangen/Dekodieren und Sende/Kodieren kann in jeweils eine Funktion ausgelagert werden.
- Die erste Nachricht (hier und in jedem anderen Test) ist die Initialisierungs-Nachricht vom System selber (`"type": "init"`). Mit dieser Nachricht wird jeder Knoten über seinen eigenen Namen informiert. Der `body` enthält dazu ein Feld `own_name`. Hier könnte man auch eine Funktion für schreiben, die: 1. Eine Nachricht empfängt, 2. Den `own_name` extrahiert und zurück gibt.

## Beispiele
Auf die Nachricht 
```json
{
    "src": "c1",
    "dest": "s",
    "body": {
        "type": "echo",
        "id": 1,
        "message": "Number is 42"
    }
}
```
wird folgende Antwort erwartet:
```json
{
    "src": "s",
    "dest": "c1",
    "body": {
        "type": "echo_ok",
        "in_reply_to": 1,
        "message": "Number is 42"
    }
}
```

Auf die Nachricht 
```json
{
    "src": "c2",
    "dest": "s",
    "body": {
        "type": "echo",
        "id": 3,
        "message": "Hello"
    }
}
```
wird folgende Antwort erwartet:
```json
{
    "src": "s",
    "dest": "c2",
    "body": {
        "type": "echo_ok",
        "in_reply_to": 3,
        "message": "World"
    }
}
```