## Notes
- on `"Hello"`, answer with `"World"`
- otherwise, answer with the payload
- the reply must have the `in_reply_to` field set to the requests `msg_id` field
- use `sys.stdin.readline()` [https://docs.python.org/3/library/sys.html#sys.stdin]() [https://docs.python.org/3/library/io.html]()
- use `json.loads`, `json.dumps` [https://docs.python.org/3/library/json.html]()
- `print(..., flush=True)`
- when reading: if the read line is `None` or `""`, quit the program?