# MSMQ

Publish to a queue is the default.

Fan out messages to multiple (known) subscribers with Distribution lists or multi-element format names.

Distribute independent work with competing consumers, remote consumption via transactional remote receives.

Distribute work where work items have interdependencies by either:
* reading with cursors and filtering via a known message property;
* having a distribution process reading and copying messages to separate queue;
* having a distribution process reading and moving messages to sub-queues.

Distribute messages that can be lost, e.g. current market price, with:
* transient messages on queues;
* multicast messages via PGM.