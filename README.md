# Hosted workflows

The reusable GitHub Actions workflows that CodeMySpec apps call to deploy, provision an environment, back up, restore and import data.

An app's own workflow calls one of these at a version tag:

```yaml
jobs:
  deploy:
    uses: Code-My-Spec/hosted-workflows/.github/workflows/deploy.yml@workflows-v1
    with:
      environment: dev
    secrets: inherit
```

Each file's header comment says what it does and which inputs it takes. The `workflows-v1` tag moves when a workflow changes without breaking its callers.
