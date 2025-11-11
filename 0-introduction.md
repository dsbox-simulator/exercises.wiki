# Introduction

This introduction is intended to familiarise you with the distributed systems simulator `dsbox`.
`dsbox` simulates a distributed system by starting the individual (simulated) nodes as separate processes,
which can then exchange messages with each other via their standard input and output in [JSON](https://www.json.org) format.

For this introduction (and every exercise) you will need a copy of the source code of the [exercise repository](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) on your computer. You can clone the repository with
```
git clone https://git.bs.informatik.uni-siegen.de/dsbox/exercises.git
```
or download it as a zip file [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).


## DsBox

Installation instructions can be found [here](https://git.bs.informatik.uni-siegen.de/dsbox/simulator/releases/latest) (only accessible via the university network/VPN).

Start the simulator by running `dsbox.exe` or `dsbox` (on Linux). You should then see the user interface.

![the dsbox user interface](images/00-basic.png)

At the top, you will see a toolbar that you can use to control the simulation. In the middle, there is a Lamport diagram where you can follow the logical sequence of the messages sent. Below that, there are two lists: on the left, a list of messages that are currently in circulation, and on the right, a list of log messages. The result of the simulation will appear there later, and you can also display log messages from your program there for troubleshooting purposes.

## A first example

To solve a task, you must write a program that implements the requirements of the task. This program then represents a node in the distributed system. As already mentioned, a node receives messages by reading a line on the standard input and sends messages by outputting a line on the standard output. These messages must always be in [JSON](https://www.json.org) format (more on this later). In addition, a node can output lines to the standard error output, which then appear as log messages in the user interface.

You will implement the tasks in [Python](https://www.python.org), so make sure you have Python installed[^6]. For an initial test, create a new Python file (e.g. `00-intro.py`) in your preferred editor (e.g. [Visual Studio Code](https://code.visualstudio.com)) with the following content:

```python
import sys

message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
```

This program reads a line (i.e. a message) from the standard input (`sys.stdin.readline()`). Since each line on the standard input in the simulation is a single message, this line is basically the equivalent of "receiving" a message (from the simualted network). It then outputs the entire message to the standard error output as a log message. In Python, this is done using the `print` function with the parameter `file=sys.stderr`. Note also the parameter `flush=True`: here, the line should be output immediately[^1].

To run the simulator, you need two things: your implementation and a test. For the introduction, we have provided a test in `00-intro.lua`. Start the simulator and load both programs by pressing the blue button at the top of the toolbar. Then click on `Browse` under "Test" and select the file `00-intro.lua` from this repositories source code[^2]. Under `Server`, select the file you just created[^3]. The user interface recognises from the file extension `.py` that this is a Python program and automatically inserts the call to the `python` interpreter[^8].  Then, with `Save & Restart`, both programs are loaded and executed.

![the first start](images/01-start.png)

Here you can see that the program immediately wrote a line to the log: The first message the program received[^4]. The node that wrote this line is `server` (in the other tasks, the nodes may have different names, e.g., `s1`, `s2`, `s3`, ... or similar). In addition, you can see a black dot in the Lamport diagram, which marks the time at which the line was output.

Since the program only outputs the first message received as a log, we can conveniently see an example of a correctly formatted message here. The message came from the source `core` (`"src": "core"`) and went to the destination `server` (`"dest": "server"`, your program in this case) and has a message content (`"body": {...}`). The content, in turn, consists of a message type `init` (`"type": "init"`) and the field `"name": "server"`. Here, the simulation (`core`) informs the newly started node with an `init` message about the name of this node[^9]. Every newly started node receives such a message before any other message is delivered to it.

With this knowledge, we can now compose our own messages. In the Lamport diagram, you will see another node named `test` next to your own[^5]. We now want to send a message to this node: To do this, we simply need to output a correctly formatted line to the standard output. Add the following line to your program:

```python
# ... 

print('{"src": "server", "dest": "test", "body": {"type": "hello"}}', flush=True)
```

We send the `test` node a message of type `hello`. In the user interface, you can restart the simulation by clicking the "Restart" button (this will also reload your program with the modified code). Your message should now appear in the user interface: First, your message is listed in the "Messages" table. This table displays all messages that have been sent but not yet received[^7]. Second, you will see a white dot in the Lamport diagram at the time the message was sent. You may notice something strange here: sometimes the sent message will appear before the log message, and sometimes after (you can also use the "Restart" button several times to observe this phenomenon). And this is despite the fact that we definitely write the log message _first_ in the program, and _then_ send the `hello` message. How can this be? There are technical reasons for this: The simulation reads the standard output and standard error output from a node in parallel, and in doing so, messages and log lines can get mixed up with one another.

![the first message](images/02-sent.png)


The message has been sent, but the recipient (`test`) has not yet received it. This is because the simulation starts in paused mode by default: nodes can act, send messages, print log lines, etc., but no messages are actually delivered to their destination unless the user continues the simulation. Press the "Step" button to have a single pending message delivered by the simulation.

![the first delivery](images/03-received.png)

Here you can see that the `test` node has received the message and immediately sent another message. Below in the table, you can see that the node responds with the same message that was sent to it (note that the "From" and "To" fields are swapped). Clicking "Step" again delivers this message as well. Since the `server` node does not respond to this message, nothing else will happen when "Step" is clicked from this point on. To actually read this message, our program must read another line. After that, we can also output this message as a log line, for example, and send another message. Extend your program with the following lines


```python
# ... 

message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
print('{"src": "server", "dest": "test", "body": {"type": "exit"}}', flush=True)
```

The message sent to the `test` node has the type `exit`. For this introduction, the test responds by ending the simulation and outputting a "success" message.

![introduction successfully finished](images/04-finished.png)

Yor full source code from the example should now look something like this:

```python
import sys

message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
print('{"src": "server", "dest": "test", "body": {"type": "hello"}}', flush=True)

message = sys.stdin.readline()
print(message, file=sys.stderr, flush=True)
print('{"src": "server", "dest": "test", "body": {"type": "exit"}}', flush=True)
```

To re-cap: your program first receives a message (the `init` message) and logs it to the user interface (using `print(message, file=sys.stderr, flush=True)`) and then sends a message to `test`. After that, it reads the reply, logs it, and sends the final `exit` message.

Congratulations! You can now move on to the [Hello, World!](1-hello-world) exercise.

## On the message format

In the introduction, you already learned about most of the message format. Each message is a JSON object with fields for the sender and recipient, as well as message body:

```json
{
    "src": "server",
    "dest": "client",
    "body": {
        "type": "hello"
    }
}
```

The fields `src`, `dest`, `body`, and `type` are required for the simulation and must be present in every message. In addition, each message can optionally have an `id` field and an `in_reply_to` field in `body`. These fields can be used to assign unique `id`s to messages, and if a message is a reply to a specific other message, its `id` can be written in the `in_reply_to` field.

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

This message has the `id` 3 and is a reply to the message with the `id` 2. IDs are not processed by the simulation itself, but are used by the tests in some tasks, and correct handling of the `in_reply_to` field is required.

In addition to these fields, the `body` of a message can also contain any other fields. These fields (including `type`) are also ignored by the simulation itself, but the tests in the tasks will specify which message types (`type`) exist and which other fields must be present in the message content.

[^1]: Otherwise, the line may only be buffered and only output with a later `print` call. If your program inexplicably does nothing, this may be the cause. Make sure that you always specify `flush=True`.

[^2]: The "Prefer Built-in lua interpreter" checkbox must remain checked. Otherwise, you can ignore it for now.

[^3]: Alternatively, you can also drag and drop the files for "Test" and "Server" from your Explorer into the two fields.

[^8]: Theoretically, you could write your program in any programming language. The simulation only expects a command to start your program, which then communicates via standard input and output. In the case of Python, the command `python <path>\<to>\<file>.py` is used.

[^4]: The second (empty) line occurs because when reading the message (`sys.stdin.readline()`), the end of line (`"\n"`) is also read, and when writing the log line, the `print` function also adds an end of line. This results in one line with the message and one empty line being output. To avoid this duplication, you can use `print(message.strip(), ...)` to remove the superfluous line ending from the read message.

[^5]: The `test` node will appear in every task, but is rarely a real "participant" in the system. It is often only used to output log messages, e.g. when your test has been successfully completed.

[^6]: To check if your Python installation is working correctly, open a terminal and run the command `python --version` (or `python3 --version`). This should output something like `Python 3.13.9` and not produce an error. If this is not the case, make sure that Python is installed correctly and is present in the environment variable `PATH` (more on this [here](https://realpython.com/add-python-to-path)).

[^7]: The "Show all messages" switch can be used to also display messages that have already been received.

[^9]: There are two other fields (`"core_name"` and `"is_test"`) in the `init` message, but you can ignore them for the exercies. If you are curious: `"core_name"` is the name of a "node" that represents the actual simulation core itself. It is used to send/receive system messages (It is, for example, the `"src"` for the `init` message itself). `"is_test"` will always be set to `false` for your server implementations.
