A service represents a [logical microservice](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/logical-versus-physical-architecture) with a well defined public API surface which is described with [[Endpoints]]. 

A service can have one deployment per [[Environment|Environments]]. Each deployment can have its own health state and version. 

A service can reference packages of a package feed - usually these are SDK client libraries to use the service. 
