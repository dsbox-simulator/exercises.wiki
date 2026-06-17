# Ricart Agrawala Algorithm

> As always, make sure you have a current copy of the [exercise repositories](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises/-/archive/main/dsbox-exercises-main.zip?ref_type=heads).

In this exercise you will implement the mutual exclusion algorithm by Glenn Ricart and Ashok Agrawala. To that end, there will be a node called "res" that you will have to coordinate exclusive access to among a number of nodes. You will also have to implement lamport timestamps for this exercise, which should be easy after you have already implemented the more complex vector clocks in [exercise 3](3-vetor-clocks). The initialisation routine should be familiar by now.

- After the usual initialization message, you will receive a message with `"type": "all_servers"` and a field `servers`: an array containing the names of the individual participants (Note: these messages will not contain lamport timestamps yet).

After initialisation you will receive an operation from the `"test"` node, which you will have to apply to a value (which is just an integer) that is stored in the the `"res"` node. Two message types describe operations:

- a message with `"type": "add"` means that you will have to add a number to the value of the resource stored in `"res"`. The message contains a `"value"` field, which is, unsurprisingly, the value to be added to the resource.
- similarly, a message with `"type": "sub"` means you will have to subtract a value from the resource.

In order to interact with the resource in `"res"`, it supports the following message types, sent by a node:

- in order to retreive the  current value, you must send a message of type `"read"` to `"res"`, to which it will respond with a message of type `"read_ok"` with a field called `"value"` containing the current value of the resource.
- in order to save a new value, you must send a message of type `"write"` to `"res"`, with a field called `"value"` containing the new value. `"res"` will respond with a message of type `"write_ok"`.

During an update, i.e., between `"read"` and `"write"` the resource must not be accessed by another node, otherwise an error is emitted and the test fails. So it is up to you to coordinate the nodes in order to ensure mutual exclusion.

For the implementation of the Ricart Agrawala algorithm, two further message types are necessary:

- when a node wants to access the resource, it must send a message with `"type": "lock"` to the other nodes.
- when a node wants to signal that another node that has sent a `"lock"` message may proceed, it should send a message with `"type": "lock_ok"` to that node.

In order for the algorithm to work, all messages (except for the initialisation) contain a field `"lamport"` with the senders current lamport timestamp. You must handle these timestamps as well and include them in all your outgoing messages. Note that the algorithm requires the `"lock"` messages sent by a process to be sent as a single multicast message, i.e. every other process must receive this message with the same lamport timestamp. Since `dsbox` does not support multicasts, you must fall back to sending several individual `"lock"` messages to each process. Make sure that for these outgoing messages you do not increment you internal lamport timestamp, even though these would _technically_ be different events.

## Tips

- Since the name of a message's sender is already contained in the message, it is sufficient that the body of the `"lock"` messages just contains the lamport time stamp. The ordering of processes is defined via their position in  `"all_servers"`. The order of names in `"all_servers"` is garanteed to be the same across all nodes. This is important when you have to determine the order of different `"lock"` requests.
- Remember to not send a `"lock"` request message to `"res"` itself by accident (it is included in `"all_servers"`). It will emit an error and the test will fail.
- When receiving a new operation to perform, since you cannot immediately access the resource, you might need to save the operation somewhere so that you know what to do when you finally have the `"lock_ok"` of the other nodes.
- For simplicity, in this exercise you only have to process a single operation, so no need to worry about receiving a new operation while still processing a previous one.
- Just like in the [vector clocks](3-vector-clocks) exercise, receiving a message is a distinct event from sending a message.


## Beware

When running this exercise, you might observe the nodes behave in a strange way: In the user interface, a message might be shown as being delivered to a node, however the node later sends a message with a lamport timestamp _lower_ than that message's timestamp. But the node should have updated its internal lamport timestamp to at least that messagess tiemstamp (plus one). How can that be? 

> ![This node seemingly received a message with timestamp `3`](images/strange_lamport_1.png) 
>
> This node seemingly received a message with timestamp `3`

> ![And then sends one with timestamp `2`?](images/strange_lamport_2.png)
>
> And then sends one with timestamp `2`?

Is there a mistake in the implementation of lamport timestamps? Is the simulator broken? Well, neither[^1]! So what is going on here? The problem is the following: When the simulation core deliveres a message to a process, it writes that message (as a string) to the receiving processes standard input, and then considers that message as "received". However, that does not mean that the process has actually read that line from its standard input and processed that message (at this point it is only "available" to that process). Similarly, when the simulation reads a line from a processes standard output, it conisders that message as being sent at _that_ moment, even though the process might already have written that line to its standard ouput much earlier (in which case it will have been buffered somewhere along the way). So in the example above, the simulation writes the message with lamport timestamp `3` to the receiving processes standard input while that process has probably already written the message with timestamp `2` to its output. But since the core happens to read and write data in this particular order in the example, the resulting graph looks a bit strange to the observant viewer.

Note that this behaviour (probably) only happens when you use the "Resume" button in the interface. If you happen to notice it, try restarting the simulation and stepping through it using the "Step" button. The lamport timestamps will probably all look correct now, but additionally the entire sequence of message interchanges might look different. In the end, both versions of the resulting graph are "correct" in their own way, and if your solution is correct, it should produce a correct result one way or another.

Meanwhile, there is a [new version](https://git.bs.informatik.uni-siegen.de/dsbox/simulator/releases/latest) of the simulator available (version 0.2.2, dated from 2025-12-11) which avoids this behaviour by being a bit more clever in the order in which it reads and writes data to and from processes. Keep in mind that it cannot guarantee to prevent the phenomenon entirely, due to the nature of how data is exchanged through standard input and output on modern OSes.

[^1]: Of course, you might have actually made a mistake in your implementaion of lamport timestamps, you should always check that first!
