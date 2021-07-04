The system allows you to manage the following high-level entities of your software solution:

- [[Organizations]]
    - [[Projects]]
        - [[Services]]
            - [[Endpoints]] (e.g. OpenAPI, GRPC, GraphQL)
            - [[Service Deployments]]
        - [[Environments]]
        - [[Repositories]]
            - [[Repository Projects]] (e.g. .csproj)
        - [[Artifacts]]
        - Configuration
            - [[Recommenders]]
        - [[Teams]]
    - [[Package Feeds]] (e.g. NuGet)
        - [[Packages]]

## Organizations

The organization is the entry point to other entities and usually represents a company with its projects and package feeds.

For more information, see [[Organizations]].

## Projects

A project manages a collection of Services, Teams, Environments and individual Permissions.

For more information, see [[Projects]].

## Services

A service represents a logical microservice with a well defined public API surface, called [[Endpoints]]. 

For more information, see [[Services]].

## Endpoints

An endpoint is an API which can be consumed by other services or external consumers. There are various endpoint types like OpenAPI, GRPC or GraphQL.

For more information, see [[Endpoints]].

## Environments

An environment is an isolated system where multiple [[Services]] can be deployed and operated. 

For more information, see [[Environments]].

## Repositories

TBD.

## Recommenders

TBD.

## Artifacts

An artifact represents an external entity which is not tracked within the system. 

For more information, see [[Artifacts]].

## Package Feeds

TBD. 

## Packages

TBD.