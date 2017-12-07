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