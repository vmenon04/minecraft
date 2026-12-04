# Contributing and releases

## Making a change

`main` is protected. Every change goes through a pull request and needs the owner's approval as code owner.

Pull requests (which start from [a template](../.github/pull_request_template.md) with these rules) are squashed into one commit on `main`, titled with the pull request's title. That title must be a [conventional commit](https://www.conventionalcommits.org), because releases are made from these titles (see below). The `pr-title` check enforces it.

| Title | Means | Release |
| --- | --- | --- |
| `fix(mc-site): show offline servers in grey` | A fix to what a part ships | Patch (1.0.2 → 1.0.3) |
| `feat(aibot): answer in the player's language` | Something new in what a part ships | Minor (1.1.0 → 1.2.0) |
| `feat(rocket-lockett)!: move to Minecraft 27` | A change that breaks something (note the `!`) | Major (1.0.0 → 2.0.0) |
| `docs: ...`, `ci: ...`, `test: ...`, `chore: ...`, `refactor: ...` | Anything else | None |

The scope (`aibot`, `rocket-lockett`, `mc-site`, or `deps`) is optional. Which part gets released depends on the files the change touches, not on the scope.

If a merged title was wrong, edit the merged pull request's description and add the right message between `BEGIN_COMMIT_OVERRIDE` and `END_COMMIT_OVERRIDE` lines. release-please uses that from its next run.

Each part has its own CI workflow, which runs only when that part's files change:

| Workflow | Runs on changes to | Checks |
| --- | --- | --- |
| `aibot` | `aibot/` | The plugin builds |
| `rocket-lockett` | `servers/rocket-lockett/`, `aibot/` | The image builds, the server starts with a fresh world, every plugin loads, and the map answers |
| `mc-site` | `mc-site/` | The tests pass, and the image builds and answers `/api/status` |

Each workflow can also be run by hand from the Actions tab.

## Releasing

Each part is released on its own by [release-please](https://github.com/googleapis/release-please). After a `feat` or `fix` reaches `main`, it opens (or updates) a release pull request for each part that changed, such as `chore(main): release mc-site 1.0.3`. That pull request bumps the version in `.release-please-manifest.json` (and in `aibot/pom.xml` for AIBot) and adds the changes to the part's `CHANGELOG.md`. Nothing is released until it is merged.

Merging a release pull request tags `main` and creates the GitHub Release, then publishes:

| Tag | Publishes |
| --- | --- |
| `aibot-vX.Y.Z` | `AIBot-X.Y.Z.jar`, attached to the release |
| `rocket-lockett-vX.Y.Z` | `ghcr.io/vmenon04/rocket-lockett:X.Y.Z` |
| `mc-site-vX.Y.Z` | `ghcr.io/vmenon04/mc-site:X.Y.Z` |

The publishing jobs run only for a release and only after the checks pass. Building and testing never have permission to write. Once made, a release tag can't be moved or deleted (except by an admin).

The server image builds AIBot from source, but release-please assigns each commit to a part by the folder it touches. A change only under `aibot/` releases AIBot, not the server image. To ship it in the server, include a change under `servers/rocket-lockett/` too, or add a `Release-As: X.Y.Z` line to the end of a later commit's message that touches it.

A release doesn't change what's running. The deployment repository names the version for each server, and changing it there is what deploys.

## Dependencies

Renovate opens pull requests for the base images, Maven and Python dependencies, and GitHub Actions. Their titles are `fix(deps): ...`, so merging one leads to a release of that part, except GitHub Actions updates (`ci(deps): ...`), which don't. Plugin jars are pinned by URL in the server's Dockerfile, which Renovate can't follow, so check those by hand (see [the server image](rocket-lockett.md#changing-a-plugin-or-paper)).
