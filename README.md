# Hosted workflows

The reusable GitHub Actions workflows that CodeMySpec apps call to deploy, provision an environment, back up, restore and import data.

## Use them in your own app

Fork this repo and call your fork. The workflows change here whenever CodeMySpec's own apps need them to, and the `workflows-v1` tag moves with them, so a fork is how you keep a copy that changes only when you say.

Your app's own workflow then calls one from the fork:

```yaml
jobs:
  deploy:
    uses: your-org/hosted-workflows/.github/workflows/deploy.yml@main
    with:
      environment: dev
    secrets: inherit
```

Each file's header comment says what it does, which inputs it takes and which secrets it reads. Outside CodeMySpec's own organisations the jobs run on `ubuntu-latest`, so a fork needs no runner of its own.

## What CodeMySpec's apps do

They call this repo at the `workflows-v1` tag. That tag moves when a workflow changes without breaking its callers.

The workflows are licensed under Apache-2.0.
