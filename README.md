# Immich Pocket

A [Pockets](https://github.com/runpockets/pockets) wrapper for [Immich](https://immich.app/) ([immich-app/immich](https://github.com/immich-app/immich)) — a high-performance, self-hosted photo and video management solution.

> [!WARNING]
> Always follow a [3-2-1](https://www.backblaze.com/blog/the-3-2-1-backup-strategy/) backup strategy for your photos and videos.

## Run in Pockets

### From GitHub

1. Install [Pockets](https://github.com/runpockets/pockets).
2. Add this Pocket via **New pocket → GitHub** (`thetoasteth/immich-pocket`) or run:
   ```bash
   pockets add thetoasteth/immich-pocket
   ```
3. Set `DB_PASSWORD` under **Runtime variables** in Pockets.
4. Click **Build & start**.

### From a local clone

```bash
git clone https://github.com/thetoasteth/immich-pocket.git
cd immich-pocket
pockets link .
```

Then configure `DB_PASSWORD` under **Runtime variables** in Pockets and click **Build & start**.

## Runtime Variables

Configure these in Pockets under **Runtime variables** (never commit a `.env` file; see [`.env.example`](./.env.example)):

| Variable | Kind | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `DB_PASSWORD` | Secret | Yes | — | PostgreSQL database password (`A-Za-z0-9` alphanumeric recommended by Immich) |
| `DB_USERNAME` | Plain | No | `postgres` | PostgreSQL database username |
| `DB_DATABASE_NAME` | Plain | No | `immich` | PostgreSQL database name |
| `TZ` | Plain | No | `Etc/UTC` | IANA timezone identifier for container logs and timestamps |
| `IMMICH_VERSION` | Plain | No | `v4.0.0` | Immich container image tag (defaults to `v4.0.0`, or override with a tag like `v4`) |

## Services & Memory Defaults

Defined in [`docker-compose.yml`](./docker-compose.yml) and [`pocket.yaml`](./pocket.yaml) (`pockets.dev/v1alpha2`, `arm64` and `amd64`):

| Service | Image | Default Memory Limit | Notes |
| --- | --- | --- | --- |
| `immich-server` | `ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-v4.0.0}` | `4g` | Primary web & API entrypoint on port `2283` (`/api/server/ping`) |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-v4.0.0}` | `4g` | Smart search, facial recognition, and ML inference (`v2` models by default) |
| `database` | `ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade` | `2g` | PostgreSQL 19 with VectorChord 1.5.0 (`-upgrade` migrates PG 14–18 automatically; `shm_size: 128mb`) |
| `redis` | `docker.io/valkey/valkey:9` | `512m` | Valkey job queue and cache |

## Persistent Volumes

| Volume | Type | Backup Policy | Mount Target |
| --- | --- | --- | --- |
| `immich-library` | `user-selected` | `manual` | `/data` (`immich-server`) |
| `postgres-data` | `managed` | `auto` | `/var/lib/postgresql/data` (`database`) |
| `model-cache` | `managed` | `exclude` | `/cache` (`immich-machine-learning`) |
| `server-cache` | `managed` | `exclude` | `/cache` (`immich-server`) |

## Upgrading to v4.0.0

- **PostgreSQL 14 → 19:** Existing installs migrate automatically on startup via the `-upgrade` Postgres image (a backup of the old cluster is kept in `14.bak` inside `postgres-data`). Back up your database before upgrading.
- **Mobile apps:** Immich mobile apps on `v2` are no longer supported by `v4` servers; update mobile clients to `v3` or `v4`.
- **Machine learning models:** `MACHINE_LEARNING_MODEL_REVISION` now defaults to `v2`, so `immich-machine-learning` will download updated models on first start.
- **Security headers:** Helmet headers (`IMMICH_HELMET_FILE`) are enabled by default in `v4.0.0`. Set `IMMICH_HELMET_FILE` only if you need custom map tile hosts or cross-origin framing.

## Validation

```bash
pockets validate
```

## Links

- [Pockets](https://github.com/runpockets/pockets)
- [Immich Website](https://immich.app/)
- [Immich Documentation](https://docs.immich.app/)
- [Immich Upstream Repository](https://github.com/immich-app/immich)

## License

This Pocket configuration repository is licensed under the [MIT License](./LICENSE). [Immich](https://github.com/immich-app/immich) and its container images are licensed under [AGPL-3.0](https://github.com/immich-app/immich/blob/main/LICENSE).
