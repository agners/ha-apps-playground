# Home Assistant apps playground

Experimental Home Assistant apps for testing. These are not official Home
Assistant apps and they can break at any time.

## Installation

[![Add this app repository to your Home Assistant instance.][repository-badge]][repository-link]

Or add the repository manually: go to **Settings** > **Apps** > **Install
app**, open the menu at the top right, select **Repositories** and add:

```text
https://github.com/agners/ha-apps-playground
```

## Apps

- **File editor**: a preview of the File editor built on
  [HA Workbench](https://github.com/agners/ha-workbench). It can be installed
  next to the official File editor.
  Source: [agners/app-configurator](https://github.com/agners/app-configurator).

## How it works

Each app lives in its own source repository, which builds and publishes the
container image. This repository only holds the app information Home
Assistant needs to offer the app. The apps are listed in `.apps.yml`.

The Update workflow is started manually. It copies the app information from
the source repository and sets the version to the latest commit, after
checking that the image for that commit is published.

[repository-badge]: https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg
[repository-link]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fagners%2Fha-apps-playground
