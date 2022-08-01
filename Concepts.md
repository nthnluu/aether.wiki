This wiki page describes, at a high level, the key concepts you will work with when using Aether. This page aims to be concise, descriptive, and free of jargon.

## Action
An action handles an incoming request. Actions contain the actual business logic of your application.

When working with other server frameworks, you may know actions as "handlers", "RPC handlers", "HTTP handlers", etc. The term action is used regardless of whether the request was sent by RPC or HTTP.

## Interceptor
An interceptor is a piece of code that extends the behavior of Aether HTTP and RPC clients and servers. Interceptors are hooks that run before and after your actions and can be used to implement authentication, logging, or instrumentation.

## Resource
A resource represents something that is initialized on server startup, and whose initialization is slow, unreliable (e.g. depends on a network connection), or relies on a `context.Context`. Think database connection handles or gRPC service clients.


