I've used several commercial messaging systems, and have maintained and written a propitiatory messaging system.  

The basic messaging system is the **publish-subscribe** pattern, where:
* one (or more) sources of information publish a message about a particular `topic`
* zero or more consumers of information subscribe to the `topic` and receive those messages

Most messaging systems go beyond the `pub-sub` pattern and offer a `queue` pattern, where:
* one (or more) sources add a message to a particular `queue`
* each message is read by a single worker, although serveral workers may be consuming different messages from the same queue

## Tibco Rendezvous (RV)

[Tibco RV](http://www.tibco.co.uk/products/automation/enterprise-messaging/rendezvous) is a widely used commercial messaging system.  The general case for RV is to use [multicast](https://en.wikipedia.org/?title=Multicast) to allow one or more producers to efficiently broadcast messages to many consumers:

* All messages are routed through a locally installed [RV Daemon](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.041.htm#1066740)
* Typically messages are [reliable](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.044.htm) but not *guaranteed*, meaning messages can be lost but generally aren't.
* If [reliable delivery](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.044.htm) is not good enough then RV offers [certified delivery](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.097.htm) which comes with additional overhead and reduced performance.
* RV also supports [distributed queues](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.116.htm) where a messages is guaranteed to be processed by only one receiver.
* RV also offers [fault tolerance](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.126.htm) where a number of processes receive a message but only one process at-a-time is *active* and only the *active* process handles the message.
* RV has its own [self-describing message format](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.054.htm)
* RV is typically used to send messages over a network, althoug it can be used to send messages [between threads or processes on the same machine](https://docs.tibco.com/pub/rendezvous/8.4.3/doc/html/tib_rv_concepts/rv_concepts.6.069.htm)

## Tibco EMS

[Tibco EMS](https://docs.tibco.com/pub/ems/8.2.1/doc/html/index.htm) is a commercial implementation of the JMS interface.  Why would you use EMS over RV? RV is aimed at high message rate applications, think stock market price updates, where as EMS is aimed at lower message rates, higher delivery guarantees, and more controls.
I think the idea of message brokers appeals to larger organisations who tend to favour things which can be *centrally controlled*, and the brokers are often managed by a separate team.

