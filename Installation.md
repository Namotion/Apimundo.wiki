This page describes how to self-host the system as a Docker image.

## Requirements

- Docker host (e.g. an Azure App Service)
- Azure SQL
- Azure Blob Storage
- Application Insights (optional)

TBD.

## Installation on Azure

- Create an Azure Blob Storage resource
- Create an Application Insights instance (optional)
- Create an Azure SQL database
    - Enable access from Azure resources
- Create an App Service for Containers (Linux)
    - In Containers select “apiverse” (TBD)
    - In Configuration select Advanced and insert the following JSON with the connection strings and keys of the previously created resources:

TBD.