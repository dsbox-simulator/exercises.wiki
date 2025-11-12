# Vector Clocks

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In this task, you are going to implement a node in a distributed system that works with vector clocks. Your node should be able to receive messages containing a vector timestamp and then respond with a reply that also contains a correct timestamp. The actual messages themselves are irrelevant: in this task, only empty messages (except for the timestamp) with `"type": "msg"` are exchanged. To do this, you implement the following sequence:

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants. Your implementation is not always the first entry in this array, so make a note of which index you occupy in this array. For `"servers": ["s1", "s2", "s3"]` and `"name": "s2"`, you are the node at index 1.
- You must then respond to each message (which will always have `"type": "msg"`) with a reply (also `"type": "msg"`) and the correct vector time.
- Vector timestamps are transmitted as arrays of integers in the `clock` field. The assignment of the individual stamps to the respective participants refers to the array `all_servers`. With `"servers": ["s1", "s2", "s3"]` and `"clock": [0, 2, 1]`, node `"s2"` therefore has timestamp `2`.


## Tips: 
- The first messages, `init` and `all_servers`, do not yet have a timestamp and should not be included in the calculation (your timestamp should therefore start at `[0, 0, ... 0]` _after_ these two messages).
- When you receive a message and reply to it, you must increment your timestamp twice: once for receiving and once for sending.

## Beispiel

First, you will receive the messages `init` (as always) and `all_servers`:
```json
{"src": "core", "dest": "s3", "body": {"type": "init", "name": "s3", ...}}
```
```json
{"src": "core", "dest": "s3", "body": {"type": "all_servers", "servers": ["s1", "s2", "s3"]}}
```

So your node is `s3` with index `2`. Let the first message be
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
then the following response is expected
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
And your stored timestamp is now `[2, 1, 2]`. If a message follows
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
then the following response is expected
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