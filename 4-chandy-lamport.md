# Chandy Lamport algorithm

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In this exercise you should implement the snapshot algorithm developed by Leslie Lamport and K. Mani Chandy. In order to do so, there are
a few more messages that you need to handle in this exercise. First of all, the initialisation routine follows the one from the [previous](3-vector-clocks) exercise:

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants.

Then, you will receive messages of four different types. Two message types provide you with some data, the other two message types are related to the snapshot algorithm. The data related messages are:

- a message of type `"insert"` will be sent to you with field named `"data"` containing a string. This string has be added to an initially empty set of strings that your server needs to retain.
- conversly a message type `"remove"` will be sent to you with `"data"` field, to indicate that you need to remove that string from your set

These messages should be easy to handle by using pythons [sets](https://docs.python.org/3/tutorial/datastructures.html#sets). You do not need to worry about duplicates, the simulation will only send you `"insert"` messages for data that is not already in your set and `"remove"` messages for data that is.

Now for the actual algorithm to be implemented. At some point, your implementation will receive a message of type `"start_snapshot"` (without further fields) from the `test` node, that indicates that you should now initiate a snapshot acdording to the algorithm. This means saving your local state and sending a marker message to all other servers. Marker messages are also of type `"marker"` without further fields. Then, for each server, record all messages from the point the snapshot was started up to the point you received a `"marker"` message from that server. This should conclude the snapshot.

At some later point, your server will then receive a `"get_snapshot"` to which you must reply with a message (of type `"snapshot"`) and two fields:

- A field `"data"` containing a list of strings, which represents the local state for your snapshot
- A field `"messages"` containing a list of messages that were recorded as part of the snapshot

The `"messages"` list should contain all recorded messages as-is. This means that each element in the list should be an object with a field `"src"`, a field `"dest"`, a field `"body"`, etc. An example is given below.

## Tips

- You will need some way of determining if you still need to record messages from a given sender or not. A [set](https://docs.python.org/3/tutorial/datastructures.html#sets) can also be helpful here.
- Additionally, when receiving a `"snapshot"` message you need some way of determining whether you are already recording a snapshot or have to initiate a new one
- When initiating a snapshot and saving your local state, make sure to actually create a copy of the current state. Since the snapshot at the end should contain a list of strings (as apposed to a set), the set can be conveniently copied into a list using `list(data)` (where `data` is your current local state).

## Examples

Once the algorithm finishes, a valid `"snapshot"` message could look like this:
```json
{
    "src": "s1",
    "dest": "test",
    "body": {
        "type": "snapshot",
        "data": ["wolf","dog"],
        "messages": [
            {
                "src": "s3",
                "dest": "s1",
                "body": {
                    "type": "remove",
                    "data": "dog"
                }
            },
            {
                "dest": "s1",
                "src": "s4",
                "body": {
                    "type": "insert",
                    "data": "meerkat"
                }
            }
        ]
    }
}
```