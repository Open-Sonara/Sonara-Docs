# Installing Sonara

Sonara runs as a set of Docker containers. You need Docker Engine 24+ with the Compose plugin (or Docker Desktop, Portainer, Unraid, TrueNAS SCALE, Synology Container Manager).

> **Status:** The current release is on [Sonara's releases page](https://github.com/Open-Sonara/Sonara/releases); use 1.0.1 or later (1.0.0 doesn't start with a blank `SONARA_SECRET_KEY`). Images are on GitHub Container Registry (`ghcr.io/open-sonara/sonara-server`, `-web`, `-gateway`) for `linux/amd64` and `linux/arm64`. `SONARA_VERSION` picks the tag: a version such as `1.0.1` stays put until you change it, `latest` follows releases, and `edge` follows the main branch.

## 1. Standard Linux / Docker Desktop

```bash
mkdir sonara && cd sonara
curl -fsSLO https://raw.githubusercontent.com/Open-Sonara/Sonara/main/docker-compose.yml
curl -fsSL  https://raw.githubusercontent.com/Open-Sonara/Sonara/main/.env.example -o .env
# Edit .env: set SONARA_DB_PASSWORD and the paths to your music
docker compose up -d
```

Open `http://<your-server>:8080` and follow the setup wizard:

1. **Administrator** — create the first account.
2. **Music library** — pick folders inside `/data/music` (your `SONARA_MUSIC_PATH`). Mark existing collections read-only; create an empty *managed* library for music Sonara acquires.
3. **Audio preferences** — formats, streaming quality, transcoding, organization template.
4. **Integrations** — optional providers and their availability.
5. **Background processing** — scan schedule, sync frequency, concurrency.
6. **Done** — review storage, services and integration status.

Check status at any time with `docker compose ps` (all services should become `healthy`).

## 2. Storage

Everything lives under `/data` inside the containers:

| Container path | Host path (`.env`) | Contents |
|----------------|--------------------|----------|
| `/data/music` | `SONARA_MUSIC_PATH` | Your music. Add `:ro` to the mount in `docker-compose.yml` for read-only. |
| `/data` | `SONARA_DATA_PATH` | Sonara's own folders below. **Back this up.** |
| `/data/config` | (inside the data path) | Configuration and the secret key. |
| `/data/artwork`, `/data/cache` | (inside the data path) | Artwork and thumbnails; the transcode cache. |
| `/data/backups` | (inside the data path) | Sonara's backups ([BACKUPS.md](BACKUPS.md)). |
| `/data/downloads` | (inside the data path) | Acquisitions in progress (temporary files). |
| `/data/inbox` | (inside the data path, or its own mount) | Music to sort into the library (Sonara Inbox). |
| `/data/quarantine` | (inside the data path) | Files that need review before they enter the library. |

Any of them can live elsewhere: add a volume for that container path in `docker-compose.yml` (for example `- /mnt/fast/sonara-cache:/data/cache`). Sonara only changes ownership of its own folders (`config`, `artwork`, `cache`, `backups`, `downloads`, `quarantine`), never of `/data/music` or `/data/inbox`.
| named volume `postgres-data` | — | Database. Sonara backs it up itself (daily, into `/data/backups`); see [BACKUPS.md](BACKUPS.md). |

Multiple music locations: mount each under `/data/music` (e.g. `/mnt/disk1/music:/data/music/disk1` and `/mnt/disk2/flac:/data/music/flac:ro`) and add each folder in the wizard, as libraries of their own (a library at `/data/music` itself would overlap them). To use other locations, set `SONARA_LIBRARY_BASES` (comma-separated container paths). A folder for downloads next to a `/data/music` library is mounted the same way: `/mnt/user/media/sonara-obtained:/data/obtained` with `SONARA_LIBRARY_BASES=/data/music,/data/obtained`.

**Coming from an earlier development build** that mounted music at `/music`: change the volume to `/data/music` (and drop the old `/downloads` volume; downloads now live in `/data/downloads`), start Sonara, then point the library folders at the new path:

```bash
docker compose run --rm api library relocate --from /music --to /data/music --dry-run   # check
docker compose run --rm api library relocate --from /music --to /data/music
```

Files keep their relative paths, so nothing is rescanned from scratch. Alternatively keep the old mount and set `SONARA_LIBRARY_BASES=/music`.

Music can also live on network shares, S3-compatible services and module storage, set up later in Settings → Storage ([STORAGE.md](STORAGE.md)). **Cloud gateway (optional):** for strict transfer limits on a Cloudflare R2 bucket, a Cloudflare Worker in [`deploy/cloud-gateway`](https://github.com/Open-Sonara/Sonara/tree/main/deploy/cloud-gateway), deployed to your Cloudflare account rather than with Docker ([STORAGE.md](STORAGE.md#strict-limits-with-the-cloud-gateway)).

## 3. Permissions (PUID / PGID)

Sonara's server containers drop root privileges and run as `PUID:PGID`. Files Sonara writes (data, downloads, managed libraries) are owned by that user. Sonara never changes ownership of your music folders.

| Platform | Typical values |
|----------|----------------|
| Unraid | `PUID=99`, `PGID=100` |
| Synology | the UID/GID of your DSM user (`id <user>` over SSH) |
| TrueNAS SCALE | `apps` user `568:568`, or your dataset owner |
| Linux | your user (`id -u`, `id -g`) |

A managed library must be writable by this user.

### Hardware video transcoding (optional)

Music videos that browsers can't play are converted by the `worker` container. To convert on a GPU, choose the encoder in the video settings (`hardware_acceleration`) and give the worker the device:

```yaml
  worker:
    # Intel Quick Sync or VA-API (Intel/AMD): the render device, readable by PUID's group
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "${RENDER_GID:-105}"   # getent group render | cut -d: -f3
    # NVIDIA NVENC instead (needs the NVIDIA Container Toolkit):
    # deploy:
    #   resources:
    #     reservations:
    #       devices: [{ driver: nvidia, count: 1, capabilities: [gpu, video] }]
```

`GET /api/v1/videos/hardware` (and the Videos settings page) shows which hardware encoders the image's FFmpeg offers and the last time one failed. When a hardware encoder fails, the video is converted in software instead, so playback never depends on the GPU. VA-API uses `SONARA_VIDEO_VAAPI_DEVICE` (default `/dev/dri/renderD128`).

## 4. Reverse proxy

Sonara exposes one HTTP port (default 8080). Terminate TLS in your existing proxy and forward everything (including WebSockets) to it.

**Nginx Proxy Manager:** new proxy host → forward to `sonara-host:8080`, enable *Websockets Support*, request an SSL certificate, enable *Force SSL*.

**Traefik (labels on the gateway service):**
```yaml
    labels:
      - traefik.enable=true
      - traefik.http.routers.sonara.rule=Host(`music.example.com`)
      - traefik.http.routers.sonara.entrypoints=websecure
      - traefik.http.routers.sonara.tls.certresolver=letsencrypt
      - traefik.http.services.sonara.loadbalancer.server.port=8080
```

**Caddy:**
```
music.example.com {
    reverse_proxy sonara-host:8080
}
```

Set `SONARA_PUBLIC_URL=https://music.example.com`. If your proxy is not on a private network range, add its address to `SONARA_GATEWAY_TRUSTED_PROXIES` and `SONARA_TRUSTED_PROXIES` so client IPs (used for rate limiting, audit logs and telling listeners at home from remote ones) are correct.

**Keep secrets out of your proxy's logs.** Some clients send secrets where a proxy may log them. Guests of a [Blend](BLEND.md#guests) send their token in the `X-Blend-Guest` header, and the guest page posts a link's token in the body of `POST /api/v1/public/blends/join` and `/api/v1/public/blends/invitation`. People who open a link to someone's statistics ([Sonara Insights](INSIGHTS.md)) send its token in the `X-Insights-Link` header. Subsonic apps put their password, token, salt or API key in the address (`p`, `t`, `s`, `apiKey`), and so do storage event notifications (`token`), signed links (`sig`) and sign-in answers (`code`, `state`). Sonara's own gateway (`deploy/gateway/Caddyfile`) deletes the `X-Blend-Guest`, `X-Insights-Link`, `X-Csrf-Token` and `Referer` headers from its log and hides those parameters. A proxy in front of it should do the same: don't log request headers or bodies, and mask those parameters if it logs addresses. For nginx, keep `$http_x_blend_guest` and `$http_x_insights_link` out of `log_format`. Traefik's access log drops headers by default (`accessLog.fields.headers.defaultMode`); keep it so, or set `accessLog.fields.headers.names.X-Blend-Guest=drop` and `accessLog.fields.headers.names.X-Insights-Link=drop`. Don't add the part of an address behind `#` to any redirect: a guest link and a link to statistics (`/shared#…`) keep their token there.

**Don't add framing headers of your own.** Sonara says which pages other websites may show in a frame: none, except the [widgets](DEVELOPERS.md#widgets) under `/api/v1/public/widgets/` and the cards people put on other websites from Insights, under `/api/v1/public/insights/embeds/`. Those say themselves who may frame them (`Content-Security-Policy: frame-ancestors`). A proxy that adds `X-Frame-Options` or its own `Content-Security-Policy` to every answer breaks them; leave both headers out for these two paths. Their addresses (`/api/v1/public/insights/embeds/<token>.svg` and the others) hold a token that anyone can read in the website they're on, so Sonara's gateway doesn't hide it in its log.

If the server is reachable from the internet **before** you finish the wizard, set `SONARA_SETUP_TOKEN` so nobody else can claim the administrator account.

## 5. Platforms

Sonara is several containers (gateway, web, api, worker, scheduler, PostgreSQL, Valkey), so every platform runs it from the Compose file. The images are multi-architecture (`linux/amd64` and `linux/arm64`), so ARM boards and ARM NAS models work the same way.

Ready-made files for each platform below (the compose file, a `.env.example` with that platform's paths and user IDs, and a TrueNAS renderer) are in **[Open-Sonara/Sonara-NAS](https://github.com/Open-Sonara/Sonara-NAS)**.

### Portainer

1. *Stacks → Add stack*, name it `sonara`.
2. Build method *Repository* (`https://github.com/Open-Sonara/Sonara-NAS`, reference `refs/heads/main`, compose path `docker-compose.yml`), or *Web editor* with the contents of `docker-compose.yml`. Use the web editor if you want to change the file, for example to add `:ro` to the music volume.
3. Under *Environment variables*, add at least `SONARA_DB_PASSWORD`, `SONARA_MUSIC_PATH` and `SONARA_DATA_PATH`, plus `PUID`/`PGID` (the owner of your music files) and `SONARA_VERSION` (e.g. `1.0.1`). Use absolute host paths: Portainer runs Compose inside its own container, so relative paths such as `./data` don't end up where you'd expect. Anything else from `.env.example` can go here too.
4. *Deploy the stack*. The first start runs the database migrations; wait until every container is *healthy*, then open `http://<host>:8080`.

Updating: set `SONARA_VERSION` to the new version, then *Update the stack* with *Re-pull image* on. If you use `latest`, *Pull and redeploy* is enough.

### Unraid

There's no single-container Community Applications template, because Sonara needs several cooperating containers. Use the **Compose Manager** plugin (Community Applications → *Docker Compose Manager*):

1. *Docker* tab → *Compose* → *Add new stack* `sonara`, then *Edit stack* → *Compose file* and paste `docker-compose.yml`.
2. *Env file*:
   ```
   SONARA_DB_PASSWORD=<a long random password>
   SONARA_MUSIC_PATH=/mnt/user/media/music
   SONARA_DATA_PATH=/mnt/user/appdata/sonara/data
   PUID=99
   PGID=100
   SONARA_PORT=8080
   ```
3. *Compose up*. The WebUI is `http://<unraid-ip>:8080`.
4. For read-only access to your collection, change the music volume in the compose file to `${SONARA_MUSIC_PATH}:/data/music:ro`, and add a separate writable share for a managed library (for example `/mnt/user/media/sonara:/data/music/managed`).

Keep `appdata` on the cache pool. The database lives in the `postgres-data` volume inside Docker's image (`docker.img` or the Docker directory); include it in your backups, or use Sonara's own backups (see [BACKUPS.md](BACKUPS.md)), which land in `/mnt/user/appdata/sonara/data/backups`.

### Synology DSM 7.2+ (Container Manager)

1. Create `/volume1/docker/sonara/data` in File Station, and note your music share, for example `/volume1/music`.
2. Find your user's IDs over SSH with `id <user>`, or use the defaults below and give that user read access to the music share.
3. *Container Manager → Project → Create*: path `/volume1/docker/sonara`, *Create docker-compose.yml*, and paste the file. Then add a `.env` next to it (File Station or SSH) with:
   ```
   SONARA_DB_PASSWORD=<a long random password>
   SONARA_MUSIC_PATH=/volume1/music
   SONARA_DATA_PATH=/volume1/docker/sonara/data
   PUID=1026
   PGID=100
   ```
4. Build and start the project. Use *Control Panel → Login Portal → Advanced → Reverse Proxy* to put HTTPS in front (enable the WebSocket headers under *Custom Header → Create → WebSocket*).

ARM-based models (for example the *j* and *play* series) use the arm64 images automatically, though low-memory models (1–2 GB) will be slow at audio analysis. Turn analysis off in Settings → Library if needed.

### TrueNAS SCALE 24.10+ (Electric Eel)

1. Create a dataset, for example `tank/apps/sonara/data`. Give the `apps` user (568) write access, and read access to your music dataset.
2. *Apps → Discover Apps → ⋮ → Install via YAML*, name it `sonara`, and paste `docker-compose.yml` with the variables written out. TrueNAS doesn't read a `.env` file, so replace each `${VAR:-default}` with your value:
   - `SONARA_DB_PASSWORD` in both the `x-server` and `postgres` sections
   - volumes such as `/mnt/tank/apps/sonara/data:/data` and `/mnt/tank/media/music:/data/music:ro`
   - `PUID: "568"` and `PGID: "568"`
3. Save. The app shows in *Installed*; open `http://<truenas-ip>:8080`.

On older TrueNAS SCALE releases (Dragonfish and earlier), use the Dockge or Portainer catalog app and follow the Portainer steps.

### Raspberry Pi and other ARM boards

Use a 64-bit OS (Raspberry Pi OS 64-bit, Ubuntu Server arm64). A Pi 4 or 5 with 4 GB or more runs Sonara comfortably for personal libraries. Store the database and `/data` on an SSD rather than the SD card. Transcoding and audio analysis are CPU-bound, so lower `SONARA_WORKER_CONCURRENCY` to 2 on a Pi.

## 6. Updating

```bash
docker compose pull
docker compose up -d
```

Database migrations run automatically when the `api` container starts. Before it updates the database, Sonara writes a recovery point of it to the backup folder (the pre-upgrade backup) and doesn't start if that fails. For a backup with your files too, run **Back up now** in Sonara Vault first; see [BACKUPS.md](BACKUPS.md#upgrading-from-sonara-111) and, for restoring, [Recovering a whole server](BACKUPS.md#recovering-a-whole-server).

## 7. Building images locally (development)

```bash
docker build -t ghcr.io/open-sonara/sonara-server:latest server
docker build -t ghcr.io/open-sonara/sonara-web:latest web
docker build -t ghcr.io/open-sonara/sonara-gateway:latest deploy/gateway
docker compose up -d
```
