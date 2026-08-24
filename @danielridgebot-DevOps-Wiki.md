# @danielridgebot

## Overview

_Meet Daniel_. 

**Daniel Ridge** ([@danielridgebot](https://github.com/danielridgebot)) is a bot, and its repo [**check-ghpages-versions**](https://github.com/hackforla/check-ghpages-versions)' current function for [hackforla/devops](https://github.com/hackforla/devops) is to automatically check the dependencies for the Docker image created from [__ghpages-docker__](https://github.com/hackforla/ghpages-docker) and used by Hack for LA. (For more details, see __ghpages-docker__'s [README](https://github.com/hackforla/ghpages-docker#readme) & [wiki](https://github.com/hackforla/ghpages-docker/wiki)).

### Problem Being Solved

> `ghpages-docker` is designed to mimic the GitHub Pages environment on a local server, and is thus pegged to the dependency versions used by GitHub Pages. When those change, the `ghpages-docker` `Dockerfile` needs to be updated, and a new image built from it and pushed to Docker Hub. 

@danielridgebot's workflows in repo `check-ghpages-versions` periodically 
- check those dependencies and, 
- when GitHub Pages upgrades to a new version, open an issue in the [hackforla/devops](https://github.com/hackforla/devops) repo.

> Specifically, there are two dependencies that need to be checked: **Ruby** and the `github-pages` **Ruby gem***. There is one workflow for each, entitled check-ghpages-version.yml and check-ruby-version.yml, respectively. The code for both is nearly identical...

*A gem for Ruby is a package that provides a standard format for distributing Ruby programs and libraries. (References: [RubyGems Wiki](https://en.wikipedia.org/wiki/RubyGems), [What is a gem?](https://guides.rubygems.org/what-is-a-gem/))

### Value Created from Solution

Having a bot @danielridgebot 
- automates the process of checking the dependencies (1) Ruby and (2) the github-pages Ruby gem and saves manual labor from engineers
- ensures the [`ghpages-docker`](https://github.com/hackforla/ghpages-docker) are up-to-date (in regards to the above 2 dependencies).

### Solution (simplified explanation):

In Daniel's `check-ghpages-versions/.github/workflows/` <a href="https://github.com/hackforla/check-ghpages-versions/tree/main/.github/workflows" target="_blank">repo subdirectory link</a>,
- `check-gh-pages-version.yml`
  - _workflow runs every day at 1200 UTC_ 
  - reads the official GitHub Pages' current version** of `github-pages` gem
  - reads the version number currently being used by `ghpages-docker`, stored in `release versions/github-pages-gem.txt`
  - compares the 2 version numbers:
    - if there is a change, the workflow opens an issue in `hackforla/devops` notifying the DevOps team that an update is required. 
    - writes the new version number to `github-pages-gem.txt` and commits the change.***

- `check-ruby-version.yml`
  - _workflow runs every day at 1215 UTC, on its own schedule and independently of `check-gh-pages-version`_
  - reads the official GitHub Pages' current version** of `Ruby`
  - reads the version number currently being used by `ghpages-docker`, stored in `release versions/ruby.txt`
    - if there is a change, the workflow opens an issue in `hackforla/devops` notifying the DevOps team that an update is required. 
    - writes the new version number to `ruby.txt` and commits the change.***

- `keepalive.yml`
  - _workflow runs every Monday at 0330 UTC_
  - makes an empty commit if the repo has had no commits for more than 50 days
  - exists because GitHub automatically disables scheduled workflows after 60 days with no repository activity. That is what silently stopped both checks above between 2026-01-07 and 2026-08-24.

**GitHub's dependency list with release versions: [https://pages.github.com/versions.json](https://pages.github.com/versions.json)

***Note that this means that by the time an issue is opened, the version number in the relevant text file already reflects the new version used by GitHub Pages, not the version currently used in ghpages-docker.

### Stakeholders
- the <a href="https://github.com/hackforla/website" target="_blank">Websites</a> team that uses the <a href="https://github.com/hackforla/ghpages-docker" target="_blank">`ghpages-docker`</a>.

### Contributing
If you are interested in contributing, please reach out to <a href="https://github.com/ericvennemeyer" target="_blank">@ericvennemeyer</a> and/or @hackforla's <a href="https://github.com/hackforla/devops" target="_blank">Ops</a> or <a href="https://github.com/hackforla/website" target="_blank">Website</a> project manager. Thank you for being interested in improving the package!

## Technical Details

### Installation

### Current State

### Future Development

### Anticipated technical outcomes

### Resources/Instructions
- <a href="https://github.com/danielridgebot" target="_blank">@danielridgebot</a>
- <a href="https://github.com/hackforla/check-ghpages-versions" target="_blank">`check-ghpages-versions`</a>
- <a href="https://github.com/hackforla/ghpages-docker" target="_blank">`ghpages-docker`</a>
- <a href="https://github.com/hackforla/ghpages-docker#readme" target="_blank">`ghpages-docker`'s README</a>
- <a href="https://github.com/hackforla/ghpages-docker/wiki" target="_blank">`ghpages-docker`'s Wiki</a>
- Follow the steps here, [How do you update ghpages-docker](https://github.com/hackforla/ghpages-docker/wiki#how-do-you-update-ghpages-docker), for more details on to resolve issues opened by Daniel. 

### Language
YAML

### Platform
Docker

### Automation triggers
[See above](https://github.com/hackforla/devops/wiki/@danielridgebot-DevOps-Wiki#solution-simplified-explanation)

### Input required
No input is required, although the issues created by Daniel (Output) is currently expected to be closed manually by a human. Follow the steps here, [How do you update ghpages-docker](https://github.com/hackforla/ghpages-docker/wiki#how-do-you-update-ghpages-docker), for more details on to resolve issues opened by Daniel. 

### Output
The workflow opens an issue in `hackforla/devops` notifying the DevOps team that an update of either `github-pages-gem` or `Ruby` is required.

## API

### Documentation
- <a href="https://docs.github.com/en/actions/using-workflows/about-workflows" target="_blank">GitHub Actions</a>
- <a href="https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#about-yaml-syntax-for-workflows" target="_blank">Workflow</a>
- [All the issue opened by DanielRidgeBot](https://github.com/hackforla/devops/issues?q=is%3Aissue+author%3Adanielridgebot)

### What's next
- consider moving the workflows off `secrets.DR_PAT`, a personal access token that has to be rotated before it expires, and onto the org's GitHub App credentials
- [Feature request: upgrade to operation of bot, more instructions in the issues it creates](https://github.com/hackforla/devops/issues/52)
- Update this wiki