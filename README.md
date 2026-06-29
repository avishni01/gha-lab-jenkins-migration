# GHA Lab Jenkins Migration

This folder contains Jenkins pipeline examples and guided migration exercises.

## Suggested Order

1. `Jenkinsfile.simple`
2. `Jenkinsfile.with-parameters`
3. `Jenkinsfile.with-docker`
4. `Jenkinsfile.with-deploy-approval`

For each Jenkinsfile, open the matching exercise in `migration-exercises/` and fill in the mapping table before writing a GitHub Actions workflow.

## Migration Concepts

| Jenkins | GitHub Actions |
| --- | --- |
| Agent | Runner |
| Stage | Job or step group |
| Step | Step |
| Parameters | `workflow_dispatch` inputs |
| Credentials | Secrets or OIDC |
| Archive artifacts | `actions/upload-artifact` |
| Input approval | Environment protection rules |
| Shared library | Reusable workflow or composite action |

Keep migrations small at first. Preserve behavior, prove it with tests, then improve the workflow design.

