# Installation

PinchYT publishes Linux images for `amd64` and `arm64` at `ghcr.io/thebadfella/pinchyt`. Docker selects the correct
architecture automatically.

## Before you begin

Install Docker Engine with Docker Compose and create two writable host directories:

- `config` stores the SQLite database, logs, metadata, cookies, and application state.
- `downloads` stores downloaded media.

Keep `config` on a local disk when possible. SQLite's default WAL journal mode is not designed for most network file
systems.

## Docker Compose

Create a directory for PinchYT and save this as `compose.yaml`:

```yaml
services:
  pinchyt:
    image: ghcr.io/thebadfella/pinchyt:latest
    container_name: pinchyt
    environment:
      TZ: America/Regina
    ports:
      - "8945:8945"
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    restart: unless-stopped
```

Replace `America/Regina` with an [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones),
then start PinchYT:

```sh
docker compose up -d
docker compose ps
```

Open `http://localhost:8945`. The first startup may take a short time to report `healthy`.

## Pin a release

`latest` follows the newest published release. For a controlled deployment, replace it with a tag from the
[releases page](https://github.com/TheBadFella/PinchYT/releases). A pinned tag makes upgrades and rollbacks predictable.

## File permissions

Both mounted directories must be writable by the user that runs the container. Do not run the container as root solely
to bypass a permissions error; files created as root can become inaccessible to media servers and backup jobs.

The image uses a default `UMASK` of `022`. Override it only when your storage layout requires different permissions.

## Secure the web interface

An unconfigured installation does not require a login. Before publishing PinchYT through a reverse proxy, configure
either:

- `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD`; or
- [OIDC single sign-on](OIDC-Single-Sign-On).

The reverse proxy must support WebSocket connections for live interface updates. Use HTTPS whenever credentials or
session cookies cross an untrusted network.

See [Environment variables](Environment-Variables) for the remaining deployment controls.
