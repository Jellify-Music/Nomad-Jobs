# Changelog

History and rationale for jobs managed in this repo. Job spec (`.nomad.hcl`)
files themselves stay lean — the "why" behind a decision, a fix, or a
workaround lives here instead, dated, so it's still findable without reading
through commit-by-commit diffs. As of 2026-09-30 this replaces the older
convention (still visible in this repo's git history, and still used in the
separate hand-deployed `nomad-jobs` repo) of writing that history as long
inline HCL comments.

Newest entries first, grouped by job.

## github-team-sync

### 2026-11-18

- **New job.** Periodic (every 15 minutes) Apple `container` task on the
  macOS/arm64 nodes that mirrors the Jellify-Music `design`, `engineering`
  and `triage` GitHub teams into Keycloak's `Jellify Members` group, which
  carries the `jellify-member` realm role Penpot requires. Only team members
  who've signed in with GitHub at least once (so have a linked Keycloak
  user) can be added. It refuses to run if GitHub returns no members at all,
  so a revoked token can't empty the group.
- Uses its own `github-team-sync` service-account client rather than an
  admin user. On this Keycloak (26.8) a service-account token also needs the
  `kc-admin-api` client scope: without that audience the admin API returns a
  bare 401 even with the right `realm-management` roles.

## penpot

### 2026-12-04

- **Assets are local; NFS is only a backup.** Container NFS bind mounts
  went stale on cosmonautical (dispatcharr's EBADF on `/data/plugins`,
  2026-11-29/30), and Penpot's backend had to be restarted by hand on
  2026-12-02. The backend and frontend now bind only
  `$NOMAD_ALLOC_DIR/penpot-assets` on a sticky, migrating 1 GB ephemeral
  disk (32 MB of assets at the time). `seed-assets` replaces
  `ensure-assets-dir`: it restores `/Volumes/Jellify/penpot/assets` into a
  fresh alloc and skips NFS entirely once seeded, so a restart during an
  NFS outage still comes up. `sync-assets` rsyncs back every minute and on
  shutdown, without `--delete`.
- Seeding and creating the directory are one task because Nomad starts
  prestart tasks in parallel.
- Volume binds spell out `/opt/nomad/alloc/${NOMAD_ALLOC_ID}/alloc/...`
  because `nomad-driver-container` reports image isolation, so
  `${NOMAD_ALLOC_DIR}` in task config would be the in-container `/alloc`.
- Side effect: the containers no longer touch a network volume, so they
  no longer depend on the macOS Network Volumes TCC grant.

### 2026-11-23

- **Capped the backend's database pool at 10 (min 2).** Penpot's default
  pool is 60 connections with `min-size` falling back to `max-size`
  (`backend/src/app/db.clj`), so the backend held 60 connections open even
  when idle. On the shared Patroni cluster (`max_connections = 100`, ~15
  client apps) that left it at its limit, and new connections from any app
  failed with `remaining connection slots are reserved for roles with the
  SUPERUSER attribute`. Set via `PENPOT_DATABASE_MAX_POOL_SIZE` /
  `PENPOT_DATABASE_MIN_POOL_SIZE`.

### 2026-11-19

- **Fixed GitHub sign-in for everyone with `jellify-member`.** The `github`
  identity provider's post-login flow, `github post login`, contained only a
  conditional sub-flow: "no `jellify-member` role → Deny access". For a user
  who *has* the role, that sub-flow is skipped. Nothing in the flow
  succeeded, so Keycloak failed the login as `invalid_user_credentials` and
  showed "Invalid username or password". Found when thirty6down, newly added
  to `engineering` and synced into `Jellify Members`, couldn't sign in from
  any fresh session. Added a top-level **Allow access** step (Required)
  after the gate. Keycloak config is managed by hand, so this was a change
  through the admin API, not a code change.
- **Docs fix: Keycloak does gate GitHub logins.** The 2026-11-18 entry and
  the README said only Penpot's role check stops GitHub sign-ins. That's
  wrong: `github post login` denies users without `jellify-member`, and the
  README now documents the flow. A new team member's first GitHub sign-in is
  still refused, but it creates and links their Keycloak user, so the next
  sync can add them.

### 2026-11-18

- **Moved from the Ubuntu/amd64 nodes (`docker`) to the macOS/arm64 nodes
  (Apple `container`).** All three images are multi-arch. Assets moved from
  `/mnt/jellify/penpot/assets` to the same share's macOS mount,
  `/Volumes/Jellify/penpot/assets`. Container bind mounts write as the host
  user running Nomad (uid 1000) whatever uid the image uses, so the old
  `chown 1001` is gone. The directory must be created once from an Ubuntu
  node, though: the share's root isn't writable by uid 1000 (see README).
- `schema-init`'s script is now inline in `args`, because the container
  driver doesn't mount the task's `secrets/` dir. Credentials come in as
  env vars instead. Its memory went from 64 to 256 MiB and the frontend's
  from 256 to 512 MiB, because each container task is its own Linux VM.
- **Access limited to Jellify-Music GitHub team members.** The backend now
  sets `PENPOT_OIDC_ROLES=jellify-member` and `PENPOT_OIDC_ROLES_ATTR=roles`,
  so Penpot refuses a login without that realm role. The role is granted by
  the `Jellify Members` group, which
  [`github-team-sync`](github-team-sync) maintains, and by `Admins`. The
  Keycloak `penpot` client also uses a `browser-penpot` flow that denies the
  same users, in the same way `semaphore`'s flow gates on Senior Cosmonaut.
  But Keycloak doesn't re-run a client's browser flow after an identity
  provider login, so Penpot's own check is the one that holds for GitHub
  sign-ins.
- All images pinned by tag and digest, per the repo-wide convention.
- **Needs a one-time TCC approval on each Mac before it can start:**
  bind-mounting `/Volumes/Jellify` makes `container-runtime-linux` ask for
  Network Volumes access, and that prompt blocks container start on a
  headless host (see README).

### 2026-10-05

- **New job.** [Penpot](https://penpot.app) 2.18.2 at `penpot.jellify.app`,
  with frontend, backend and exporter as `docker` tasks on the Ubuntu/amd64
  nodes. It uses the shared cosmonautical `postgres` and `redis` (DB 3)
  clusters, which jellify jobs can discover through Consul because Consul
  is a single datacenter. Assets are stored on the Jellify NFS share
  (`/mnt/jellify/penpot/assets`) using the filesystem backend, not
  SeaweedFS S3. The frontend's nginx serves stored files directly from that
  mount via `X-Accel-Redirect`, so S3 would have added a second network hop
  for every asset.
- **Keycloak SSO only, labelled "Sign in with Cosmonautical."**
  `PENPOT_OIDC_NAME` sets the button's full text. Password login and open
  registration are off, and `oidc-registration` creates an account on a
  first Keycloak login.

## bobby

### 2026-11-11

- **Switched from `manuel-rw/jellyfin-discord-music-bot` to
  [`felix920506/jellychord`](https://github.com/felix920506/jellychord)**
  (`ghcr.io/felix920506/jellychord:latest`, digest-pinned so Renovate still
  opens a PR per new build). Same job ID, Discord bot application and
  `jellify/bobby/DISCORD_CLIENT_TOKEN` key; the bot now authenticates to
  Jellyfin with an API key (`jellify/bobby/JELLYFIN_API_KEY`) instead of a
  username/password, since jellychord has no user-login support. The old
  `JELLYFIN_AUTHENTICATION_USERNAME`/`_PASSWORD` keys and the dedicated
  `bobby` Jellyfin account are no longer used. Commands moved from
  `/summon`/`/play` etc. to the `/jellychord` group; the bot joins the
  invoker's voice channel on the first queued track, so there's no separate
  summon step. Also drops the `:dev` pin and its Jellyfin 12 websocket
  workaround from 2026-09-30 below.

### 2026-09-30

- **Fixed: bot joined voice but never actually played anything, stuck
  reconnecting its Jellyfin WebSocket forever.** Reported as "bobby can't
  join my voice channel" - misleading, since `/summon`/`/play` did put it in
  the channel; the real failure was `[JellyfinWebSocketService] WebSocket
  error: Unexpected server response: 403` on a 5s reconnect loop, confirmed
  against Jellyfin's own log on `cassiopeia`
  (`Error processing request: "Token is required". URL "GET" "/socket"`,
  paired with `User "bobby" ... stopped playback ... at "0"ms` - REST auth
  succeeded, the `/socket` handshake didn't). Root cause: Jellyfin here runs
  **12.1.0**, but the image was pinned to `:latest` -> the `1.5.0` release
  (built 2026-08-26), which predates a jellyfin-sdk compatibility fix the
  upstream maintainer merged 2026-09-13
  ([`manuel-rw/jellyfin-discord-music-bot#618`](https://github.com/manuel-rw/jellyfin-discord-music-bot/issues/618),
  merged as #621) specifically for Jellyfin 12's websocket auth. No tagged
  release has shipped with that fix as of this writing - only the rolling
  `:dev` tag (confirmed built 2026-09-13T18:38:35Z, right after the fix
  landed) has it, and the upstream issue thread itself fizzled out without a
  maintainer confirmation that `:dev` fully resolves it end-to-end for
  everyone. Chose to pin the exact `:dev` digest
  (`sha256:c429544911995cff5d5d0bc88c5f89ef96305dde3abb1638bc7cdeb08735866b`)
  rather than float on `:dev` or wait indefinitely for a stable release -
  same `image:tag@sha256:digest` shape Renovate's existing regex manager for
  this repo already parses (`renovate.json`, `customManagers`), so a later
  digest change on `:dev` still surfaces as a normal Renovate PR rather than
  silently drifting; needs a human to actually merge it though, since
  `:dev` is an unstable branch build, not a release - don't auto-merge a
  bobby image bump the way `jerry`/`valheim`'s `:latest` bumps might be
  treated.
- **Fixed: bot couldn't authenticate to Jellyfin, so it never found music or
  joined voice.** Root cause - the `secrets/.env` template's values were
  unquoted, and Nomad's `template { env = true }` line parser
  ([`hashicorp/go-envparse`](https://github.com/hashicorp/go-envparse))
  treats a bare `#` as the start of a comment *anywhere* in an unquoted
  value, no preceding whitespace required - it doesn't follow the
  dotenv/shell convention of only doing that after whitespace. The Jellyfin
  account's password contains a `#`, so only the characters before it ever
  reached the container's environment; every `POST
  /Users/AuthenticateByName` to Jellyfin came back `401`, confirmed via
  `/v1/client/fs/logs` on the alloc's `stderr`. Fixed by wrapping all three
  templated values in double quotes - `go-envparse` preserves `#` (and most
  other characters) literally inside quotes. Applied the same fix to
  `jerry/jerry.nomad.hcl` and `minecraft/minecraft.nomad.hcl`'s
  `RCON_PASSWORD` line, which had the identical unquoted-value pattern and
  the same latent bug risk (`valheim/valheim.nomad.hcl`'s `PASSWORD` was
  already quoted). Note this only guards against unquoted special
  characters like `#` - a literal `"` inside a secret would still need
  escaping (`go-envparse` supports `\"` inside double quotes, same as JSON),
  not handled here since none of the current secrets are known to contain one.
- **Renamed from `jellyfin-music-bot` to `bobby`** (job ID, directory, and
  Consul KV prefix all moved from `jellyfin-music-bot`/`jellify/jellyfin-music-bot/*`
  to `bobby`/`jellify/bobby/*`) before its first deploy - no import/migration
  needed since nothing was registered yet. Considered reusing `jerry`'s
  Discord token instead of provisioning a new bot application; rejected -
  Discord tokens are one-session-per-application, so both jobs running under
  the same token would fight over the gateway connection, and `jerry`'s
  application was never granted the voice-connect/speak permissions or
  Voice States intent this bot needs. Reusing it would also make `/summon`
  etc. show up under `jerry`'s bot identity in Discord, not a distinct bot.
  This established the naming convention for Discord bots in this repo:
  named after Grateful Dead members matching their role - `jerry` (Jerry
  Garcia, chat bot) and `bobby` (Bobby Weir, voice bot) - see
  [`jerry/README.md`](../jerry/README.md#naming).
- **Added.** Runs [`manuel-rw/jellyfin-discord-music-bot`](https://github.com/manuel-rw/jellyfin-discord-music-bot)
  (`ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest`) to broadcast the
  Jellify Jellyfin library into Discord voice channels, specifically for
  streaming into `The Music Hall` (channel ID `1437161572396044288`) on the
  Jellify Discord server (guild ID `1351285328400351344`). Constrained to
  `amd64` (the Ubuntu jellify nodes), by request - it doesn't need
  galileo/hopper's arm64 capacity, unlike `jerry`.
  - This bot has no env var for auto-joining a fixed voice channel or guild -
    it's single-guild only, and joins whichever voice channel the command
    issuer is in when they run `/summon`. So after each deploy/restart,
    someone has to sit in The Music Hall and run `/summon` (then `/play`,
    `/playliked`, `/random`, etc.) to actually start playback - it isn't
    zero-touch. `LOCKED_CHANNEL_IDS` (unset here) would restrict which text
    channel(s) accept bot commands, not which voice channel it joins - left
    unset for now.
  - Needs a dedicated Jellyfin account for the bot (not the admin account,
    per upstream's own advice) - its credentials plus the Discord bot token
    must be populated in Consul KV at `jellify/bobby/DISCORD_CLIENT_TOKEN`,
    `.../JELLYFIN_AUTHENTICATION_USERNAME`, and
    `.../JELLYFIN_AUTHENTICATION_PASSWORD` before the first deploy - same
    pattern as `jerry`'s Discord token. The Discord bot application itself
    (token, invite with voice-connect/speak permissions) still has to be
    created by hand in the Discord Developer Portal first.
  - `JELLYFIN_SERVER_ADDRESS` points at the public
    `https://jellyfin.jellify.app` Traefik hostname, not a LAN address -
    Jellyfin itself runs on `cassiopeia` in the separate `cosmonautical`
    datacenter (see the legacy `nomad-jobs` repo's `jellyfin.nomad.hcl`), not
    in `jellify` alongside this bot.
  - A genuinely new job, nothing registered yet - skips the `terraform
    import` step other jobs in this repo needed.

## Repo tooling

### 2026-11-18

- **Renovate's custom managers now match the job specs.** Renovate 41+
  treats a `managerFilePatterns` entry as a glob unless it's wrapped in
  `/.../`, so `"\\.nomad\\.hcl$"` matched nothing and none of the Docker
  images in the `.nomad.hcl` files were tracked. Now `"/\\.nomad\\.hcl$/"`.
- **The Minecraft updater now sees new Chunky releases.** The Modrinth
  lookup only asked for `paper`-loader versions. Chunky is pinned to its
  Bukkit build, whose later versions are tagged `bukkit`/`spigot` only,
  so 1.5.3 sat there while 1.5.66 was out. The query now uses the pinned
  version's own loaders; the filename-shape check still keeps it on the
  Bukkit jar.
- **No more `:latest` images.** valheim → `3.8.12` (what `:latest` pointed
  at), bobby → jellychord's `sha-6e6f07c` commit tag (the digest it was
  already pinned to; upstream publishes no version tags). jerry is pinned
  by digest alone for now: the discord-bot build only pushes `:latest`, so
  there's no other tag to use until it publishes `sha-` tags too.
  `tests/test_conventions.py` now fails on `:latest` or a missing digest.

### 2026-10-04

- **Added `.github/workflows/minecraft-updates.yml`, and dropped Renovate's
  8 Modrinth managers.** Every Minecraft download is now a pinned
  URL + checksum in `minecraft.nomad.hcl`'s `locals.artifacts` table (see
  the minecraft entry below), and a Renovate regex manager can't regenerate
  either half: Modrinth's CDN path embeds an opaque version ID, and Renovate
  can't compute a file hash. Those managers could only post "do not merge as
  is" Dependency Dashboard nudges, and they didn't cover Paper or
  Geyser/Floodgate at all. The workflow runs
  `.github/scripts/minecraft_artifacts.py` daily, resolves every entry
  against its real upstream (Fill, GeyserMC, Modrinth), re-verifies the new
  checksum against a fresh download, and opens one complete, mergeable PR
  per update (matrix job + `peter-evans/create-pull-request`). Daily rather
  than Renovate's weekly schedule because a Geyser bump is what lets
  Bedrock players back in after a client update. One PR per artifact
  rather than one rolling PR, so an urgent Geyser bump never waits on a
  datapack bump that needs more thought. Stdlib-only Python, so the
  workflow needs nothing but an interpreter. Before merging, `check`/`apply`
  were run against a copy of the pins with Paper, Geyser and BlueMap
  deliberately set back a build; `apply` reproduced the real URLs, checksums
  and README version cells exactly.

### 2026-09-30

- **Added Renovate** (`renovate.json`), requested directly ("keep track of
  updates... so I can just merge an auto generated PR to bump changes").
  Covers the two things that are both (a) actually tracked by a version or
  digest and (b) require no bespoke verification to bump: the `:latest`
  Docker images in `jerry`/`valheim`/`bobby` (via `pinDigests`
  and a custom regex manager, since a bare `image = "..."` line in a
  `.nomad.hcl` file isn't a format Renovate recognizes natively — its
  `terraform`/Dockerfile managers don't scan Nomad job specs), and the
  `hashicorp/nomad` provider constraint in `versions.tf` (Renovate's
  `terraform` manager already scans any `*.tf` file for this, no extra
  config needed). Deliberately does **not** cover the pinned plugin/datapack
  jars in `minecraft/minecraft.nomad.hcl`'s `fetch-pinned-plugins` task
  (Chunky, AuraSkills, ViaVersion, ViaBackwards, BlueMap, AutoTreeChop,
  Terralith, Tectonic) — each of those pins a Modrinth CDN URL and a sha1
  together, and Renovate's regex-based custom managers can only swap in a
  new version/digest string in place, not regenerate an independent URL
  (the CDN path embeds a Modrinth-assigned version ID, not the plain version
  number) and recompute a hash from it. Those still need the same manual
  compatibility-with-pinned-game-version check and checksum verification
  done for each one so far. See `README.md`'s "Dependency updates (Renovate)"
  section.
- **Added version-number tracking for the 8 Modrinth-pinned plugins/datapacks**
  above, requested directly ("extract version numbers from the minecraft
  mods so that they could be tracked"). A `customDatasources.modrinth` entry
  queries each project's Modrinth releases filtered to `loaders=["paper"]`
  and `game_versions=["26.2"]` — the same filter used by hand for every past
  entry — and 8 regex managers (one per plugin/datapack) extract just the
  version number already embedded in each pinned filename for comparison.
  Deliberately set `dependencyDashboardApproval: true` rather than letting
  these open PRs outright: a regex manager can only swap in the matched
  version-number text, so an approved PR here would still carry the old,
  now-mismatched URL and sha1 — actively wrong if merged as-is. A new
  compatible version instead just appears as a pending item on the
  Dependency Dashboard issue, meant purely as a "check this one" nudge, not
  something to approve into a PR.

## minecraft

### 2026-12-06

- **Fixed: Bedrock players couldn't join ("Terracotta" /
  `InitialConnection-149`), while Java worked.** Geyser changed its default
  Bedrock transport to NetherNet on 2026-10-26 and removed the RakNet-only
  transport on 2026-10-31. Our bump to 2.12.1 (build 1304 -> 1313, `904cc3e`)
  migrated the config to `transport: nethernet`. A NetherNet join first
  makes an HTTP signaling request to Geyser on **TCP** 19132
  (`Built-in signaling started on http://0.0.0.0:19132` in the log), then
  opens WebRTC on UDP 19132. Traefik and the UniFi rule only carried UDP, so
  signaling hit a closed port on cassiopeia. Nothing reached Geyser, so the
  server log showed no Bedrock attempts at all. Confirmed from cassiopeia:
  `kepler:19132/tcp` answered HTTP 404, `cassiopeia:19132/tcp` refused.
  `minecraft-bedrock` now also carries a TCP router on Traefik's new
  `bedrock-signaling` entrypoint (added in `Cosmonautical/Nomad-Jobs`'s
  `traefik` job, along with a longer UDP session timeout), and the UniFi
  Bedrock port-forward rule now forwards TCP and UDP.

### 2026-10-14

- **Added DirectionHUD (1.8.4.0+26.2) plus its required library OtterLib
  (0.4.0.1+26.2).** It's an on-screen HUD for coordinates, direction and time
  of day, with saved destinations and death locations, and each player
  toggles it with `/hud`. It was picked over a client-side info mod (MiniHUD
  and similar) for the same reason as BlueMap: it runs on the server, so it
  works for every Java version ViaVersion bridges and for Bedrock players
  through Geyser. Alternatives considered: TAB + PlaceholderAPI (more
  flexible, but much more config for the same result) and the dedicated
  "day counter" plugins on Modrinth (none had published a 26.2 build).
  DirectionHUD's `plugin.yml` hard-depends on OtterLib (`depend:
  [OtterLib]`). Its Modrinth metadata also lists Fabric API, but that only
  applies to the Fabric build and is ignored here. OtterLib has only ever
  been published as betas, so it is this job's one non-release pin.
- **Update workflow: two fixes so the new pins actually get bump PRs.**
  `modrinth_update` used to skip everything except `release`, which would
  have left OtterLib pinned forever. It now also accepts `beta` when the
  current pin is already a beta (never `alpha`). It also compared the
  pinned URL's percent-encoded filename (`...1.8.4.0%2B26.2.jar`) against
  the API's decoded one (`...1.8.4.0+26.2.jar`). Those never matched, so any
  file with a `+` in its name, which includes both new pins, would never
  have been offered an update. The pinned filename is now decoded first.
- **Fixed: `test_apply_to_readme` broke on every merged bump PR.** It ran
  against the live README with the old version numbers hardcoded, so
  merging the Paper/Geyser/BlueMap bumps (#12, #13, #17) turned `main` red.
  It now uses a fixed set of sample table rows.
- **Raised the deployment `healthy_deadline` from Nomad's 5m default to
  10m** (and `progress_deadline` from 10m to 15m, since it has to stay above
  the healthy deadline). A cold start runs the `seed-data` restore from NFS,
  then downloads 13 artifacts, then boots Paper, and that regularly ran past
  5m, marking the alloc unhealthy before the server was even up.
- **Fixed: the ViaVersion 5.12.0 -> 5.12.1 bump (#15) left the server unable
  to start.** Every attempt failed with `Checksums did not match ... Expected:
  9d7788... Got: f0154d7...`, even though the pin was correct (Modrinth's API
  and a fresh download both give `9d7788...`). `seed-data` had restored the
  old 5.12.0 jar from NFS, and the artifact getter writes into an existing
  file without truncating it. 5.12.1 is 558 bytes smaller than 5.12.0, so the
  result was the new jar followed by the old jar's last 558 bytes (rebuilding
  that by hand gives `f0154d7...` exactly). Retries and a fresh alloc didn't
  help, because the sticky `ephemeral_disk` carried the bad file over each
  time. Any bump to a smaller file would hit the same thing. `seed-data` now
  deletes every managed artifact path after the restore, so each one is
  downloaded fresh.

### 2026-10-04

- **Every download is now a pinned Nomad `artifact`, and the three fetch
  prestart tasks are gone** (`fetch-paper`, `fetch-geyser-floodgate`,
  `fetch-pinned-plugins`). All of them were hand-rolled curl + python3 +
  shasum scripts doing what go-getter already does: fetch a URL, verify a
  checksum, skip if already present. The job spec now has one
  `locals.artifacts` table (destination -> URL + checksum) and a single
  `dynamic "artifact"` block on the main `minecraft` task. The job file
  dropped from 463 to ~330 lines, and the hosts no longer need curl/python3
  to fetch anything.
- **Paper, Geyser and Floodgate are pinned too, not just the Modrinth
  plugins.** Paper is pinned to 26.2 build 129 (sha256, from Fill's
  content-addressed download URL), and Geyser 2.11.3 build 1248 / Floodgate
  2.2.5 build 141 are pinned to exact GeyserMC builds (sha256). Previously
  `fetch-paper` resolved the build from the `paper_version` Nomad Variable,
  and Geyser/Floodgate tracked latest on every restart, so a restart could
  quietly change the server. Every bump is now a reviewed diff instead.
  Floodgate's Spigot build isn't published on Modrinth (only Fabric/NeoForge),
  so both GeyserMC jars come from GeyserMC's own API.
  Trade-off: Bedrock clients auto-update, and a Bedrock protocol change
  locks Bedrock players out until Geyser is bumped, so Geyser bumps need
  prompt merging.
- **Artifacts live on the main task, not a prestart task, on purpose.**
  Nomad fetches a task's artifacts when that task starts, which is after
  `seed-data`'s restore from NFS, so fresh jars always overwrite restored
  copies. Every artifact sets `mode = "file"` and `archive = "false"`;
  otherwise go-getter would unpack the `.zip` datapacks into directories.
  `../alloc/minecraft-data/...` as a destination was confirmed accepted by
  `nomad job validate` (it stays inside the allocation directory).
- **Updates now arrive as PRs** from `.github/workflows/minecraft-updates.yml`
  (see Repo tooling above). Paper only moves within its pinned game version
  (26.2); a game-version bump stays manual, since every plugin and datapack
  has to be re-checked against it.
- The `paper_version` key in the `nomad/jobs/minecraft` Nomad Variable is
  unused now and can be deleted once this is deployed.

### 2026-10-02

- **Moved to Nomadable's `game_servers` group, Java now comes from apt.**
  Constrained to `meta.inventory_groups` containing `game_servers`
  (euler/kepler), keeping the `amd64` constraint as a guard. The
  `fetch-jdk` prestart task is gone: the JRE is now
  `openjdk-25-jre-headless`, installed on that group by Nomadable through
  `additional_apt_packages`, and `start.sh` runs
  `/usr/lib/jvm/java-25-openjdk-amd64/bin/java`. Libraries a job needs are
  host provisioning, not something each job downloads for itself; Ubuntu
  26.04's OpenJDK build was the same 25.0.4.1 that Adoptium served, without
  adding Adoptium's apt repo to nomaduntu. Java now updates with the rest of
  the host's packages instead of to Adoptium's latest 25.x on each fresh
  node. The leftover `/opt/nomad/temurin-jdk` on each amd64 node is unused
  and safe to delete.

### 2026-09-30

- **`start.sh`'s `cleanup()` trap now preserves the real exit code**, instead
  of always reporting 0. Root-caused a live incident: a Nomadable/Ansible run
  against `euler.jellify.app` (bumping the `nomadintosh`/`nomaduntu`
  collection pin) tore down the task's wrapper process without going through
  its own SIGTERM handling, orphaning the backgrounded `java` process — which
  kept `world/session.lock` held. Every subsequent restart's `java` then
  failed instantly with `DirectoryLock: already locked`, but Nomad's UI and
  API only ever showed `Terminated Exit Code: 0`, because `cleanup()`'s last
  line was `rsync ... || true` — under a `trap ... EXIT` with no explicit
  `exit`, the shell reports whatever the trap's own last command returned,
  not the status that actually triggered the trap. Masked the real failure
  through all 5 restart attempts before the job dropped into its 30m backoff.
  Fixed by capturing `rc=$?` as `cleanup()`'s first statement and calling
  `exit "$rc"` at the end, so a crashed `java` now surfaces as a real
  non-zero exit instead of a silent, misleading success. (The orphan itself
  was resolved by hand — `kill` the stray PID on the host, then stop the
  stuck allocation via the Nomad API so a fresh one gets scheduled with a
  reset restart counter, since the client refuses to restart a task that's
  already in backoff.)
- **Removed the self-hosted status page (`minecraft-status` task).** It
  crash-looped the entire allocation: its CSS was embedded in a Python
  f-string using doubled `{{ }}` to escape literal braces, but the file is
  written out through a Nomad `template` block, which runs raw file content
  through Go's `text/template` engine *before* Python ever sees it — Nomad
  parsed `{{ color-scheme: dark; }}` as a template action and failed on the
  hyphen (`bad character U+002D '-'`), which killed the task, which per
  Nomad's group semantics killed its sibling `minecraft` task too. Decided
  not worth re-fixing and maintaining a hand-rolled Java SLP / Bedrock
  RakNet implementation for a cosmetic status page — no solid premade
  alternative exists that's both self-hosted (not a third-party API) and
  independent of the game server process itself (so it can report
  "offline"), so this was cut rather than replaced.
- **BlueMap moved from `minecraft.jellify.app/map` to the bare root.** With
  the status page gone, nothing else needs the root — dropped the
  `PathPrefix(/map)` router rule and the `stripprefix` middleware entirely.
- **Moved off galileo/hopper (macOS/arm64 Mac minis) onto the Ubuntu/x86_64
  jellify nodes** (`kepler`/`fibonacci`/`euler`/`dijkstra`) via a
  `${attr.cpu.arch} == amd64` constraint — the same one `valheim.nomad.hcl`
  already uses. Confirmed via the Nomad API before the move: each of the
  four x86_64 nodes reports ~27600 MHz / ~31300MB fingerprinted capacity,
  comfortably covering the resource bump below; galileo/hopper's own arm64
  fingerprint was a small fraction of that.
- **Resources bumped to 10000 MHz / 16384MB** (was 8 MHz / 6144MB — the old
  numbers were conservative even for a Mac mini). JVM heap raised alongside
  it (`-Xms8G -Xmx14G`, was `-Xms2G -Xmx4G`) to actually use the new
  allocation, leaving ~2GB of the 16GB reservation for off-heap/OS overhead
  rather than handing the JVM the entire thing.
- **Every macOS-specific path/tool updated for Linux**, following this same
  move: `/Volumes/Jellify/minecraft` → `/mnt/jellify/minecraft` (Linux
  jellify nodes mount the same NFS export at a different path — confirmed
  live via SSH to all four nodes); the NFS-mount-wait check's string match
  updated for Linux `mount`'s output format (`" on <path> type nfs"`, not
  macOS's `" on <path> (nfs"`); `fetch-jdk`'s Adoptium download switched
  from `mac/aarch64` to `linux/x64`, and its JDK-present check from
  `$jdk_dir/Contents/Home/bin/java` (macOS bundle layout) to
  `$jdk_dir/bin/java` (Linux tarball's flat layout); dropped an unused
  `HOME=/Users/violet` env var. `shasum`, `rsync`, `curl`, and `mount` were
  all confirmed present on all four target hosts before relying on them.
  `raw_exec` itself was kept (not switched to the `java` driver) even
  though the original macOS-only bug that forced `raw_exec` doesn't apply
  on Linux — it's a proven working setup already, no reason to swap it out.
- **Confirmed, then fixed: the job really was running as root.** Live alloc
  logs on `euler.jellify.app` showed Paper's own
  `YOU ARE RUNNING THIS SERVER AS AN ADMINISTRATIVE OR ROOT USER` warning —
  `raw_exec` tasks with no `user` set inherit the Nomad agent's own user, and
  that agent's systemd unit (as shipped by HashiCorp's apt package) runs as
  root by default for the client role. Fixed at the agent level, not here:
  `nomaduntu` (the Ansible collection managing these hosts) now overrides
  that with a systemd drop-in so the agent — and everything it runs via
  `raw_exec`, this job included — runs as a dedicated non-root `nomad`
  system user instead, matching how `consul` and the macOS/Nomadintosh
  agents already run non-root. See that repo's `CHANGELOG.md` (1.3.0) and
  `roles/nomad/README.md` for the actual change and its tradeoffs. No edit
  needed here — this job never set `user` itself, so it picks up the fix
  automatically once that playbook is deployed.
- **`/mnt/jellify/minecraft` re-permissioned ahead of the deploy.** `chgrp -R
  900` + `chmod -R g+rwX`, done directly (not through either repo) since it's
  live NFS data, not host config or a job spec — gid 900 is what `nomaduntu`
  will pin the new `nomad` service user to (see above); numeric-gid
  ownership works even before that group name exists on the hosts
  themselves, so this didn't need to wait for the `nomaduntu` deploy. Once
  that deploy runs, the `nomad` user lands in the same gid and can write
  here immediately - nothing further needed on this directory.
- Established this CHANGELOG.md as where this kind of history goes from now
  on, instead of long inline `.nomad.hcl` comments.
- **AutoTreeChop 1.7.5 added**, pinned and checksum-verified: fells an entire
  tree from one log break and auto-replants the correct sapling, so chopped
  forest actually regrows instead of leaving permanent stumps. Requested
  directly ("auto regrowth plugin ... trees and other vegetation
  automatically regrow"). Confirmed via Modrinth's API to declare support up
  to game version 26.3, covering the pinned 26.2 build — same margin
  BlueMap's pin has. Chosen over TimberReplant, TreeFalls, RealisticGrowth,
  EzTree, TreeForce, and Auto Crop Replant: most of those hadn't published a
  release declaring 26.2 support yet, and TimberReplant splits an unrelated
  Fabric/Forge mod line and a separate, less mature Bukkit/Paper plugin line
  across the same Modrinth project page, making it easy to pin the wrong
  file. No hard dependencies (protection-plugin/CoreProtect/PlaceholderAPI
  integration is optional) — doesn't need Vault or any other plugin already
  running here.

### 2026-09-29

- **BlueMap v5.28 (Paper build) added**, pinned and checksum-verified,
  originally mounted at `/map` behind a Traefik `PathPrefix` + `stripprefix`
  middleware (superseded above, now at the bare root). Chosen over a
  client-side minimap mod because this server bridges multiple Java
  versions (via ViaVersion/ViaBackwards) and Bedrock (via Geyser/Floodgate)
  — a Fabric/Forge-only minimap mod would only ever work for a subset of
  players. Confirmed via Modrinth's API to declare support up to game
  version 26.3, covering the pinned 26.2 Paper build. Not yet fully
  redeploy-safe as of this writing: BlueMap's own `plugins/bluemap/core.conf`
  needs its `accept-download` flag set (Mojang asset download consent) and
  `webserver.conf`'s port pinned to 8100 to match the network port, but the
  exact generated key names/layout for v5.28 hadn't been confirmed live at
  time of writing. Plan: deploy once the server is empty, let BlueMap
  generate its own defaults, patch the real config by hand/RCON once the
  keys are visible, then fold the confirmed values into an idempotent seed
  step (same `set_prop` pattern `seed-data` already uses).
- **A self-hosted status page was added** (removed 2026-09-30, see above) —
  pinged the server's own Java (SLP handshake) and Bedrock (RakNet
  unconnected-ping) ports directly, both protocols hand-implemented in
  Python's stdlib, specifically to avoid depending on a third-party status
  API/widget.
- **ViaVersion + ViaBackwards v5.12.0 added**, pinned (not always-latest
  like Geyser/Floodgate) specifically because `paper_version` is pinned too
  — a version pin only actually holds the server's protocol version steady
  if the bridge plugins are pinned alongside it. Confirmed via Modrinth's
  API to have a real (non-SNAPSHOT) release declaring Paper 26.2 support.
- **AuraSkills v2.4.0 added** (RPG skills/leveling, formerly "Aurelium
  Skills"). mcMMO was considered and rejected — it isn't distributed via
  Modrinth or Hangar at all (own site + GitHub only), so there was no
  trusted API path to verify a 26.2-compatible build the way everything
  else here is verified.
- **Terralith v2.6.4 and Tectonic v3.0.25 datapacks added**, confirmed
  compatible with Minecraft 26.2 via Modrinth's API, dropped in as `.zip`
  files directly (Minecraft loads zipped datapacks natively).
- **`json.loads(..., strict=False)` fix for PaperMC's Fill API.** Confirmed
  on build 129 for Paper 26.2: PaperMC's commit messages sometimes contain
  raw unescaped newlines, which strict-mode JSON parsing rejects as an
  "Invalid control character" — the try/except around the channel check was
  silently swallowing that as `channel=""` and skipping right past a
  genuinely `STABLE` build down to an older one that happened not to have
  problematic commit text. `strict=False` fixes the root cause; the
  try/except stays as a backstop for a truly malformed response.
- **Plugins directory made persistent** (`/Volumes/Jellify/minecraft/plugins`,
  now `/mnt/jellify/minecraft/plugins`). Originally deliberately ephemeral
  so Geyser/Floodgate always got a fresh dev build on every start, but that
  left nowhere for any *other* plugin to keep its own config/data across a
  restart. `fetch-geyser-floodgate` still overwrites only its own two files
  fresh every start; everything else in the directory is left alone.

### 2026-09-28

- **Local disk (via `ephemeral_disk`, `sticky` + `migrate`) became the
  live/hot copy** instead of the server reading/writing NFS directly. Root
  cause of a real bug where placed blocks were disappearing: the
  NFS-mounted share was causing multi-second main-thread stalls during
  Paper's own level-data saves, confirmed via an in-game thread dump. A new
  `seed-data` task does a one-time restore-from-NFS onto a fresh/empty local
  disk (only when local disk doesn't already have a world — `sticky`/
  `migrate` normally carries the local copy forward across a restart on the
  same host) plus an idempotent `server.properties` upsert.
- **`enforce-secure-profile` set to `false`.** Bedrock players connect
  through Floodgate as virtual accounts with no real Mojang-signed chat
  key, so the default (`true`) left them muted server-side ("Chat disabled
  due to missing profile public key", confirmed live in the server log)
  while Java players chatted normally.
- **`raw_exec` + a wrapper script adopted for the main task**, replacing the
  `java` driver. The `java` driver correctly fingerprinted the real JDK on
  `galileo` but its own executor couldn't actually fork/exec it
  (`operation not permitted`) — confirmed no corresponding TCC denial was
  logged for this one, ruling out a grantable-permission fix; the identical
  command worked fine over plain SSH. Same pattern `keycloak.nomad.hcl`
  already used successfully. (Superseded 2026-09-30: this job now runs
  exclusively on Linux, where this specific bug doesn't apply, but
  `raw_exec` was kept anyway as an already-proven setup.)
- **`fetch-jdk` added**: downloads a portable Adoptium JDK tarball rather
  than relying on a pre-installed JDK or a Homebrew cask. The cask
  (`brew install --cask temurin`) shells out to macOS's privileged
  `installer -pkg`, which needs an interactive Authorization Services
  approval and hung indefinitely over plain SSH (confirmed twice on
  `hopper`) — a different, unfixable-remotely mechanism from the TCC
  prompts below. Pinned to JDK feature version 25 specifically: Paper
  26.1+ requires Java 25+, confirmed the hard way when the first
  end-to-end deploy crash-looped against a JDK 21 fetched before this was
  known.
- **`cd` into the local data dir before launching java**, rather than
  passing every path as a CLI flag and leaving cwd at the task's own
  directory. `ops.json`/`whitelist.json`/ban lists/`usercache.json` have no
  CLI flag — Paper always writes these to cwd — so this is what makes them
  land in the same persistent, synced-back directory as everything else.
  Replaced an earlier `restore-identity-files`/`sync-identity-files`
  workaround that reached into a sibling task's directory (removed, no
  longer needed).
- **Periodic `rsync` sync-back added** (every 120s) to the durable NFS
  copy, covering the whole local data tree. `rsync`'s delta transfer
  instead of a plain `cp`, specifically to avoid pushing the entire world
  over NFS on every tick — that sustained-NFS-write-load pattern is exactly
  what caused the multi-second stalls above. No `--delete`: a file missing
  locally shouldn't get force-deleted from the backup copy. One final sync
  runs on a trapped `EXIT`/`INT`/`TERM` so a deliberate stop/redeploy loses
  nothing beyond the last tick.
- **`spawn-protection` set to `0`** (default 16 blocks non-op
  building/breaking near spawn).
- **RCON exposed internal-only by design**: bound to localhost, never
  registered as a Nomad service, never port-forwarded or routed through
  Traefik. Exists purely so ops tooling (the Chunky pre-gen run below, and
  a possible future whitelist automation) can issue console commands
  without needing `raw_exec` stdin access, which Nomad doesn't expose for
  that driver.
- **Chunky 1.5.3 added** for world pre-generation; its ~5,000-block-radius
  pre-gen run was kicked off once by hand over RCON, not wired into the
  job's own startup logic.

### 2026-09-27

- **First deploy**, to `galileo.jellify.app`, in a new `jellify` Nomad
  datacenter (data on the Jellify NAS, 10.10.37.32, mounted via
  Nomadintosh's `nfs_mounts` role). `violet` turned out to already be UID
  1000 on both jellify hosts, so no UID change was needed despite that
  being the original plan.
- **NFS/network-volume TCC gate hit**: `prepare-data-dir`'s `mkdir -p`
  against the NFS mount hung with zero output/error rather than failing
  fast, confirmed via `log show` as a `kTCCServiceSystemPolicyNetworkVolumes`
  denial against the `nomad` process itself (not the `mkdir` binary) — the
  same command over plain SSH succeeded instantly. Needs a human at the
  physical machine (or an active Screen Sharing session) to grant `nomad`
  access under Privacy & Security → Files and Folders/Full Disk Access;
  can't be scripted. Expected once per new macOS host. (Moot as of
  2026-09-30's move to Linux hosts.)
- **`restore-identity-files` had to be `poststart`, not `prestart`**: Nomad
  doesn't create every task's directory up front for a whole allocation,
  only for the tasks in the currently-active lifecycle tier — as
  `prestart` this failed outright because the main task's own directory
  didn't exist yet at that point.
- **Paper version-resolution channel-check bug found and fixed.** Paper
  runs two version lines side by side (a new `26.x` scheme, at the time
  `ALPHA`-channel, alongside the real stable `1.21.x` line) — a version
  string with no `-rc`/`-pre` suffix isn't enough to tell a real release
  from an alpha one, only the build's own `channel` field is. `26.3` had no
  such suffix but its latest build's channel was `ALPHA`; the naive
  string-based filter picked it as "latest" on the first run. Fixed to walk
  candidates and use the first whose latest build is actually `STABLE`,
  unless a version is pinned explicitly (a deliberate pin isn't
  second-guessed).
- **GeyserMC's `/builds/latest` needs `curl -L`.** That endpoint is a `302`
  redirect to the actual build-number endpoint — without `-L`, `curl -f`
  "succeeds" with an empty body instead of erroring, since a redirect isn't
  itself a failure.
- **`eula.txt` rendered fresh via a plain `template` block on every start.**
  Its content is static (`eula=true`), so there's nothing to lose by not
  persisting it.

## valheim

### 2026-10-02

- **Constrained to Nomadable's `game_servers` group** (euler/kepler) via
  `meta.inventory_groups`, alongside the existing `amd64` constraint, so
  game servers stay off the other amd64 nodes. Already running on kepler,
  so this was an in-place update.

## jerry

No history recorded here yet — `jerry.nomad.hcl` is small and has had no
notable operational incidents so far. Future changes to it should still get
an entry here rather than inline comments, per the convention above.

## actions-runner

### 2026-12-04

- **Changed: runners are org-wide.** Both groups now register through
  `POST /orgs/Jellify-Music/actions/runners/generate-jitconfig` (env
  `GITHUB_ORG`, replacing `GITHUB_REPOSITORY`) instead of the `App` repo's
  endpoint, so `Re-Jellify` and any other org repo can use them. They join
  the org's Default runner group (id `1`), which must allow public
  repositories for `App` to keep them.
- **Changed: `jellify/actions-runner/GITHUB_PAT` needs a new token.** The
  old one was scoped to `Jellify-Music/App` (Administration: read and
  write); the org endpoint needs an org-owned fine-grained PAT with
  **Self-hosted runners: read and write**. Swap the key before deploying.

### 2026-11-18

- **Fixed: a runner that failed once never came back.** lovelace (the
  renamed betelgeuse) was missing `/opt/github-actions`, so `start.sh`'s
  `mkdir -p "$HOME"` failed on its first run. By then it had already
  deleted `secrets/github_pat`, and since Nomad renders templates once per
  allocation, every one of 65+ restarts died reading the missing file. The
  2026-10-26 fix below only covered API errors. Now:
  - The macOS `start.sh` checks the runner binary, copies it and creates
    its directories *before* touching the PAT.
  - Both groups read the PAT from the rendered file the first time (and
    delete it, as before), and from the host's Consul agent
    (`CONSUL_HTTP_ADDR`) after a task restart. Any failure now heals on the
    next restart once its cause is fixed. If Consul itself is down,
    `start.sh` exits and Nomad retries later.
  - The macOS group sends the PAT to `curl` on stdin like the Linux group,
    so it's no longer in `curl`'s argv.
  - `/opt/github-actions` itself is now created by Nomadable
    (`directories__github_runners`) rather than by hand.
- **Note: deleting the PAT file doesn't keep it from CI.** Consul has no
  ACLs, so any workflow step can read `jellify/actions-runner/GITHUB_PAT`
  from the local agent (`127.0.0.1:8500` on macOS, the host IP from a Linux
  container). Reading it from Consul after a restart therefore exposes
  nothing new. Keeping it from CI for real needs Consul ACLs (or Nomad
  workload identity with Vault/Nomad Variables).

### 2026-10-26

- **Fixed: galileo's runner stuck offline after one failed API call.** When
  the 2.338.1 bump rolled out on 2026-10-25, galileo's first
  `generate-jitconfig` call got a 409 from GitHub (most likely a runner-name
  clash with the outgoing allocation). `set -e` exited `start.sh`, and by
  then it had already deleted `secrets/github_pat`. Nomad doesn't re-render
  templates on a task restart, so every restart after that died reading the
  missing file. That was 480+ restarts and nothing registered, while the
  allocation sat in `pending`. A failed `generate-jitconfig` now retries
  inside the loop, where the PAT is still in memory, instead of exiting.
  Runner names also get a `$RANDOM` suffix so two registrations in the same
  second can't clash. Both groups had the same bug.

### 2026-10-04 (Linux runners)

- **Added `actions-runner-linux`: x64 Linux runners on Ubuntu hosts in
  `github_runners`** (`fibonacci` and `dijkstra` to start), labelled
  `self-hosted,Linux,X64`. They run the official
  `ghcr.io/actions/actions-runner` image under the docker driver instead of
  copying the macOS group's host-toolchain setup: nomaduntu has no roles
  for that toolchain, and the macOS group depends on `plutil`, Homebrew and
  `/Users/violet` paths. Same JIT loop and PAT. Differences: JSON parsed
  with `jq`, the PAT passed to `curl` on stdin, `start.sh` runs as root and
  empties `/etc/sudoers` before running each job as `runner` (the image's
  passwordless sudo would let any job read the PAT), and leftover `runner`
  processes are killed between jobs. 16 GiB of memory, because the App's
  `gradle.properties` gives Gradle an 8 GiB heap by itself (`-Xmx8192m`)
  for Android release builds.
- **macOS group renamed `actions-runner` -> `actions-runner-macos`**, and
  its `darwin` constraint moved from the job into the group. Renaming a
  group stops its allocations and places new ones, so applying this
  restarts the runners on `galileo` and `hopper` (any CI job running at
  that moment is cancelled).

### 2026-10-04

- **UTF-8 locale (`LANG`/`LC_ALL` = `en_US.UTF-8`).** Nomad starts the
  runner with no locale, and CocoaPods then fails `pod install` with
  `Unicode Normalization not appropriate for ASCII-8BIT`. That broke the
  App's first `maestro-ios` run on these runners (Jellify-Music/App#1443).
  The App's `install-pods` action now sets the locale itself too, but other
  tools (Ruby, Python, `xcodebuild` output) expect one as well, and
  GitHub-hosted macOS runners always have one.

### 2026-10-03

- **Ruby 4.0 on `PATH` (`/opt/homebrew/opt/ruby@4.0/bin`).** For the App's
  iOS jobs (CocoaPods and fastlane through bundler) once they move to these
  runners. The App's shared `install-pods` action uses `ruby/setup-ruby` only
  on GitHub-hosted runners, pinned by its `ios/.ruby-version`; here the
  version comes from Nomadable's `ruby@4.0` formula, which tracks the same
  major.minor. The versioned opt path stays on 4.0 when Homebrew's plain
  `ruby` moves to a newer line.
- **Node 24 on `PATH` (`/opt/homebrew/opt/node@24/bin`).** The Android
  build needs `node` even though the App repo standardizes on bun: React
  Native's Gradle plugin bundles the JS and resolves autolinking with it.
  Workflows got it from `actions/setup-node` until now; the runners now
  have Homebrew's `node@24` instead, so `setup-node` was dropped from the
  Maestro workflow (Jellify-Music/App#1468). `node@24` is keg-only and the
  LTS line, so a `brew upgrade` won't move the build to a new major.

### 2026-10-02

- **Rewritten: runners are now fully managed by this job.** Previously the
  runner was downloaded and registered by hand on each host
  (`/opt/github-actions`, a persistent registration named after the host)
  and Nomad only started its `run.sh`. Now Nomadable pre-warms the runner
  at `/opt/actions-runner/current` (Renovate-tracked there), and `start.sh`
  copies it into the allocation and loops over single-use [JIT registrations](https://docs.github.com/en/rest/actions/self-hosted-runners#create-configuration-for-a-just-in-time-runner-for-a-repository),
  using a PAT from Consul KV (`jellify/actions-runner/GITHUB_PAT`). The
  `_work` folder is wiped before every job.
- **Why the runner isn't an `artifact`:** the first deploy of this rewrite
  downloaded it with one, and every allocation failed with `tar archive
  contains too many files: 4097 > 4096` (go-getter's decompression limit).
- **`service` with `count = 2` → `system` constrained to
  `meta.inventory_groups` containing `github_runners`.** Prompted by hopper
  silently having no runner: its `raw_exec` driver wasn't healthy when
  version 7 deployed (2026-10-01), the deployment hit its progress deadline,
  and a failed deployment stops Nomad placing the missing allocation even
  after the node recovered (`nomad job eval` placed nothing). A system job
  has no deployment to get stuck, and `count = 2` never had a
  `distinct_hosts` constraint anyway. The `arm64` constraint is gone (the
  group membership is the real constraint); `darwin` stays because the `env`
  paths are macOS-specific.
- **Runner state moved out of violet's home.** `HOME` is
  `/opt/github-actions/home` and the tool cache
  `/opt/github-actions/toolcache`, so Gradle caches, AVDs and bun's install
  cache (previously ~18 GB per host under `/Users/violet`) live in one tree.
  bun's cache is cleared once it passes 10 GB.
- **Toolchain is now Ansible-managed and version-pinned** (Nomadable
  `github_runners` group vars → Nomadintosh's `homebrew_packages`,
  `release_archives` and `android_sdk` roles): bun via
  `oven-sh/bun/bun@<version>`, Maestro under `/opt/maestro/current`,
  `openjdk@17` as `JAVA_HOME`. The App's self-hosted workflows stopped
  installing bun, Maestro and the JDK themselves.

### 2026-09-30

- **Brought under Terraform**, migrated from the `Nomadintosh` Ansible
  collection's `github_actions` role (a Jinja2 `.j2` template rendered to
  `actions-runner.nomad.hcl` on the host and registered via `nomad job run`),
  which was removed 2026-09-05 once job deployment moved out of Ansible.
  `galileo.jellify.app`'s inventory entry still shows `gh_actions.enabled:
  true` in that repo (`hopper.jellify.app` runs it too, just not reflected
  there) - this file is the same job, just brought under Terraform rather
  than a fresh spec. `count`, `resources`, and the env block were taken from
  the job as actually registered (`GET /v1/job/actions-runner` on
  `cassiopeia`, confirmed running on both `galileo`/`hopper`), not from the
  removed Ansible role's defaults, which had drifted (the role's own
  default was `memory = 10240`; the live job has been running at `cpu = 16`,
  `memory = 8192` for a while, presumably tuned by hand after the role was
  removed) - no restart policy is set either, matching the live job, which
  never had one and just runs on Nomad's own service-job default
  (`attempts = 2`, `interval = "30m"`, `delay = "15s"`, `mode = "fail"`).
- **Added an explicit `arm64`/`darwin` constraint**, which the live job
  doesn't have (`Constraints: null` in the API response) - it only ever
  landed on `galileo`/`hopper` because `gh_actions` was enabled by hand on
  exactly those two hosts, not because of any scheduler-enforced rule. Made
  explicit so the job can't drift onto one of the amd64 Ubuntu jellify
  nodes (kepler/fibonacci/euler/dijkstra, added for valheim/minecraft) if
  the cluster's node pool changes - the runner needs to build for
  Android/iOS, which is why it has to be this specific arch/OS combination
  and not just "any jellify node."
