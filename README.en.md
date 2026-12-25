# Switch Parental Controls · V6 DNS Edition

[简体中文](README.md) · English · [Release notes](RELEASE.md#english)

Use a phone or desktop browser to check today's play time, add or subtract minutes, and set a separate limit for each day of the week. A single Docker container serves the dashboard and the heartbeat API. SQLite stores commands and audit records.

The Switch initiates each connection and receives commands in the heartbeat response. After changing Wi-Fi networks, it can reconnect as long as the server is reachable. The console needs neither a fixed IP address nor an inbound port.

> **Before you deploy.** > This build uses plain HTTP. Anyone who can observe or modify traffic on the route could capture device keys, admin passwords or session cookies, or alter commands. Prefer a trusted network. Use a unique password and keep the NAS administration interface private.

## Credits and provenance

This unofficial modification is based on **[gmaitxqqq / switch-pctltcp-remoteandlocal](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal)** at [V6 commit `c33f1b7`](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal/commit/c33f1b7c0c40de930d7731a3f40ff8827f9e42c2). Thanks to the original author for the Switch parental control implementation, dual heartbeat channels, web dashboard, command queue, acknowledgments, SQLite persistence and weekly reset.

| Project | Relationship to this build |
| --- | --- |
| [switch-pctltcp-web · V3](https://github.com/gmaitxqqq/switch-pctltcp-web) | Credited by upstream as the foundation for LAN web management |
| [switch-pctltcp-sysmodule · V4](https://github.com/gmaitxqqq/switch-pctltcp-sysmodule) | Earlier version that introduced the background module and automatic startup |
| [switch-pctltcp-remote · V5](https://github.com/gmaitxqqq/switch-pctltcp-remote) | Earlier version that introduced remote heartbeats |
| [SysDVR](https://github.com/exelix11/SysDVR) and [sys-con](https://github.com/o0Zz/sys-con) | Upstream credits SysDVR for CI examples and sys-con for Makefile and NPDM packaging examples |

You do not need to install these earlier projects. The Switch build uses [devkitPro](https://devkitpro.org/) and [libnx](https://github.com/switchbrew/libnx). The server retains [FastAPI](https://github.com/fastapi/fastapi), [Uvicorn](https://github.com/Kludex/uvicorn), [APScheduler](https://github.com/agronholm/apscheduler) and [aiosqlite](https://github.com/omnilib/aiosqlite). See the [pinned versions](server/requirements.txt).

## Changes from upstream V6

| Component | Changes |
| --- | --- |
| [Switch network client](source/heartbeat_client.c) | Replaces `inet_addr` with `getaddrinfo`. Accepts IPv4 addresses, hostnames and DDNS names, and tries the returned IPv4 addresses in order. Sends the device key only in the Bearer header and removes it from the URL. |
| [Dashboard and API](server/app.py) | Adds password login, logout and a 12-hour HttpOnly, SameSite=Strict session cookie. Removes the LAN login exemption and URL key authentication. Admin API clients can still use a separate Bearer credential. |
| [Docker deployment](server/docker-compose.yml) | Moves credentials to `.env`. Maps host port `18888` to container port `8888` by default. Runs as a non-root user with a read-only root filesystem, drops all capabilities, caps CPU at one core and memory at 256 MiB, and uses Python for health checks. |
| [Data recovery](server/db.py) | Fixes SQLite row access, the acknowledgment timestamp field and conversion of restored commands. Heartbeats can report `null` for individual days with unknown limits. |

The [parental control implementation](source/pctl_handler.c), [main loop](source/main.c), dual channels and Monday reset policy are inherited from V6. The dashboard shows daily usage and command history. Per-game timelines, allowed hours and per-session limits are outside this build's scope. The dashboard itself is in Chinese.

## 1. Start the NAS service

Install Docker and Docker Compose. For a fresh installation from source, run the following from the repository root. Keep your existing `.env` when upgrading.

```sh
cd server
cp .env.example .env
```

Edit `.env` and replace both placeholders with different random values. We recommend 32 random letters and digits for each. The server accepts 16–128 printable ASCII characters without leading or trailing spaces.

| Setting | Purpose |
| --- | --- |
| `PSK_SWITCH` | Device key. Must match `psk` on the Switch. |
| `PSK_ADMIN` | Dashboard password. Keep it on the server. |
| `SERVER_PORT` | NAS host port. Defaults to `18888`. |
| `WEEKLY_RESET_ENABLED` | Enables automatic weekly resets. Defaults to `true`. |
| `WEEKLY_RESET_CRON` | Defaults to `0 1 * * mon`, Monday at 01:00 Beijing time (UTC+8). |
| `WEEKLY_RESET_MINUTES` | Daily limit after a reset. Defaults to one minute. |

In the directory containing `docker-compose.yml`, choose one way to prepare the image.

- **Build from source** with `docker compose build`.
- **Install offline** with `docker load -i switch-pctl-v6-dns-amd64.tar` if you obtained the x86-64 image separately. For ARM64, build from source.

Start the service and check its status.

```sh
docker compose up -d --no-build
docker compose ps
```

Open `http://<NAS-address>:18888/` and sign in with `PSK_ADMIN`. A response of `{"status":"ok"}` from `/health` means the database and any enabled scheduler are available. Check the dashboard's latest heartbeat to confirm that the Switch is online.

## 2. Install the Switch module

Use a Switch with Atmosphère already configured. Power off before handling the SD card. Back up the existing BD23 module and configuration. Disable older modules that could change the same limits.

1. Use a binary built from this modification, or run `make -j2` at the repository root with devkitA64 and libnx installed. Copy the resulting `pctltcp-sysmodule.nsp` to the `exefs.nsp` path below. No game installer is needed.
2. If using the CI archive, merge its `atmosphere` folder into the SD card root. For a manual installation, also copy [toolbox.json](toolbox.json) and create an empty `flags/boot2.flag`.
3. Copy [tunnel.conf.example](tunnel.conf.example) to `tunnel.conf` as UTF-8 plain text. Check these four paths on the SD card.

```text
atmosphere/contents/010000000000BD23/exefs.nsp
atmosphere/contents/010000000000BD23/toolbox.json
atmosphere/contents/010000000000BD23/flags/boot2.flag
switch/pctltcp-sysmodule/tunnel.conf
```

Use this example for a single server.

```json
{
  "host": "switch.example.com",
  "port": 18888,
  "psk": "replace-with-your-device-key"
}
```

Use a bare IPv4 address or a hostname with an IPv4 record. Leave the scheme, port and path out of `host`. Set `port` to the port reachable from the console. Replace `psk` with the server's `PSK_SWITCH`. Keep the admin password off the SD card.

Boot emuMMC and connect to Wi-Fi. Once the dashboard shows a heartbeat, try adding five minutes. Wait for the acknowledgment and verify the limit on the console. Commands queue while the console is offline, so avoid repeated clicks.

### Optional second server

Add `local_host`, `local_port` and `local_psk` to the same JSON object. Either channel can use a hostname or an IPv4 address. Both run concurrently and both can issue commands. When using two independent servers, enable the Monday reset on only one of them.

A private IP address may belong to a different device on an unfamiliar Wi-Fi network. The client could send its key to that device over plain HTTP. For a single service, prefer one hostname that works at home and away.

### Remote access

The hostname must resolve to a reachable IPv4 address. Use DDNS if the public address changes. Check the service port, router forwarding and firewall rules. Carrier-grade NAT can prevent ordinary port forwarding. At home, the same public hostname may require NAT loopback or a local DNS override. Keep the NAS administration interface private.

## 3. Maintenance and troubleshooting

**Weekly reset.** A temporary increase can change a recurring weekday limit. For example, a 90-minute allowance this Wednesday could carry over to next Wednesday. At 01:00 on Monday (UTC+8), the server queues a command setting all seven days to one minute each. This overwrites custom weekly limits too. Set `WEEKLY_RESET_ENABLED=false` to keep a fixed weekly plan. An offline Switch receives the command after reconnecting. If the server was down at the scheduled time, check the limits and reset them manually if needed.

**Changing passwords.** Edit `.env` in the original Compose project and run the command below. An ordinary restart keeps the previous environment. Changing only `PSK_ADMIN` requires a new dashboard login. Changing `PSK_SWITCH` also requires updating the SD card configuration and rebooting the Switch.

```sh
docker compose up -d --force-recreate --no-build
```

| Symptom | What to check |
| --- | --- |
| Dashboard loads but the last heartbeat is `--` | Check the boot flag, configuration path and `switch/pctltcp-sysmodule/sysmodule.log` on the SD card. The dashboard marks a console offline after 90 seconds without a valid heartbeat. Repeated failures can extend the retry interval to five minutes. |
| `POST /heartbeat` returns 401 | Check the device key against the container configuration. Keep real keys out of issues. |
| Login fails | A 401 from `POST /login` indicates a password mismatch. After five failures from one IP in a five-minute window, subsequent attempts receive 429 until that window ends. |
| Data seems missing after redeployment | Check the Compose project name and volume. SQLite uses `/data/pctl_commands.db` on the `pctl-data` volume. When reusing an older volume, check write access for UID/GID `10001:10001`. |

Back up the named volume. Avoid `docker compose down -v`, which removes volumes. Keep `.env`, `tunnel.conf`, databases and unredacted logs out of Git.

## Verification

The BD23 module was built with devkitPro and its NSP structure was checked. An isolated Linux/amd64 Docker test with a simulated console covered login, heartbeats, acknowledgments, queue recovery after restart, the Monday schedule and the reset command. ARM64 builds, firmware compatibility, roaming between networks and long-term operation still need testing in the target environment.
