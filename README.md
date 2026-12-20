# RGDPS Globe Server

Runs the Globed central server and game server on GitHub Actions, with:
- Portwarp tunnel for the central server (stable `ws://` extra port on the same tunnel, or Cloudflare quick tunnel fallback if `CENTRAL_SERVER_URL` is unset)
- Portwarp tunnel for the game server (`tcp+udp` on the public port from `GAME_SERVER_ADDRESS`, matching the public port)
- Local [GDProxy](https://github.com/dankmeme01/gdproxy) caching proxy for RGDPS (`https://www.rickgdps.xyz/datastore`) so central-server GD API calls go through a token-authenticated local proxy
- Automatic re-queue before the 6-hour GitHub Actions timeout
- Persistent server data via Actions cache (SQLite databases are checkpointed before saving)

## Required repository secrets

| Secret | Description |
|---|---|
| `PORTWARP_AUTH` | Base64-encoded `tar.gz` of the Portwarp CLI `~/.portwarp` login folder |
| `GH_PAT` | GitHub token that can trigger Actions workflows |
| `CENTRAL_SERVER_URL` | Stable public central server URL, e.g. `ws://host.pwrp.cc:12346` (extra Portwarp port mapped to local `4341`/TCP). If unset, a temporary Cloudflare `wss://` URL is created each run |
| `GLOBED_ADMIN_IDS` | Optional comma-separated Geometry Dash **account IDs** to make `super_admins` in `central-data/config/users.toml`, e.g. `1536` |
| `GAME_SERVER_ADDRESS` | Public Portwarp address from the tunnel dashboard, including port, e.g. `udp://host.pwrp.cc:12345` |
| `GLOBED_GS_PASSWORD` | Optional internal game-server password |
| `GDPS_UPSTREAM_URL` | Optional upstream GD API base URL that GDProxy forwards to. Default `https://www.rickgdps.xyz/datastore` |

## Portwarp setup

1. Create a free account at https://portwarp.com.
2. Create a tunnel in the dashboard:
   - Protocol: `UDP + TCP` (or UDP)
   - Local port: **must equal the public port** Portwarp gives you (for example, if the public address ends in `:12345`, set local port `12345`). The workflow reads the listen port from `GAME_SERVER_ADDRESS`, because Qunet's ping advertises the listen port.
   - Enable the tunnel and copy its public address into `GAME_SERVER_ADDRESS`, e.g. `udp://host.pwrp.cc:12345`.
3. Add an **extra port** to the same tunnel for the central server:
   - Protocol: `TCP`
   - Local port: `4341`
   - Copy the assigned public port and set `CENTRAL_SERVER_URL` to `ws://<tunnel-host>:<extra-port>`.
   - Free plan includes 2 extra ports per tunnel, and the extra port stays the same across server restarts.
4. On a machine with a browser:
   ```bash
   curl -fsSL https://portwarp.com/download/install.sh | bash
   pwrp login
   pwrp tunnels
   pwrp connect --all --save --detach
   ```
5. Save the login state as the `PORTWARP_AUTH` secret:
   ```bash
   tar -czf - -C "$HOME" .portwarp | base64 -w0
   ```

## Manual trigger

Actions -> Globed Server -> Run workflow.

## Restarts, disconnects, and data persistence

GitHub-hosted runners have a hard 6-hour job limit. The workflow runs for roughly 5h 40m, then stops the containers, checkpoints and saves the SQLite databases (`db.sqlite`, `features.sqlite`) plus config, and queues the next run.

- Players are disconnected during every restart (usually ~1-2 minutes of downtime). This is unavoidable on GitHub-hosted runners; use a self-hosted runner or VPS if you need 24/7 uptime without restarts.
- Featured levels and player accounts are stored in `globed/central-data/features.sqlite` and `globed/central-data/db.sqlite`, restored from the Actions cache. If they disappear after a restart, check the run log for `Restore server data` / `Inspect restored server data` and make sure the cache was restored and saved.
- `GLOBED_ADMIN_IDS` sets `super_admins` in `central-data/config/users.toml` on every run (for example `1536`). Repo admins can log in to the admin panel without a password. Update the secret and restart the workflow after changing it.
- `users.toml` is generated with the documented defaults (`database_url`, pool size, whitelist/voice/room-name flags, player-count retention, empty punishment reasons). `script_sign_key` is generated once and kept stable across restarts. The example `owner` / `staff` / `supporter` roles are added only when the file has no roles yet; custom roles are preserved.

## Troubleshooting: `Failed to join the level. It is likely unlisted or deleted.`

This error is generated on the joining player's client. Globed only shares the level ID; it does not send the level file. The joining player's Geometry Dash must download the level from **its own GDPS server**.

- Both players must use the same **GDPS URL** (GDPS Switcher / game client), not just the same Globed server URL.
- Both players must be logged in to that GDPS.
- The level must be uploaded and **listed/public**. Editor, local, unlisted, or deleted levels cannot be joined by other players.
- Test with a public community level (not a built-in main level) and confirm the joiner can download it solo.
- If the popup stays on `Fetching level data..`, check whether RGDPS/Cloudflare is blocking `getGJLevels21.php`, disable VPN/proxy on the joiner, and verify the GDPS handles Globed's level-by-ID fetch (`type=26`).
- `GDPS_API_BASE_URL` / `gd_api_base_url` only affects server-side GD API calls (profiles, credits, featured levels). It does not change the joining client's level download.


## GDPS API proxy (GDProxy)

The workflow builds a lightly patched [dankmeme01/gdproxy](https://github.com/dankmeme01/gdproxy) (pinned commit, patch in `gdproxy.patch`) and runs it on `127.0.0.1:3000`:

- Central server `core.toml` is configured with `gd_api_base_url = "http://127.0.0.1:3000/datastore"` and a per-run `gd_api_auth_token`.
- GDProxy forwards requests to `GDPS_UPSTREAM_URL` (default `https://www.rickgdps.xyz/datastore`), caches read-only responses for 1 hour, and requires the generated `Authorization` token.
- The first run builds GDProxy (~1 minute); the build is cached by `actions/cache` for subsequent restarts.

Note: GDProxy runs on the same GitHub Actions runner as the central server, so it uses the runner's outbound IP. If RGDPS/Cloudflare challenges that IP (HTTP 403 `Just a moment...`), either disable the challenge for `/datastore/*.php` on RGDPS, or host GDProxy on a different host/VPS and point `gd_api_base_url`/`gd_api_auth_token` there.
