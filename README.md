# PipeIt July CI/CD Project

![CI/CD](https://github.com/SethGiddy/pipeit-july/actions/workflows/ci.yml/badge.svg)

## 1. Project Overview

PipeIt July is a Node.js application built using Express. It demonstrates how to implement an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions and Render.

The application provides:
- A home page displaying a greeting.
- A `/health` endpoint to check application availability.
- A `/version` endpoint to identify the deployed Git commit SHA.

The pipeline automatically tests code, checks code quality, generates coverage reports, packages the application and deploys successful changes to Render.

It also demonstrates how pull requests are checked without triggering production deployments and how failed tests prevent broken code from reaching production.

## 2. Tools and Technologies

- Node.js 22
- Express
- JavaScript
- Git and GitHub
- GitHub Actions
- Render
- npm
- ESLint
- Dependabot

## 3. Run Locally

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

## 4. Run Automated Tests

Run the automated test suite:

```bash
npm test
```

The tests check:
- The addition function.
- The `/health` endpoint.
- The `/version` endpoint.

### Code Coverage

Run:

```bash
npm run test:coverage
```

This uses Node.js built-in test coverage functionality to report how much application code is covered by automated tests.

### ESLint

Run:

```bash
npm run lint
```

ESLint checks the JavaScript code for issues such as undefined variables and unused variables.

## 5. CI/CD Pipeline

The workflow configuration is located at:

`.github/workflows/ci.yml`

### Workflow Triggers

The pipeline runs when:

- Code is pushed to the `main` branch.
- A pull request targets `main`.
- The workflow is manually triggered.

### Pipeline Jobs

**Job 1 — Test**

Runs automated tests using Node.js 20 and Node.js 22 through a matrix strategy.

Each Node.js version runs the test suite independently. Coverage reports are generated and uploaded as GitHub Actions artefacts.

**Job 2 — Lint**

Runs ESLint to check JavaScript code quality.

The lint job runs in parallel with the test job.

**Job 3 — Package**

Runs after both test and lint succeed.

It installs production dependencies, creates a ZIP package and uploads the package as a GitHub Actions artefact.

**Job 4 — Deploy and Verify**

Runs after the test, lint and package jobs succeed.

It triggers a Render deployment, verifies that the expected Git commit SHA is running at the live `/version` endpoint and performs live application smoke tests.

A deployment summary is also written to GitHub Actions, showing the application URL and deployed commit SHA.

### Job Dependencies

The `needs:` property controls the order in which dependent jobs execute.

- `package` needs `test` and `lint`.
- `deploy` needs `test`, `lint` and `package`.

Deployment is skipped for pull requests because the deploy job only permits non-pull-request events on `main`.

### Pipeline Diagram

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

## 6. Live Application

**Render Application URL:** https://pipeit-july-c9vm.onrender.com

### Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Displays the application greeting. |
| `/health` | Returns the application health status as JSON. |
| `/version` | Returns the deployed Git commit SHA. |

**Verified deployment commit SHA:**  93c6a267e5f9c1e02479b4f4c0fef91f3cd4ed04

The `/version` endpoint helps confirm that the application running on Render corresponds to the commit deployed by GitHub Actions.

## 7. Security

The Render deploy hook is stored as a GitHub Actions repository secret:

`RENDER_DEPLOY_HOOK_URL`

The public Render application URL is stored as a GitHub Actions variable:

`RENDER_SERVICE_URL`

The deploy hook is not stored in the application source code because it is a sensitive credential that can trigger deployments.

The workflow uses read-only repository permissions where possible.

### Branch Protection

A GitHub ruleset named `Protect main branch` is configured to protect the production branch.

Pull requests must pass the required automated checks before merging into `main`.

The required checks include:

- Test on Node.js 20.
- Test on Node.js 22.
- Lint JavaScript.

Force pushes and branch deletion are restricted by the ruleset.

## 8. Dependency Management — Dependabot

Dependabot is configured in:

`.github/dependabot.yml`

It checks npm dependencies and GitHub Actions weekly.

Dependabot can create pull requests to update outdated dependencies and workflow actions, helping keep the project secure and maintainable.

## 9. Troubleshooting Log

### Issue 1 — GitHub Actions Workflow Trigger Error

**Problem:** GitHub Actions initially reported that no event triggers were defined in the workflow.

**Investigation:** The workflow configuration used the YAML key `on`, which was being interpreted incorrectly.

**Resolution:** The key was quoted as `"on":` and the corrected workflow was pushed to GitHub.

### Issue 2 — Controlled Test Failure

**Problem:** During a controlled CI/CD experiment, the expected result of the `add()` test was deliberately changed from 5 to 99.

**Investigation:** The GitHub Actions test jobs failed on Node.js 20 and Node.js 22 because the actual result did not match the expected value.

**Impact:** The package and deployment jobs were blocked because they depended on successful test completion.

**Resolution:** The expected value was restored to 5. The corrected changes were pushed to the feature branch, the pull request checks passed, and the corrected pull request was merged into `main`, triggering a successful deployment.

## 10. Task Nine — End-to-End CI/CD Experiments

Three experiments were conducted to demonstrate the behaviour of the pipeline.

### Experiment A — Successful Release

A change was made to the application greeting and pushed to `main`.

GitHub Actions successfully ran the test, lint, package and deploy jobs.

The updated greeting was confirmed on the live Render application, and the deployed commit SHA was checked using `/version`.

### Experiment B — Pull Request Without Deployment

A feature branch was created and a pull request was opened against `main`.

The test and lint checks ran, followed by packaging. The production deploy job was skipped because the workflow does not deploy pull requests.

After the pull request was merged, the merge to `main` triggered a full deployment.

### Experiment C — Controlled Failure

The expected result in the addition test was deliberately changed from 5 to 99.

The test jobs failed, preventing packaging and deployment.

The expected result was restored to 5, the pull request checks passed, and the corrected changes were merged into `main`.

This demonstrated that the pipeline prevents a failing test from reaching production.

## 11. Reflection

### Why does each job do its own checkout instead of sharing files with the previous job?

Each GitHub Actions job runs on a separate, fresh runner. Files checked out in one job are therefore not automatically available to another job.

Each job performs its own checkout to access the repository files it needs.

When jobs need to share generated files, GitHub Actions artefacts can be uploaded and downloaded between jobs.

### What would I add to this pipeline next, and why?

I would consider adding automated security scanning and more comprehensive test coverage.

Security scanning would help identify vulnerable dependencies and potential security weaknesses before deployment.

More comprehensive tests would increase confidence that application changes do not introduce unexpected problems.

I would also continue improving the pipeline's monitoring and deployment verification to make production releases more reliable.

---

**Project Repository:** https://github.com/SethGiddy/pipeit-july