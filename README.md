github-action-build
======

Composite GitHub Action to build a brdgm.me application.

Dependency installation uses `npm ci --ignore-scripts`; the project must build without install lifecycle scripts.

Code analysis with SonarQube Cloud uses [secretless analysis](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/secretless-analysis): no `SONAR_TOKEN` secret is needed, but the job requires the `id-token: write` permission and secretless analysis must be enabled for the SonarQube Cloud organization. The analysis is skipped for pull requests from forks.

Usage example:

```yaml
name: Build

on:
  push:
    branches:
      - develop
  pull_request:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: brdgm/github-action-build@v2
```

## Releasing

GitHub automatically generates release notes for new releases.

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags). Push the release tag as a user or with a token other than `GITHUB_TOKEN` so it triggers the workflows.
