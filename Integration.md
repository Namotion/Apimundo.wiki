There are many ways to programmatically manage the Apimundo entities. This page describes ways to manage Apimundo from e.g external scripts (in contrast to settings which make Apimundo poll for changes). 

# REST API

## Apimundo.Client

[![Apimundo](https://img.shields.io/badge/Apimundo.Client%20API-Apimundo-728199.svg)](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/Apimundo.Client/versions/latest?tab=types)

Client library to use the [Apimundo Web API](https://apimundo.com/organizations/namotion/projects/apimundo/services/1/endpoints/1/environments/3/version/latest/compare/none) in .NET

# Command line

## Apimundo.CLI

[![Apimundo](https://img.shields.io/badge/Apimundo.CLI%20API-Apimundo-728199.svg)](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/Apimundo.CLI/versions/latest?tab=types)

CLI tool to automate Apimundo within your CI/CD pipelines.

To install the global tool run: 

```
dotnet tool install -g apimundo.cli
```

### add-repository-changeset

Upload an index of the repository in the current working directory:

```
apimundo add-repository-changeset `
    /organization:"myOrganizationName" `
    /project:"myProjectName" `
    /repository:"myRepositoryName" `
    /branch:"myBranchName" `
    /commit:"myCommitHash" `
    /api-key:"myApiKey"
```

### create-service

```
apimundo create-service `
    /organization:"myOrganizationName" `
    /project:"myProjectName" `
    /title:"My Service" `
    /api-key:"myApiKey" /url:"https://apimundo.com"
```

### compare-endpoint-document

In your CI pipeline you can check the new local OpenAPI specification (`./openapi.json`) against the currently deployed one specified with the endpoint ID and environment name. This is useful to do a check whether the API introduces a breaking change and the major version must be increased. The CLI command fails with code 1 (fail) if the provided API violates [semver](https://semver.org/). 

```
apimundo compare-endpoint-document `
    /organization:"myOrganizationName" `
    /project:"myProjectName" `
    /endpoint:123 `
    /environment:"dev" `
    /path:"./openapi.json" `
    /api-key:"myApiKey" /url:"https://apimundo.com"
```

## Authenticate with password-flow

If Apimundo is installed on an App Service with App Service Authentication then API Keys won't work because the App Service doesn't route unauthenticated HTTP requests to the application. In this case you can authenticate with OAuth2 password-flow with a user with regular Admin access. Use the following additional CLI parameters: 

```
add-repository-changeset `
    ...
    /url:https://your-apimundo-instance.azurewebsites.net `
    /token-endpoint:"https://login.microsoftonline.com/YourTenantId/oauth2/token" `
    /client-id:"YourClientId" `
    /client-secret:"YourSecret" `
    /username:"user@domain.com" ` 
    /password:"YourPassword" 
```

# CI/CD Integration

## Azure DevOps YAML Builds

Upload repository metadata to Apimundo (master branch only): 

```yaml
- task: PowerShell@2
  displayName: 'Upload to Apimundo'
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))
  inputs:
    targetType: 'inline'
    script: |
      dotnet tool install -g apimundo.cli
      apimundo add-repository-changeset /organization:"myOrganizationName" /project:"myProjectName" `
          /repository:"$(Build.Repository.Name)" /branch:"$(Build.SourceBranchName)" `
          /commit:"$(Build.SourceVersion)" /api-key:"$(ApimundoApiKey)"
```

The variable `ApimundoApiKey` must be defined as a build variable (can be created in the project admin settings).