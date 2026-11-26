# Installation

Pinchflat-ngx publishes Linux images for `amd64` and `arm64` at `ghcr.io/thebadfella/pinchflat-ngx`. Docker selects the correct
architecture automatically.

## Before you begin

Install Docker Engine with Docker Compose and create two writable host directories:

- `config` stores the SQLite database (SQLite image), logs, metadata, cookies, application state, and in-app PostgreSQL dumps when that image is used.
- `downloads` stores downloaded media.

Keep `config` on a local disk when possible. SQLite's default WAL journal mode is not designed for most network file
systems.

The `latest` image uses SQLite. A separate `latest-postgres` image uses PostgreSQL. Pick one image; the adapter is
built into the image and is not a runtime switch on the SQLite tag.

## Docker Compose

Create a directory for Pinchflat-ngx and save this as `compose.yaml`:

```yaml
services:
  pinchflat-ngx:
    image: ghcr.io/thebadfella/pinchflat-ngx:latest
    container_name: pinchflat-ngx
    environment:
      TZ: America/Regina
    ports:
      - '8945:8945'
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    restart: unless-stopped
```

Replace `America/Regina` with an [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones),
then start Pinchflat-ngx:

```sh
docker compose up -d
docker compose ps
```

Open `http://localhost:8945`. The first startup may take a short time to report `healthy`.

## Unraid

For a fresh SQLite installation, use the [Pinchflat-NGX Docker template](https://raw.githubusercontent.com/TheBadFella/Pinchflat-NGX/master/templates/pinchflat-ngx.xml). If you already run upstream Pinchflat on Unraid, follow [the migration guide](Migrating-from-Pinchflat#switch-on-unraid) to keep your library.

1. In **Apps**, search for Pinchflat-NGX. If the listing is not available yet, save the linked XML as `/boot/config/plugins/dockerMan/templates-user/my-pinchflat-ngx.xml` on Unraid. Then go to **Docker > Add Container** and select the saved Pinchflat-NGX template.
2. Keep **Appdata** on local Unraid storage. Set **Downloads** to a writable host share or folder. These two paths should be separate. Choose a different **WebUI Port** if host port `8945` is already in use.
3. Set **Time Zone**, apply the template and open **WebUI** from the container menu. After your first download, verify it appears in the host folder you selected.

If startup or a download fails, check the container logs and the host share permissions. Confirm both paths are mounted read-write and that the container can write to them. Report Pinchflat-NGX issues on [GitHub](https://github.com/TheBadFella/Pinchflat-NGX/issues).

## PostgreSQL image

To start a **new** installation on PostgreSQL, use `ghcr.io/thebadfella/pinchflat-ngx:latest-postgres` and set
`DATABASE_ADAPTER` plus `DATABASE_URL`. Current images expect PostgreSQL 18:

```yaml
services:
  pinchflat-ngx:
    image: ghcr.io/thebadfella/pinchflat-ngx:latest-postgres
    container_name: pinchflat-ngx
    environment:
      DATABASE_ADAPTER: postgres
      DATABASE_URL: ecto://pinchflat-ngx:change-me@postgres/pinchflat-ngx
      TZ: America/Regina
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - '8945:8945'
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    restart: unless-stopped

  postgres:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: pinchflat-ngx
      POSTGRES_PASSWORD: change-me
      POSTGRES_USER: pinchflat-ngx
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U pinchflat-ngx -d pinchflat-ngx']
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - postgres-data:/var/lib/postgresql
    restart: unless-stopped

volumes:
  postgres-data:
```

The PostgreSQL image creates and migrates its own schema. It does not copy an existing SQLite database. PostgreSQL 16
or earlier volumes are not compatible with PostgreSQL 18 as-is; dump and restore, or follow an explicit major-version
upgrade, before reusing that data.

Keep using `latest` for an existing SQLite installation until you have migrated its data separately. In-app PostgreSQL
dumps are documented in [Backups and Restore](Backups-and-Restore).

## Optional PO-token provider

Leave this unset unless YouTube presents SABR or authentication problems. Add a bgutil-compatible provider on the
Compose network and set `POT_PROVIDER_URL` to its internal URL, for example `http://pot-provider:4416`. Do not publish
the provider's port. Start it with the compose profile you assign to that service.

Pinchflat-ngx images include the matching bgutil yt-dlp plugin. **Settings > Diagnostics** reports a bounded `/ping` health
check and never displays tokens. See [Environment Variables](Environment-Variables) and
[yt-dlp's PO-token guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide).

## Optional local download staging

Set `DOWNLOAD_STAGING_PATH` to an absolute path inside the container when downloads should finish on local disk before
their completed files are transferred to `/downloads`. Unset keeps the existing direct-to-library behavior.

Mount a local directory at that path. Staging and `/downloads` may be on different filesystems. The path must be
writable and different from the media root. See [Environment Variables](Environment-Variables).

## Pin a release

`latest` follows the newest published release. For a controlled deployment, replace it with a tag from the
[releases page](https://github.com/TheBadFella/pinchflat-ngx/releases). A pinned tag makes upgrades and rollbacks predictable.

## File permissions

**Available in 2026.11.3, merged in [PR #212](https://github.com/TheBadFella/Pinchflat-NGX/pull/212), commit [36c299d](https://github.com/TheBadFella/Pinchflat-NGX/commit/36c299d8c174adc28436170c9d372c08af0700e2). Not included in stable 2026.11.2.**

The container starts as root (`0:0`) by default. Startup supports three identity
modes:

1. **Legacy root** (default): neither `PUID` nor `PGID` is set. Startup behaviour is
   unchanged.
2. **Direct Docker user**: set Docker's `user: 'UID:GID'` (or `docker run --user
   UID:GID`). Startup runs as that identity and checks the mounted paths. Privileged
   ownership preparation is not available.
3. **Root preparation then drop**: start as root and set both `PUID` and `PGID`.
   Startup validates the pair, prepares the configured application directories,
   optionally repairs existing application-state ownership, and permanently drops to
   `PUID:PGID` before runtime setup, migrations and the application.

`PUID` and `PGID` are the only supported names. `GID`, `GUID` and `TUID` are not
aliases. Both values must be nonzero decimal integers no greater than 2147483647.
The numeric identity does not need an entry in `/etc/passwd`.

### Prepare directories and drop privileges

```yaml
services:
  pinchflat-ngx:
    image: ghcr.io/thebadfella/pinchflat-ngx:latest
    environment:
      TZ: America/Regina
      PUID: "1000"
      PGID: "1000"
      # FIX_PERMISSIONS: "1" # explicit repair of existing application state
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    restart: unless-stopped
```

When the container starts as root and both IDs are set:

- `PUID` and `PGID` are validated before any filesystem change.
- Setting only one of them, an empty value, zero, a negative or nonnumeric value, an
  ID above 2147483647, or an unsupported `FIX_PERMISSIONS` value stops startup before
  any write.
- Missing top-level directories are created and changed to `PUID:PGID`:
  `CONFIG_PATH`, `MEDIA_PATH`, the SQLite `DATABASE_PATH` parent, `EXTRAS_PATH`, the
  `LOG_PATH` parent, `POSTGRES_BACKUP_PATH`, `METADATA_PATH`, `TZ_DATA_PATH` and the
  optional `DOWNLOAD_STAGING_PATH`. The image's dedicated
  `/etc/elixir_tzdata_data` directory is included when it exists.
- **Existing descendants are not changed by default.** Existing root-owned files can
  still block startup. Use `FIX_PERMISSIONS=1` or repair them explicitly after a
  backup.
- After preparation, startup drops to `PUID:PGID` with `setpriv`, clears root
  capabilities and retains nonzero supplementary groups supplied through
  `group_add`. Group `0` is discarded.
- Runtime setup, permission probes, migrations and Pinchflat then run as `PUID:PGID`.
  The private runtime directory is created after the drop, by the selected user.

### `FIX_PERMISSIONS`

`FIX_PERMISSIONS` defaults to `0`. Only `0` and `1` are accepted, and it is valid only
when the container starts as root with both `PUID` and `PGID` set.

With `FIX_PERMISSIONS=1`, startup recursively repairs ownership of application state:

- `CONFIG_PATH`;
- the configured `TZ_DATA_PATH` (including `/etc/elixir_tzdata_data` when configured).

It does **not** recurse into `MEDIA_PATH` or any download tree. Only the top-level
download destination is prepared. Directories outside those two repair roots, such as
an overridden extras, metadata, log, backup, staging or PostgreSQL backup path, get
top-level preparation only.

The repair changes ownership, not file contents or permission modes. Before the first
change it rejects:

- protected system roots such as `/`, `/etc`, `/usr`, `/app` and `/bin`;
- a `CONFIG_PATH` or `TZ_DATA_PATH` that overlaps `MEDIA_PATH`;
- symlinked roots or ancestors;
- nested mounts under a repair root.

A rejected configuration stops without writing. A later `chown` failure is reported as
a partial repair; startup does not continue with root fallback. Repair can be slow on
large trees and can fail on read-only storage, NFS root-squash, SMB or ACL-controlled
mounts. Stop other writers and back up the data first.

Ownership changes apply to the host files behind a bind mount. They do not repair
storage-server ACL rules, root-squash settings or read-only mounts.

### Direct Docker `user:`

Docker's native `user:` value works without `PUID`/`PGID`:

```yaml
services:
  pinchflat-ngx:
    image: ghcr.io/thebadfella/pinchflat-ngx:latest
    user: '99:100'
    environment:
      TZ: America/Regina
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    restart: unless-stopped
```

The same value works with `docker run --user 99:100`. There is no separate non-root
image. The UID does not need an entry in `/etc/passwd`.

If you combine `user:` with `PUID`/`PGID`, the actual starting UID and GID must match
the pair. A mismatch stops startup before any write. A matching pair uses the direct
path and reports that privileged ownership preparation is unavailable. Leaving
`PUID`/`PGID` unset is simpler when you use `user:`.

`user:` changes the container process identity. It does not configure a rootless Docker
daemon. See the [rootless mode documentation](https://docs.docker.com/engine/security/rootless/)
if you need that separate host-level change.

### Prepare host directories

- `./config`, `./downloads`, and any path you override must be writable by the selected
  UID and GID.
- With `PUID`/`PGID`, root can prepare the top-level directories in the container. The
  host bind mount must still allow `chown`; read-only, NFS root-squash, SMB and
  ACL-controlled mounts may reject it.
- Add supplementary groups when shared media storage needs them:

  ```yaml
  services:
    pinchflat-ngx:
      user: '99:100'
      group_add:
        - '1000'
  ```

  The same `group_add` groups are retained after a `PUID`/`PGID` privilege drop. Group
  `0` is never retained.
- Stop other writers and back up the data before changing ownership. Do not run a blanket
  recursive `chown -R` or `chmod -R` over an existing library; it can change files you did
  not intend to touch.
- `UMASK` defaults to `022` and is applied after the identity is selected. Override it
  only when your storage layout requires different permissions.

### What startup checks

Before migrations and the web server, startup checks that it can write to the paths the
application actually uses:

- media, metadata, extras, temporary files and tzdata;
- the parent directory of the log file;
- the parent directory of the SQLite database, or the PostgreSQL backup directory;
- the download staging directory when configured;
- the directory containing `yt-dlp`, so updates can replace it.

Each check writes a unique hidden probe file and removes it. Existing files are not
touched. A failure exits with the exact path and the running `uid:gid`, and no jobs start.
The message also lists the matching path environment variables.

### Private runtime directory

Startup creates `/tmp/pinchflat-runtime-<uid>/` with `bin/`, `home/` and `tmp/` owned by
the running UID with mode `0700`. This happens after a `PUID`/`PGID` privilege drop, so the
tree is owned by the selected user, not root.

- `/usr/local/bin/yt-dlp` stays a root-owned `0755` seed. Startup copies it to
  `bin/yt-dlp` only when that file does not exist yet, then prepends `bin/` to `PATH`.
- Existing runtime directories, the yt-dlp copy, and the seed target are checked for
  symlinks, foreign ownership, group/world permissions and unreadable modes. Startup
  refuses to use an unsafe path. It does not chown, chmod or fall back to root.
- `HOME` is preserved when it is an existing writable directory other than `/`.
  Otherwise it becomes the private `home/`.
- `TMPDIR` becomes the private `tmp/` when it is unset or `/tmp`. An explicitly set
  `TMPDIR` must be a real directory owned by the running UID and writable; otherwise
  startup fails. Python and the JavaScript challenge solver then use that directory.

`TMPFILE_PATH` defaults to `<TMPDIR>/pinchflat/data`, outside the private `bin/`
directory. An explicit `TMPFILE_PATH` still takes precedence.

`PATH`, `HOME` and `TMPDIR` are set before the release loads runtime configuration, so
`MEDIA_PATH`, `CONFIG_PATH`, `METADATA_PATH`, `EXTRAS_PATH`, `LOG_PATH`, `TZ_DATA_PATH`,
`DATABASE_PATH`, `DOWNLOAD_STAGING_PATH` and `POSTGRES_BACKUP_PATH` keep working as
overrides. An unusable override fails the permission check with its path.

### Restart and recreation

- `docker compose restart` keeps `/tmp/pinchflat-runtime-<uid>/bin/yt-dlp`, so a completed
  update stays in place.
- Recreating the container (`docker compose up --force-recreate`, an image update, or a
  new container) removes that runtime tree. Startup seeds the image's yt-dlp again, then
  the boot update policy re-applies the configured version. Until that job finishes, the
  container runs the baked-in version.
- The runtime directory is separate from application temporary-data cleanup. Cleanup of
  `TMPFILE_PATH` does not delete the active yt-dlp copy.

### QuickJS-NG instead of Deno

Images from 2026.11.3 include QuickJS-NG `0.18.0` at `/usr/local/bin/qjs` as yt-dlp's
JavaScript runtime. Deno is no longer installed. Node remains in the image only as a
build tool for assets.

The application passes
`--no-js-runtimes --js-runtimes quickjs:/usr/local/bin/qjs`
after user and plugin config locations. A base or plugin config file therefore cannot
select a missing runtime or disable JavaScript solving. There is no remote EJS component
download.

The upstream MIT license notice is installed at
`/usr/share/licenses/quickjs-ng/LICENSE`.

### yt-dlp updates

An update is written to a sibling candidate file and validated before it replaces the
working executable. Validation requires:

- the packaged `qjs` to run `--version`;
- the candidate to return a non-empty `--version`;
- the candidate to accept `--no-js-runtimes --js-runtimes quickjs:<path>` during real
  option parsing, not only the short `--version` path.

If validation fails, the previous executable stays in place and the candidate is removed.
The update policy keeps its existing stable, nightly, frozen, nightly-until-stable and
pinned behaviour. The direct nightly fallback writes to a sibling file in the writable
runtime `bin/` directory, validates it, and renames it into place.

## Secure the web interface

An unconfigured installation does not require a login. Before publishing Pinchflat-ngx through a reverse proxy, configure
either:

- `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD`; or
- [OIDC single sign-on](OIDC-Single-Sign-On).

The reverse proxy must support WebSocket connections for live interface updates. Use HTTPS whenever credentials or
session cookies cross an untrusted network.

See [Environment variables](Environment-Variables) for the remaining deployment controls.

## Moving from upstream Pinchflat

For an existing upstream installation, follow [Migrating from Pinchflat](Migrating-from-Pinchflat). An optional [config backup and rollback guide](Backing-up-config-before-migration) is available separately.

<a id="upcoming-plugin-management"></a>

## Plugin management

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179). The bgutil PO-token plugin is already bundled; the new Settings installer refuses duplicate bundled modules. Continue using `POT_PROVIDER_URL` for the provider. See [yt-dlp plugins](yt-dlp-plugins) for optional third-party packages.
