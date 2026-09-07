# Backups and restore

The `/config` mount contains the SQLite database, logs, cookies, metadata, and application state. Back it up as one
unit. The `/downloads` mount contains media and can use a separate schedule according to its size and value.

## Create a consistent backup

For a simple filesystem backup, stop the container before copying `config`:

```sh
docker compose stop pinchyt
cp -a ./config ./config-backup-YYYY-MM-DD
docker compose start pinchyt
```

Adjust the service name and paths to match your Compose file. Backup software may use an atomic filesystem or volume
snapshot instead, but the snapshot must include the SQLite database and its WAL files from the same point in time.

Do not treat a copy of only `pinchflat.db` taken from a running WAL-mode database as a complete backup.

## Restore

1. Stop the container with `docker compose down`.
2. Move the current config directory aside instead of overwriting it.
3. Restore the complete backup to the path mounted at `/config`.
4. Confirm its ownership and permissions.
5. Start the same PinchYT image version that created the backup.
6. Run `docker compose up -d` and inspect container health and logs.

Verify several sources, media paths, Settings, and **Settings > Diagnostics** before deleting the old config directory.

## Test restores

Periodically restore into an isolated container with a different host port and copied or read-only media storage. Never
point a restore test at the active config directory.
