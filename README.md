# Central GitHub Workflows & Configurations

This repository (`Karthik22296/.github`) hosts reusable GitHub Actions workflows shared across all repositories. Client repositories should only **import** these workflows using minimal caller YAML files.

```mermaid
flowchart LR
    PUSH["PR / Push / One-Click Dispatch"] --> SEC["Gitleaks Secret Scan"]
    PUSH --> BE_GATE{"Backend target?"}
    PUSH --> FE_GATE{"Frontend target?"}

    subgraph BE["Backend (.NET)"]
        direction LR
        BE_GATE --> BE_BUILD["Build (-warnaserror) + NuGet Scan"]
        BE_BUILD --> BE_TEST["Tests + OpenCover"]
        BE_TEST --> BE_DEP["Azure Web App Deploy"]
    end

    subgraph FE["Frontend (Node / Angular)"]
        direction LR
        FE_GATE --> FE_BUILD["npm audit + CSP Check + Build"]
        FE_BUILD --> FE_TEST["Unit Tests"]
        FE_TEST --> FE_DEP["Vercel Auto-Deploy"]
    end

    BE_TEST --> SONAR["SonarCloud (Optional)"]
    FE_TEST --> SONAR
    SEC --> SUM["Visual Pipeline Summary"]
    SONAR --> SUM
```

---

## Available Reusable Workflows

### 1. Central Full-Stack CI & Security Pipeline (`ci-fullstack.yml`)
Runs Gitleaks (`pull-requests: read`), `.NET` build/audit/tests + OpenCover, `Node/Angular` audit/optional strict-CSP check/build/tests, optional SonarCloud (`sonarqube-scan-action@v6`), and writes a visual Markdown status table to `$GITHUB_STEP_SUMMARY`.

#### Usage in Client Repositories (`.github/workflows/ci.yml`)
```yaml
name: CI & Security Pipeline

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  workflow_dispatch:
    inputs:
      target:
        description: Choose which pipeline slice to run
        required: true
        type: choice
        default: all
        options: [all, backend, frontend]

permissions:
  contents: read
  pull-requests: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  pipeline:
    uses: Karthik22296/.github/.github/workflows/ci-fullstack.yml@main
    with:
      target: ${{ inputs.target || 'all' }}
      backend-dir: backend
      backend-solution: YourSolution.sln
      dotnet-version: '10.0.x'
      frontend-dir: frontend
      check-inline-scripts: true
      verify-frontend-file: dist/frontend/browser/theme-init.js
      sonar-project-key: Karthik22296_your-repo
    secrets: inherit
```

---

### 2. Central Azure Web App Deploy (`azure-webapp-deploy.yml`)
Publishes a `.NET` API and deploys to Azure App Service via `azure/webapps-deploy@v3`. Skips cleanly with a notice when `app-name` or `AZURE_WEBAPP_PUBLISH_PROFILE` is unset.

#### Usage in Client Repositories (`.github/workflows/azure-deploy.yml`)
```yaml
name: Deploy Backend to Azure App Service

on:
  push:
    branches: [main]
    paths: ['backend/**', '.github/workflows/azure-deploy.yml']
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    uses: Karthik22296/.github/.github/workflows/azure-webapp-deploy.yml@main
    with:
      app-name: ${{ vars.AZURE_WEBAPP_NAME }}
      working-directory: backend
      solution-path: YourSolution.sln
      project-path: src/Your.Api/Your.Api.csproj
      dotnet-version: '10.0.x'
    secrets: inherit
```

---

### 3. Central AI PR Review (`pr-review.yml`)
Automated code review powered by `pr-review-agent`. Analyzes PR diffs, detects stack conventions, posts inline comments, commit status checks, and adds the `ai-reviewed` label.

#### Usage in Client Repositories (`.github/workflows/code-review.yml`)
```yaml
name: Global AI PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write
  statuses: write
  checks: read

jobs:
  review:
    permissions:
      contents: read
      pull-requests: write
      statuses: write
      checks: read
    uses: Karthik22296/.github/.github/workflows/pr-review.yml@main
    secrets: inherit
```

---

### 4. Central SonarCloud Analysis (`sonarcloud.yml`)
Standalone SonarCloud / SonarQube scan using `SonarSource/sonarqube-scan-action@v6`, with optional coverage artifact download and clean skip when `SONAR_TOKEN` is unset.

#### Usage in Client Repositories (`.github/workflows/sonarcloud.yml`)
```yaml
name: SonarCloud Analysis

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: read

jobs:
  sonar:
    uses: Karthik22296/.github/.github/workflows/sonarcloud.yml@main
    with:
      project-key: "Karthik22296_your-repo"
      organization: "karthik22296"
    secrets: inherit
```

---

## Secrets Management

Using `secrets: inherit` lets caller repos automatically pass repository or organization secrets:

| Secret / Variable | Used By | Notes |
| --- | --- | --- |
| `GEMINI_API_KEY` | `pr-review.yml` | Required when calling `pr-review.yml` |
| `SONAR_TOKEN` | `ci-fullstack.yml`, `sonarcloud.yml` | Optional — skips cleanly if unset |
| `SONAR_HOST_URL` *(variable)* | `ci-fullstack.yml`, `sonarcloud.yml` | Optional (defaults to `https://sonarcloud.io`) |
| `AZURE_WEBAPP_NAME` *(variable)* | `azure-webapp-deploy.yml` | Optional — skips cleanly if unset |
| `AZURE_WEBAPP_PUBLISH_PROFILE` | `azure-webapp-deploy.yml` | Optional — skips cleanly if unset |
