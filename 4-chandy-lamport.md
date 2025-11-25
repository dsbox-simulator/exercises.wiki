# Chandy Lamport algorithm

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In this exercise you should implement the snapshot algorithm developed by Leslie Lamport and K. Mani Chandy. In order to do so, there are
a few more messages that you need to handle in this exercise. First of all, the initialisation routine follows the one from the [previous](3-vector-clocks) exercise:

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants. Your implementation is not always the first entry in this array, so make a note of which index you occupy in this array. For `"servers": ["s1", "s2", "s3"]` and `"name": "s2"`, you are the node at index 1.

Then, there are two message types that are easy to handle, and provide you with some data and messages, that should be a part of your snapshot:

- a message of type `"insert"` will be sent to you with field named `"data"` containing a string. This string has be added to an initially empty set of strings that your server needs to retain.
- conversly a message type `"insert"` willb e sent to you with `"data"` field, to indicate that you need to remove that string from your set

These messages should be easy to handle by using pythons [sets](https://docs.python.org/3/tutorial/datastructures.html#sets). You do not need to worry about duplicates or anythin else, the simulation will only send you `"insert"` messages for data that is not already in your set and `"remove"` messages for data that is.

Now for the actual algorithm to be implemented. At some point, your implementation will receive a message of type `"snapshot"` (without further fields) from the `test` node, that indicates that you should now initiate a snapshot acdording to the algorithm. This means saving your local state and sending a marker message to all other servers. Marker messages are also of type `"snapshot"` without further fields. Then, for each server, record all messages from the point the snapshot was started up to the point you received a `"snapshot"` message from that server. This should conclude the snapshot.

At some later point, your server will then receive a `"get_snapshot"` to which you must reply with a message (also of type `"get_snapshot"`) and two fields:

- A field `"data"` containing a list of strings, which represents the local state for your snapshot
- A field `"messages"` containing a list of message that were recorded as part of the snapshot

## Tips

- You will need some way of determining if you still need to record messages from a given sender or not. A [set](https://docs.python.org/3/tutorial/datastructures.html#sets) can also be helpful here.
- Additionally, when receiving a `"snapshot"` message you need some way of determining wether you are already recording a snapshot or have to initiate a new one
- When initiating a snapshot and saving your local sate, make sure to actually create a copy of the current state. Since the snapshot at the end should contain a list of strings (as apposed to a set), the set can be conveniently copied into a list using `list(data)` (where `data` is your current local state).