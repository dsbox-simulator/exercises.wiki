# Hello, World!

> As always, make sure you have a current copy of the [exercise repositories](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises/-/archive/main/dsbox-exercises-main.zip?ref_type=heads).

> The "Test" file for this exercise is `01-hello-world.lua`

In this first exercise, you should further familiarize yourself with the simulator on your own and lay the groundwork for the next tasks. To do this, there is a small task to complete: Write a node that responds to messages of type `echo` with an appropriate reply. Each message also contains an `id` and a `message`. The following must apply to each antwork:

- The message type `type` must be `echo_ok`.
- The reply must have the `in_reply_to` field set to the `id` of the received message (the reply itself does not need to have an `id`).
- If `message` contains `"Hello"`, the `message` field in the reply must be set to `"World"`.
- Otherwise, the `message` field in the reply must have the same value as in the received message.

To do this, you not only need to be able to receive messages, but also to decode and manipulate them. Python offers a module called `json`, which you can use to parse a message from a JSON string into a dictionary and to serialize a dictionary back into a JSON string. This makes it easy to manipulate messages without having to edit strings manually. Take a look at the [documentation](https://docs.python.org/3/library/json.html) and research how to encode and decode JSON objects in Python.

The test sends a random number of messages from random sources with random content. So you need to be prepared to respond to any number of messages. When the test is finished, the function `sys.stdin.readline` in your program will return an empty string (`""`) or `None`. This tells you that the "connection" has been interrupted and you no longer need to process any more messages. Take note of the order of operations here, you will need to loop through the following steps:
1. read a line using `sys.stdin.readline`
2. check if that line is `""` or `None`
    - if so, break the loop
3. decode the message and send an appropriate reply
4. go to step 1

## Tips
- For each message, think about what each field in the reply (e.g. `src`, `dest`, ...) has to be set to.
- Remember that the first message that each node receives is always a `init` message. You have to receive it first, before starting the aforementioned loop. No reply to the `init` message is necessary.
- In the following exercises, you will always have to decode and manipulate messages. Maybe you can create a functions for sending and receiving messages that handle the standard output/input as well as decoding and encoding messages.
- Adittionally a function for logging a line to the user interface can be convenient to have (that handles `print` with the appropriate parameters)
- Last but not least, in every exercise you will have to receive an `init` message at the start of your program. Maybe you can also create a function that receives a single message, and then returns the `name` from the message body.

## Examples
For the message:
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
the following reply is expected:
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

For the message:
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
the following reply is expected:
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
