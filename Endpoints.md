An Endpoint tracks one logical and public API component of a [[Service|Services]]. 

The structure looks as following:

- **Endpoints**
    - **Endpoint Documents (Versions):** Each Endpoint can have a specific version served per [[Environment|Environments]]. Older versions are kept so that versions can be compared and the consumer has a history of versions.
    - **Environment Endpoints**: Describes the current version deployed to a specific [[Service|Services]] version and [[Environment|Environments]]

There are multiple types of Endpoints: 

- [OpenAPI](https://www.openapis.org/)
- [GRPC](https://grpc.io/)
- [GraphQL](https://graphql.org/)
- [SigSpec](https://github.com/RicoSuter/SigSpec) (planned)
- [AsyncAPI](https://www.asyncapi.com/) (planned)

Usually there is only one Endpoint per specification type (i.e. a Service usually has only one RESTful web api).

## Environment Endpoints

An Endpoint can have metadata per [[Environment|Environments]] where you can define the URL to the current Endpoint specification and the actual API URL in the given Environment or to the live [Swagger UI](https://github.com/swagger-api/swagger-ui).

## Statistics

To enable OpenAPI Endpoint statistics you need to configure Application Insights credentials in the [[Environment|Environments]] under "Monitoring" (Seq is currently not supported). 

In the [[Service|Services]] of the Endpoint you need to specify a filter for the particular Service (or "true" to include all logs). 

With this information Apimundo will retrieve the requests logs and group them by the OpenAPI operations.