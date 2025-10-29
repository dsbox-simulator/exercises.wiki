# Einführung

In dieser Einführung sollen Sie sich mit dem Verteilte Systeme Simulator `dsbox` vertraut machen.
`dsbox` simuliert ein verteiltes System indem es die einzelnen (simulierten) knoten als separate Prozesse startet,
die dann über ihre standard Ein- und Ausgabe Nachrichten im [JSON](https://www.json.org) Format miteinander austauschen können.

## DsBox

Hinweise zur Installation finden Sie [hier](https://git.bs.informatik.uni-siegen.de/dsbox/simulator/releases/latest) (nur im Uni Netz/VPN erreichbar)

Starten Sie den Simulator indem sie `dsbox.exe` oder `dsbox` (unter Linux) ausführen. Dann sollten sie die Benutzeroberfläche sehen.

![Die DsBox Benutzerobefläche](images/00-basic.png)

Oben sehen sie eine Werkzeugleiste mit der Sie die Simulation Steuern können. in der Mitte befindet sich ein Diagram in dem Sie den logischen Verlauf der versendeten Nachrichten verfolgen können. Darunter sind zwei Auflistungen: Links eine Liste mit den Nachrichten, die Momentan im Umlauf sind, und rechts eine Liste mit Log-Nachrichten. Dort wird später das Ergebnis der Simulation auftauchen, und Sie können auch zur Fehlersuche Log-Nachrichten aus Ihrem Programm dort anzeigen.

## Ein erstes Beispiel

Um eine Aufgabe zu lösen müssen Sie jeweils ein Programm schreiben, welches die Anforderungen der Aufgabe implementiert. Dieses Programm stellt dann einen Knoten im Verteilten System dar. Wie bereits erwähnt empfängt ein Knoten Nachrichten, indem es eine Zeile auf der standard Eingabe liest, und sendet Nachrichten indem es eine Zeile auf der standard Ausgabe ausgibt. Diese Nachrichten müssen immer im [JSON](https://www.json.org) format sein (mehr dazu später). Zusätzlich kann ein Knoten aber Zeilen auf der standard Fehlerausgabe ausgeben, die dann als Log-Nachrichten in der Benutzeroberfläche auftauchen.

Die Aufgaben werden Sie in [Python](https://www.python.org) implementieren, stellen sie dazu sicher, dass Sie Python installiert haben[^6]. Für einen ersten Test, erstellen Sie eine neue Python Datei (z.B. `00-intro.py`) in Ihrem bevorzugten Editor (z.B. [Visual Studio Code](https://code.visualstudio.com)) mit folgendem Inhalt:

```python
import sys

message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
```

Dieses Programm liest eine Zeile (also eine Nachricht) von der standard Eingabe (`sys.stdin.readline()`), und gibt die gesamte Nachricht auf der standard Fehlerausgabe als Log-Nachricht aus. In Python geschieht das über die `print` Funktion mit dem Parameter `file=sys.stderr`. Beachten Sie auch den Parameter `flush=True`: Hier soll die Zeile sofort Ausgegeben werden[^1].

Um den Simulator auszuführen, brauchen Sie zwei Dinge: Ihre Implementierung, und einen Test. Für die Einführung haben wir Ihnen einen "Test" unter `00-intro.lua` bereit gestellt. Starten Sie den Simulator und laden Sie beide Programme, indem Sie oben in der Werzeugleiste den blauen Knopf drücken. Klicken Sie dann unter "Test" auf "Browse" und wählen Sie die Datei `00-intro.lua`[^2]. Unter "Server" wählen Sie die Datei, die Sie soeben erstellt haben[^3]. Die Benutzeroberfläche erkennt anhand der Dateiendung `.py`, dass es sich um ein Python Programm handelt, fügt von selber den Aufruf des `python` Interpreters ein[^8].  Dann werden mit "Save & Restart" beide Programme geladen und ausgeführt.

![Der erste Start](images/01-start.png)

Hier sehen Sie, dass das Programm sofort eine Zeile in den Log geschrieben hat: Die erste Nachricht die das Programm erhalten hat[^4]. Der Knoten der diese Zeile geschrieben hat ist hier `server` (in den anderen Aufgaben haben die Knoten ggf. andere Namen, z.B. `s1`, `s2`, `s3`, ... o.ä.). Zusätzlich sehen sie im Lamport-Diagramm einen schwarzen Punkt, der den Zeitpunkt markiert zu dem die Zeile ausgegeben wurde.

Da das Programm lediglich die erste erhaltene Nachricht als Log ausgibt, können wir Praktischerweise heir ein Beispiel für eine korrekt formatierte Nachricht sehen. Die Nachricht kam von der Quelle `core` (`"src": "core"`) und ging das Ziel `server` ( `"dest": "server"`, Ihr Programm in diesem Fall) und hat einen Nachrichteninhalt (`"body": {...}`). Der Inhalt wiederum besteht aus einem Nachrichtentyp `init` (`"type": "init"`) und dem Feld `"name": "server"`. Hier informiert also die Simulation (`core`) den neu gestarteten Knoten mit einer `init`-Nachricht darüber wie dieser Knoten im Folgenden heißt. Jeder gestartete Knoten bekommt als erstes eine solche Nachricht geschickt.

Mit diesem Wissen können wir nun unsere eigenen Nachrichten verfassen. Im Lamport-Diagramm sehen Sie einen weiteren Knoten mit dem Namen `test` neben ihrem eigenen[^5]. Diesem Knoten möchten wir nun eine Nachricht senden: Dazu müssen wir lediglich eine korrekt formatierte Nachricht auf der standard Ausgabe ausgeben. Erweitern Sie Ihr Programm um folgende Zeile:

```python
print('{"src": "server", "dest": "test", "body": {"type": "hello"}}', flush=True)
```

Wir schicken dem `test` Knoten also eine Nachricht vom Typ `hello`. In der Benutzeroberfläche können sie mit dem Knopf "Restart" die Simulation neu starten (dabei wird auch Ihr Programm mit dem geänderten Code neu geladen). In der Benutzerobefläche sollte nun Ihre Nachricht auftauchen: Zum einen wird Ihre Nachricht in der "Messages" Tabelle aufgelistet. Dort werden alle Nachrichten angezeigt, die Versendet, aber noch nicht Empfangen worden sind[^7]. Zum anderen sehen Sie im Lamport-Diagram einen weißen Punkt zur Zeit wo die Nachricht gesendet wurde. Hierbei werden Sie eventuell eine Merkwürdigkeit entdecken: Manchmal wird die gesendete Nachricht _vor_ der Log-Nachricht auftauchen, und manchmal danach (Sie können auch den Knopf "Restart" mehrmals verwenden um das Phänomen zu beobachten). Und das obwohl wir im Programm definitiv _erst_ die Log-Nachricht schreiben, und _dann_ die `hello` Nachricht. Wie kann das sein? Das hat technische Gründe: Die Simulation liest die standard Ausgabe und standard Fehlerausgabe von jedem Knoten parallel aus, und dabei kann es vorkommen, dass Nachrichten und Log-Zeilen miteinander vertauscht werden.

![Die erste Nachricht](images/02-sent.png)


Die Nachricht wurde bisher nur versendet, aber der Empfänger (`test`) hat sie noch nicht empfangen. Das liegt daran, dass die Simulation standardmäßig pausiert startet: Knoten können agieren, Nachrichten senden, Log-Zeilen drucken etc., aber es findet kein Nachrichtenaustausch statt, ohne dass der Benutzer die Simulation fortführt. Drücken Sie den Knopf "Step" um eine einzelne ausstehende Nachricht von der Simulation zustellen zu lassen.

![Der erste Nachrichtenaustausch](images/03-received.png)

Hier sehen Sie jetzt, dass der `test` Knoten die Nachricht empfangen hat, und außerdem sofort eine weitere Nachricht versendet hat. Darunter in der Tabelle sehen sie, dass der Knoten mit der selben Nachricht antwortet, die ihm gesendet wurde (beachten Sie, dass die Spalten "From" und "To" vertauscht sind). Mit einem weiteren Klick auf "Step" wird auch diese Nachricht zugestellt. Da der `server` Knoten nicht auf diese Nachricht reagiert, wird ab hier nichts weiter geschehen, wenn "Step" geklickt wird. Um diese Nachricht tatsächlich zu lesen, muss unser Programm wiederum ein Zeile einlesen. Danach können wir auch diese Nachricht beispielsweise als Log-Zeile ausgeben und eine weitere Nachricht versenden:


```python
message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
print('{"src": "server", "dest": "test", "body": {"type": "exit"}}', flush=True)
```

Die Nachricht die hierbei an den `test` Knoten gesendet wird hat den Type `exit`. Für diese Einführung reagiert der Test damit, dass der die Simulation beendet und eine "Erfolgs" Nachricht ausgibt.

![Einführung erfolgreich beended](images/04-finished.png)

## Zum Nachrichten-Format

In der Einführung haben Sie bereits den größten Teil des Nachrichten-Formats kennen gelernt. Jede Nachricht ist ein JSON-Objekt, mit Feldern für den Sender und Empfänger, sowie einem Nachrichteninhalt:

```json
{
    "src": "server",
    "dest": "client",
    "body": {
        "type": "hello"
    }
}
```

Die Felder `src`, `dest`, `body` und `type` werden sind erforderlich für die Simulation und müssen in Jeder Nachricht vorhanden sein. Zudem kann jede Nachricht optional noch ein Feld `id` und ein Feld `in_reply_to` in `body` haben. Mit diesen Feldern könne Nachrichten eindeutige `id`s vergeben werden, und wenn eine Nachricht ein Antwort auf eine bestimmt andere Nachricht darstellt, kann dessen `id` in das `in_reply_to` feld geschrieben werden.

```json
{
    "src": "server",
    "dest": "client",
    "body": {
        "id": 3,
        "in_reply_to": 2,
        "type": "world"
    }
}
```

Diese Nachricht hat die `id` 3 und ist eine Antwort auf die Nachricht mit der `id` 2. Ids werden von der Simulation selber nicht verarbeitet, aber von den Tests in manchen Aufgaben verwendet, und die korrekte Handhabung vom `in_reply_to` Feld wird verlangt.

Der `body` einer Nachricht kann neben diesen Feldern auch noch beliebige weitere Felder enthalten. Diese Felder (inklusive `type`) werden von der Simulation selber auch nicht beachtet, aber die Tests der Aufgaben werden vorgaben machen welche Nachrichtentypen (`type`) es gibt, und welche weiteren Felder im Nachrichteninhalt vorhanden sein müssen.

[^1]: Ansosten wird die Zeile ggf. nur gepuffert und erst mit einem späteren `print` Aufruf ausgegeben. Sollte Ihr Programm einmal unerklärlicherweise nichts tun, kann das eine Ursache sein. Prüfen Sie, dass Sie immer `flush=True` mitgeben.

[^2]: Der Schlater "Prefer Built-in lua interpreter" muss dabei eingeschaltet bleiben. Sie können Ihn ansonsten vorerst ignorieren.

[^3]: Alternativ können Sie die Datein für "Test" und "Server" auch via "drag-and-drop" aus Ihrem Explorer in die beiden Felder ziehen.

[^8]: Theoretisch könnten Sie Ihr Programm in einer beliebigen Programmiersprache schreiben. Die Simulation erwartet lediglich ein Kommando um Ihr Programm zu starten, welches dann über die standard Ein- und Ausgabe kommuniziert. Im Falle von Python wird also das Kommando `python <pfad>\<zur>\<datei>.py` verwendet.

[^4]: Die zweite (leere) Zeile kommt daher, dass beim Lesen der Nachricht (`sys.stdin.readline()`) das Zeilenende (`"\n"`) mit gelesen wird, und beim Schreiben der Log-Zeile die `print` Funktion auch ein Zeilenende anfügt. Daher wird eine Zeile mit der Nachricht und eine leere Zeile ausgegeben. Um diese Dopplung zu vermeiden können sie mit `print(message.strip(), ...)` das überflüssige Zeilenende aus der gelesenen Nachricht entfernen.

[^5]: Der `test` Knoten wird in jeder Aufgabe auftauchen, ist aber selten ein richtiger "Teilnehmer" im System. Oft wird er nur benutzt um Log Nachrichten auszugeben, z.B. Wenn ihr Test erfolgreich durchgelaufen ist.

[^6]: Um zu Prüfen ob Ihre Python-Installation korrekt funktioniert, öffnen Sie ein Terminal und führen Sie den Befehl `python --version` (oder `python3 --version`) aus. Dieser sollte so etwas wie `Python 3.13.9` ausgeben, und keinen Fehler produzieren. Ist dies nicht der Fall, stellen Sie sicher, dass Python korrekt installier ist, und in der Umgebungsvariable `PATH` vorhanden ist (mehr dazu [hier](https://realpython.com/add-python-to-path))

[^7]: Mit dem Schalter "Show all messages" können auch Nachrichten angezeigt werden die bereits empfangen worden sind.