# Exercise 02: Parameters

## What The Jenkinsfile Does

- Lets the user choose `APP_ENV`.
- Lets the user decide whether linting should run.
- Runs tests with the selected environment.

## What Needs To Be Migrated

Create a manually triggered GitHub Actions workflow with inputs for environment and lint behavior.

## GitHub Actions Features To Use

- `workflow_dispatch`
- Typed inputs
- Job or step-level `if`
- Environment variables

## Mapping Table

| Jenkins concept | GitHub Actions equivalent | Notes |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

## TODO

- [ ] Convert Jenkins parameters into `workflow_dispatch` inputs.
- [ ] Use the boolean input to control the lint step.
- [ ] Pass the selected app environment to tests.
- [ ] Add comments explaining the input choices.

