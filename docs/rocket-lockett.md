# The Rocket Lockett server image

`servers/rocket-lockett/Dockerfile` builds the whole server as one image, published to `ghcr.io/vmenon04/rocket-lockett`. It starts from [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), which handles downloading Paper, the EULA and server settings, and adds the plugins.

## What's in it

| Part | Version | What it does |
| --- | --- | --- |
| Paper | Minecraft 26.3, build 256 | The server itself. Set by `VERSION` and `PAPER_BUILD`. |
| [BlueMap](https://bluemap.bluecolored.de) | 5.29 | Renders the world as a 3D web map, served on port 8100 and shown at [mc.vasumenon.com/map](https://mc.vasumenon.com/map/). |
| [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) | 2.6.25 | Proximity voice chat, on UDP port 24454. Players need the matching client mod. |
| [EssentialsX](https://essentialsx.net) | 2.22.1 development build 1833 | The standard server commands. No stable release supported Minecraft 26.3 yet, so this is a development build that does, pinned by build number and checksum. |
| [Geyser](https://geysermc.org) | 2.12.2, build 1344 | Lets Bedrock players (phones, tablets, Windows) join, on port 19132: TCP for signaling, UDP for the game. Simple Voice Chat doesn't work for them. |
| [Floodgate](https://geysermc.org/wiki/floodgate/) | 2.2.5, build 141 | Lets Bedrock players sign in with their Microsoft account instead of a Java one. Their names start with a `.`. |
| [AIBot](aibot.md) | from this repository | `/ai` in chat. Built from `aibot/` at the same commit as the image. |

Each downloaded jar is added with `ADD --checksum=sha256:...`, so the build fails if a file ever changes at its source.

## Settings kept in the image

Plugin settings in `servers/rocket-lockett/plugins/` are copied in with the jars. Today that is BlueMap's `core.conf`:

- `accept-download: true` lets BlueMap download Minecraft's textures from Mojang to draw the map, which means accepting [Mojang's terms](https://www.minecraft.net/en-us/eula) for that download.
- `render-thread-count: 1`, following BlueMap's guidance for machines with 4 cores or fewer, since the server needs most of one. The first full render is slow; later ones only redraw what changed.

Geyser takes its settings from `GEYSER_*` environment variables, which override its `config.yml` (the variable is the option's path in capitals, with `_` for `.` and `-`). The image sets `GEYSER_JAVA_AUTH_TYPE=floodgate`; everything else is Geyser's default:

- Bedrock players connect over NetherNet, Bedrock's newer connection method. Geyser's built-in signaling, which players reach first, runs on TCP 19132, and game traffic uses UDP 19132. Publish and forward both.
- Geyser tells players to connect to this machine's own addresses plus the public address it finds over STUN, so nothing names the host.
- Signaling is plain HTTP, so the first time players join they may be asked whether to trust the server.

Floodgate writes `key.pem` into `plugins/floodgate/` on first start. It stays in the server's data and is never part of the image; if Geyser ever runs on another machine, that machine needs the same key.

The server keeps its own `bukkit.yml`, `spigot.yml` and Paper configs: `SKIP_DOWNLOAD_DEFAULTS=true` stops the image from filling in missing ones.

## How plugins reach the server

At each start, the base image syncs the image's `/plugins` folder into the server's `plugins/` folder. Before that, it removes the jars at the top level of `plugins/` (`REMOVE_OLD_MODS`, limited to `*.jar` at depth 1). So:

- a plugin removed from the image disappears from the server at the next start;
- plugin data folders, such as Essentials' player homes, stay.

Worlds and player data live in the server's data folder and are never part of the image.

## Adding players to the whitelist

Run these in the server console (`ssh -t flatboy 'sudo docker exec -it minecraft rcon-cli'`).

- **Java players:** `whitelist add <name>`.
- **Bedrock players:** `fwhitelist add <gamertag>`. Floodgate looks up the player's Xbox ID (XUID) through GeyserMC's service. If that answers "Unable to find user in our cache", get the player's XUID in hex (sites that look up an Xbox gamertag show it) and add their Floodgate UUID instead: `00000000-0000-0000-`, then the XUID's first 4 hex digits, `-`, and the other 12. For example, XUID `0009ABCDEF012345` is `fwhitelist add 00000000-0000-0000-0009-abcdef012345`. The player shows as "unknown" in `whitelist list` until they join, which doesn't matter: the server checks the UUID.
- A Java player and their own Bedrock account are two separate players, each with their own whitelist entry, inventory and position.

## Changing a plugin or Paper

1. Change the plugin's URL and its checksum in the Dockerfile. Get the checksum with `shasum -a 256 <jar>`.
2. Open a pull request. CI builds the image and starts it with a fresh world. It fails unless the server finishes starting, AIBot, Essentials, BlueMap, Simple Voice Chat, Geyser and Floodgate each report "Enabling", no plugin fails to load, BlueMap's web server answers, Geyser's signaling starts, `GEYSER_JAVA_AUTH_TYPE` reaches the server, and something listens on TCP 19132.
3. Title the pull request `fix(rocket-lockett): ...`. After merging, merge the release pull request that release-please opens (see [contributing and releases](contributing.md)).

Renovate keeps the base images and GitHub Actions current, but it can't follow the plugin download addresses. When updating Paper, check each plugin's page for a build that supports the new version.

Geyser needs updating whenever Bedrock does: Bedrock clients update themselves, and a Geyser that doesn't know their version turns them away with "Outdated Geyser proxy!". Its builds are listed at [geysermc.org/download](https://geysermc.org/download); the API at `https://download.geysermc.org/v2/projects/geyser/versions/<version>/builds` gives each build's SHA-256.

## Building it yourself

From the repository root:

```sh
docker build -f servers/rocket-lockett/Dockerfile -t rocket-lockett .
docker run --rm -p 25565:25565 -p 8100:8100 -p 19132:19132/tcp -p 19132:19132/udp \
  -e EULA=TRUE rocket-lockett
```

Setting `EULA=TRUE` accepts the [Minecraft EULA](https://www.minecraft.net/en-us/eula). Add a volume on `/data` to keep the world between runs.
