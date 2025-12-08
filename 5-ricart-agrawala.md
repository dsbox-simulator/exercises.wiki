# Ricart Agrawala Algorithm

> As always, make sure you have a current copy of the [exercise repositories](https://git.bs.informatik.uni-siegen.de/dsbox/exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://git.bs.informatik.uni-siegen.de/dsbox/exercises/archive/main.zip).

In this exercise you will implement the mutual exclusion algorithm by Glenn Ricart and Ashok Agrawala. To that end, there will be a node called "res" that you will have to coordinate exclusive access to among a number of nodes. You will also have to implement lamport timestamps for this exercise, which should be easy after you have already implemented the more complex vector clocks in [exercise 3](3-vetor-clocks). The initialisation routine should be familiar by now.

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants (Note: these messages will not contain lamport timestamps yet).

After initialisation you will receive an operation from the `"test"` node, which you will have to apply to a value (which is just an integer) that is stored in the the `"res"` node. Two message types describe operations:

- a message with `"type": "add"` means that you will have to add a number to the value of the resource stored in `"res"`. The message contains a `"value"` field, which is, unsurprisingly, the value to be added to the resource.
- similarly, a message with `"type": "sub"` means you will have to subtract a value from the resource.

In order to interact with the resource in `"res"`, it supports the following message types, sent by a node:

- in order to retreive the  current `"value"`, you must send a message of type `"lock_and_read"` to `"res"`, to which it will respond with a message of type `"locked"` with a field called `"value"` containing the current value of the resource.
- in order to save a new `"value"`, you must send a message of type `"write_and_unlock"` to `"res"`, with a field called `"value"` containing the new value. `"res"` will respond with a message of type `"unlocked"`.

As you might guess from their names, these two message types go in pairs: Between `"lock_and_read"` and `"write_and_unlock"` the resource is considered locked by the sender, and if any other node tries to access `"res"` during that time, an error is emitted and the test fails. So it is up to you to coordinate the nodes.

For the ricart-agrawala implementation, two further message types are necessary:

- when a node wants to access the resource, it must send a message with `"type": "lock"` to the other nodes.
- when a node wants to signal that another node that has sent a `"lock"` message may proceed, it should send a message with `"type": "lock_ok"` to that node.

In order for the algorithm to work, all messages (except for the initialisation) contain a field `"lamport"` with the senders current lamport timestamp. You must handle these timestamps as well and include them in all your outgoing messages.

## Tips

- the order of names in `"all_servers"` is garanteed to be the same across all nodes. This might be important when trying to determine priority of different `"lock"` requests.
- remember to not send a `"lock"` request message to `"res"` itself by accident (it is included in `"all_servers"`). It will emit an error and the test will fail.
- When receiving a new operation to perform, since you cannot immediately access the resource, you might need to save the operation somewhere so that you know what to do when you finally have the `"lock_ok"` of the other nodes.
- just like in the [vector clocks](3-vector-clocks) exercise, receiving a message is a distinct event from sending a message.