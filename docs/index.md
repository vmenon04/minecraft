---
description: Rocket Lockett, a Paper Minecraft server built as one pinned image, with its AI chat plugin and status site.
---

# minecraft

This repository holds my Minecraft servers and everything that goes with them: the Rocket Lockett server, a chat plugin that answers players' questions, and [mc.vasumenon.com](https://mc.vasumenon.com), which shows whether the servers are up. The servers run on flatboy, an old ThinkPad at home.

The rest of the documentation covers each part: the [README](../README.md) for a short overview, the [Rocket Lockett server image](rocket-lockett.md), [AIBot](aibot.md), [mc-site](mc-site.md), and [contributing and releases](contributing.md).

## Playing on Rocket Lockett

- **Address:** Java Edition 26.3 at `mc.vasumenon.com`. Bedrock Edition at `bedrock.vasumenon.com`, port 19132. Bedrock players appear with a `.` before their name.
- **Whitelist:** only listed players can join. Ask me to add you.
- **Map:** a live 3D map of the world at [mc.vasumenon.com/map](https://mc.vasumenon.com/map/), drawn by BlueMap.
- **Voice chat (Java only):** proximity voice chat through Simple Voice Chat. It is optional: install the Simple Voice Chat mod in your own game to hear and talk to players near you.
- **Ask a question:** type `/ai <question>` in chat, such as `/ai how do I find ancient debris`. The answer comes back in chat once the answering service replies.
- **Everyday commands:** EssentialsX provides the usual server commands.

## How the server is built

The whole server is one container image, built from this repository:

1. **Everything is pinned.** The image fixes the Paper version and build, and every plugin jar by its download address and SHA-256 checksum. Nothing on the server changes unless a file in this repository does.
2. **Every change is tested.** On each change, CI builds the image, starts it with a fresh world, and fails unless Paper and every plugin load and the map answers.
3. **Releases are tags.** release-please proposes each release as a pull request; merging it makes a tag such as `rocket-lockett-v1.2.0`, which publishes the image to GitHub's container registry. Which version runs on flatboy is decided in a separate, private deployment repository, which only names the version.
4. **The world is never in the image.** Worlds, player data and plugin data live in the server's data folder on flatboy, so replacing the image never touches them. At each start the image's plugins replace the ones on the server, so the server runs exactly the image's set of plugins.

The same pattern covers the site: `mc-site` is its own image with its own release tags, and AIBot is released as a jar and also built into the server image from source.

## What's in the repository

| Folder | What it is | Released as |
| --- | --- | --- |
| `servers/rocket-lockett/` | The Rocket Lockett server: Paper and its plugins, pinned, as one image | `ghcr.io/vmenon04/rocket-lockett` |
| `aibot/` | `/ai`, a Paper plugin that answers players' questions in chat | `AIBot-X.Y.Z.jar` on GitHub Releases |
| `mc-site/` | mc.vasumenon.com: server status and the host machine's vital signs | `ghcr.io/vmenon04/mc-site` |

The code is open source under the MIT licence: [github.com/vmenon04/minecraft](https://github.com/vmenon04/minecraft).
