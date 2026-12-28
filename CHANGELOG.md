# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Note:** created 2026-12-28 during an app audit and backfilled from
> `git log`; the repo had no CHANGELOG and no git tags before that date.
> The installer version comes from `APP_VERSION` in `build_installer.py`;
> the CI workflow (`.github/workflows/build-installer.yml`) builds and
> publishes a release whenever a `v*` tag is pushed.

## [Unreleased]

## [1.0.1]

### Fixed

- Hotkeys being swallowed in some contexts, and installer issues
  (commit `c451f4f`).

### Added

- Global hotkey control for Voicemeeter with visual on-screen notifications:
  volume up/down, mute toggle, auto-repeat while held, YAML-configurable
  hotkeys and channels, system-tray background operation.
- Windows installer (built by `build_installer.py`, published by CI on
  `v*` tags); F13–F24 hotkey support discovered and documented.
