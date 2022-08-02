This page describes, at a high level, the key concepts you will work with when using Aether. This page aims to be concise, descriptive, and free of jargon.

## Action
An [Action](https://github.com/nthnluu/aether/wiki/Actions) handles an incoming request. Actions are where you define the actual business logic of your application.

When working with other server frameworks, you may know actions as "handlers", "RPC handlers", "HTTP handlers", etc. The term action is more generic: it is used regardless of whether the request was sent by RPC or HTTP.

## Interceptor
An interceptor is a piece of code that extends the behavior of Aether HTTP and RPC clients and servers. Interceptors are hooks that run before and after your actions and can be used to implement authentication, logging, instrumentation, etc. 

## Resource
A resource represents something that is initialized on server startup, and whose initialization is slow, unreliable (e.g. depends on a network connection), or relies on a `context.Context`. Think database connection handles or gRPC service clients.

## Aether Component
An Aether Component is a self-contained, reusable piece of functionality that can be used by an Aether server. Components are the fundamental building blocks of an Aether server: they are the API by which users configure and extend Aether servers. Actions, Interceptors, and Resources are all implemented as Aether Components.

## Server Context
The Server Context is a server-scoped data structure that allows shared data between Aether Components. It is essentially a `map[*servercontext.Key]any` that lives in each `aether.Server` instance.
