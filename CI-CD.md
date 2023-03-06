## Tools

* Github Actions
* Docker
* Docker Hub

## Github Actions

Whenever a branch with a PR of base `main` or `main` itself is pushed to, the [CI/CD workflow](https://github.com/christianbookout/SENG-371-Project/blob/main/.github/workflows/ci.yml) will be run.

This trigger will result in both Flask and Node being built and tested. The testing environment using Cypress for Node and pytest for Flask are run, and any errors will result in a failing build. 

## Docker

Currently, the Docker environment is used for development, where both the Node and Flask servers are run in Docker containers. For instructions on how to use this, view [the Wiki page for the usage of Flask and Node](https://github.com/christianbookout/SENG-371-Project/wiki/Usage-of-Flask-and-Node).

## Aspirations

In the future, the Docker containers made to run Flask and Node will be built on a push to a branch named `deploy`, allowing for deploys to be made easily. This is how the website will be hosted. As well, Docker Hub will be used to store the containers. 

