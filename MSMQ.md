Publish to a queue is normal pattern for MSMQ.

Fan out messages to multiple (known) subscribers with [Distribution lists](https://msdn.microsoft.com/en-us/library/ms704262(v=vs.85).aspx) or [multi-element format names](https://msdn.microsoft.com/en-us/library/ms704008(v=vs.85).aspx).

Distribute independent work by publishing to a queue and reading with competing consumers. You can consume messages from remote queues via [transactional remote receives](https://msdn.microsoft.com/en-us/library/ms700128(v=vs.85).aspx) but this requires DTC transactions, MSMQ internal transactions are **not supported**.

Distribute work where work items have interdependencies by publishing on a queue and either:
* reading with [cursors](https://msdn.microsoft.com/en-us/library/ms707023(v=vs.85).aspx) and filtering via a known message property.  Note: you have to be careful when [using cursors within transactions](https://msdn.microsoft.com/en-us/library/ms711365(v=vs.85).aspx);
* having a distribution process reading and copying messages to separate queue;
* having a distribution process reading and moving messages to [sub-queues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx), which is more efficient that copying messages between queues.

Filters and distribution processes are best to use the known message properties, e.g. [AppSpecific](https://msdn.microsoft.com/en-us/library/ms707108(v=vs.85).aspx), [Extension](https://msdn.microsoft.com/en-us/library/ms703177(v=vs.85).aspx), or [Label](https://msdn.microsoft.com/en-us/library/ms703250(v=vs.85).aspx) to avoid having to read and deserialize the message body.

Distribute messages that can be lost, e.g. current market price, with:
* publishing [transient "express" messages](https://msdn.microsoft.com/en-us/library/ms704130(v=vs.85).aspx#Anchor_0) on queues;
* publishing [multicast messages via PGM](https://msdn.microsoft.com/en-us/library/ms703254(v=vs.85).aspx).

## Workgroup mode

To be able to Peek or Receive a remote queue that has been installed in Workgroup mode you will need to:

1. Add a registry DWORD setting of `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSMQ\Parameters\Security\NewRemoteReadServerAllowNoneSecurityClient` and set it's value to 1
2. Add security permission for the `ANONYMOUS USER` account to Peek / Receive from the queue

See [Secured Remote Read](https://technet.microsoft.com/en-us/library/cc771268(v=ws.10).aspx#Anchor_2) on MSDN