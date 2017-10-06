### Point to point
Send to one queue with one receiver

Example: handle over of work to next step in a pipeline

### Load balancing (and fault tolerance of stateless services)
Send to one queue with a number of receivers 

Example: N producers of work and M workers

### Multiple (known) recipients
* Send to distribution list (public queues only)
* Send multi-element format name (multiple queues)

Example: change of configuration sent to multiple services

### Broadcast to unknown number of recipients
Send to multicast group (non-transactional only, must be on same subnet).

Example: a transient market price message

### Keep a log of messages sent
Turn on queue journaling
