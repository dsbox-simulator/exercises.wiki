# Clock synchronisation

> As always, make sure you have a current copy of the [exercise repositories](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises) source code. If you have cloned the repository you can update it with `git pull` or download the newest copy [here](https://gitlab.git.nrw/Felix.Breitweiser/dsbox-exercises/-/archive/main/dsbox-exercises-main.zip?ref_type=heads).

In this exercise, you are to synchronize a clock using Cristian's algorithm. There is a node called `clock` that you have to synchronize with. To check whether your synchronization works (at least once), `clock` then sends regular requests to which you have to respond with your own time. So you should implement the following sequence:

- At the beginning, `clock` waits for a request with `"type": "sync"` (without further content).
- `clock` responds with a reply containing `"type": "sync"` and a field `"time"`, which contains its current time.
    - You must then set your clock using Cristian's algorithm.
- `clock` then sends regular requests with `"type": "time"`.
    - You must respond with a reply containing `"type": "time"` and a field `"time"` with your current time.

The test runs until the clocks of the two nodes drift too far apart (about 100ms). Since the exact parameters for clock drift are chosen randomly by the test, the test will produce different results. On average, your implementation should produce 5-10 successful attempts before the clocks drift too far apart.

## Tips
- All times in this test are represented in seconds since January 1, 1970, at 0:00 a.m., as a decimal number accurate to at least the millisecond. Conveniently, Python offers a function `time()` with the [`time`](https://docs.python.org/3/library/time.html) module that returns exactly this number.
- Python does not offer a way to "set" the clock. You must manually correct the output of the `time.time()` function. Once you have calculated the current time using Cristian's method, determine the difference between the current time and `time.time()` and always add this for subsequent queries to the value of `time.time()`.
- Always run this test using the "Resume" button. If you try to run the simulation step by step, there will be no successful attempts after synchronization. The reason for this is, of course, that the clocks continue to run while you have paused the simulation in the user interface. Accordingly, the clocks will probably have drifted too far by the time the first `time` request is made.
