# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Choose the forwarded port when starting a session. The VM defines the allowed targets in `TUNNEL_TARGETS`; the agent reports their ports and only ever forwards to one of them. Agent 0.2.0; optional fields, so old and new versions work together.

### Changed
- The agent reports `targetPort` in its sync and the tunnel card shows the real forwarded port (optional field, so older agents keep working).
- `update-agent.sh` now does `git fetch` + `git reset --hard @{upstream}` instead of `git pull`, so local changes to tracked files can no longer block an update (they are discarded).
- Tunnel card notice no longer hardcodes port 8080 (the target port is now configurable).
- `install-agent.sh` and `update-agent.sh` accept `--port N` to set the local port the tunnel forwards to (`TUNNEL_TARGET_URL`).
- The demo app is now local-dev only (port 18080) and is no longer installed on the VM, so it cannot take port 8080 from OpenWebUI. The tunnel still targets `http://localhost:8080` by default. Re-running `install-agent.sh` removes the demo app from VMs installed earlier.
- Event stream timestamps show date and time (`HH:mm:ss - DD MMM YYYY`); client date formatting now uses `dayjs`.

### Added
- `TUNNEL_NO_TLS_VERIFY` (default `false`): passes `--no-tls-verify` to `cloudflared` so `TUNNEL_TARGET_URL` can be an `https://` origin with a self-signed/internal certificate.
- Cloudflare Worker (Hono) API: agent sync, agent WebSocket nudges, control, events, login/logout, health.
- `AgentHub` Durable Object (SQLite): desired state, status, capped event log, offline alarm, login rate limiter.
- Single-page "Holo-HUD" UI (Vite, React, Tailwind, SWR + Axios, Motion): lock/unlock in place, reactor control,
  status, tunnel, and event panels, an animation for every action, full-screen layout, reduced-effects mode.
- Python agent: Quick Tunnel manager, HTTPS sync client, WebSocket nudge listener, reconciler with start backoff.
- Demo app, systemd units, installer/update scripts, optional QUIC sysctl tuning.
- GitHub Actions: `ci.yml` (web, agent and shell checks on pull requests and non-`main` branches) and
  `deploy.yml` (build + deploy to Cloudflare on push to `main`, without re-running tests).
- Documentation (`docs/`), four ADRs, and `CLAUDE.md` for AI agents. graphify knowledge-graph setup.

- Session length: starting a tunnel requires choosing 1, 2, 4, 8 or 12 hours in a modal. The tunnel stops
  automatically when time is up (server-side alarm plus a local deadline in the agent); the UI shows a countdown.
- `scripts/gen-secret.sh` works on Windows too (falls back from `openssl` to Python, `/dev/urandom` or PowerShell).

### Notes
- The web test setup uses `@cloudflare/vitest-plugin` (successor of the deprecated `vitest-pool-workers`).
- `deploy.yml` uploads Worker secrets with `wrangler secret bulk` after `wrangler deploy` instead of the
  `wrangler-action` `secrets:` input, so the order (deploy, then secrets) is explicit.
