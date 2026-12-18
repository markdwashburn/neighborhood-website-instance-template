# Contributing

Changes go through pull requests; `main` is protected.

1. Changes to the app itself (pages, checks, web server) belong in
   [neighborhood-website](https://github.com/markdwashburn/neighborhood-website). This
   repository holds only what each neighborhood's copy needs to run a release of it.
2. Run the content check before opening a pull request (README.md › Check your content).
   CI runs it again.
3. Add your change under "Unreleased" in `CHANGELOG.md`.
4. Use placeholders, not real names, places, addresses or accounts.
5. Report security problems privately (see `SECURITY.md`), not in an issue.
6. To release, after moving the pin to a new app release: rename "Unreleased" to that
   release's version and today's date (`## [X.Y.Z] - YYYY-MM-DD`), add an empty
   "Unreleased" above it, and update the links at the bottom of the file. Merging it
   tags the version and publishes the release.

By contributing, you agree that your contribution is under this project's license (0BSD,
see `LICENSE`).
