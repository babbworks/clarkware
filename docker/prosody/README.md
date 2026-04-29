# Prosody XMPP Server — Clark IPE

Prosody runs as a Docker container. The only file you need to provide is `prosody.cfg.lua` — everything else is handled by the image.

## What the image provides

- Prosody server binary + all standard modules
- `mod_muc` (multi-user chat rooms)
- `mod_mam` (message archive — full history replay)
- `mod_smacks` (stream management — resumable sessions)
- `mod_bosh` + `mod_websocket` (browser-compatible transports)
- `mod_register` (in-band account registration)

## TLS certificates (dev)

The config references certs at `/etc/prosody/certs/clark.local.key` and `.crt`.
In dev with `c2s_require_encryption = false` these are not required for the IPE to work.

To generate self-signed certs for local testing:

```bash
docker exec clark-prosody prosodyctl cert generate clark.local
```

This creates certs in `/var/lib/prosody/` inside the container. Mount them or copy them to `docker/prosody/certs/` and add a volume mount in compose.yml if you want them to persist across container rebuilds.

## User account provisioning

Accounts are provisioned automatically by the Clark API server when operators log in
(via `IdentityService` → `prosodyctl adduser`).

To manually create an account:

```bash
docker exec -it clark-prosody prosodyctl adduser alice.chen@clark.local
```

To list all accounts:

```bash
docker exec clark-prosody prosodyctl shell -- user:list()
```

## Ports

| Port | Purpose |
|------|---------|
| 5222 | XMPP client-to-server (operators, future chat app) |
| 5269 | XMPP server-to-server (federation — not used in Phase 1) |
| 5347 | XMPP component protocol (Clark API server bridge) |
| 5280 | HTTP: BOSH, WebSocket, admin API |

## Room scheme

Rooms are managed by `RoomManager` in `@clark/messaging`:

| Room JID | Purpose |
|----------|---------|
| `job.{id}@conference.clark.local` | Per-job channel |
| `issue.{id}@conference.clark.local` | Per-issue thread |
| `zone.{id}@conference.clark.local` | Zone-wide channel |
| `ws.{id}@conference.clark.local` | Workstation channel |
| `agent.{name}@conference.clark.local` | AI-assisted conversation |

## Future chat app

The chat app connects to Prosody directly:
- Native XMPP: port 5222
- Browser (WebSocket): `ws://clark.local:5280/xmpp-websocket`
- Browser (BOSH): `http://clark.local:5280/http-bind`

Users authenticate with their Clark username and password (same credentials, synced on login).
