TBD.

# Command line

## Apimundo.CLI

CLI tool to automate Apiverse within your CI/CD pipelines.

### add-repository-changeset

```
apimundo add-repository-changeset /organization:"namotion" /project:"apiverse" `
    /repository:"$(Build.Repository.Name)" /branch:"$(Build.SourceBranchName)" `
    /commit:"$(Build.SourceVersion)" /api-key:"$(ApimundoApiKey)"
```

# REST API

## Apimundo.Client

Client library to use the Apiverse API in .NET

# CI/CD Integration

## Azure DevOps YAML Builds

Upload repository metadata to the system (master branch only): 

```yaml
- task: PowerShell@2
  displayName: 'Upload to Apiverse.io'
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))
  inputs:
    targetType: 'inline'
    script: |
      dotnet tool install -g apimundo.cli
      apimundo add-repository-changeset /organization:"namotion" /project:"apiverse" `
          /repository:"$(Build.Repository.Name)" /branch:"$(Build.SourceBranchName)" `
          /commit:"$(Build.SourceVersion)" /api-key:"$(ApimundoApiKey)"
```

The variable `ApiverseApiKey` must be defined as a build variable (can be created in the project admin settings).