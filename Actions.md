## Overview
In Aether, an "action" refers to something that handles requests to the server.

## Serving gRPC Actions
Register a gRPC service implementation with an Aether server by using the `action.RegisterGRPC` component.
```go
func components() component.Bundle {
   var components component.Bundle
   
   s := &service{}
   component.Add(action.RegisterGRPC(&pb.MyServiceDesc).Actions(s))

   return components
}
```

The `Actions` method makes Aether map each RPC method from `MyService` (defined by a .proto file) to the corresponding methods on `s` per the generated `MyServiceServer` interface.

You can also register methods individually using the `Action` method. For methods with no registered implementation, the Aether server will return an `Unimplemented` error when called:

```go
func components() component.Bundle {
   var components component.Bundle
   
   s := &service{}
   component.Add(action.RegisterGRPC(&pb.MyServiceDesc).Action("GetResponse", s.GetResponse))

   return components
}
```