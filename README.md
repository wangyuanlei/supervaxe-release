# Supervaxe — Release Mirror (GitHub)

This repository hosts **build artifacts only** (no source code) for Supervaxe, the self-hosted AI customer
service system. Two deployment paths are supported: **native binary** (section 4) and **Docker Compose**
(section 6).

- Latest version: **v1.1.11** (install and upgrade packages published)
- Preferred download: **Release assets** (stable direct links, CDN-backed); files under `v<version>/` are a fallback
- Primary channel for mainland China: Gitee `wangyuanlei2/supervexa-release` (Chinese README)
- Documentation: official documentation center — installation guide and containerized deployment

> The packages are also committed under `v<version>/` because `update.sh` runs `git pull` on the server.
> For a normal download you do **not** need to clone the whole repository.

---

## 1. Install package vs upgrade package

| | Install package | Upgrade package |
|---|---|---|
| File name | `supervaxe-v<version>-linux-x86_64.tar.gz` | `supervaxe-upgrade-v<version>-linux-x86_64.tar.gz` |
| Used for | First-time installation on a **new** machine | Upgrading a system that is **already running** |
| Contents | `supervaxe`, `supervaxe.sh`, `migrations/`, `README.txt` | `manifest.json`, `supervaxe`, `migrations/`, `upgrade.sh`, `README.txt` (**no** `supervaxe.sh`) |
| How to run | extract → `./supervexa init` → `./supervaxe.sh start` | client-side "Version upgrade" page, or run `upgrade.sh` from the package |

The upgrade package has no start/stop script, so it cannot be used for a fresh install; the install package
does not run database migrations. Do not mix them up.

## 2. Download

Release assets (recommended):

```bash
# v1.1.11 install package
wget https://github.com/wangyuanlei/supervaxe-release/releases/download/v1.1.11/supervaxe-v1.1.11-linux-x86_64.tar.gz

# v1.1.11 upgrade package
wget https://github.com/wangyuanlei/supervaxe-release/releases/download/v1.1.11/supervaxe-upgrade-v1.1.11-linux-x86_64.tar.gz

# Download the matching .sha256 file as well (append .sha256 to the file name)
```

Fallback: the same files are committed under `v1.1.11/` in this repository (raw links).

## 3. Verify (required)

```bash
sha256sum -c supervaxe-v1.1.11-linux-x86_64.tar.gz.sha256
```

Each `.sha256` file holds one line: `<64-char sha256>  <file name>`. The built-in upgrade client also verifies
the signed checksum from the official API, so a tampered mirror copy is rejected.

## 4. First-time installation

Prerequisites you must already run: **PostgreSQL, Redis, Qdrant, ffmpeg**, plus a reachable chat model service.

```bash
mkdir -p /opt/supervaxe && cd /opt/supervaxe
tar xzf supervaxe-v1.1.11-linux-x86_64.tar.gz

./supervexa init       # interactive: database / Redis / Qdrant / admin / listen port

# Claim a license.key for this machine code in the customer portal, put it in the same directory

./supervaxe.sh start   # status / restart / stop use the same script
```

- Admin console: `http://<server-ip>:18011/login`
- Health check: `curl -i http://127.0.0.1:18011/health` → 200

## 5. Upgrade

1. **In-product (recommended)**: admin console → "Version upgrade" → check → download → verify → install.
   Checksums come from the signed official API, independent of this repository.
2. **`update.sh` on the server** (assumes the binary lives at `<service-dir>/target/release/supervexa`):

   ```bash
   git clone https://github.com/wangyuanlei/supervaxe-release.git
   cd supervaxe-release
   ./update.sh                            # default service dir /data/work/supervexa
   SVX_DIR=/opt/supervexa ./update.sh     # service installed elsewhere
   ```

   It performs: `git pull` → locate the newest version directory → `sha256sum -c` → back up the old binary →
   stop → extract and replace (syncing `supervexa.sh` when present, old one kept as `supervexa.sh.pre-*`) →
   start → poll `SERVER_PORT` from `.env` (default 18011) for up to 30 seconds.
3. **Manual**: stop the service, extract the upgrade package, run its `upgrade.sh`. It takes a mandatory
   database backup first and applies migrations through the new binary's `migrate` subcommand (never by
   executing `migrations/*.sql` directly, which would corrupt the sqlx ledger).

> Back up before upgrading. Migrations only move forward; rolling back means restoring the data too.

## 6. Docker Compose (full stack: app + PostgreSQL + Redis + Qdrant)

Same application, with the dependencies managed by Compose. Full guide (first-boot sequence, licensing,
backup, FAQ) is in the documentation center under "containerized deployment".

### 6.1 What you need

| Item | Where |
|---|---|
| Docker Engine 24+ and Compose v2 | install yourself (`docker compose version` must work) |
| Image package `supervaxe-cn-1.1.11-amd64.tar.gz` (215 MB, linux/amd64) | **Release assets of this repository** |
| `docker-compose.yml` + `.env.example` | the **`docker/`** directory of this repository |
| Image checksum | `supervaxe-cn-1.1.11-amd64.tar.gz.sha256` on the same Release page |

### 6.2 Import the image, fetch configs, fill in parameters

```bash
sha256sum -c supervaxe-cn-1.1.11-amd64.tar.gz.sha256
gunzip -c supervaxe-cn-1.1.11-amd64.tar.gz | docker load
docker images supervaxe-cn            # tag: supervaxe-cn:1.1.11-11aa5861

mkdir -p /opt/supervaxe-docker && cd /opt/supervaxe-docker
wget https://github.com/wangyuanlei/supervaxe-release/raw/main/docker/docker-compose.yml
wget -O .env.example https://github.com/wangyuanlei/supervaxe-release/raw/main/docker/.env.example
cp .env.example .env
# edit .env: SVX_IMAGE / POSTGRES_PASSWORD / ADMIN_PASSWORD are required
```

Default host ports are **18021 (admin)** and **18022 (H5)**; change them in `.env`. The database, Redis and
Qdrant are not published to the host.

### 6.3 Start and verify

```bash
docker compose up -d
docker compose ps          # all four services (healthy)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18021/health   # expect 200
```

### 6.4 Container-specific notes

- **Machine code** comes from a persistent fingerprint inside the data volume (`/app/data/machine_id`), not
  from host hardware: recreating the container or upgrading the image keeps the same machine code. Moving to
  another server requires migrating the `appdata` volume, otherwise a new license is needed.
- **Upgrade**: load the new image, change `SVX_IMAGE` in `.env`, run `docker compose up -d app`.
- **Backup**: `appdata` volume (`.env`, keys, license, uploads) + `pgdata` volume + Qdrant snapshots.
  `docker compose down` keeps volumes; `down -v` deletes data.

## 7. Versions

| Version | Install package | Upgrade package |
|---|---|---|
| **v1.1.11** | Release asset + `v1.1.11/` | Release asset + `v1.1.11/` |
| v1.0.6 / v1.0.4 / v1.0.3 / v1.0.2 | — | `v<version>/` only |
| v1.0.0 | `v1.0.0/` (no `supervexa.sh`) | — |

Checksums always come from the matching `.sha256` file; hashes are not copied into this table on purpose.

## 8. Licensing

Supervaxe is licensed per machine: each deployment generates a unique machine code on first start and a
matching `license.key` must be issued. Without a valid license the software runs in free mode (H5 channel
only, single administrator). Binary artifacts are public for convenient download; commercial use requires a
purchased license. Do not redistribute license files.

## 9. Other channels

| Channel | Role | Address |
|---|---|---|
| Official download page | current version and all mirrors | official website "Download" |
| Gitee (mainland China) | primary channel, Chinese docs | `wangyuanlei2/supervexa-release` |
| GitHub (this repository) | international / backup, English docs; Docker image lives here | `wangyuanlei/supervaxe-release` |

## 10. FAQ

**Only downloaded the `.tar.gz`, no `.sha256` — can I still install?** Yes, but you lose integrity checking.
Fetch the matching `.sha256` from the same Release.

**`sha256sum -c` reports FAILED?** Incomplete download (interrupted transfer or a rewriting proxy). Re-download
or take the file from another mirror.

**`update.sh` says the service directory does not exist, or health check fails?** Point `SVX_DIR=` at the real
directory, and check `<service-dir>/logs/supervexa.log`. If the service is managed by systemd, the
`supervexa.sh stop/start` calls inside `update.sh` do not apply — upgrade manually or from the admin console.

**Does Docker deployment still need PostgreSQL / Redis / Qdrant / ffmpeg installed?** No. Compose starts the
three dependencies and ffmpeg is baked into the application image; the host only needs Docker.

**Why is the Docker image package not on Gitee?** Gitee has a smaller release-attachment size limit; the image
is published here, configuration files are mirrored in both repositories.

**Is there an ARM (aarch64) build?** Only `linux-x86_64` is published (the Docker image is amd64 as well).
