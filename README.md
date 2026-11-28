# GitHub Actions Shared Workflows

A centralized collection of reusable GitHub Actions workflows and composite actions designed to standardize CI/CD processes across multiple repositories.

The project demonstrates a modular, maintainable and version-controlled approach to CI/CD engineering, with a focus on automation, developer experience, security and self-hosted runner infrastructure.

## Objectives

- Reduce CI/CD configuration duplication across repositories.
- Provide standardized and configurable build, test and release processes.
- Separate pipeline orchestration from reusable execution logic.
- Support centralized maintenance and independent component versioning.
- Enable consistent security and quality controls.
- Support self-hosted and ephemeral runner infrastructure.
- Simplify onboarding of new projects.

---

## Architecture

The repository provides two levels of CI/CD abstraction:

| Component | Responsibility |
|---|---|
| Reusable workflows | Job orchestration, dependencies, runner selection and pipeline configuration |
| Composite actions | Reusable sequences of execution steps |
| Consumer workflows | Event triggers, project-specific configuration and workflow invocation |

```mermaid
flowchart TD
    A[Consumer Repository] --> B[Consumer Workflow]
    B --> C[Reusable Workflow]
    C --> D[Quality Job]
    C --> E[Test Job]
    D --> F[Build Job]
    E --> F
    D --> G[Python Setup Action]
    E --> G
    F --> G
    G --> H[Self-hosted Runner]
```

Consumer repositories define **when** workflows execute and provide project-specific configuration, while the centralized repository defines **how** CI/CD processes are implemented.

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       ├── python-ci.yaml
│       └── secrets-demo.yml
├── actions/
│   └── pyproject-setup/
│       └── action.yml
├── docs/
└── README.md
```

---

## Reusable Workflows

### Python CI

**Location:** `.github/workflows/python-ci.yaml`

A configurable CI workflow for Python projects using `uv` for dependency and environment management.

Features:

- Static code analysis with Ruff.
- Code formatting validation.
- Static type checking with mypy.
- Automated testing with pytest.
- Python package building.
- Build metadata generation.
- Artifact publishing.
- Configurable job execution.
- Self-hosted runner selection.

---

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `python-version` | string | `3.13` | Python version |
| `runner-group` | string | `devops-lab-runners` | Runner group |
| `runner-label` | string | `docker` | Required runner label |
| `run-quality-checks` | boolean | `true` | Enable code quality checks |
| `run-tests` | boolean | `true` | Enable automated tests |
| `build-package` | boolean | `true` | Enable package building |
| `artifact-retention-days` | number | `3` | Artifact retention period |

---

#### Outputs

| Output | Description |
|---|---|
| `build-id` | Unique build identifier generated from commit and workflow execution metadata |

---

#### Usage

Create a workflow in the consumer repository:

```yaml
name: Python CI

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    uses: ic-devops-lab/github-actions-shared-workflows/.github/workflows/python-ci.yaml@main
    with:
      python-version: "3.13"
      runner-group: devops-lab-runners
      runner-label: docker
      run-quality-checks: true
      run-tests: true
      build-package: true
      artifact-retention-days: 3
```

The example uses the development branch. Stable consumers should reference a versioned release or a specific

---
