A list of all integrations available:

- Add Swagger UI and Swagger endpoints to your [[Services]] with automatic polling
- Add [[deployment for each service|Service Deployments]] and environment
    - Requires an HTTP health endpoint ideally with a 'version' property (e.g. ‘1.2.3’)
- Add logging backend (Application Insights or Seq)
    - Credentials per [[Environment|Environments]] in the Monitoring tab (edit the Environment to add the logging backend credentials)
    - A log filter per [[Service|Services]] (edit the Service to add a logging filter criteria)
- Add a private [[NuGet feed|Package Feeds]] in your [[Organization|Organizations]]
- Add [[Repository Project|Repository Projects]] (.csproj) scanning to your CI pipelines (use [[CLI|Integration]] to upload a snapshop of the latest projects and their dependencies)


(Ordered by value/effort ratio)