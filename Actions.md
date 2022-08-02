## Overview
In Aether, an "action" refers to something that handles requests to the server.

## Serving Actions with gRPC
Register a gRPC service implementation with an Aether server by using the `action.ServeWithGRPC` module.
```go
func modules() module.Set {
   var modules module.Set
   
   horoscopeService := &service{}
   modules.Add(action.ServeWithGRPC(&pb.HoroscopeService).Actions(horoscopeService))

   return modules
}
```

The `Actions` method maps each RPC method from `HoroscopeService` (defined by `HoroscopeService.proto`) to the corresponding methods on `horoscopeService` per the generated `HoroscopeService` interface.

You can also register methods individually using the `Action` method. For methods with no registered implementation, the Aether server will return an `Unimplemented` error when called:

```go
func modules() module.Set {
   var modules module.Set
   
   s := &service{}

   grpcServer := action.ServeWithGRPC(&pb.HoroscopeService)
   grpcServer.Action("GetDailyHoroscope, s.GetDailyHoroscope)
   grpcServer.Action("DeleteHoroscope, IgnoreRequest) // An action that returns a constant value

   modules.Add(grpcServer)

   return modules
}
```

## Serving Actions with HTTP
You can also assign actions to HTTP routes:
```go
func modules() module.Set {
   var modules module.Set
   
   horoscopeService := &service{}

   httpServer := action.ServeWithHTTP(&pb.HoroscopeService)
   httpServer.Get("/horoscope", s.GetDailyHoroscope)
   httpServer.Post("/profile/birthtime", s.UpdateBirthTime)

   modules.Add(httpServer)

   return modules
}
```
The request parameters (the values that `&pb.GetDailyHoroscopeRequest` and `&pb.UpdateBirthTime` are filled with) can be passed as URL-encoded query params or in the POST body. In the case of a POST request, the values of the POST body take precedence.
