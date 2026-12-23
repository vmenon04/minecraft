# minecraft

[![server status](https://img.shields.io/endpoint?url=https%3A%2F%2Fmc.vasumenon.com%2Fapi%2Fbadge)](https://mc.vasumenon.com)

Rocket Lockett, my Paper server for Java and Bedrock players, with an in-game
AI command and a live status page.

## Join

- **Java:** `mc.vasumenon.com`
- **Bedrock:** `bedrock.vasumenon.com`, port `19132`

The server is whitelisted, so ask me to add you. You can look around first on
the [live map](https://mc.vasumenon.com/map/).

## What's here

| Folder | What it is |
| --- | --- |
| [`servers/rocket-lockett/`](servers/rocket-lockett) | The server: Paper and its plugins as one Docker image |
| [`aibot/`](aibot) | The plugin behind `/ai <question>` |
| [`mc-site/`](mc-site) | [mc.vasumenon.com](https://mc.vasumenon.com), the status page |

## How it's built

Paper is pinned by version and build, and every downloaded plugin by version
and checksum. AIBot is built from this repository at the same commit. CI
starts the real server with a fresh world and fails if any plugin doesn't
load. Worlds and player data never go in the image.

[Server](docs/rocket-lockett.md) · [AIBot](docs/aibot.md) ·
[Status site](docs/mc-site.md) · [Contributing](docs/contributing.md)

[MIT](LICENSE)
