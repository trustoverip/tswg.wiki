## Definition
**interfaces** within the ToIP Stack between components include **apis** and **protocols**


## Examples


## Notes
There are two common ways to hook a service user to a service provider:
[ApplicationProgrammingInterface](http://wiki.c2.com/?ApplicationProgrammingInterface) ([CommonObjectRequestBrokerArchitecture](http://wiki.c2.com/?CommonObjectRequestBrokerArchitecture), many many libraries)
Protocol ([HyperTextTransferProtocol](http://wiki.c2.com/?HyperTextTransferProtocol), [FileTransferProtocol](http://wiki.c2.com/?FileTransferProtocol), etc)
An **API** provides a library that you must link with to use the services. This tightly binds the client and server together. The API tends invade all code layers and creates massive dependencies between layers. It also tends to be simple to use.
A **protocol** defines a standard request-response layer and a common transport. Nothing other than the standard binds the client and server together. Protocols are more complex to use as they are less direct and take a lot of serializing/deserializing/dispatching type logic.


## See Also
- api
- [protocol](https://github.com/trustoverip/tswg/wiki/protocol)


## Tags
#tswg
* **#hide** 
