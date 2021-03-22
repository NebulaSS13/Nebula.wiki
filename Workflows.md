The repository contains several workflows used to automate some specific tasks either by event (push) or on a schedule. For example, we use a test workflow for unit testing, which runs whenever a pull request is opened or updated.

All workflow settings are written in `.yml` files, and are are stored in [.github/workflows](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows), which is a location used by Github to load and configure actions on the repository.

#### _You must enable Actions in your repository settings if you wish workflows to run._

## Enabling Actions
- Log in as a repository administrator.
- Navigate to `Settings` > `Actions` and tick `Allow all actions`.
- Navigate to `Settings` > `Branches` > `Branch protection rules` and select `Add rule`.
- Under `Branch name pattern`, enter `dev` or the name of your active branch.
- Under `Protect matching branches`, tick `Require status checks to pass before merging`.
- Under `Status checks found for this repository` tick `Code` and all checks beginning with `Maps`.
- Save changes.

Here is list of the workflows in the repository at time of writing, along with a description of their function and some instructions on how to configure them.
## 1. [test.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/test.yml)
### Description:
This workflow runs on pull requests (opened or updated) and conducts CI and unit testing for each configure map. If enabled, this workflow _must_ pass for a PR to be mergable without admin overrides.

### Installation steps:
This one doesn't require specific setup and should work as soon as workflows are enabled on the repository.

## 2. [make_changelogs.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/make_changelogs.yml)
### Description: 
This workflow creates a new `.yml` file in `html/changelogs` based on the body of a merged pull request. Refer to [the pull request template](https://github.com/NebulaSS13/Nebula/blob/dev/.github/PULL_REQUEST_TEMPLATE.md) for specific syntax.

### Installation steps:


## 3. [changelog_generation.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/changelog_generation.yml)
### Description: 
This workflow runs on a schedule, currently set to once a day, and will compile all `.yml` files in `html/changelogs` into a single HTML document that is shown to players when joining the server.

### Installation steps:

