# Jellyfin

Docker Compose setup for Jellyfin on `172.22.20.5`.

## Paths

- Config: `/home/adrianchatto/appdata/jellyfin`
- Movies: `/mnt/MainDrive/Movies`
- TV: `/mnt/MainDrive/TV`

The Jellyfin config/database stays on local disk for SQLite performance. Media mounts are read-only inside Jellyfin.

## Deploy

```sh
cp .env.example .env
docker compose up -d
```

Jellyfin will be available at:

```text
http://172.22.20.5:8096
```
