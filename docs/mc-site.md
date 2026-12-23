# mc-site

[mc.vasumenon.com](https://mc.vasumenon.com) is a small Flask app, styled as a 1990s home page, that shows whether each Minecraft server is up and how flatboy, the laptop hosting them, is doing.

## What it shows

- **Server status:** for each server, up or down, players online out of the maximum, and the Minecraft version.
- **The machine:** memory in use, uptime, CPU temperature, battery charge and whether it's on mains power.

The page refreshes itself from `/api/status` every 30 seconds.

## How status is checked

The app asks each server for its status the same way the game's server list does, using the [Server List Ping](https://minecraft.wiki/w/Java_Edition_protocol/Server_List_Ping) protocol. It needs no plugin or login on the server. A server that doesn't answer within 2 seconds counts as down.

Machine figures come straight from Linux: `/proc/meminfo`, `/proc/uptime`, `/proc/loadavg`, the `x86_pkg_temp` thermal zone and `/sys/class/power_supply`.

Results are cached for 30 seconds in the process, which is why the app runs a single worker. However often the page is loaded, each server is asked at most twice a minute.

## The JSON API

`GET /api/status` returns, for example (values are illustrative):

```json
{
  "checked_at": 1764600000,
  "servers": [
    { "id": "rocket_lockett", "name": "Rocket Lockett", "machine": "flatboy", "join": "mc.vasumenon.com",
      "online": true, "latency_ms": 3, "version": "Paper 26.3", "players": 2, "max_players": 20, "motd": "..." }
  ],
  "machine": { "uptime_s": 86400, "load": [0.4, 0.3, 0.3], "mem_used": 0, "mem_total": 0,
               "cpu_temp_c": 48, "battery_pct": 100, "on_ac": true }
}
```

The servers' internal addresses and ports are never included. A server that's down is just `"online": false`.

`GET /api/badge` gives Rocket Lockett's status in the format [shields.io's endpoint badge](https://shields.io/badges/endpoint-badge) reads, from the same cached status:

```json
{ "schemaVersion": 1, "label": "server", "message": "online · Paper 26.3", "color": "brightgreen" }
```

The message is `online` followed by the server's version when it reports one, or `offline` in red when it doesn't answer. To show it as a badge:

```markdown
![server status](https://img.shields.io/endpoint?url=https%3A%2F%2Fmc.vasumenon.com%2Fapi%2Fbadge)
```

## Security

Every response carries a strict Content Security Policy (only the site's own scripts and styles, no framing, no forms), plus `nosniff` and a referrer policy. The container runs as an unprivileged user. The map at `/map/` isn't served by this app: a proxy in front of it sends those requests to BlueMap.

## Running it

```sh
docker build -t mc-site mc-site
docker run --rm -p 8000:8000 -e MC_HOST=<server host> mc-site
(cd mc-site && pip install -r requirements.txt -r requirements-dev.txt && python -m pytest tests)
```

`MC_HOST` is where the servers listen, `127.0.0.1` by default. The list of servers and their ports is in `SERVERS` at the top of `app/app.py`. The tests check that every server is listed, that addresses are never published, the cache time, the badge, the security headers, and that `/map/` is left to the proxy.

Its release (tag `mc-site-vX.Y.Z`, made by release-please) publishes the image to `ghcr.io/vmenon04/mc-site`.
