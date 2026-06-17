# Vector Clocks

> As always, make sure you have a current copy of the [exercise repositories](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises/-/archive/main/dsbox-exercises-main.zip?ref_type=heads).

In this task, you are going to implement a node in a distributed system that works with vector clocks. Your node should be able to receive messages containing a vector timestamp and then respond with a reply that also contains a correct timestamp. The actual messages themselves are irrelevant: in this task, only empty messages (except for the timestamp) are exchanged. To do this, you implement the following sequence:

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants. Your implementation is not always the first entry in this array, so make a note of which index you occupy in this array. For `"servers": ["s1", "s2", "s3"]` and `"name": "s2"`, you are the node at index 1.
- Vector timestamps are transmitted as arrays of integers in the `clock` field of the body of each message. The assignment of the individual stamps to the respective participants refers to the array `all_servers`. With `"servers": ["s1", "s2", "s3"]` and `"clock": [0, 2, 1]`, node `"s2"` therefore has timestamp `2`.
- You will (randomly) receive two kinds of messages:
    1. a message with `"type": "msg"` requires no reply, but you need to update your vector clock with the clock in the message
    2. a message wth `"type": "request"` requires you to reply with a message with `"type": "reply"` and, of course, your clock.


## Tips
- The first messages, `init` and `all_servers`, do not yet have a timestamp and should not be included in the calculation (your timestamp should therefore start at `[0, 0, ... 0]` _after_ these two messages).
- Keep in mind that _receiving_ a message is considered and event, as well as _sending_ a message. So when you reply to a request, you should have incremented your own clock twice.

## Example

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
No reply is expected and your stored timestamp is now `[2, 1, 1]`. 
If the next received message is
```json
{
    "src": "s1",
    "dest": "s3",
    "body": {
        "type": "request",
        "clock": [5, 2, 1]
    }
}
```
then the following response is expected
```json
{
    "src": "s3",
    "dest": "s2",
    "body": {
        "type": "reply",
        "clock": [5, 2, 3]
    }
}
```
