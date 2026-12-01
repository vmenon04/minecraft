# Contributing and releases

## Making a change

`main` is protected. Every change goes through a pull request and needs the owner's approval as code owner.

Each part has its own CI workflow, which runs only when that part's files change:

| Workflow | Runs on changes to | Checks |
| --- | --- | --- |
| `aibot` | `aibot/` | The plugin builds |
| `rocket-lockett` | `servers/rocket-lockett/`, `aibot/` | The image builds, the server starts with a fresh world, every plugin loads, and the map answers |
| `mc-site` | `mc-site/` | The tests pass, and the image builds and answers `/api/status` |

Each workflow can also be run by hand from the Actions tab.

## Releasing

Each part is released on its own, by a tag on `main`:

| Tag | Publishes |
| --- | --- |
| `aibot-vX.Y.Z` | `AIBot-X.Y.Z.jar` as a GitHub Release. The tag must match the version in `aibot/pom.xml`. |
| `rocket-lockett-vX.Y.Z` | `ghcr.io/vmenon04/rocket-lockett:X.Y.Z` and a GitHub Release |
| `mc-site-vX.Y.Z` | `ghcr.io/vmenon04/mc-site:X.Y.Z` and a GitHub Release |

Only admins can create or move release tags. The publishing jobs run only for tags and only after the checks pass. Building and testing never have permission to write. Release notes start from the same part's previous release.

A release doesn't change what's running. The deployment repository names the version for each server, and changing it there is what deploys.

## Dependencies

Renovate opens pull requests for the base images, Maven and Python dependencies, and GitHub Actions. Plugin jars are pinned by URL in the server's Dockerfile, which Renovate can't follow, so check those by hand (see [the server image](rocket-lockett.md#changing-a-plugin-or-paper)).
