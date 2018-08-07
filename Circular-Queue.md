# Circular Queue Concept
Circular queues operate on a "First in, First out" concept, aka FIFO.
Elements are added at one end (the "tail" of the queue) and removed from the other end (the "head" of the queue).
You should not be accessing elements out of order, or from the middle of the queue.

Circular queues are allowed to overwrite themselves, and sometimes that is desired.
Still, be aware of the size limit of the circular queue and the number of elements enqueued at the time.

## Queue Operations
The following operations may be useful to consider when designing a circular queue in code.
Enqueue and dequeue operations are necessary.

* __enqueue__: Add an element to the tail of the queue
* __dequeue__: remove an element from the head of the queue
* __first__: examine the element at the head of the queue
* __isEmpty__: Tells you whether the queue is empty or not.
* __size__: Returns the number of items currently in the queue
* __toString__: Returns a string representation of what is in the queue.