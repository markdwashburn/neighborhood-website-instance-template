# Changelog

Notable changes to this template. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Each release has the same
number as the neighborhood-website release it runs.

## [Unreleased]

### Changed

- The site runs the app's own `compose.yaml` at the pinned release, so its container
  settings always match that release. The release is pinned in one place, and
  `compose.override.yaml` points the app at this repository's `content/`.

## [0.3.0] - 2026-12-17

### Added

- First release: runs neighborhood-website v0.3.0 with placeholder content, built from
  the app's code at that release's commit. CI checks the content and that the site is
  served, on every pull request.

[unreleased]: https://github.com/markdwashburn/neighborhood-website-instance-template/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/markdwashburn/neighborhood-website-instance-template/releases/tag/v0.3.0
