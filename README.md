# Minecraft Server

Configuration, launcher files and web apps for the Raspberry Pi Minecraft
server. The repo holds three things:

- the Paper server's configuration and plugins (`config/`, `plugins/`),
- the Go web apps under [`web/`](web) and their pages under [`sites/`](sites),
- the deploy files under [`deploy/`](deploy), including the three containers
  the Pi runs ([`deploy/containers`](deploy/containers)), and the CI/CD
  pipeline in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Containers

The Pi runs three containers with Docker Compose
([`deploy/containers/compose.yaml`](deploy/containers/compose.yaml)):

| Container | Image | What it runs |
| --- | --- | --- |
| `mc-server` | `ghcr.io/ryancaudill04/minecraft-server/mc-server` | LazyMC and Paper ([`Dockerfile`](deploy/containers/mc-server/Dockerfile)), with Java 25 and the pinned Paper jar and libraries inside the image |
| `play` | `ghcr.io/ryancaudill04/minecraft-server/play` | play.ryancaudill.dev ([`Dockerfile`](deploy/containers/web/Dockerfile), target `play`) |
| `admin` | `ghcr.io/ryancaudill04/minecraft-server/admin` | admin.ryancaudill.dev (the same Dockerfile, target `admin`) |

- **Data stays on the Pi.** The world, configs, plugins and
  `server.properties` are in the server folder (`~/minecraft_server`), which
  is mounted at `/server`. play and admin mount it read-only. Images hold
  only programs.
- **Networking is unchanged.** All three use the Pi's own network, so LazyMC
  is on `0.0.0.0:25565`, Paper on `127.0.0.1:25566`, RCON on
  `127.0.0.1:25575`, admin on `127.0.0.1:8081` and play on `127.0.0.1:8082`,
  as before. cloudflared, the router, `mc-backup` and `mc-rcon` work as they
  did.
- **Files keep their owner.** Each container runs as the Pi's user.
- **Deploys.** [`mc-containers.service`](deploy/systemd/mc-containers.service)
  runs [`stack.sh`](deploy/containers/stack.sh), which runs
  `docker compose up` with the images the release pins in
  `deploy/images.env`, checks that LazyMC answers on 25565 (play's and
  admin's health checks pass with the server offline, so this is the
  deploy's check on it), and removes this repo's images that no installed
  release pins, so a rollback to any release mc-agent keeps needs no
  download. mc-agent restarts it on every deploy (see
  [Releases](#releases-and-deploys)). play and admin are rebuilt for every
  release. mc-server's tag is a hash of its inputs
  ([`scripts/images.sh`](scripts/images.sh)), so the server only restarts
  when its image changes.
- **A stopped server stays stopped.** If you stop `mc-server` (from admin,
  or `docker stop mc-server`), a deploy updates it but doesn't start it,
  until the Pi reboots: at boot it starts again, as `minecraft.service` did.
- **Crashes restart.** If LazyMC dies, the container stops Paper cleanly
  and exits, and Docker starts it again.
- **admin's controls** start and stop the `mc-server` container through the
  Docker socket. From its container, admin can't run `mc-backup.service` or
  change the Pi's firmware settings: start a backup on the host with
  `systemctl --user start mc-backup`, and the Pi settings show read-only.

Day to day, on the Pi:

```bash
docker ps                                    # the three containers
docker logs -f mc-server                     # LazyMC and Paper
~/apps/current/deploy/containers/stack.sh up # re-apply the active release
docker stop mc-server                        # stop the server (Paper saves first)
docker start mc-server
```

Host settings go in `~/.config/minecraft/host.env`: `SERVER_DIR`,
`BACKUP_DIR`, `BACKUP_KEEP_DAYS` and `MC_HEAP` (Paper's heap, default `10G`).
After changing one, run `systemctl --user restart mc-containers`. admin's
secrets in `~/.config/minecraft/secrets.env` are read literally: write
values without quotes, and a `$` stays a `$`.

### Moving the Pi to containers

Do this before merging the first container release into `main`. mc-agent
deploys within minutes of the release, and `mc-server` can't take port 25565
while `minecraft.service` holds it.

1. Install Docker Engine and the Compose plugin
   (`curl -fsSL https://get.docker.com | sh`, or Docker's apt repository),
   then `sudo usermod -aG docker "$USER"` and log in again. Check with
   `docker compose version`.
2. Stop the old server and keep it off:
   `systemctl --user disable --now minecraft` and remove its link,
   `rm ~/.config/systemd/user/minecraft.service`. The server is down from
   here until the release deploys.
3. Restart the user manager, so user units such as mc-agent get the docker
   group: `sudo systemctl restart user@$(id -u)`.
4. After the release's first push, make the three GHCR packages public
   (GitHub > Packages > each package > Package settings > Change
   visibility), so the Pi can pull them without logging in.

mc-agent then installs the release: it stops and unlinks `play.service` and
`admin.service`, starts `mc-containers.service`, and waits for play and admin
to answer. A rollback to an older release stops the play and admin
containers and starts the old units again, and leaves `mc-server` running.

## Connection details

Connection addresses, account names, and router details are deliberately kept out of this public repository. Authorized users can find them in the ignored `connection.private.md` file on the server-admin machine.

Minecraft Java Edition uses the standard TCP port `25565`. If remote players need access, forward only that port to the server's private LAN address and reserve that address in the router's DHCP settings. Do not forward SSH to the public internet; use SSH keys over the local network or a VPN for administration.

## Repository policy

Commit server configuration, launcher scripts, and plugin configuration. Do not commit generated worlds, logs, caches, downloaded runtime libraries, credentials, private keys, or newly downloaded JAR files. The existing checked-in JARs (`server.jar` and the plugin jars) are retained for the current deployment; newly downloaded JARs are ignored.

Files the server generates are not tracked either. That includes the Paper
jar under `versions/` and spark's `plugins/spark/tmp/` folder, which spark
recreates on start.

Before enabling services such as RCON or the Paper management server, keep their passwords and secrets out of Git. Use a local, ignored override or an environment-specific secret store instead.

## RCON

RCON replaces the console now that Paper runs in a container. It listens on `127.0.0.1:25575` only, because RCON binds to `server-ip` (`127.0.0.1`); never forward that port. Set `enable-rcon=true` and a long random `rcon.password` in the ignored `server.properties` on the Pi, and the same password as `RCON_PASSWORD` in `~/.config/minecraft/secrets.env` (mode `0600`), which compose passes to the admin container. Then run commands over SSH with `~/apps/current/bin/mc-rcon list`, or from the admin page's Console. RCON only answers while Paper is awake; LazyMC keeps it asleep until someone joins.

## Paper server files

The `mc-server` image holds Java 25, LazyMC and the patched Paper jar with
its `libraries/`. Its build runs [`scripts/fetch-server.sh --patch`](scripts/fetch-server.sh),
which downloads what [`deploy/server.json`](deploy/server.json) pins and runs
Paperclip, checking every SHA-256. The server folder doesn't need
`server.jar`, `versions/`, `libraries/` or `lazymc` any more. Copy
`server.properties.example` to `server.properties` before the first start.

## LazyMC

[`deploy/containers/mc-server/lazymc.toml`](deploy/containers/mc-server/lazymc.toml)
puts the Paper server to sleep when it has no players and wakes it when
somebody connects. LazyMC listens publicly on TCP port `25565`; while it is
running, Paper is automatically bound privately to `127.0.0.1:25566`. Keep
the router forwarding TCP `25565` only.

The container's entrypoint ([`entrypoint.sh`](deploy/containers/mc-server/entrypoint.sh))
runs LazyMC, which runs [`start.sh`](deploy/containers/mc-server/start.sh)
on demand. The first connection wakes Paper. If Paper takes more than 25
seconds to start, the player is asked to reconnect once it's ready.
`docker stop mc-server` sends SIGTERM to LazyMC and Paper together (with
SIGCONT, in case LazyMC froze Paper to sleep), and waits for Paper to save,
up to 4 minutes.

## Pinned server versions

[`deploy/server.json`](deploy/server.json) pins the Minecraft version, the
Paper build (Paperclip `server.jar`) and LazyMC, each with its download URL
and SHA-256. Plugins are pinned in
[`plugins/manifest.json`](plugins/manifest.json) (see [Plugins](#plugins)).
To fill a server folder from both:

```bash
scripts/fetch-server.sh [--patch] <server folder>
```

It downloads what's missing, checks every SHA-256, and stops on a file that
doesn't match a manifest. `--patch` also runs Paperclip to make
`versions/` and `libraries/` (needs Java 25). To upgrade, change the
manifest in a PR, then run the script with `--replace --patch` on the
server. CI checks that the tracked jars match the manifests and that every
pinned URL still serves the pinned file.

### Applying a server update on the Pi

A change to `deploy/server.json` changes the `mc-server` image's tag, so it
ships with the next release: mc-agent's deploy recreates the container,
which restarts the server. Back up first if it matters
(`systemctl --user start mc-backup`).

Plugins are still in the server folder and don't deploy automatically yet
(#15). After a change to `plugins/manifest.json` is merged, from the checkout
on the Pi:

```bash
systemctl --user start mc-backup   # back up first; check journalctl --user -u mc-backup
docker stop mc-server
git pull && scripts/fetch-server.sh --replace ~/minecraft_server
docker start mc-server
```

## Server folder

`scripts/migrate-server-dir.sh` moves the world and other runtime files out
of the checkout into their own server folder (#73). It's a dry run unless
given `--apply`, and refuses to run while the server is up. On the Pi, the
plan is to keep the server folder at `~/minecraft_server` and move the
checkout:

```bash
scripts/migrate-server-dir.sh --move-checkout-to ~/src/minecraft-server
```

If it stops partway through, it prints the commands that are left, and
running it again with `--checkout ~/src/minecraft-server` finishes the job.

## Backups

`mc-backup.service` runs [`deploy/backup/mc-backup.sh`](deploy/backup/mc-backup.sh).
Nothing schedules it: backups run only when you start one, from admin or
with `systemctl --user start mc-backup`. It ships in the release, so
mc-agent installs and updates it like the containers. It never starts, stops or waits on
the `mc-server` container. Each run writes
`~/backups/minecraft/world-YYYYmmdd-HHMMSS.tar.gz` with a `.sha256` file next
to it, checks the archive, and removes backups 10 days old or older, except
ones flagged for safe keeping. An archive holds `world`,
`world_nether`, `world_the_end` and the runtime files git doesn't track
(`server.properties`, `ops.json`, `whitelist.json`, the ban lists and
`usercache.json`).

- **Paper asleep** (the usual case when nobody is on): the world is copied as-is.
  LazyMC sleeps Paper by freezing its process, which counts as asleep: a
  frozen Paper writes nothing.
- **Paper awake, RCON on:** saving is paused with `save-off` and
  `save-all flush` during the copy, then turned back on with `save-on`.
- **Paper awake, RCON off:** the backup waits up to 30 minutes for Paper to
  sleep, then fails rather than copy files Paper is writing.

To let backups run while people are playing, turn on RCON as described in
[RCON](#rcon). The backup reads the password from `rcon.password` in the
server folder's `server.properties`.

Settings such as retention and an off-Pi copy go in `~/.config/minecraft/host.env`,
the same file that sets `SERVER_DIR`; the script's header lists them all.
admin reads `BACKUP_DIR` and `BACKUP_KEEP_DAYS` from it too, so both agree.
For example:

```bash
BACKUP_KEEP_DAYS=14
BACKUP_COPY_TO=user@nas:backups/minecraft/
```

### Managing backups from admin

The Backups section of admin.ryancaudill.dev lists every backup with its
size and when the cleanup will remove it. From there you can:

- **Keep** a backup for safe keeping. The cleanup never removes it, and it
  can't be deleted until the flag is removed. The flag is a
  `<archive>.keep` file next to the archive.
- **Download** or **delete** one.
- **Back up now**, which starts `mc-backup.service`.

Only the `world-*` backups are cleaned up, each time a backup runs; others in the folder,
such as `pre-migrate-*` from `scripts/migrate-server-dir.sh`, stay until
you delete them.

Or from a shell: run one with `systemctl --user start mc-backup`, read its log
with `journalctl --user-unit mc-backup`, and keep one with
`touch ~/backups/minecraft/world-YYYYmmdd-HHMMSS.tar.gz.keep`.

### Restoring

```bash
systemctl --user stop minecraft
cd ~/backups/minecraft && sha256sum -c world-YYYYmmdd-HHMMSS.tar.gz.sha256
mkdir ~/restore && tar -xzf world-YYYYmmdd-HHMMSS.tar.gz -C ~/restore
cd ~/minecraft_server
mkdir ~/world-before-restore && mv world world_nether world_the_end ~/world-before-restore/
mv ~/restore/world ~/restore/world_nether ~/restore/world_the_end .
systemctl --user start minecraft
```

Only move back what you need: `~/restore` also has the backed-up
`server.properties` and player lists. Delete `~/world-before-restore` once the
restored world looks right.

## World map (squaremap)

[squaremap](https://github.com/jpenilla/squaremap) renders a top-down map
of the world to PNG tiles on disk while Paper is awake, and play serves
them read-only at `https://play.ryancaudill.dev/map/`. The map keeps
working while Paper sleeps, because play only reads files. squaremap's own
web server is off ([`plugins/squaremap/config.yml`](plugins/squaremap/config.yml)),
so nothing new listens on the Pi.

- **CPU:** one render thread. Changed chunks are re-rendered in batches of
  at most 256 every 30 seconds. A first full render runs only when you ask
  for it (`squaremap fullrender world` in the console) and keeps one of the
  Pi's four cores busy until it finishes: minutes for a few thousand blocks
  across, longer for a pre-generated world.
- **Disk:** about one 512×512 PNG per region (512×512 blocks) at full zoom,
  plus a third more for the zoomed-out levels. Rough estimate: 100–250 KB
  per region, so a 5,000-block-wide explored area (~100 regions) is about
  15–35 MB and a 20,000-block-wide one (~1,600 regions) is about 200–550 MB.
  `du -sh plugins/squaremap/web/tiles` shows the real number.
- **Area:** `visibility-limits` in the config renders only a circle of
  radius 10,000 blocks around 0,0 (~1,200 regions, at most about
  160–400 MB). Without it, a full render covers every generated chunk,
  including a whole Chunky pregen. Move the center to spawn, and widen it as
  people build farther out. The nether has its own circle of radius 1,250,
  the same ground as the overworld's 10,000 since a nether block is 8
  overworld blocks. The End keeps the default 10,000, which covers the outer
  islands that end gateways lead to.
- **Worlds:** play's Map section previews the overworld, the nether and the
  End, each once squaremap lists it in `tiles/settings.json`. Their names come
  from `display-name` in the config.
- **Privacy:** every build inside the limit is visible to anyone with the
  URL. Live player positions are off in squaremap's config, and play always
  answers `tiles/players.json` with an empty list. Showing positions would
  first need a filter for players who hide from the server list (#113) and
  a CSP that allows squaremap's player heads.
- To reset the map, stop Paper and delete `plugins/squaremap/web/tiles`.

## Plugins

[`plugins/manifest.json`](plugins/manifest.json) pins each plugin jar by
file name and SHA-256, with the URL it was downloaded from. Admin's
Plugins section shows each installed jar as pinned, changed, unpinned,
missing or invalid. When you update a plugin, update its manifest entry in
the same PR; `go test ./internal/plugins` checks the checked-in jars
against it.

## Web apps

Each app is a small Go server in `web/cmd/<name>`. play and admin run in
their own containers (see [Containers](#containers)) and listen on loopback
only. Cloudflare Tunnel carries public traffic to it (see
[Outside setup](#outside-setup)).

| App | Command | Site | Address | What it serves |
| --- | --- | --- | --- | --- |
| play | [`web/cmd/play`](web/cmd/play) | play.ryancaudill.dev | `127.0.0.1:8082` | The player dashboard ([`sites/play`](sites/play)) and `GET /api/status`, `/api/world`, `/api/players`, plus squaremap's tiles at `/map/` |
| admin | [`web/cmd/admin`](web/cmd/admin) | admin.ryancaudill.dev | `127.0.0.1:8081` | The admin page ([`sites/admin`](sites/admin)) and `GET /api/status`, `/api/deploy`, `/api/plugins`, `/api/me`, `/api/logs`, plus `POST /api/console` (RCON) and `POST /api/server/{action}` (start, stop or restart the `mc-server` container, or wake Paper). Behind Cloudflare Access |
| mc-agent | [`web/cmd/mc-agent`](web/cmd/mc-agent) | none | none | Installs releases on the Pi (see [Releases](#releases-and-deploys)) |
| mc-players | [`web/cmd/mc-players`](web/cmd/mc-players) | none | none | A command-line tool that prints who is online. It isn't part of a release |
| mc-rcon | [`web/cmd/mc-rcon`](web/cmd/mc-rcon) | none | none | A command-line RCON client (see [RCON](#rcon)) |

- **Server status** comes from status pings, so checking it never wakes the
  server. The apps ping Paper on `127.0.0.1:25566` first, then LazyMC on
  `127.0.0.1:25565`. Paper answering means awake, and LazyMC answering means
  sleeping or starting.
- **World and player data** in play come from files in the server folder
  (`usercache.json` and `world/`), so they work while the server sleeps.
- **Deploy data** in admin comes from `~/apps`, the folder mc-agent installs
  releases into: the active tag, its release notes, and when it was built and
  applied.
- **Shared files.** `sites/shared/` is served at `/shared/` by play and admin.
- **Caching.** play and admin serve their static files with
  `Cache-Control: no-cache` and their API with `no-store`, so a new release
  shows up without purging Cloudflare's cache.

Shared Go code is in `web/internal/`: `site` (static files and JSON),
`mcstatus` and `ping` (status pings), `world` and `nbt` (world files), and
`deploy` (mc-agent's install and rollback).

### Running locally

```bash
cd web
go vet ./...
go test -race ./...

# Run play against a local server folder (it reads as offline if nothing
# listens on the Paper and LazyMC ports, and /api/world returns 503 if the
# folder has no world/, as in a fresh clone).
go run ./cmd/play -dir ../sites/play -shared ../sites/shared -server .. -addr 127.0.0.1:8082
go run ./cmd/admin -dir ../sites/admin -shared ../sites/shared -addr 127.0.0.1:8081
```

The script tests run from the repo root:

```bash
scripts/ci-changes_test.sh
scripts/release-notes_test.sh
```

## How changes ship

Every change goes through the `dev` branch:

1. Branch from an up-to-date `dev` and open a pull request into `dev`
   (`gh pr create --base dev`). CI runs its checks on it.
2. Merging it into `dev` deploys the dev sites, dev-play.ryancaudill.dev
   and dev-admin.ryancaudill.dev. They serve the real pages with a frozen,
   synthetic API and refuse every change, so you can preview a design
   without touching the Pi.
3. To ship, open a pull request from `dev` into `main` and merge it with a
   merge commit (not a squash). That publishes a release, and mc-agent
   installs it on the Pi within minutes (see
   [Releases and deploys](#releases-and-deploys)).

`main` takes pull requests only from `dev`: the `from-dev` check
([`from-dev.yml`](.github/workflows/from-dev.yml)) fails any other. Nobody
pushes to `main` or `dev` directly. If a pull request was opened against
`main` by mistake, merge `dev` into its branch and change its base to `dev`.

## CI/CD

[`ci.yml`](.github/workflows/ci.yml) runs on every pull request, every push
to `main` or `dev`, and by hand.

1. **changes** lists the changed files and
   [`scripts/ci-changes.sh`](scripts/ci-changes.sh) turns them into scopes. On
   a pull request it compares with the merge base. On a push it compares with
   the newest `r<N>` release tag, so a failed run's changes are picked up by
   the next one.
2. **Scoped jobs** run only when their scope changed:

   | Scope | Turned on by | Checks |
   | --- | --- | --- |
   | go | always | `gofmt`, `go vet`, `go test -race`, an arm64 build |
   | play | `web/cmd/play`, `sites/play`, shared code | JS syntax, smoke test of the built server |
   | admin | `web/cmd/admin`, `sites/admin`, `tests/admin`, shared code | JS syntax, unit tests of the page's helpers, smoke test of admin |
   | mc_server | server configs, jars, `deploy/containers/mc-server`, `config/`, `plugins/` | shellcheck of the container's scripts, `lazymc.toml` addresses and paths, no secrets in `server.properties.example` |
   | infra | `deploy/`, `scripts/`, `.github/` | actionlint, shellcheck, the script tests, a test release whose units `systemd-analyze` verifies and whose compose ports match its health checks |
   | images | anything that goes into an image: `web/`, `sites/`, `deploy/containers/`, `deploy/server.json`, `scripts/fetch-server.sh` | builds the three arm64 images on an arm64 runner and runs them with `stack.sh` as the Pi does: play sees a sleeping LazyMC, admin answers, and a stop is clean |

   Any change under `.github/` turns every scope on.
3. **ci-ok** passes when every job passed or was skipped. It is the one check
   branch protection requires.
4. **release** runs on `main` after ci-ok, when something that ships changed
   (`web/`, `sites/`, `deploy/`, the release and image scripts or the
   workflows), or on a manual run. It:
   - picks the next tag, `r<N+1>`,
   - builds and pushes the `play` and `admin` images tagged `r<N+1>`, and the
     `mc-server` image if its inputs changed, to GHCR,
   - writes release notes: [`scripts/release-changes.sh`](scripts/release-changes.sh)
     lists the PRs merged since the last tag, and
     [`scripts/release-notes.sh`](scripts/release-notes.sh) turns them into
     `notes.json`. A PR labeled `enhancement` is a feature, `bug` is a fix,
     and anything else is other,
   - builds the release with [`scripts/build-release.sh`](scripts/build-release.sh),
   - publishes it as a GitHub Release with `release.tar.gz` and
     `release.tar.gz.sha256`.
5. **dev** runs on `dev` after ci-ok. It builds the dev sites with
   [`scripts/build-dev.sh`](scripts/build-dev.sh) and deploys them to
   Cloudflare Workers.

To build a release by hand (it needs Go, and `jq` if you pass notes):

```bash
scripts/build-release.sh <tag> <output folder> [notes.json]
```

The tarball holds the host's arm64 binaries in `bin/` (mc-agent, mc-rcon
and pi-firmware), `deploy/systemd/`, `deploy/backup/`, `deploy/containers/`
(`compose.yaml` and `stack.sh`), `deploy/images.env` (the images it pins),
`deploy/release.json`, `deploy/notes.json` when notes were given, and
`VERSION`. play, admin and mc-server ship as images.

## Releases and deploys

mc-agent runs on the Pi from
[`mc-agent.timer`](deploy/systemd/mc-agent.timer), every 2 minutes. Each run
of `mc-agent deploy`:

1. Asks GitHub for the newest release. It stops if that release is already
   active, or if it failed before (recorded in `~/apps/failed`).
2. Downloads it, checks the SHA-256, and unpacks it into
   `~/apps/releases/<tag>`.
3. Stops, disables and unlinks units the previous release ran that the new
   one doesn't list.
4. Points the `~/apps/current` symlink at the new release and records the
   switch in `~/apps/active.json`.
5. Links each unit in [`deploy/release.json`](deploy/release.json) into
   `~/.config/systemd/user` through `current`, reloads systemd, enables and
   restarts the listed services (`mc-containers.service`, which brings the
   containers up on the release's images), and enables the timers.
6. Waits for every health URL in `release.json` to answer.

If any step after the switch fails, mc-agent switches back to the previous
release and writes the tag to `~/apps/failed`, so it isn't retried. Publish a
new release to try again. It keeps the 5 newest releases and removes older
ones. It never touches units installed by hand.

Other commands, run on the Pi:

```bash
~/apps/current/bin/mc-agent status     # the agent's version and the active release
~/apps/current/bin/mc-agent rollback   # activate the newest other installed release
~/apps/current/bin/mc-agent version
journalctl --user-unit mc-agent        # deploy logs
```

A manual rollback only lasts until the timer's next run. That run sees the
newest release isn't active and installs it again, unless its tag is in
`~/apps/failed`. To stay on the older release, either disable the timer
first (`systemctl --user disable --now mc-agent.timer`; a plain `stop` lasts
only until the next reboot, because the enabled timer starts again at boot),
or, after the rollback, write the newer tag to `~/apps/failed`. Writing it
before the rollback doesn't work: a successful rollback clears that file.

### First install on a new Pi

The mc-agent unit runs `~/apps/current/bin/mc-agent`, so the first release has
to be installed by an agent run some other way. Build it on the Mac and run
it once on the Pi:

```bash
cd web && CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o ../bin/mc-agent ./cmd/mc-agent
# copy bin/mc-agent to the Pi, then on the Pi:
./mc-agent deploy
```

That installs the newest release, which links and enables everything in
`release.json`, including `mc-agent.timer`. After that the timer keeps the Pi
up to date.

User units only start at boot without a login if lingering is on for that
user (`loginctl enable-linger <user>`). TODO (owner): confirm lingering is
how the Pi is set up.

A fork deploys from its own repo with `mc-agent -repo <owner>/<repo> deploy`.
The unit doesn't pass `-repo`, so a fork also needs to change the default in
`web/cmd/mc-agent/main.go` or the unit.

## Outside setup

Some of the setup lives outside this repo, in the Cloudflare dashboard, the
router and GitHub settings. This is a checklist for rebuilding it. Use
placeholders such as `<your-domain>` and keep the real values in
`connection.private.md`.

### Cloudflare Tunnel

The web apps listen on loopback, and a Cloudflare Tunnel run by `cloudflared`
on the Pi carries traffic for each hostname to them. Nothing on the router is
opened for the websites.

1. Install `cloudflared` on the Pi and run it as a system service.
2. Create a tunnel and map each hostname to its local address:

   | Hostname | Service |
   | --- | --- |
   | `admin.<your-domain>` | `http://127.0.0.1:8081` (admin) |
   | `play.<your-domain>` | `http://127.0.0.1:8082` (play) |

   The addresses come from `-addr` in `deploy/containers/compose.yaml`. If you change one,
   change the tunnel too.

TODO (owner):
- How `cloudflared` is installed and run on the Pi (package, system service,
  and whether the tunnel is managed in the dashboard or by a local config
  file).
- A tracked `deploy/cloudflared/config.example.yml` (#70) doesn't exist yet.

### Cloudflare Access

admin.ryancaudill.dev is behind Cloudflare Access. The admin app itself has no
login and is read-only.

1. In Zero Trust, add a self-hosted application for `admin.<your-domain>`.
2. Add a policy that allows only the owner.

TODO (owner):
- The policy's rules and login method.
- Where the team domain (`<team>.cloudflareaccess.com`) and application AUD
  will go. `secrets.env` (#71) doesn't exist in the repo yet, and nothing in
  the code checks the Access token today.

### DNS

- The website hostnames are routed by the tunnel.
- Minecraft can't go through the tunnel, because it's raw TCP on `25565`, not
  HTTP. It needs a **DNS-only** (grey cloud) `A` record pointing at the home
  connection's public IP, `<mc-hostname>.<your-domain>`.

TODO (owner):
- The Minecraft hostname.
- Dynamic DNS (#19): how the `A` record follows a changing home IP, if it
  does.

### Router

- Forward TCP `25565` only, to the Pi's LAN address. LazyMC listens on it.
- Reserve the Pi's address in DHCP so the forward keeps working.
- Never forward SSH.

TODO (owner): the router model and where these settings are, kept in
`connection.private.md`.

### GitHub

- Actions must be enabled (on a fork they're off until you turn them on).
- The release job needs `contents: write` and `pull-requests: read`, which
  `ci.yml` asks for. It runs in the `production` environment.
- Require the `ci-ok` check on `main`.

TODO (owner): the rulesets on `main` (#7) and any protection rules on the
`production` environment.
