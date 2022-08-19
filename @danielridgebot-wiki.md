# Intro & Purpose

_Meet Daniel_. 

**Daniel Ridge** ([@danielridgebot](https://github.com/danielridgebot)) is a bot, and its repo [**check-ghpages-versions**](https://github.com/danielridgebot/check-ghpages-versions)'s current function for [hackforla/ops](https://github.com/hackforla/ops) is to automatically check the dependencies for the docker images created and used by Hack for LA. (For more details, see [__ghpages-docker__](https://github.com/hackforla/ghpages-docker)'s [README](https://github.com/hackforla/ghpages-docker#readme) & [wiki](https://github.com/hackforla/ghpages-docker/wiki)).

> `ghpages-docker` is designed to mimic the GitHub Pages environment on a local server, and is thus pegged to the dependency versions used by GitHub Pages. When those change, the `ghpages-docker` `Dockerfile` needs to be updated, and a new image built from it and pushed to Docker Hub. The workflows in this repo periodically check those dependencies and, when GitHub Pages upgrades to a new version, open an issue in the [hackforla/ops repo](https://github.com/hackforla/ops).

> Specifically, there are two dependencies that need to be checked: **Ruby** and the `github-pages` **Ruby gem***. There is one workflow for each, entitled check-ghpages-version.yml and check-ruby-version.yml, respectively. The code for both is nearly identical...

*A gem for Ruby is a package that provides a standard format for distributing Ruby programs and libraries. (References: [RubyGems Wiki](https://en.wikipedia.org/wiki/RubyGems), [What is a gem?](https://guides.rubygems.org/what-is-a-gem/))

# Behavior

In Daniel's `check-ghpages-versions/.github/workflows/` ([repo subdirectory link](https://github.com/danielridgebot/check-ghpages-versions/tree/main/.github/workflows)),
- `check-gh-pages-version.yml`
  - _workflow runs every day at 1200 UTC_ 
  - reads the official GitHub Pages' current version** of `github-pages` gem
  - reads the version number currently being used by `ghpages-docker`, stored in `release versions/github-pages-gem.txt`
  - compares the 2 version numbers:
    - if there is a change, the workflow opens an issue in `hackforla/ops` notifying the Ops team that an update is required. 
    - writes the new version number to `github-pages-gem.txt` and commits the change.**

- `check-ruby-version.yml`
  - _workflow is triggered to run upon the completion of `check-gh-pages-version` workflow_
  - reads the official GitHub Pages' current version** of `Ruby`
  - reads the version number currently being used by `ghpages-docker`, stored in `release versions/ruby.txt`
    - if there is a change, the workflow opens an issue in `hackforla/ops` notifying the Ops team that an update is required. 
    - writes the new version number to `ruby.txt` and commits the change.***

**GitHub's dependency list with release versions: [https://pages.github.com/versions.json](https://pages.github.com/versions.json)

***Note that this means that by the time an issue is opened, the version number in the relevant text file already reflects the new version used by GitHub Pages, not the version currently used in ghpages-docker.

# Steps to Resolve Issues

Follow the steps here to resolve issues opened by Daniel. 

More at https://github.com/hackforla/ghpages-docker#if-you-are-a-member-of-the-hack-for-la-organization (i.e. if you are NOT a member of Hack for LA...)

> If you are a member of the Hack for LA organization:
This repo uses a GitHub Action to build and push the Docker image to the [hackforlaops/ghpages](https://hub.docker.com/r/hackforlaops/ghpages/tags) repo on Docker Hub. The newly-built image will replace the previous version, and appear with the tag latest. The build-and-push action can be triggered in one of two ways:

> 1. Automatically, whenever a new commit is pushed that changes the Dockerfile, .dockerignore file, .gitignore file, or anything in the /copy directory. (Commits to any other files will not trigger a new build.) This means that a new image will be built automatically any time the Dockerfile is updated to match a new version of Ruby or Jekyll being used by GitHub Pages.
Manually, by navigating to the Actions tab in the menu bar at the top of the repo, clicking on the Publish Docker Image workflow in the list of workflows on the left, and then clicking the Run Workflow button on the right. This will build and push a new image whether any changes have been made or not.

> 2. Manually, by navigating to the Actions tab in the menu bar at the top of the repo, clicking on the Publish Docker Image workflow in the list of workflows on the left, and then clicking the Run Workflow button on the right. This will build and push a new image whether any changes have been made or not.