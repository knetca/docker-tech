# docker-tech

A small Docker Compose stack: a few web utilities behind Caddy.

## Contents

- [Services](#services)
- [Layout](#layout)
- [Usage](#usage)

## Services

| Service | Image / build | Purpose |
|---|---|---|
| caddy | `caddy:2-alpine` | TLS termination (automatic certificates), reverse proxy, static file hosting |
| wifiqr | `bndw/wifi-card` | WiFi QR code generator |
| pwgen | `jocxfin/pwgen` | Password generator |
| visualsubnetcalc | `ckabalan/visualsubnetcalc` | Visual subnet calculator |

Only Caddy publishes ports (80, 443/tcp, 443/udp). Everything else is reachable only on the compose network.

Image tags are pinned in `docker-compose.yml`. Review them occasionally.

## Layout

```
.
├── docker-compose.yml
├── config/caddy/Caddyfile
└── volumes/                  # runtime state, do not commit
    ├── caddy/data/           # certificates and ACME state
    └── caddy/config/
```

Add `volumes/` to `.gitignore`.

## Usage

Requirements: Docker with the Compose plugin, DNS records pointing at the host, and inbound TCP 80 and 443 reachable (needed for ACME certificate issuance).

1. Edit `config/caddy/Caddyfile` and replace the site hostnames with your own.

2. Start the stack:

   ```
   docker compose up -d --build
   docker compose ps
   ```

3. Validate and reload Caddy after config changes:

   ```
   docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

Notes:

- Compose reads the `docker-compose.yml` in the current directory. `docker compose ls` shows which file a project uses.
- Adding a volume mount to an existing service requires `docker compose up -d <service>`. A Caddy reload does not add mounts.
