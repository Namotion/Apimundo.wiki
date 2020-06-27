TBD.

# Command line

## Apiverse.CLI

CLI tool to automate Apiverse within your CI/CD pipelines.

# REST API

## Apiverse.Client

Client library to use the Apiverse API in .NET

# CI/CD Integration

TBD.

## Azure DevOps YAML Builds

Upload repository metadata to the system (master branch only): 

```yaml
- task: PowerShell@2
  displayName: 'Upload to Apiverse.io'
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))
  inputs:
    targetType: 'inline'
    script: |
      dotnet tool install -g apiverse.cli
      apiverse add-repository-changeset "namotion" "apiverse" "$(Build.Repository.Name)" "$(Build.SourceBranchName)" "$(Build.SourceVersion)" "$(Build.SourcesDirectory)" --url "https://apiverse.io" --api-key "$(ApiverseApiKey)"
```

The variable `ApiverseApiKey` must be defined as a build variable (can be created in the project admin settings).