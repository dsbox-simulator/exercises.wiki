# Primary Based Remote Write Protocol for Sequential Consistency

> As always, make sure you have a current copy of the [exercise repositories](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises/-/archive/main/dsbox-exercises-main.zip?ref_type=heads).

In this exercise you will be implementing the primary based remote write protocol for sequential consistency. Since the protocol relies on two different types of nodes (a primary server and several backup servers), for the first time in this exercise your implementation will be run twice (in parallel). Once as the primary server, and once as one of several backup servers. The other backup servers will be provided by the test, as usual.

You will still only submit one program which will have to implement both the primary and backup server. How does your implementation know if it is running as a primary or not?

- After the usual initialization message, you will again receive a message with `"type": "all_servers"` and a field `servers`. This time however the message contains an extra `"primary"` field containing the name of the primary server.

After that the protocol can get started. But of course, you will need some sort of resource to "update" for the protocol to make sense.

- Each server should hold an initially empty list, and will receive requests to insert data into the list.
- At the end of the test, each server must have the same list, i.e. the insert operations executed in the same order.

To make sure every server executes requests in the same order, they will have to coordinate through the primary. There are only two main message types to consider for this exercise:

- servers will receive messages of `"type": "insert"` with a field called `"data"` containing a string to be inserted into the list,
- when the primary sends a message of `"type": "insert"` to a backup server, the latter will respond with a message of `"type": "insert_ok"` when it has finished the insertion,
- `"insert"` messages will contain an `"id"` field, which must also be present in `"insert_ok"` messages in the `"in_reply_to"` field,
- when the backup server knows that an `"insert"` request has completed, it must send an `"insert_ok"` message to the original client of the request with the `"in_reply_to"` field set accordingly.

Keep in mind that you will have to implement both the primary server and the backup server side of this protocol. Your backup server will receive messages of type `"insert"` from the `"test"` node, and has to handle those accordingly. The other backup servers will send `"insert"` requests to the primary server, assuming they got them from some other clients, who will not be represented in the test in order to keep the visualisation a bit cleaner. (Similarly they will not send a final `"insert_ok"` to the pretended client)

At the end of the test, the `"test"` node will send a message of `"type": "get_data"` to both of your servers to which they must respond with a message of `"type": "data"` with a field called `"data"` containg their final list for the test. The test will then compare the lists from all servers and make sure they are in the same order.

## Tips

- The primary server must only process one `"insert"` request at a time and must wait before processing the next request until the previous one has finished according to the protocol. But it will receive several `"insert"` requests at a time and so must queue them up. In python, you can use a `list` as a queue using `.append(elem)` to insert into the queue and `.pop(0)` to remove from the queue.
- the backup server will receive all requests from the `"test"` node, so it does not have to concern itself with figuring out who will need to receive the `"insert_ok"` message after a request completes.
