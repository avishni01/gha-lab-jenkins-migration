# Exercise 01: Simple Build And Test

## What The Jenkinsfile Does

- Checks out source code.
- Installs Python development dependencies.
- Runs the pytest suite.
- Archives test output if it exists.

## What Needs To Be Migrated

Create a GitHub Actions workflow that runs on push and pull request, installs Python, runs tests, and uploads optional test output.

## GitHub Actions Features To Use

- `on: push`
- `on: pull_request`
- `actions/checkout`
- `actions/setup-python`
- `actions/upload-artifact`

## Mapping Table

| Jenkins concept | GitHub Actions equivalent | Notes |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

## TODO

- [ ] Identify each Jenkins stage.
- [ ] Decide whether each stage should become a job or a step.
- [ ] Write the first GitHub Actions workflow.
- [ ] Run it and compare the output to Jenkins behavior.

