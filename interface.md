## Definition
**interfaces** within the ToIP Stack between components include **apis** and **protocols**

## Examples

## Notes
There are two common ways to hook a service user to a service:
 - [Application Programming Interface](http://wiki.c2.com/?ApplicationProgrammingInterface) 
 - Protocols
   - [CommonObjectRequestBrokerArchitecture](http://wiki.c2.com/?CommonObjectRequestBrokerArchitecture)
   - [HyperTextTransferProtocol](http://wiki.c2.com/?HyperTextTransferProtocol)
   - [FileTransferProtocol](http://wiki.c2.com/?FileTransferProtocol)

An **api** (API) provides a library that you must link with to use the services. This tightly binds the client and server together. The API tends invade all code layers and creates massive dependencies between layers. It also tends to be simple to use.

A **protocol** defines a standard request-response layer and a common transport. Nothing other than the standard binds the client and server together. Protocols are more complex to use as they are less direct and take a lot of serializing/deserializing/dispatching type logic.


## See Also
- [api](https://github.com/trustoverip/tswg/wiki/api)
- [protocol](https://github.com/trustoverip/tswg/wiki/protocol)



