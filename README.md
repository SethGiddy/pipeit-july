# PipeIt July CI/CD Project

![CI/CD](https://github.com/SethGiddy/pipeit-july/actions/workflows/ci.yml/badge.svg)

## 1. Project overview

PipeIt July is a simple Node.js application built using Express.

The application provides:
- A home page displaying a greeting.
- A `/health` endpoint to check application availability.
- A `/version` endpoint to identify the deployed Git commit SHA.

The project demonstrates how to build an automated CI/CD pipeline using GitHub Actions and Render.

The pipeline automatically tests code, checks code quality, generates coverage reports, packages the application and deploys successful changes to Render.

It also demonstrates how pull requests can be checked without triggering production deployment and how failed tests can block a release.

## 2. Tools and technologies

- Node.js 22
- Express
- JavaScript
- Git and GitHub
- GitHub Actions
- Render
- npm
- ESLint
- Dependabot

## 3. Run locally

Clone the repository:

```bash
git clone https://github.com/SethGiddy/pipeit-july.git
cd pipeit-july
```

Install dependencies:

```bash
npm ci
```

Start the application:

```bash
npm start
```

The application runs locally at:

`http://localhost:3000`

## 4. Run automated tests

Run the test suite:

```bash
npm test
```

The tests check:
- The addition function.
- The `/health` endpoint.
- The `/version` endpoint.

### Run code coverage

```bash
npm run test:coverage
```

This uses Node.js's built-in test coverage functionality to report how much application code is covered by the automated tests.

### Run ESLint

```bash
npm run lint
```

ESLint checks the JavaScript code for issues such as undefined variables and unused variables.

## 5. CI/CD pipeline

The pipeline is implemented in:

`.github/workflows/ci.yml`

### Workflow triggers

The workflow runs when:
- Code is pushed to the `main` branch.
- A pull request targets `main`.
- The workflow is manually triggered.

### Pipeline jobs

**Job 1 — Test**

Runs the automated tests using Node.js 20 and Node.js 22 through a matrix strategy.

Each version runs independently. Coverage reports are generated and uploaded as GitHub Actions artefacts.

**Job 2 — Lint**

Runs ESLint to check JavaScript code quality.

The lint job runs in parallel with the test job.

**Job 3 — Package**

Runs after both test and lint succeed.

It installs production dependencies, creates a ZIP package and uploads the package as a GitHub Actions artefact.

**Job 4 — Deploy and verify**

Runs after the test, lint and package jobs succeed.

It triggers a Render deployment, verifies that the expected Git commit SHA is running at the live `/version` endpoint and performs live application smoke tests.

A deployment summary is also written to the GitHub Actions run summary, showing the application URL and deployed commit SHA.

### Job dependencies

The `needs:` property controls the order in which dependent jobs execute.

- `package` needs `test` and `lint`.
- `deploy` needs `test`, `lint` and `package`.

Deployment is skipped for pull requests because the deploy job has a condition that permits deployment only for non-pull-request events on `main`.

### Pipeline diagram

```text
       Push to main / Pull Request
                    |
          ---------------------
          |                   |
        TEST                 LINT
      Node 20/22           ESLint
          |                   |
          ---------+----------
                   |
                   v
                PACKAGE
                   |
                   v
                 DEPLOY
              (main only)
                   |
                   v
            Render deployment
                   |
                   v
          Verify SHA and health
                   |
                   v
          Deployment summary
```

## 6. Live application

**Render application URL:** https://pipeit-july-c9vm.onrender.com

Application endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Displays the application greeting. |
| `/health` | Returns the application health status. |
| `/version` | Returns the deployed Git commit SHA. |

**Successful deployment commit SHA:** sha256:1be21162108aceb180b6fccf4bfb29499354c4698f34073ab9eecf568cc2942f

The `/version` endpoint helps confirm that the application running on Render corresponds to the commit deployed by GitHub Actions.

## 7. Security

The Render deploy hook is stored as a GitHub Actions repository secret:

`RENDER_DEPLOY_HOOK_URL`

The public Render application URL is stored as a GitHub Actions variable:

`RENDER_SERVICE_URL`

The deployment hook is not stored in the application source code because it is a sensitive credential that can trigger deployments.

The workflow uses read-only repository permissions where possible.

Sensitive credentials, passwords and API keys must never be committed to the repository.

## 8. Dependency management

Dependabot is configured in:

`.github/dependabot.yml`

It checks npm dependencies and GitHub Actions weekly.

Dependabot can create pull requests to update outdated dependencies and workflow actions, helping keep the project secure and maintainable.

## 9. Troubleshooting log

### Issue 1 — GitHub Actions workflow trigger error

**Problem:** GitHub Actions initially reported that no event triggers were defined in the workflow.

**Investigation:** The workflow configuration used the YAML key `on`, which was being interpreted incorrectly.

**Resolution:** The key was quoted as `"on":` and the corrected workflow was pushed to GitHub.

### Issue 2 — [Add your actual controlled test failure]

**Problem:** [Describe the incorrect expected value in the add() test.]

**Investigation:** [Explain how the failed test was identified in GitHub Actions.]

**Resolution:** [Explain how the expected value was restored to 5 and the workflow passed again.]

## 10. Reflection

### Why does each job do its own checkout instead of sharing files with the previous job?

Each GitHub Actions job runs on a separate, fresh runner. Files checked out in one job are therefore not automatically available to another job.

Each job performs its own checkout to access the repository files it needs.

When jobs need to share generated files, GitHub Actions artefacts can be uploaded and downloaded between jobs.

### What would I add to this pipeline next, and why?

I would consider adding automated security scanning and more comprehensive test coverage.

Security scanning would help identify vulnerable dependencies and potential security weaknesses before deployment.

More comprehensive tests would increase confidence that application changes do not introduce unexpected problems.

I would also continue improving branch protection so that changes cannot be merged into the production branch without passing the required checks.