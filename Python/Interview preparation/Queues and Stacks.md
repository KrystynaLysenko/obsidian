## Queues
- contain *nodes*, has *FIFO* protocol
- can be implemented with *linked lists* or *arrays*
- support *3 main operations*:
	1. `enqueue` - add to the back of the queue
	2. `dequeue` - remove from the from on the front of the queue, returns its value
	3. `peek` - returns the value at the front, without removing it
-  usually has *3 basic properties*:
	1. `head` - item at the front
	2. `tail` - item at the back
	3. `size` - how many nodes are in the queue
- can be *bounded* (limited by size), has `has_space` method and `max_size` property
- enqueueing into a full queue can cause a *queue overflow*
- dequeueing from an empty queue can cause a *queue underflow*

## Stacks
- contains *ordered set of data*
- follows *LIFO* or *FILO* protocol (means the same)
- has *3 main methods*:
	1. `push` - *adds* data to the *top of the stack*
	2. `pop` - *removes* data from the *top of the stack*
	3. `peek` - *returns* data from the *top of the stack*, without removing it
- can be implemented using *linked lists* (more efficient than *list* or *array*).
- the top is the *head*, the bottom is the *tail*
- can have *limited size*
