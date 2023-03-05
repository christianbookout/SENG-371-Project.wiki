The CI/CD pipeline works through Github Actions.

## On Push/PR

Whenever a branch with a PR of base `main` or `main` itself is pushed to, the [CI/CD workflow](https://github.com/christianbookout/SENG-371-Project/blob/main/.github/workflows/ci.yml) will be run.

This trigger will result in both Flask and Node being built and tested. The testing environment using Cypress for Node and pytest for Flask are run, and any errors will result in a failing build. 