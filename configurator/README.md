# Home Assistant App: File editor

Browser-based file editor and workbench for the Home Assistant configuration.

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

![File editor in the Home Assistant Frontend][screenshot]

## About

This is a preview of the File editor built on [HA Workbench][workbench], a
rewrite of the editor formerly known as Configurator. It is meant for testing
and can be installed next to the official File editor.

## Features

- Editor with tabs, syntax highlighting, YAML linting, search and replace.
- File tree with upload, download, rename, move and delete.
- Search in all files and open files by name.
- Home Assistant's configuration check after saving, with errors shown at the
  reported file and line.
- Home Assistant panel to insert entities, actions and snippets, observe
  events, test templates and check, reload or restart Home Assistant.
- Terminal in the app container.
- Stage, commit, push and pull changes in Git repositories and view diffs.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[screenshot]: https://github.com/agners/app-configurator/raw/main/images/screenshot.png
[workbench]: https://github.com/agners/ha-workbench
