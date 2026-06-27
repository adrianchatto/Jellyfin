# Jellyfin

Docker Compose setup for Jellyfin on `172.22.20.5`.

## Paths

- Config: `/mnt/MainDrive/Config/Jellyfin`
- Movies: `/mnt/MainDrive/Movies`
- TV: `/mnt/MainDrive/TV`

Media mounts are read-only inside Jellyfin.

## Deploy

```sh
cp .env.example .env
docker compose up -d
```

Jellyfin will be available at:

```text
http://172.22.20.5:8096
```
