# CI

CI config is in `.github/workflows/playwright.yml`. The workflow is active.

## Why Docker

Cloudflare served security-verification pages instead of the application
when UI tests accessed practicesoftwaretesting.com from GitHub Actions.
CI therefore runs the application in Docker and accesses it through
localhost:4200, with the API available on localhost:8091.

Playwright runs directly on the GitHub runner.

## When It Runs

The workflow runs on:

- push to any branch
- pull request targeting `main` or `master`

## What It Does

1. Checks out this repository, sets up the latest Node.js LTS, and installs dependencies with `npm ci`.
2. Fetches the test application's pinned `PST_APP_REF` commit into the runner's temporary directory and selects Sprint 5. Laravel uses `APP_ENV=testing` to avoid email delivery during password recovery.
3. Builds and starts the Angular UI, Laravel API, Nginx, and MariaDB containers through Docker Compose.
4. Installs the API's Composer dependencies and prepares writable Laravel directories.
5. Waits for MariaDB, then runs `php artisan migrate:fresh --seed --force` against this run's test database.
6. Waits for HTTP availability at `http://localhost:4200` and `http://localhost:8091/status`.
7. Installs Playwright browsers and system dependencies.
8. Runs `npx playwright test` with `TEST_ENV=dev`; `getEnvironment()` selects headless mode because GitHub Actions supplies `CI=true`.
9. Generates an Allure HTML report when results exist, including when tests fail, and uploads the raw results and HTML report as artifacts.
10. Collects application logs and uploads the logs artifact.
11. Stops the Compose project and removes its volumes using a cleanup step with `always()`.
12. Deploys the report to GitHub Pages only after pushes to `main` or `master`.

## Artifact

The `allure-results` and `allure-report` artifacts are retained for 30 days. The first contains raw Allure result files and attachments; the second contains the generated HTML report. Both are uploaded for push and pull request runs when the report is available.

Push runs to `main` and `master` publish the generated report to GitHub Pages, including runs where tests fail after producing results. Pushes to other branches still generate and upload the Allure report artifact, but do not deploy it. Each deployment replaces the report at the Pages URL, so it shows the most recently deployed push to either allowed branch. Pull request runs keep their own HTML report as an Actions artifact but do not deploy it to Pages. Pushing to a branch with an open PR can trigger both the push and PR workflow runs.

For local report generation, install the Allure CLI and run `allure generate allure-results --clean -o allure-report`; see [Commands](./commands.md#reports). Set the Pages source to **GitHub Actions** in repository settings and allow the `github-pages` environment to deploy from `main` and/or `master`, matching the branch or branches you use.

The `docker-logs` artifact is also retained for 30 days. It contains container status, Docker Compose logs, and the Laravel log when available. Log collection and upload use `always()` so failed setup or tests can still be investigated. Logs are collected before container and volume cleanup.

Failed UI tests save screenshots when a page is available and retain traces, including on the first attempt with no retries. Failures before browser or page creation may have no browser artifacts. API-only tests do not produce browser screenshots.

Attachments are available in the generated Allure report. Changing recording settings affects future runs only.

## Environment Variables

The workflow defines job-level environment variables for the local Docker application. These process variables take precedence over the optional root `.env`, which is currently tracked by Git.

| Variable | Behavior |
| --- | --- |
| `TEST_ENV` | Set to `dev` so UI and API tests target the local Docker application. |
| `TEST_BROWSER` | Read from the GitHub Actions repository variable of the same name. Empty or whitespace-only uses all projects configured in `dev`. |
| `HEADLESS` | Controls local runs. A non-empty `CI` forces headless mode, including when `HEADLESS=false`. |
| `API_ADMIN_EMAIL`, `API_ADMIN_PASSWORD` | Public seed credentials for the isolated Docker database, used by API clients and test-user setup and cleanup. |
| `SPRINT` | Set to `sprint5`. |
| `PST_APP_REF` | Pins the upstream application's source commit. |
| `COMPOSE_PROJECT_NAME` | Unique for each workflow run and attempt; scopes containers, volumes, and cleanup. |

GitHub Actions supplies `CI=true`. The current workflow uses two workers and environment-defined retries. Browser selection does not remove the dedicated `api` project.

Set the repository variable `TEST_BROWSER` to `firefox` to select Firefox. Leave it unset or empty to use the default `dev` browser list: Chromium, WebKit, Mobile Chrome, and Mobile Safari.

The workflow explicitly supplies an empty process value when the repository variable is unset, so a root `.env` browser selection does not replace the CI default.

The framework's root `.env` is not required in CI because the workflow supplies the selected environment and local seed credentials. Private credentials for other environments should come from GitHub Actions secrets or another secrets manager. See [Environment Config](./environment-config.md#current-environment) and [Commands](./commands.md).
