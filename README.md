# SampleApp

Skeleton .NET Function App. Pipeline is driven entirely by shared templates in `app-pipeline-templates`.

## Repo structure

```
src/
  SampleApp.FunctionApp/   # Function App project
tests/
  SampleApp.Tests/         # Unit tests
azure-pipelines.yml        # ADO pipeline — references app-pipeline-templates repo
```

## Pipeline setup (Azure DevOps)

1. Push this repo and `app-pipeline-templates` to your ADO project.
2. In `azure-pipelines.yml`, update the `name:` field under `resources.repositories`
   to match your ADO project name (e.g. `MyProject/app-pipeline-templates`).
3. Create a new pipeline pointing to `azure-pipelines.yml`.
