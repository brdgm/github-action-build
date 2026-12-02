github-action-build
======

Composite GitHub Action to build a brdgm.me application.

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
