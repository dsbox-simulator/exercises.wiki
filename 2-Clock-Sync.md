# Clock synchronisation

- don't run in interactive mode
- first: send a "sync" request, and wait for a reply, then apply cristians method to set your clock
- then: on every "time" request, reply with the current "time" 
- explain time.time?
- explain how to calculate the synced clock?