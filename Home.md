Welcome to the MediatR.ConnectR wiki!

MediatR.ConnectR is a wrapper around MediatR. The use of MediatR.ConnectR does not change how MediatR is used. You still create Handlers, and use `IMediater.Send(,)` and `IMediator.Publish(,)`. 

The Mediator Pattern is about decoupling code. However, there isn't much that can be done to help prevent temporal coupling. Implementing MediatR.ConnectR with existing temporal coupling could cause issues to be expressed that were not visible before. Here are some guidelines to help prevent these issues.

* Expect a delay may occur when using `.Send(,)`  
When sending a Request, MediatR only takes as long as the Dependency Injector resolution and calling a few functions. ConnectR could double that, plus serialization, deserialization, or even message queue processing. It's also much more likely that the request will fail.

* Don't rely on the `.Publish(,)` completing in order and before continuing
MediatR will execute Notification handlers in order of registration, and won't return from `await` until all handlers are complete. ConnectR can cause the handlers to execute in any order, including parallel. Also, the handler may not be executed right away.
