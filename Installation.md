This page describes how to self-host the system as a Docker image.

## Requirements

- Docker host (e.g. an Azure App Service)
- Azure SQL
- Azure Blob Storage
- Application Insights (optional)

In the future the system will be able to use different databases and storage technologies.

## Installation on Azure

- Create an Azure Blob Storage resource
- Create an Application Insights instance (optional)
- Create an Azure SQL database
    - Enable access from Azure resources
- Create an App Service for Containers (Linux)
    - In "Containers settings" select "apimundo" (TBD: Where to host the image and how to obtain license?)
    - In "Configuration" select "Advanced edit" and insert the following JSON with the connection strings and keys of the previously created resources:

```json
[
  {
    "name": "ApplicationInsights__InstrumentationKey",
    "value": "XXX",
    "slotSetting": false
  },
  {
    "name": "Authentication__Audience",
    "value": "XXX",
    "slotSetting": false
  },
  {
    "name": "Authentication__Authority",
    "value": "XXX",
    "slotSetting": false
  },
  {
    "name": "Storage__BlobConnectionString",
    "value": "DefaultEndpointsProtocol=https;AccountName=XXX;AccountKey=XXX;EndpointSuffix=core.windows.net",
    "slotSetting": false
  },
  {
    "name": "Storage__SqlConnectionString",
    "value": "Server=tcp:XXX.database.windows.net,1433;Initial Catalog=Apimundo;Persist Security Info=False;User ID=apiverse;Password=XXX;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;",
    "slotSetting": false
  }
]
```

## Notes

- Currently Google Analytics is configured to a single instance. If you need to turn this off in your local installation, please contact us.