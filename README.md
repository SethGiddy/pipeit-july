# PipeIt July CI/CD Project

![CI/CD](https://github.com/SethGiddy/pipeit-july/actions/workflows/ci.yml/badge.svg)

## Project overview

This project is a simple Node.js application built with Express. It provides a home page, a health-check endpoint and a version endpoint.

The project demonstrates a CI/CD pipeline using GitHub Actions and Render. The pipeline automatically tests code changes, packages the application and deploys successful changes to Render.

It also demonstrates how pull requests are checked without deploying and how failing tests prevent broken code from reaching production.

## Tools used

- Node.js 22
- Express
- Git and GitHub
- GitHub Actions
- Render
- npm

## Run locally

Clone the repository and install dependencies:

```bash
npm ci
```

Start the application:

```bash
npm start
```

The application runs locally at `http://localhost:3000`.

## Run tests

Run the automated tests:

```bash
npm test
```

The tests check the addition function, the health endpoint and the version endpoint.

## CI/CD pipeline

The GitHub Actions workflow is triggered by:

- A push to the `main` branch.
- A pull request targeting `main`.
- A manual workflow run.

### Pipeline jobs

1. **Test:** Checks out the repository, installs Node.js 22 and dependencies, and runs the automated tests.
2. **Package:** Runs only after the test job succeeds. It installs production dependencies, creates a ZIP package and uploads it as a GitHub Actions artefact.
3. **Deploy and verify:** Runs after the test and package jobs succeed. It triggers a Render deployment and checks that the deployed commit SHA matches the expected GitHub commit.

The `needs:` property controls job dependencies. The package job needs the test job, while the deploy job needs both test and package to succeed.

Deployment is skipped for pull requests because the deploy job has a condition that only permits deployment from non-pull-request events on `main`.

### Pipeline flow

```text
Push to main / Pull Request
             |
             v
        TEST JOB
             |
       Tests pass?
             |
             v
       PACKAGE JOB
             |
      Package created
             |
             v
      DEPLOY JOB
      (main pushes only)
             |
             v
      Render deployment
             |
             v
      Verify live version
```

## Live application

**Render URL:** [https://pipeit-july-c9vm.onrender.com]

- `/` — Displays the application greeting.
- `/health` — Returns the application health status as JSON.
- `/version` — Returns the deployed Git commit SHA, or `local` when running locally.

**Successful deployment commit SHA:** [418e3b7f36b6d4cce85f29488b5077737b6449af]

## Security

The Render deploy hook is stored as a GitHub Actions repository secret named `RENDER_DEPLOY_HOOK_URL`.

The public Render service URL is stored as a GitHub Actions variable named `RENDER_SERVICE_URL`.

The deploy hook is not stored in the source code because it contains a sensitive deployment credential. This prevents unauthorised access to the deployment process.

The workflow also uses read-only repository permissions where possible.

## Troubleshooting log

Record actual problems encountered during development and testing.

| Issue | How it was identified | Resolution |
|---|---|---|
| GitHub Actions initially did not recognise the workflow triggers. | The workflow run reported that no event triggers were defined in `on`. | Quoted the YAML key as `"on":` and pushed the corrected workflow. |
| [ADD YOUR CONTROLLED FAILURE RESULT] | [Describe the failed test and the GitHub Actions result.] | [Explain how you restored the expected test value to 5 and verified the workflow.] |

## Reflection

**Why does each job do its own checkout instead of sharing files with the previous job?**

Each GitHub Actions job runs on a separate, fresh runner. Therefore, the files checked out in one job are not automatically available to another job. Each job performs its own checkout to access the repository files it needs. Where jobs need to share generated files, artefacts can be uploaded and downloaded between jobs.

**What would I add to this pipeline next, and why?**

I would add automated code linting and code coverage reporting. Linting would help identify coding errors and maintain consistent code quality, while code coverage would show how much of the application is tested. These improvements would make the pipeline more reliable and help identify problems earlier.