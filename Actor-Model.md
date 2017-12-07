## Actors

Actor is the fundamental unit of functionality. A micro-process with a mailbox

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

# More details

Actors are objects which encapsulate state and behavior, they communicate exclusively by exchanging messages which are placed into the recipient's mailbox. 

An actor is a container for State, Behavior, a Mailbox, Children and a Supervisor Strategy.

Actors were defined in the 1973 and follow stringent form of object oriented concepts. The quintessential feature of actor systems is that tasks are split up and delegated until they become small enough to be handled in one piece. 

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



## Let them fail
This is different than other methods: not letting any leaking
Options about how to handle failure:
* Each parent handles a child failure
* An important actor, might need to sustain its state and create a new actor for each request. This is called "Error Kernel Pattern" from Erlang
* If one actor depends on another actor for carrying out its duty, it should watch that other actor's liveness and act upon receiving a termination notice. Not same as supervision

![ErrorKernel](http://getakka.net/images/ErrorKernel.png)

## Actors bets practices
Actors should be nice co-workers...no development without design 	

How to do blocking calls:
 * Set a dedicated thread pool
 * Task with upper bound of such calls at anytime
 * Task with a thread pool with sufficient number of threads
