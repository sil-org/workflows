# workflows

Shared workflows for GitHub Actions

## terraform

Static code analysis for Terraform. Performs the following checks:

- terraform fmt -check
- terraform validate
- tflint
- trivy config -- scans Terraform for security misconfigurations (only fails the build on CRITICAL issues)

Inputs:

- terraform-version -- Version of Terraform to use for `terraform fmt`, `terraform init`, and `terraform validate`. Defaults to latest version.
- directory -- Run checks in this directory, relative to project root. Defaults to project root.
- test-dir -- If specified, `terraform init` and `terraform validate` will run in this directory. Otherwise, they will run in the directory specified by the `directory` input. This is useful for a reusable module that has a test directory containing test or example code that can be used as a root module containing the module to be tested.

## govulncheck

Vulnerability scanning for Go projects using `govulncheck`, as described [here](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck).
If the scan fails, the action will send an email using AWS SES.

## kestra-deploy

Deploys a repo's Kestra flows and namespace files with `kestractl` and the repo's own `scripts/deploy.sh`:

- a push to main deploys to dev, with the flows' triggers disabled, if the commit is still the tip of main
- a pushed `v*` tag deploys to prod, if its commit is on main
- a manual run (`workflow_dispatch`) deploys the chosen branch to dev, with triggers disabled

Other events deploy nothing. To roll back prod, re-run an earlier tag's deploy job, or revert on main and tag that.

The calling repo needs:

- `scripts/deploy.sh <dev|prod> [extra kestractl flows deploy flags]`, which reads its host, tenant and token from `KESTRACTL_HOST`, `KESTRACTL_TENANT` and `KESTRACTL_TOKEN`
- GitHub environments `dev` and `prod`, each with the variables `KESTRA_HOST` and `KESTRA_TENANT` and the secret `KESTRA_API_TOKEN`
- `secrets: inherit` on the calling job, so the environment's `KESTRA_API_TOKEN` reaches the deploy

Inputs:

- kestractl-version -- Version of kestractl to install. Defaults to 3.7.2.
- node-version -- If specified, sets up this Node.js version and runs `npm ci --ignore-scripts` before deploying, for a `deploy.sh` that builds with npm. Defaults to none.
- go-version-file -- If specified, sets up the Go version in this file (e.g. `go.mod`) before deploying, for a `deploy.sh` that builds with Go. Defaults to none.

Example, with the repo's own tests first. The `edited` type tests a stacked pull request again when its base changes to main.

```yaml
name: Test and deploy

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, edited]
  push:
    branches: [main]
    tags: ['v*']
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    # Edits other than a base change (e.g. to the title) don't change the code.
    if: github.event.action != 'edited' || github.event.changes.base
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci --ignore-scripts
      - run: npm test

  deploy:
    needs: test
    if: github.event_name != 'pull_request'
    uses: sil-org/workflows/.github/workflows/kestra-deploy.yml@main
    with:
      node-version: '24'
    secrets: inherit
```
