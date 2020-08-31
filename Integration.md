There are many ways to programmatically manage the Apimundo entities.

# REST API

## Apimundo.Client

Client library to use the [Apimundo Web API](https://apimundo.com/organizations/namotion/projects/apimundo/services/1/endpoints/1/environments/3/version/latest/compare/none) in .NET

# Command line

## Apimundo.CLI

CLI tool to automate Apimundo within your CI/CD pipelines.

To install the global tool run: 

```
dotnet tool install -g apimundo.cli
```

### add-repository-changeset

```
apimundo add-repository-changeset /organization:"myOrganizationName" /project:"myProjectName" `
    /repository:"myRepositoryName" /branch:"myBranchName" `
    /commit:"myCommitHash" /api-key:"myApiKey"
```

### create-service

```
apimundo create-service /organization:"kkk" /project:"a" `
    /title:"Bar" `
    /api-key:"myApiKey" /url:"https://apimundo.com"
```

# CI/CD Integration

## Azure DevOps YAML Builds

Upload repository metadata to the system (master branch only): 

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