### Point to point
Send to one queue with one receiver

Example: handle over of work to next step in a pipeline

### Remote procedure call
Send a request message to queue, the receiver processes the message and then sends a message back to the [response queue](https://msdn.microsoft.com/en-us/library/ms705701(v=vs.85).aspx) specified on the request message.

Example: request a calculation, get the result

### Load balancing (and fault tolerance of stateless services)
Send to one queue with a number of receivers 

Example: N producers of work and M workers

### Multiple (known) recipients
* Send to distribution list (public queues only)
* Send multi-element format name (multiple queues)

Example: change of configuration sent to multiple services

### Broadcast to unknown number of recipients
Send to [multicast group](https://msdn.microsoft.com/en-us/library/ms703254(v=vs.85).aspx) (non-transactional only, must be on same subnet).

Example: a transient market price message

### Serially process messages for one client (or order) but process different clients concurrently
Use a routing process that moves messages onto different [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx) for each client.  Have different receivers for each [subqueue](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx).

### Filter messages
* use a cursor to peek messages and only handle those matching the filter
* have a routing process that moves messages onto [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx) and receivers only read from the subqueues

Example: receive messages where message label starts with "XYZ"

## Message Types

* Use [recoverable messages](https://msdn.microsoft.com/en-us/library/ms704130(v=vs.85).aspx) for messages that must be processed even if the receiving service is currently down. Also consider using transactions to make sure messages have been processed.
* Use [express messages](https://msdn.microsoft.com/en-us/library/ms704130(v=vs.85).aspx) for RPC type messages where then sender may retry, or give up after some time.  Also consider setting [message timers](https://msdn.microsoft.com/en-us/library/ms705726(v=vs.85).aspx) to expire (timeout) messages 

### Keep a log of messages sent
Turn on [message journaling](https://msdn.microsoft.com/en-us/library/ms702011(v=vs.85).aspx)
