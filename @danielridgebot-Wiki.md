_Meet Daniel_. 

**Daniel Ridge** ([@danielridgebot](https://github.com/danielridgebot)) is a bot, and its repo [**check-ghpages-versions**](https://github.com/danielridgebot/check-ghpages-versions)'s current function for [hackforla/ops](https://github.com/hackforla/ops) is to automatically check the docker images created and used by Hack for LA. (For more details, see [__ghpages-docker__](https://github.com/hackforla/ghpages-docker)'s [README](https://github.com/hackforla/ghpages-docker#readme) & [wiki](https://github.com/hackforla/ghpages-docker/wiki)).

> `ghpages-docker` is designed to mimic the GitHub Pages environment on a local server, and is thus pegged to the dependency versions used by GitHub Pages. When those change, the `ghpages-docker` `Dockerfile` needs to be updated, and a new image built from it and pushed to Docker Hub. The workflows in this repo periodically check those dependencies and, when GitHub Pages upgrades to a new version, open an issue in the [hackforla/ops repo](https://github.com/hackforla/ops).

Within `check-ghpages-versions/.github/workflows/` ([link](https://github.com/danielridgebot/check-ghpages-versions/tree/main/.github/workflows)),
- `check-gh-pages-version.yml` contains instructions for detailed steps on how it's checking for the official GitHub Pages' current version of `github-pages gem`.
- `check-ruby-version.yml` contains instructions for detailed steps on how it's checking for the official GitHub Pages' current version of `Ruby`.

GitHub's dependency list with release versions: [https://pages.github.com/versions.json](https://pages.github.com/versions.json)