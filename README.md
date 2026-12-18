# Neighborhood website: instance template

An example template for an instance of
[neighborhood-website](https://github.com/markdwashburn/neighborhood-website): one
neighborhood's own copy of the site, with its content and settings. It doesn't contain
the app's code. It runs a pinned release of the app, with the app's own settings, and
the content in `content/`.

To start your neighborhood's site, create a repository from this template (see
[Start your neighborhood's repository](#start-your-neighborhoods-repository)).

This version runs neighborhood-website v0.3.0.

## Requirements

- Docker with Docker Compose, a version that can include a Compose file from a Git
  repository (tested with Compose v5.8.1).
- Internet access when the site is built: Docker fetches the app's code from GitHub and
  its base images from Docker Hub and Google's registry (gcr.io).

## Run it locally

From the project folder:

```sh
docker compose up -d --build
```

The site is at http://localhost:8080. It listens only on your own computer
(127.0.0.1), not on your network.

To see its log output:

```sh
docker compose logs
```

To stop it:

```sh
docker compose down
```

## Change the content

The pages are built from `content/`: `content.json`, plus the photo it names in an
`images/` folder. The app's README lists the fields and their limits:
[Use your own content](https://github.com/markdwashburn/neighborhood-website/blob/v0.3.0/README.md#use-your-own-content)
(for this version, v0.3.0).

## Check your content

To check the content without building the site:

```sh
docker compose build
docker compose run --rm --no-deps render -check
```

It prints `content OK` and the site name, or says what's wrong and where, such as
`content.json: events[2].start: must look like 2027-01-07T19:00` (lists count from 0).
CI runs the same check on every pull request.

## Start your neighborhood's repository

1. On this repository's GitHub page, select **Use this template** › **Create a new
   repository**. Make it private if its content includes material you can't share
   publicly, such as photos whose licenses don't allow it.
2. Turn on the same protections. Creating from a template copies the files, not the
   settings. Follow the app's
   [Set up a GitHub repository](https://github.com/markdwashburn/neighborhood-website/blob/v0.3.0/docs/github.md),
   skipping its first `gh repo create` line. Steps for a private repository aren't
   documented yet: some of these settings may not be available for private repositories
   on your GitHub plan.
3. Replace the content in `content/` with your own, and update this README.
4. Choose the terms for your content: replace `LICENSE` with your own, or remove it
   while the repository stays private.

## Move to a new app release

`compose.yaml` names the app release by its full commit hash, in its `include` line.
A tag could be moved to other code; a commit hash can't. Dependabot can't update it.

1. Find the commit of the new release, such as v0.4.0, with the GitHub CLI (`gh`):

   ```sh
   gh api repos/markdwashburn/neighborhood-website/git/ref/tags/v0.4.0 --jq .object.sha
   ```

2. Check that GitHub verified the commit's signature (prints `true`):

   ```sh
   gh api repos/markdwashburn/neighborhood-website/commits/COMMIT --jq .commit.verification.verified
   ```

3. In `compose.yaml`, replace the old hash with the new one, and the version in the
   comment above it. In this README, change the version in the intro and in the links
   to the app's docs.
4. Check your content with the new release (see
   [Check your content](#check-your-content)), and read the release's notes for changes
   to the content fields or to `compose.override.yaml`.
5. Open a pull request. Merge it once CI passes.

## Versions

This template's releases match the app's: template vX.Y.Z runs app vX.Y.Z. Its changes
are in `CHANGELOG.md`.

## Security

Both containers come from the app's own `compose.yaml` and code at the pinned commit,
so they get the app's security settings unchanged: non-root users, read-only file systems, no Linux capabilities,
memory and process limits, and no network access for the program that builds the
pages. See the app's README › Security defaults. The app's repository scans its images
for known vulnerabilities every week.

To report a security problem, see `SECURITY.md`.

## Contributing

See `CONTRIBUTING.md`.

## License

The files in this repository are under the BSD Zero Clause license (0BSD): you can use,
copy, change and share them for any purpose, with no conditions. See `LICENSE`.

Other material, under its own terms:

- `content/images/hero.jpg`: "A sidewalk lined with fallen leaves winds through a
  quiet neighborhood" by David Fallas, from the WordPress Photo Directory
  (https://wordpress.org/photos/photo/906a602983/), CC0: the directory's 1536-pixel
  download resized to 1024 pixels wide. Sample content; use your own neighborhood
  photo.
- The site's images are built from neighborhood-website (0BSD), on images under their
  own licenses (nginx, Go, distroless). If you publish a built image, include the
  notices the app's README › License lists.
- The GitHub workflow uses actions/checkout (MIT).
