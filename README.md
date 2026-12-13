# Ad Gateway — Build Metadata CI Pipeline

[![Build Info](https://img.shields.io/badge/GitHub%20Actions-Build%20Info-success?logo=githubactions&logoColor=white)](https://github.com/Pooriya1998/ad-gateway/actions)

An automated GitHub Actions pipeline that generates build metadata from GitHub runtime context on every push, applies environment-variable scoping across workflow, job, and step levels, and uploads the generated metadata as a downloadable artifact.

## Overview

In an ad-gateway service, identifying the exact build running in an environment is essential for troubleshooting and incident investigation.

This project addresses that requirement by automating the generation of a `build-info.json` file for every workflow execution.

Instead of manually maintaining build information, the pipeline collects metadata directly from GitHub Actions runtime variables, ensuring that every build is associated with its actual commit, branch, triggering event, actor, and workflow run number.

The workflow also demonstrates environment-variable precedence across three levels: workflow, job, and step.

> **Project scope:** This is a CI/CD learning project focused on build metadata generation and GitHub Actions. It models the Ad Gateway scenario; it does not implement the actual advertisement-processing backend or perform a real deployment.

## Key Features

- **Automated Workflow:** Runs on every push to any branch.
- **Dynamic Build Metadata:** Generates `build-info.json` using GitHub-provided runtime variables.
- **Commit Traceability:** Records the full commit SHA and its seven-character short SHA.
- **Branch Awareness:** Automatically identifies the branch associated with each workflow run.
- **Environment Variable Scoping:** Demonstrates workflow-, job-, and step-level `DEPLOY_ZONE` values.
- **Smoke Check:** Executes a lightweight check in the `thr-canary` zone.
- **Artifact Management:** Uploads `build-info.json` as a GitHub Actions artifact.
- **Build Notification:** Announces the workflow run number and inherited deployment zone.

## Pipeline Architecture

The workflow is defined in:

`.github/workflows/build-info.yml`

It runs on `ubuntu-latest` and consists of two independent jobs.

```text
                    Push Event
                        |
                        v
                 +-------------+
                 |  Workflow   |
                 |  DEPLOY_ZONE|
                 |    thr-1    |
                 +-------------+
                        |
                +-------+-------+
                |               |
                v               v
          +-----------+    +-----------+
          |  package  |    |  notify   |
          |           |    |           |
          |  thr-2    |    |  thr-1    |
          +-----------+    +-----------+
                |               |
        +-------+-------+       |
        |       |       |       v
        v       v       v   +-----------+
       Write  Smoke   Upload| Announce  |
       Build  Check  Artifact+-----------+
        Info  thr-canary    |
        |                   |
        v                   v
   build-info.json       Build Ready
        |
        v
   build-info Artifact
```

### 1. Package Job

The `package` job is responsible for generating and publishing build metadata.

It defines `DEPLOY_ZONE` at the job level with the value `thr-2` and contains three steps:

**Write build info**

Uses `jq` to generate a valid JSON file named `build-info.json` from GitHub runtime variables.

**Smoke check**

Overrides `DEPLOY_ZONE` at the step level with `thr-canary` and prints:

```text
Smoke check in zone thr-canary
```

**Upload build info**

Uploads the generated JSON file using `actions/upload-artifact@v7` with the artifact name `build-info`.

### 2. Notify Job

The `notify` job runs independently on `ubuntu-latest`.

It does not redefine `DEPLOY_ZONE`, so it inherits the workflow-level value `thr-1`.

Its `Announce` step prints a message using the current workflow run number:

```text
Build <run_number> is ready for zone thr-1
```

## Environment Variable Scoping

One of the main learning objectives of this project is understanding environment-variable precedence in GitHub Actions.

The workflow defines `DEPLOY_ZONE` at three different levels:

| Scope | Variable Value | Applied To |
|---|---|---|
| Workflow | `thr-1` | Entire workflow |
| Job | `thr-2` | `package` job |
| Step | `thr-canary` | `Smoke check` step |

The resulting behavior is:

- `package` uses `thr-2` when generating `build-info.json`.
- `Smoke check` uses its step-level override, `thr-canary`.
- `notify` inherits `thr-1` from the workflow level.

This demonstrates how environment variables are inherited and overridden at different workflow scopes.

## Build Metadata Structure

Each workflow execution generates a `build-info.json` file containing exactly seven fields.

| Field | Description | JSON Type |
|---|---|---|
| `sha` | Full commit SHA | String |
| `short_sha` | First seven characters of the commit SHA | String |
| `branch` | Branch name without the `refs/heads/` prefix | String |
| `event` | GitHub event that triggered the workflow | String |
| `actor` | GitHub username that triggered the workflow | String |
| `run_number` | Workflow run number | Number |
| `deploy_zone` | Deployment zone inherited by the package job | String |

The `run_number` field is passed to `jq` using `--argjson` to preserve its numeric JSON type rather than storing it as a string.

The generated file uses the `package` job's environment, so `deploy_zone` is set to `thr-2`.

The example template is available at:

[`docs/build-info.example.json`](docs/build-info.example.json)

## GitHub Actions Validation

The workflow was validated through two successful push scenarios.

| Run | Branch | Trigger | Result | Artifact |
|---|---|---|---|---|
| #1 | `main` | Push | Success | `build-info` |
| #2 | `hotfix/login-timeout` | Push | Success | `build-info` |

### Main Branch Execution

The first workflow execution was triggered by pushing the workflow implementation to `main`.

- Both jobs completed successfully.
- The `build-info.json` file was generated.
- The `build-info` artifact was uploaded successfully.
- The smoke-check and notification messages were produced with their expected zones.

[View Main Branch Workflow Run #1](https://github.com/Pooriya1998/ad-gateway/actions/runs/46159404346)

### Feature Branch Execution

A second execution was triggered after creating `hotfix/login-timeout` from `main` and making a small change to `README.md`.

- Both jobs completed successfully.
- A new `build-info.json` file was generated using the feature branch's own GitHub context.
- A separate `build-info` artifact was uploaded.

[View Feature Branch Workflow Run #2](https://github.com/Pooriya1998/ad-gateway/actions/runs/46160700377)

Each execution produces its own artifact containing metadata associated with that specific run.

## Project Structure

```text
ad-gateway/
│
├── .github/
│   └── workflows/
│       └── build-info.yml
│
├── docs/
│   └── build-info.example.json
│
├── .gitattributes
├── .gitignore
└── README.md
```

The `submission.txt` file is intentionally excluded from Git because it contains a personal access token required for the course submission process.

## Technologies Used

- **GitHub Actions** — Workflow orchestration and automation
- **YAML** — Workflow configuration
- **Bash** — Shell commands and runtime variable handling
- **jq** — JSON generation
- **Git & GitHub** — Version control, branches, and workflow triggers
- **GitHub Actions Artifacts** — Build metadata storage

## Learning Outcomes

This project provided practical experience with:

- GitHub Actions workflow design.
- GitHub runtime variables and execution context.
- Workflow, job, and step-level environment variables.
- Environment-variable inheritance and precedence.
- Dynamic JSON generation with `jq`.
- Correct handling of JSON string and numeric types.
- GitHub Actions artifact creation and upload.
- Multi-branch CI validation.
- Build traceability and metadata management.

## Author

**Pouria Rahimzadeh**

GitHub: [Pooriya1998](https://github.com/Pooriya1998)

Project Repository: [ad-gateway](https://github.com/Pooriya1998/ad-gateway)

Developed as part of the CI/CD course on [Quera](https://quera.org/).