# Diagnostics

Open **Settings > Diagnostics** to inspect the running Pinchflat-ngx instance.

<a id="upcoming-fixes-not-released"></a>

## Fixes

Merged in [PR #159](https://github.com/TheBadFella/Pinchflat-NGX/pull/159)
([commit b6bc6f9](https://github.com/TheBadFella/Pinchflat-NGX/commit/b6bc6f9e3d143c6c545c7f61decf5cd7dc1569e5)), included in **2026.11.0**.
The change repairs the **Retryable** and **Discarded** tabs under
**Failed Jobs**. In releases through `2026.10.20`, clicking **Discarded** may leave the Retryable
content visible. On **2026.10.20**, use **Home > Job Queue** to inspect discarded jobs and
open **Error Details**. The tab fix does not reset, retry or delete jobs.

The same change removes the periodic 30-minute job recovery rule. Long-running indexing and
download jobs can exceed that interval without failing; the old rule could requeue them while
they were still running. Interrupted jobs are still recovered before the job runner starts on
application restart. This does not retry previously discarded jobs automatically. Read their
errors before using the existing reset/retry controls.

## Before reporting a problem

1. Confirm that the container is healthy with `docker compose ps`.
2. Review recent output with `docker compose logs --tail 200 pinchflat-ngx`.
3. Open **Settings > Diagnostics** and run the relevant integrity checks.
4. Check the queue diagnostics for running, retryable, or discarded jobs.
5. Record the Pinchflat-ngx image tag and yt-dlp version.

Remove client secrets, cookies, tokens, local paths, and private media details before attaching logs to an issue.

## Non-root startup and JavaScript runtime

**Available in 2026.11.3, merged in [PR #212](https://github.com/TheBadFella/Pinchflat-NGX/pull/212), commit [36c299d](https://github.com/TheBadFella/Pinchflat-NGX/commit/36c299d8c174adc28436170c9d372c08af0700e2). Not included in stable 2026.11.2.**


These checks apply when the container runs with `user: 'UID:GID'`, when it starts as root
with `PUID`/`PGID`, or when an update or download fails after a permission change.

### PUID/PGID settings were rejected

Startup stops before any write and reports the variable. Common causes:

- Only one of `PUID` and `PGID` is set. Set both, or unset both to keep the starting
  identity.
- A value is empty, zero, negative, nonnumeric, or above 2147483647. Use a nonzero
  decimal integer.
- `GID`, `GUID` or `TUID` was used. These are not aliases; use `PUID` and `PGID`.
- `FIX_PERMISSIONS` is set without a root start and both IDs. Remove it, or start as
  root with the pair.
- `FIX_PERMISSIONS` is not `0` or `1`.

The container never falls back to root after a rejected pair.

### The pair conflicts with Docker `user:`

A non-root container that sets `PUID`/`PGID` must already run as those exact IDs. If the
message says the requested pair does not match the starting identity, remove Docker's
`user:`/`--user` or set it to the same IDs. The pair does not override `user:`.

### Ownership preparation is unavailable

A matching non-root start reports that ownership preparation is unavailable. That is
expected: only a root start can create directories or change ownership. Prepare the host
bind mounts for the selected UID/GID, or start the container as root with `PUID`/`PGID`
and let startup prepare them.

### Permission repair failed or was rejected

`FIX_PERMISSIONS=1` validates the repair roots before changing anything. It rejects:

- protected system roots such as `/`, `/etc`, `/usr`, `/app` and `/bin`;
- a `CONFIG_PATH` or `TZ_DATA_PATH` that overlaps `MEDIA_PATH`;
- symlinked roots or ancestors;
- nested mounts under a repair root.

Fix the path configuration and start again. Nothing is changed when preflight rejects the
configuration.

A later filesystem error can leave a partial repair. The message names the repair root and
says that some files may be unchanged. Read-only storage, NFS root-squash, SMB and
ACL-controlled mounts commonly cause this. Stop other writers, back up the data, correct
the mount, then rerun. There is no root fallback.

Only `CONFIG_PATH` and the configured `TZ_DATA_PATH` are repaired recursively. The media
and download tree is never repaired recursively; only its top-level destination directory
is prepared. Overridden extras, metadata, log, backup and staging directories outside the
config tree receive top-level preparation only.

### Permission check fails at startup

The message names the path and the running `uid:gid`, for example:

```text
Pinchflat-ngx cannot write to "/downloads" (uid:gid 99:100)
```

Startup stops before migrations and before jobs run. Check the process identity and the
path:

```sh
ls -ld ./config ./downloads
docker compose exec pinchflat-ngx sh -c 'ps -o pid=,uid=,gid=,args= -p 1; grep -E "^Cap(Eff|Prm|Inh|Amb|Bnd):" /proc/1/status'
```

PID 1 is the process left by the final `exec`, so it shows the identity the application
actually uses. `docker compose exec` may itself start a shell as root when the container
started as root; inspect PID 1 instead of the shell.

The host directory behind each bind mount must be writable by that UID/GID. Changing
ownership inside the image does not change the mount. Stop other writers and back up the
data before changing ownership; avoid a blanket recursive `chown -R` or `chmod -R` on an
existing library. A path override such as `MEDIA_PATH`, `TMPFILE_PATH`,
`DOWNLOAD_STAGING_PATH` or `POSTGRES_BACKUP_PATH` must point at a writable location.

### Runtime directory is rejected

Startup refuses `/tmp/pinchflat-runtime-<uid>` or its `bin/yt-dlp` when the path is a
symlink, is owned by another UID, has group/world permissions, or is not readable,
writable and searchable by the running UID. It does not repair the path or fall back to
root. Remove the rejected directory only after checking why it exists, then start the
container again. Do not point `PINCHFLAT_RUNTIME_DIR` at a shared or world-writable
location.

If `TMPDIR` is set to a symlink, a foreign-owned directory, or a directory the UID cannot
write, startup fails. Unset it to use the private `tmp/`, or point it at a directory owned
by the running UID.

### JavaScript runtime checks

Images include QuickJS-NG `0.18.0`. Check the interpreter and the packaged yt-dlp:

```sh
docker compose exec pinchflat-ngx /usr/local/bin/qjs --version
docker compose exec pinchflat-ngx yt-dlp --version
```

The yt-dlp version must support `--js-runtimes`. Confirm it parses the packaged selection:

```sh
docker compose exec pinchflat-ngx \
  yt-dlp --ignore-config --no-js-runtimes --js-runtimes quickjs:/usr/local/bin/qjs
```

This command is expected to exit with status 2 and print
`You must provide at least one URL`. It must not print `no such option` or
`unsupported JavaScript runtime`. The application adds the same flags after user and
plugin config locations.

There is no Deno fallback and no remote EJS component download. If `qjs` is missing or
fails to run, downloads that need JavaScript solving fail rather than silently switching
runtimes.

### An update was refused

An update is validated before replacing the working yt-dlp binary. A log line beginning
`Refusing to replace yt-dlp:` means the existing executable was kept and the temporary
candidate was removed. The message includes the failed check. Common causes are a missing
or broken `qjs`, a candidate that returns an empty `--version`, or a candidate that does
not accept `--js-runtimes`.

### Restart and recreation

`docker compose restart` keeps the private yt-dlp copy, including a completed update.
Recreating the container reseeds the image's version, then the boot update policy
re-applies the configured version. Check **Settings > Diagnostics** or the startup logs for
the active yt-dlp version and update policy.

See [Installation](Installation#file-permissions) for Compose examples and
[Environment variables](Environment-Variables#container-identity) for the identity and
path controls.

## Queue controls

For item-level failure explanations, actual queue states, Retry Now/Force Retry and replacement safety, start with [download recovery](Download-recovery). For deletion after a cutoff or retention expiry, use [retention and protection](Retention-and-protection).

Read the job's error before changing it: repeated authentication, rate-limit or filesystem errors usually need their root cause fixed first.

**Available in 2026.11.2:** Under **Failed Jobs**, **Reset All Retryable Jobs** makes retryable work available immediately while preserving attempt counts and error history. **Reset All Discarded Jobs** gives jobs that exhausted their attempts another chance. These are separate actions with confirmations and apply to all jobs in the chosen state, across worker types, including jobs beyond the displayed rows. Neither action resets currently executing jobs.

Individual reset/requeue controls remain available. **Requeue** stops the current job and submits a fresh copy behind waiting work; use it carefully for a genuinely hung or blocking job. Deleting a discarded job removes its queue record; it does not repair the underlying failure. Startup recovery handles jobs interrupted by shutdown.

Lower download concurrency in Settings if YouTube rate-limits the server. Rate-limit and similar bot-challenge
responses are treated as transient download failures, not as a permanent download block. If a
`YT_DLP_*_WORKER_CONCURRENCY` environment variable is set, it overrides the interface until removed.

On Home and source media tables, **Retry Now** retries a transient failure. **Force Retry** can attempt a permanent
failure. Failed history can be filtered by All, Transient, or Permanent. In **2026.11.2**, separate **Retry Transient Failed** and **Force Retry Permanent** bulk controls cover all sources on Home or the current source on its failed-media tab. See [bulk retry scope and limits](Download-recovery#retry-failed-downloads-in-bulk).

## PO-token provider

**Settings > Diagnostics** includes a PO-token provider card. With `POT_PROVIDER_URL` unset, the provider is disabled
and yt-dlp arguments stay unchanged. When a URL is set, use **Test Provider** to hit the provider's bounded `/ping`
endpoint. The UI never displays tokens.

## yt-dlp plugin failures

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179).

yt-dlp can skip a plugin that fails to import and continue. Commands through the app's yt-dlp runner scan their output and log import failures at error level with a `[yt-dlp plugins]` prefix, naming the module and available Python error.

If an Apprise server is configured in Settings, one notification is sent per distinct reported failure within an hour. Concurrent reports share the cooldown. Failed notification attempts remain retryable on a later report; application restarts reset the cooldown.

Missing Python dependencies are not installed by archive upload. For an incompatible plugin, remove it and retry the affected work. See [yt-dlp plugins](yt-dlp-plugins#limits-and-recovery). These alerts report detected import errors, not every possible plugin malfunction.

## Getting help

For connection tests and scan behavior on Plex, Jellyfin and Emby, see [media-server refresh](Media-server-refresh). For management API 401 responses, see [API access](API-access).

Use the repository's [bug report form](https://github.com/TheBadFella/pinchflat-ngx/issues/new?template=bug_report.md) for
Pinchflat-ngx-specific regressions. Use the [Upstream Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki) for behavior
shared unchanged with upstream.
