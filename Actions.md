## Overview
In Aether, an "action" refers to something that handles requests to the server.

## Defining actions
The interface of your server is defined by a service `.proto` file. When building your server, you create actions as methods used that implement the service interface generated from your service `.proto` file. Say we had the following `HoroscopeService.proto`:
```proto
service HoroscopeService {
  // Gets the daily horoscope.
  rpc GetDailyHoroscope(GetDailyHoroscopeRequest) returns (GetDailyHoroscopeResponse);

  // Looks up a specific horoscope. 
  rpc GetHoroscope(GetHoroscopeRequest) returns (GetHoroscopeResponse);

  // Updates a user's birthtime.
  rpc UpdateBirthtime(UpdateBirthtimeRequest) returns (UpdateBirthtimeResponse);
}

message Horoscope {
  string horoscope = 1;
}

message GetDailyHoroscopeRequest {
}

message GetDailyHoroscopeResponse {
    Horoscope horoscope = 1;
}

message GetHoroscopeRequest {
  string horoscope_id = 1;
  int64 date = 2;
}

message GetHoroscopeResponse {
  Horoscope horoscope = 1;
}


message UpdateBirthtimeRequest {
  int64 birthtime = 1;
}

message UpdateBirthtimeResponse {
  bool updated = 1;
}
```
In our server, we can create actions by implementing the generated `&pb.HoroscopeService` as such:
```go
type Service struct{}

func (s *Service) GetDailyHoroscope(ctx context.Context, req *pb.GetDailyHoroscopeRequest) (*pb.GetDailyHoroscopeResponse, error) {
	return nil, status.Error(status.Unimplemented, "implement me!")
}

func (s *Service) GetHoroscope(ctx context.Context, req *pb.GetHoroscopeRequest) (*pb.GetHoroscopeResponse, error) {
	return nil, status.Error(status.Unimplemented, "implement me!")
}

func (s *Service) UpdateBirthtime(ctx context.Context, req *pb.UpdateBirthtimeRequest) (*pb.UpdateBirthtimeResponse, error) {
	return nil, status.Error(status.Unimplemented, "implement me!")
}
```

## Serving actions with gRPC
Register a gRPC service implementation with an Aether server by creating a [Module] that provides your `Service`:
```go
// Module is an Aether module that provides Service.
type Module struct {}

// Name returns the module name.
func (*Module) Name() string {
	return "Horoscope Service"
}

// Dependencies returns the Aether Server Context dependencies
// of the HoroscopeService implementaion.
func (*Module) Dependencies() *module.Dependencies {
	return &module.Dependencies{
		DependsOn: []*servercontext.Key {},
	}
}

// Configure sets up and adds the gRPC server as a module.
func (*Module) Configure(b *module.Builder) error {
	horoscopeService := &Service {}
	grpcServer := action.ServeWithGRPC(&pb.HoroscopeService)
	grpcServer.Actions(s)
	b.Add(grpcServer)
	
	return nil
}
```

The `Actions` method maps each RPC method from `HoroscopeService` (defined by `HoroscopeService.proto`) to the corresponding methods on `horoscopeService` per the generated `HoroscopeService` interface.

You can also register methods individually using the `Action` method. For methods with no registered implementation, the Aether server will return an `Unimplemented` error when called:

```go
func (*Module) Configure(b *module.Builder) error {
	horoscopeService := &Service {}
	grpcServer := action.ServeWithGRPC(&pb.HoroscopeService)
	grpcServer.Action("GetDailyHoroscope", s.GetDailyHoroscope)
        grpcServer.Action("GetHoroscope", s.GetHoroscope)
        grpcServer.Action("UpdateBirthtime", s.UpdateBirthtime)
	b.Add(grpcServer)
	
	return nil
}
```

## Serving Actions with HTTP
You can also assign actions to HTTP routes:
```go
func (*Module) Configure(b *module.Builder) error {
	horoscopeService := &Service {}
	httpServer := action.ServeWithHTTP(&pb.HoroscopeService)
	httpServer.Get("/horoscope/daily", s.GetDailyHoroscope)
        httpServer.Get("/horoscope/{date}", s.GetHoroscope)
        httpServer.Post("/profile/birthtime", s.UpdateBirthtime)
	b.Add(httpServer)
	
	return nil
}
```
The request parameters (the values that `&pb.GetDailyHoroscopeRequest` and `&pb.UpdateBirthTime` are filled with) can be passed as URL-encoded query params or in the POST body. In the case of a POST request, the values of the POST body take precedence.
