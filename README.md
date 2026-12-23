# restic-bindmounts-compose

Languages: [English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Esperanto](README.eo.md)

A minimal, resilient Docker Compose template to automatically back up host directories (bind mounts) read-only to an S3-compatible storage backend (such as Garage or MinIO) using [restic](https://github.com/restic/restic).

## Features

- No custom image to maintain: uses `alpine:latest` and the official `restic` package.
- Resilient startup: if the network or S3 backend is not ready yet after a host reboot, the container does not enter a crash loop (`crond` starts normally and the backup is simply deferred until the next run).
- Encrypted, incremental, deduplicated read-only (`:ro`) backups.
- Automatic retention policy (`--keep-daily`, `--keep-weekly`, `--keep-monthly`).

## Prerequisites

- Docker and Docker Compose
- An S3-compatible repository reachable over your local network or an encrypted tunnel (e.g. Garage, MinIO)

## Setup

1. Copy `.env.example` to `.env` and fill in your real values:

```bash
cp .env.example .env
chmod 600 .env
```

2. Update the `volumes:` section in `compose.yaml` with the host directories you want to back up (always mounted as `:ro`).

3. Start the container:

```bash
docker compose up -d
```

4. Initialize the restic repository once (if it does not exist yet):

```bash
docker exec restic-bindmounts restic init
```

5. Run a first manual backup to confirm everything works:

```bash
docker exec restic-bindmounts restic backup /data --tag bindmounts --host "$RESTIC_HOST" --exclude "*.log"
docker exec restic-bindmounts restic snapshots
```

## Restore

List available snapshots:

```bash
docker exec restic-bindmounts restic snapshots
```

Restore a snapshot to a temporary directory:

```bash
docker exec restic-bindmounts restic restore latest --target /tmp/restore
```

To restore directly to the host, temporarily mount a destination directory in `compose.yaml` or run `restic` directly on the host with the same `.env` file.

## Security Notes

- Never commit the `.env` file containing `RESTIC_PASSWORD` and your S3 credentials.
- Store a copy of `RESTIC_PASSWORD` outside the backed-up server: without it, snapshots cannot be recovered.
- Prefer HTTPS or an isolated private network to reach the S3 repository.
