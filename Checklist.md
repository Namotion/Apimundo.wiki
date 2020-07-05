A list of all integrations available:

- Add Swagger Ui and Swagger endpoints to your services
- Add deployment for each service and environment
    - Requires an HTTP health endpoint ideally with ‘version’ property (e.g. ‘1.2.3’)
- Add logging backend (Application Insights or Seq)
    - Credentials per Environment in the Monitoring tab
    - A log filter per Service
- Add private NuGet feed in Organization
- Add Repository Project (.csproj) scanning to your CI pipelines


(Ordered by value/effort ratio)