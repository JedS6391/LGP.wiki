## Overview

The LGP project provides automated builds facilitated by [Travis CI](https://travis-ci.org). This means that binaries are automatically produced when changes are made and allows access to different versions of the source code as build artefacts.

This wiki article will provide some information about how the builds are structured and the different scenarios which will trigger a build. The article assumes that the reader is familiar with Git Flow model of managing branches (refer to [this](http://nvie.com/posts/a-successful-git-branching-model/) resource to learn more about Git Flow). 

## Automated Build Scenarios

Travis CI is configured to run a build whenever new changes are pushed to any branch on the remote (i.e. this GitHub repository). Builds will also be run when a pull request (PR) is created to merge changes between two branches. This ensures that:

1. Any new code added will be built in the build environment to ensure that changes that worked locally don't break anything.
2. Changes made to a branch are verified with a build before being merged into another branch.

Despite builds occurring in these two scenarios, there are also other conditions that will determine what happens during a build -- particularly with regards to deployment. This is broken down in the following sections on a per-branch basis:

### Master branch

The master branch will be built when new code is added just like every other branch. Because the project follows the Git Flow methodology, this should only occur when either a release branch or hot-fix branch is merged (via a PR).

However, when a commit on the master branch is tagged (e.g. for a new master version) -- a deployment script will run which performs the following:

- Runs a build
- Creates two build artefacts with the names `LGP-core-$version.jar` and `LGP-examples-$version.jar`, where `$version` refers to the current version in `build.gradle`.
- Deploys these artefacts to this projects [GitHub releases](https://github.com/JedS6391/LGP/releases).

Once the artefacts are deployed, a release note can be written and the release will have up-to-date binaries available for download. 

### Release branches

The process for release branches is very similar to that for the master branch, except that a release branch is any branch with a name matching the bash regular expression `^release.*$`.

When a tagged commit is created on a branch with a name matching `^release.*$`, Travis CI will perform the following:

- Runs a build
- Creates two build artefacts with the names `LGP-core-$tag_name-$now.jar` and `LGP-examples-$tag_name-$now.jar`, where `$tag_name` is the name given to the tag and `$now` is the build date (e.g. `2018-03-17`).

Similarly to builds for the master branch, these build artefacts will be deployed to the projects GitHub releases page, where a release note can be written for the release.

### Development branch

The `develop` branch is built when actions are performed on it (e.g. code is pushed, PR is merged), but these builds won't be deployed to any provider. Artefacts for the `develop` branch should either come from a feature branch build before being merged (see below), or a release branch build after a release is created.

### Feature branches

Builds for feature branches are similar to release branches, but the deployment provider is slightly different. Feature branches represent work that will eventually be merged into the `develop` branch and be released as part of a release branch. Travis CI will run a feature branch build when changes are made to a remote branch with a name matching the regular expression `^feature.*$`.

To deploy a feature branch build, it is not necessary to create a tagged commit on the feature branch -- it is enough just to push changes. When changes are pushed the following process will occur:

- Runs a build
- Creates two build artefacts with the names `LGP-core-$branch_name-$now.jar` and `LGP-examples-$branch_name-$now.jar`, where `$branch_name` is the name of the feature branch and `$now` is the build date (e.g. `2018-03-17`).
- Deploys the artefacts to Amazon S3 to the bucket `lgp-feature-builds`.

The build artefacts deployed to this bucket can be viewed [here](http://lgp-feature-builds.s3.amazonaws.com/?versions). Each artefact is versioned, so that subsequent builds don't overwrite the previous build. The latest build is indicated by the `IsLatest` flag in the response returned. If you want to download a specific version you will need to grab the version ID from the response too.

To download the artefact for a feature branch and a specific version, simply navigate to: 

```
http://lgp-feature-builds.s3.amazonaws.com/LGP-core-<feature_branch_name>-<date>.jar?versionId=<version_id>
```

If you just want to download the latest artefact for a feature branch, you can navigate to:

```
http://lgp-feature-builds.s3.amazonaws.com/LGP-core-<feature_branch_name>-<date>.jar
```

As this process is the most manual (as it should only be used by developers), there is a little bit of friction. Feel free to raise an issue or contact [me](mailto:jed.simson@gmail.com) if you are unable to access the builds for your feature branch.

*Note: In the future, it is planned to provide a nicer interface for viewing/downloading feature branch builds -- but for now using the S3 API manually is the only way.*