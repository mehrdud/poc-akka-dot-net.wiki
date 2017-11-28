## What is Akka.Net

Akka.NET helps you build reliable applications which make use of multiple processor cores in one machine ("scaling up") or distributed across a computer network ("scaling out").

Akka allows you to focus on meeting business needs instead of writing low-level code to provide reliable behavior, fault tolerance, and high performance.

* Multi-threaded behavior without the use of low-level concurrency constructs like atomics or locks. You do not even need to think about memory visibility issues.
* Transparent remote communication between systems and their components. You do not need to write or maintain difficult networking code. It's all handled via configuration
* A clustered, high-availability architecture that is elastic, scales in or out, on demand.

Actor Model
The Actor Model provides a higher level of abstraction for writing concurrent and distributed systems. It alleviates the developer from having to deal with explicit locking and thread management, making it easier to write correct concurrent and parallel systems.

Actor models provide a context
 
Messages: immutable

Actors

Persistent



Actors are objects which encapsulate state and behavior, they communicate exclusively by exchanging messages which are placed into the recipient's mailbox. 

An actor is a container for State, Behavior, a Mailbox, Children and a Supervisor Strategy.

Actors were defined in the 1973 and follow stringent form of object oriented concepts. The quintessential feature of actor systems is that tasks are split up and delegated until they become small enough to be handled in one piece. 



Let them fail.. this is different than other methods: not letting any leaking

Options about how to handle failure:

Each parent handles a child failure

An important actor, might need to sustain its state and create a new actor for each request. This is called "Error Kernel Pattern" from Erlang

If one actor depends on another actor for carrying out its duty, it should watch that other actor's liveness and act upon receiving a termination notice. Not same as supervision

Actors bets practices:
Actors should be nice co-workers...no development without design 	

How to do blocking calls:
 * Set a dedicated thread pool
 * Task with upper bound of such calls at anytime
 * Task with a thread pool with sufficient number of threads


Akka.NET helps you build reliable applications which make use of multiple processor cores in one machine ("scaling up") or distributed across a computer network ("scaling out").