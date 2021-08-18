### Releasing

Unlike our other repos, releases on this one don't happen automatically for every push to `main`. We eventually want to open-source this repo,  so I've set up something that'll make it possible to create release notes in the future.

In order to release a new version, run `yarn version --patch` locally, and then push the resulting commit and tag. A Github Actions workflow will then be triggered and a new release will go out on NPM