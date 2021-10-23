## Overview

The LGP project uses [GitHub Actions](https://github.com/features/actions) for its continuous integration workflows. 

The workflows will ensure that the project builds and that all tests succeed. This is used as a check for any changes made to the project.

## Workflows

There are two workflows that the project will use - *CI* and *Release*.

The *CI* workflow is configured to run whenever changes are pushed to any branch other than `master`. This ensures that:

1. Any new code added will be built in the build environment to ensure that changes that worked locally don't break anything
2. All automated tests past with the latest changes
3. Test coverage has not decreased

The *Release* workflow is nearly identical to the *CI* workflow. The only exception being that it will only be triggered when changes are pushed to the `master` branch.