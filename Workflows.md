Our repository support several workflows (for example, we use test workflow for unit testing in pull requests).

All workflow settings written in `.yml` files are stored in [.github/workflows](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows), which work on GitHub Actions.

#### _You should enable Actions in your repository settings in case if you want use workflows._

Here is list of all workflows in repository and some description about what they are and how you can use it:

## 1. [test.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/test.yml)
### Description:
This workflow used to provide unit testing for maps, code quality and other checks in pull requests or separate commits in repository.

### Installation steps:
Unlike other workflows, this one doesn't require additional setup steps and ready to work when you push changes to pull request in repository.

## 2. [make_changelogs.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/make_changelogs.yml)
### Description: 
This workflow used to create new `.yml` files with changelog entry from merged pull requests.

### Installation steps:


## 3. [changelog_generation.yml](https://github.com/NebulaSS13/Nebula/blob/dev/.github/workflows/changelog_generation.yml)
### Description: 
This workflow used to generate in-game changelog from `.yml` files from changelog folders.

### Installation steps:

