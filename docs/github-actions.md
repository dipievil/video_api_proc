# GitHub Actions Workflows

CI runs on **GitHub-hosted `ubuntu-latest` runners** — no self-hosted runner registration is required. This works on a free GitHub account for public repositories (GitHub-hosted minutes are free for public repos; private repos have a monthly free allowance).

## Workflow: `ci.yml`

All jobs declare `permissions: contents: read`, job-level `timeout-minutes`, `persist-credentials: false` on checkout, and a workflow `concurrency` group that cancels superseded PR runs.

| Job | Trigger | Runner | What it does |
| --- | --- | --- | --- |
| `build` | All pushes and PRs to `main`/`develop` | `ubuntu-latest` | `dotnet restore` + `dotnet build --configuration Release`, uploads `build-output` (retention: 1 day) |
| `unit-tests` | PRs to `main`/`develop` (`needs: build`) | `ubuntu-latest` | Restores NuGet assets and runs `VideoProcessingApi.UnitTests` with `--no-build` using the build artifact; uploads TRX results (retention: 7 days) |
| `integration-tests` | PRs to `main`/`develop` (`needs: build`) | `ubuntu-latest` | Restores NuGet assets and runs `VideoProcessingApi.IntegrationTests` with `--no-build`; uploads TRX results (retention: 7 days) |

The build job runs once per push/PR; test jobs reuse its compiled output instead of rebuilding the solution three extra times.

## Integration Test Environment

`ubuntu-latest` includes Docker Engine and Docker Compose v2 (`docker compose`). The workflow does **not** start Compose manually: `DockerComposeFixture` manages the full lifecycle (`down --volumes`, creating test directories, `up -d --build`, and polling `http://localhost:5002/health` for up to 5 minutes, then `down --volumes` and directory cleanup on disposal). This avoids fixed `sleep` delays, Compose v1 dependency, and leftover volumes or test directories.

`docker-compose.test.yml` and `docker-compose.yml` reference `dockerfile: dockerfile` to match the tracked lowercase filename on case-sensitive Linux runners.

## Fork Pull Requests

Fork PRs run on ephemeral GitHub-hosted VMs with a read-only `GITHUB_TOKEN` and no repository secrets; checked-out contributor code cannot persistently compromise a host. No `self-hosted` runner is used, so the self-hosted fork-PR risk does not apply.

## Test Results and Monitoring

Download TRX artifacts (`unit-test-results`, `integration-test-results`) from the Actions tab of a workflow run; build outputs are kept for 1 day and test results for 7 days. Use the Actions tab to monitor build status on pushes and test results on PRs.
