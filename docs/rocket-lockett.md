# The Rocket Lockett server image

`servers/rocket-lockett/Dockerfile` builds the whole server as one image, published to `ghcr.io/vmenon04/rocket-lockett`. It starts from [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), which handles downloading Paper, the EULA and server settings, and adds the plugins.

## What's in it

| Part | Version | What it does |
| --- | --- | --- |
| Paper | Minecraft 26.3, build 256 | The server itself. Set by `VERSION` and `PAPER_BUILD`. |
| [BlueMap](https://bluemap.bluecolored.de) | 5.29 | Renders the world as a 3D web map, served on port 8100 and shown at [mc.vasumenon.com/map](https://mc.vasumenon.com/map/). |
| [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) | 2.6.25 | Proximity voice chat, on UDP port 24454. Players need the matching client mod. |
| [EssentialsX](https://essentialsx.net) | 2.22.1 development build 1833 | The standard server commands. No stable release supported Minecraft 26.3 yet, so this is a development build that does, pinned by build number and checksum. |
| [AIBot](aibot.md) | from this repository | `/ai` in chat. Built from `aibot/` at the same commit as the image. |

Each downloaded jar is added with `ADD --checksum=sha256:...`, so the build fails if a file ever changes at its source.

## Settings kept in the image

Plugin settings in `servers/rocket-lockett/plugins/` are copied in with the jars. Today that is BlueMap's `core.conf`:

- `accept-download: true` lets BlueMap download Minecraft's textures from Mojang to draw the map, which means accepting [Mojang's terms](https://www.minecraft.net/en-us/eula) for that download.
- `render-thread-count: 1`, following BlueMap's guidance for machines with 4 cores or fewer, since the server needs most of one. The first full render is slow; later ones only redraw what changed.

The server keeps its own `bukkit.yml`, `spigot.yml` and Paper configs: `SKIP_DOWNLOAD_DEFAULTS=true` stops the image from filling in missing ones.

## How plugins reach the server

At each start, the base image syncs the image's `/plugins` folder into the server's `plugins/` folder. Before that, it removes the jars at the top level of `plugins/` (`REMOVE_OLD_MODS`, limited to `*.jar` at depth 1). So:

- a plugin removed from the image disappears from the server at the next start;
- plugin data folders, such as Essentials' player homes, stay.

Worlds and player data live in the server's data folder and are never part of the image.

## Changing a plugin or Paper

1. Change the plugin's URL and its checksum in the Dockerfile. Get the checksum with `shasum -a 256 <jar>`.
2. Open a pull request. CI builds the image and starts it with a fresh world. It fails unless the server finishes starting, AIBot, Essentials, BlueMap and Simple Voice Chat each report "Enabling", no plugin fails to load, and BlueMap's web server answers.
3. Title the pull request `fix(rocket-lockett): ...`. After merging, merge the release pull request that release-please opens (see [contributing and releases](contributing.md)).

Renovate keeps the base images and GitHub Actions current, but it can't follow the plugin download addresses. When updating Paper, check each plugin's page for a build that supports the new version.

## Building it yourself

From the repository root:

```sh
docker build -f servers/rocket-lockett/Dockerfile -t rocket-lockett .
docker run --rm -p 25565:25565 -p 8100:8100 -e EULA=TRUE rocket-lockett
```

Setting `EULA=TRUE` accepts the [Minecraft EULA](https://www.minecraft.net/en-us/eula). Add a volume on `/data` to keep the world between runs.
