This page contains the technical details of how to get started with Aether. The intended audience is users that are familiar conceptually with how Aether works but not necessarily with the technical implementation.

## Create a new Aether server
You can bootstrap an Aether project in seconds using the Aether CLI. All you need is a `.proto` file that defines the `service` that you want to implement.

```shell
aether new --proto proto/my_service.proto --service MyServiceName --outdir myservice
```