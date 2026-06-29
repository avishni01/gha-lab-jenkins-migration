# Exercise 04: Deploy Approval

## What The Jenkinsfile Does

- Builds and tests the app.
- Deploys automatically to dev.
- Waits for manual approval.
- Uses a protected credential for prod deployment.

## What Needs To Be Migrated

Create a GitHub Actions deployment workflow with a dev job and a prod job protected by a GitHub environment.

## GitHub Actions Features To Use

- GitHub environments
- Environment protection rules
- Secrets
- Job dependencies with `needs`
- Separate dev and prod deployment jobs

## Mapping Table

| Jenkins concept | GitHub Actions equivalent | Notes |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

## TODO

- [ ] Map Jenkins `input` to a protected `prod` environment.
- [ ] Replace Jenkins credentials with GitHub Actions secrets.
- [ ] Keep dev deployment automatic.
- [ ] Add clear placeholder commands instead of real deployment commands.

