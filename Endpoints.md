An Endpoint tracks one logical and public API component of a [[Service|Services]]. 

The structure looks as following:

- Endpoints
    - Endpoint Documents (Versions)
    - Environment Endpoints

There are multiple types of Endpoints: 

- [OpenAPI](https://www.openapis.org/)
- [GRPC](https://grpc.io/)
- [GraphQL](https://graphql.org/)
- [SigSpec](https://github.com/RicoSuter/SigSpec) (planned)
- [AsyncAPI](https://www.asyncapi.com/) (planned)

Usually there is only one Endpoint per type.

## Environment Endpoints

An Endpoint can have metadata per [[Environment|Environments]] where you can define the URL to the current Endpoint specification and the actual API URL in the given Environment or to the live [Swagger UI](https://github.com/swagger-api/swagger-ui).

## Statistics

To enable OpenAPI Endpoint statistics you need to configure Application Insights credentials in the [[Environment|Environments]] under "Monitoring" (Seq is currently not supported). 

In the [[Service|Services]] of the Endpoint you need to specify a filter for the particular Service (or "true" to include all logs). 

With this information Apimundo will retrieve the requests logs and group them by the OpenAPI operations.