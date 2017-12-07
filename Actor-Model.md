## Actors

Actor is the fundamental unit of functionality and encapsulates state and behaviour. A micro-process with a mailbox!

An actor can
* Send immutable messages

      > myActorRef.Tell("This is my message");

* Create other actors... actors live in hiarchies
* Change behaviou

Actors are:
* Cheap: 2.5 million actors per GB of RAM
* Lazy: If there is no work, they won't do any work
* Scalable
* Excellent at paralelising long running tasks

## Actor Model
Acotrs are the atomised level of functionality

This is how we build in resilience

Location transparency... you don't need to know where on the network your actor is deployed


This allows us to develop a codebase and scale only via configuration


Like in an economic organization, actors naturally form hierarchies. Actor Model defines the hierarchy

The Actor Model provides a higher level of abstraction for writing concurrent and distributed systems. It alleviates the developer from having to deal with explicit locking and thread management, making it easier to write correct concurrent and parallel systems. 

Actor models provide a context regardless of implementation strategy. The rest is handled via configuration

[Reactive Manifesto](http://reactivemanifesto.org/)

Messages: immutable 

## Actor structure:

![Actors Structure](https://raw.githubusercontent.com/mehrdud/poc-akka-dot-net/master/images/actor_top_tree.png)
* /: Root guardian
* /system: system guardian... don't touch it!
* /user: the guardian. This is the parent actor for all user created actors. 




