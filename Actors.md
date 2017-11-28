## Actors

Actors are objects which encapsulate state and behavior, they communicate exclusively by exchanging messages which are placed into the recipient's mailbox. 

An actor is a container for State, Behavior, a Mailbox, Children and a Supervisor Strategy.

Actors were defined in the 1973 and follow stringent form of object oriented concepts. The quintessential feature of actor systems is that tasks are split up and delegated until they become small enough to be handled in one piece. 

## Actor Model
Like in an economic organization, actors naturally form hierarchies. Actor Model defines the hierarchy

The Actor Model provides a higher level of abstraction for writing concurrent and distributed systems. It alleviates the developer from having to deal with explicit locking and thread management, making it easier to write correct concurrent and parallel systems.

![ErrorKernel](http://getakka.net/images/ErrorKernel.png)

Actor models provide a context regardless of implementation strategy. The rest is handled via configuratio


Messages: immutable 

## Actor structure:

![Actors Structure](https://raw.githubusercontent.com/mehrdud/poc-akka-dot-net/master/images/actor_top_tree.png)
* /: Root guardian
* /system: system guardian... don't touch it!
* /user: the guardian. This is the parent actor for all user created actors. 
