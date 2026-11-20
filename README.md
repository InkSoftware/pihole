# Pi-hole

Docker Compose setup for [Pi-hole](https://pi-hole.net/) behind a Traefik reverse proxy.

## Requirements

- Docker with Compose v2.30+ (uses `secrets: environment`)
- A running Traefik instance on the `pihole` network's host, with a `websecure` entrypoint and a `strict-path@file` middleware

## Setup

```sh
cp .env.example .env
# edit .env: set DOMAIN, PIHOLE_DNS_BIND(_V6), allowlists and WEB_PASSWORD
docker compose up -d
```

The web UI is served at `https://<DOMAIN>/admin/`, restricted to `IPV4_ALLOWLIST` / `IPV6_ALLOWLIST`.
DNS is exposed on port 53 (TCP/UDP) on the addresses in `PIHOLE_DNS_BIND` and `PIHOLE_DNS_BIND_V6`.

## Configuration

All settings live in `.env`; see `.env.example` for the full list.

## Updates

Dependabot opens weekly PRs to bump the pinned image tag in `docker-compose.yml`.

## Data

Pi-hole state is stored in the named volume `pihole_etc`.
