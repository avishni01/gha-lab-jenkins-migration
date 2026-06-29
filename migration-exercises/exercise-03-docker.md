# Exercise 03: Docker Build

## What The Jenkinsfile Does

- Runs Python tests.
- Builds a Docker image.
- Smoke-tests the image by importing the app.

## What Needs To Be Migrated

Create a GitHub Actions workflow that runs tests, builds the Docker image, and validates that the image starts or imports successfully.

## GitHub Actions Features To Use

- Docker CLI on GitHub-hosted runners
- Job dependencies with `needs`
- Image tags based on `${{ github.sha }}`
- Optional reusable Docker build workflow

## Mapping Table

| Jenkins concept | GitHub Actions equivalent | Notes |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

## TODO

- [ ] Decide whether tests and Docker build belong in one job or separate jobs.
- [ ] Replace Jenkins `BUILD_NUMBER` with a GitHub Actions value.
- [ ] Add a smoke test that does not require pushing to a registry.
- [ ] Note what would change when pushing to a registry later.

