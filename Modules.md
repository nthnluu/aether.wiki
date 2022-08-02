## Overview
A module is a self-contained, reuseable piece of functionality that servers built with Aether can use. It is the fundamental building block of an Aether server, and is the foundation in which users can...
1. request Aether to do something for them
   - Set up a connection to another gRPC endpoint
   - Register a gRPC or HTTP handler.
   - Run code in response to changes in the server's status.
   - ... and much more!
2. build features that are easy to share and reuse
   - Database handles
   - A high-level API for accessing a database
   - Authentication
   - Logging and metrics
3. use to set up a reuseable component
   - Initializing and configuring a library
   - Glueing together multiple modules

