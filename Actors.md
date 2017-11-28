# Actor Model
The Actor Model provides a higher level of abstraction for writing concurrent and distributed systems. It alleviates the developer from having to deal with explicit locking and thread management, making it easier to write correct concurrent and parallel systems.

Actor models provide a context



Messages: immutable 

## Actor structure:

![Actors Structure](https://raw.githubusercontent.com/mehrdud/poc-akka-dot-net/master/images/actor_top_tree.png)
* /: Root guardian
* /system: system guardian... don't touch it!
* /user: the guardian. This is the parent actor for all user created actors. 
