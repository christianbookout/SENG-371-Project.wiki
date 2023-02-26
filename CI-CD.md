The CI/CD pipeline works through Github Actions.

## On Push/PR

Whenever a branch with a PR of base `main` or `main` itself is pushed to, the [CI/CD workflow](TODO Link) will be run.

This trigger will result in both Flask and Node being built and tested.

### Flask

(TODO explain Docker and everything once that's built, as well as how the build process works) 

### Node

(TODO explain Selenium testing or whatever else we use, as well as how the build process works)