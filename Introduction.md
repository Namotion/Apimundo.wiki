The system allows you to manage the documentation of the following high-level entities:

- [[Organizations]]
    - [[Projects]]
        - [[Services]]
            - [[Endpoints]] (e.g. OpenAPI, GRPC, GraphQL)
        - [[Environments]]
        - [[Repositories]]
            - [[Code Projects]] (e.g. .csproj)
    - [[Package Feeds]] (e.g. NuGet)
        - [[Packages]]

## Organization

The organization is the entry point to other entities and usually represents a company with its projects and package feeds.

For more information, see [[Organizations]].

## Project

TBD.

For more information, see [[Projects]].

## Service

A service represents a logical microservice with a well defined public API surface, called [[Endpoints]]. 

A service can have one deployment per environment. Each deployment can have its own health state and version. A service can reference packages of a package feed - usually these are SDK client libraries to use the service. 

For more information, see [[Services]].

## Endpoint

An endpoint is an API which can be consumed by other services or external consumers. There are various endpoint types like OpenAPI, GRPC or GraphQL.

For more information, see [[Endpoints]].

## Environment

TBD. 

For more information, see [[Environments]].

## Repository

TBD.

## Package Feed

TBD. 