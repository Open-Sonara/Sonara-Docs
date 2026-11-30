# Sonara Storage

Sonara keeps your music on the server's own disks by default, and that doesn't change: a server with no storage settings works exactly as before. Sonara Storage lets you add other places, called **storage locations**, and use them for music libraries, backups, archives, replicas and cheaper tiers:

- folders on the server, including SMB/CIFS and NFS shares mounted into the container;
- S3-compatible services: Amazon S3, Cloudflare R2, Backblaze B2, Wasabi, MinIO, Garage, Google Cloud Storage (through its S3-interoperable API) and generic S3 endpoints;
- anything a module adds: WebDAV, SFTP and Azure Blob Storage are official modules.

**A track never changes identity when its file moves.** Playlists, likes, ratings and listening history refer to the track, not to where its file lives. Moving a file between locations, keeping extra copies, or caching it locally never creates a second track.

Everything in this guide needs the `storage.manage` permission, which only administrators have. The screens are under **Settings → Storage**; every action is also in the REST API ([API.md, Storage](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md)).

## The pieces

| Piece | What it is |
|-------|------------|
| **Provider** | An account or endpoint plus its credentials: "This server" (built in, can't be removed), an S3 service, or a module's adapter. |
| **Location** | A place inside a provider: a folder on the server, a bucket and prefix, or a module adapter's folder. It has a mode (read-write or read-only), a quota, a priority, a tier (hot, warm, cold, archive), the content it accepts, streaming settings, limits, prices and a health status. |
| **Library location** | A location that holds one library (Settings → Library folders). Every existing library got a local location of its own when you updated. |
| **Copy** | Where a file physically is. Each file has one primary copy and can have more: secondary copies, backups, read replicas and archive copies. |
| **Cache** | Local copies of remote files in `/data/cache/storage`, so they play instantly and keep playing when the service is down. The cache is never scanned and never a library. |
| **Rule** | "When content matches, place it here, keep a copy there, or move it there." Tiering is a rule too. |
| **Job** | A migration or replication, with progress you can follow, pause and resume. |

## Adding a location

1. **Settings → Storage → Providers → Add provider.** Pick the kind and flavor (S3 flavors, module adapters), enter the endpoint and region where they apply, and the credentials. Local folders use the built-in "This server" provider: skip this step.
2. **Settings → Storage → Add a storage location.** Pick the provider, the bucket and prefix (or the folder), the mode, and what the location is for.
3. **Test.** Sonara checks, in order: the endpoint, the credentials, listing, writing a 64 KiB test object (read-write locations only), reading it back whole and as a byte range, a short-lived link (S3), a server-side copy, and deleting the test objects. It shows each step, what the service supports, and anything to fix.
4. **Enable.** A location can only be enabled after a successful test in the last 24 hours. New locations start disabled.
5. **Use it:** add a library on it (in Settings → Library folders, choose "A storage location" instead of a folder), point routing rules at it, replicate to it, or move files to it.

A location can be read-only: Sonara then never writes, moves or deletes anything there, and its write tests are skipped.

## Local disks, SMB and NFS

The built-in "This server" provider covers the container's own filesystem. A local location's folder must be inside a library base (`SONARA_LIBRARY_BASES`), inside `/data`, or inside a folder listed in **`SONARA_STORAGE_LOCAL_BASES`** (comma-separated container paths). Sonara writes atomically (a temporary file, then a rename) and never deletes from a read-only location.

**Network shares.** Mount SMB/CIFS or NFS shares into the container (the [Sonara-NAS compose file](https://github.com/Open-Sonara/Sonara-NAS#network-shares-smbcifs-and-nfs) has examples), list the mount point in `SONARA_STORAGE_LOCAL_BASES` (or in `SONARA_LIBRARY_BASES` for a library), and give the location's provider the SMB or NFS flavor. With those flavors, Sonara:
- gives every filesystem call a timeout (10 seconds), so a hung share makes the location unavailable instead of blocking workers;
- doesn't rely on filesystem events, which don't cross the network (watched folders on shares are checked every minute).

**A share that isn't mounted fails safe.** A library folder that's missing, or empty when it used to hold files, is skipped by scans and nothing is marked missing. Mount libraries you manage yourself read-only (`:ro`).

## S3-compatible services

One adapter serves every S3-compatible service, with a **flavor** for each one's quirks and defaults. Sonara doesn't assume they behave alike: each flavor declares what it supports, and the connection test detects the rest (checksums, versioning, CORS, conditional writes) and stores it.

| Field | Notes |
|-------|-------|
| Endpoint | Derived from the region for flavors with fixed hosts; otherwise required. `https://` unless the endpoint is on a private network you allowed (see [Private endpoints](#private-endpoints)). |
| Region | Required by AWS; fixed for some flavors. |
| Addressing | `auto`, `path` (`https://host/bucket/key`) or `virtual` (`https://bucket.host/key`). |
| Bucket and prefix | Sonara works only under the prefix (for example `sonara/`), so one bucket can hold other data too. |
| Storage class | The class new uploads get (AWS, GCS). |
| Timeouts and retries | Connect 5 s, read 30 s, 3 attempts with backoff from 200 ms, per provider. |
| Custom CA | A PEM certificate for services behind a private CA. Sonara never turns TLS verification off. |

Sonara never makes a bucket public. Uploads above 64 MiB use multipart uploads (16 MiB parts), aborted on failure, and stale multipart uploads under Sonara's prefixes are cleaned up daily.

### Amazon S3 (`aws`)

Virtual-hosted addressing, region required. Supports SHA-256 checksums, versioning, storage classes with archive restore, CORS, short-lived links and conditional writes.

Create an IAM user (or role) for Sonara with access to its bucket and prefix only:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTheBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::my-music"
    },
    {
      "Sid": "ObjectsUnderSonarasPrefix",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:AbortMultipartUpload", "s3:RestoreObject"],
      "Resource": "arn:aws:s3:::my-music/sonara/*"
    }
  ]
}
```

Optional extras, each for one feature:
- `s3:ListBucketMultipartUploads` on the bucket: the daily clean-up of abandoned multipart uploads.
- `s3:GetBucketVersioning` on the bucket: the test reports whether versioning is on.
- `s3:GetBucketCors` and `s3:PutBucketCors` on the bucket: the "Configure CORS" action (see [Direct and proxied streaming](#direct-and-proxied-streaming)).
- To keep listing inside the prefix, add a condition to the first statement: `"Condition": {"StringLike": {"s3:prefix": ["sonara/*"]}}`.

For a library Sonara should only read, make the location read-only and grant only `s3:ListBucket` and `s3:GetObject`: read-only locations skip the write, copy and delete tests.

**Storage classes.** `STANDARD_IA` and `GLACIER_IR` are read immediately. `GLACIER` (Flexible Retrieval) and `DEEP_ARCHIVE` must be restored first: Sonara marks such files **archived** (not missing, not playable), and you restore them from the track's storage panel or a workflow, for a number of days. Restore progress and the expected time are shown only as AWS reports them.

### Cloudflare R2 (`r2`)

Endpoint `https://<account id>.r2.cloudflarestorage.com`, region `auto`. Create an R2 API token with **Object Read & Write**, limited to the bucket; its Access Key ID and Secret Access Key are the credentials. No versioning and no archive classes (Infrequent Access needs no restore). CORS and short-lived links work, and R2 doesn't charge for egress, which suits direct streaming.

### Backblaze B2 (`b2`)

Endpoint `https://s3.<region>.backblazeb2.com` (the region is in the bucket's endpoint, for example `us-west-004`). Create an application key restricted to the bucket, with read and write access; the keyID is the access key and the applicationKey the secret. B2 keeps old versions of every object by default: set the bucket's lifecycle to "Keep only the last version" unless you want them. No archive classes. Checksum support is detected by the test.

### Wasabi (`wasabi`)

Endpoint `https://s3.<region>.wasabisys.com`. Use a sub-user with a policy like the AWS one above. Wasabi charges every object for at least 90 days, even when it's deleted sooner: the flavor sets `minimum_storage_days` to 90 in the location's prices, and cost estimates count it. Don't use Wasabi for short-lived data such as a migration's temporary copies. No storage classes.

### MinIO (`minio`)

Path addressing, region `us-east-1` unless you configured another. MinIO usually runs on your own network: allow private endpoints (below) and use `http://` only there. Checksums are supported, versioning when you turn it on for the bucket, and MinIO can send event notifications (see [Remote libraries](#remote-libraries)).

```bash
mc admin user add myminio sonara '<a long secret>'
mc admin policy create myminio sonara-music policy.json     # the AWS policy above, with your bucket
mc admin policy attach myminio sonara-music --user sonara
```

### Garage (`garage`)

Path addressing, region `garage` (or what `s3_region` says in `garage.toml`). The flavor is conservative: checksums, CORS and versioning are detected by the test, not assumed.

```bash
garage key create sonara
garage bucket allow --read --write --owner music --key sonara
```

### Google Cloud Storage (`gcs`)

Google Cloud Storage isn't a module: Sonara uses its S3-interoperable XML API. Endpoint `https://storage.googleapis.com`, path addressing. Create an **HMAC key** for a service account (Cloud Storage → Settings → Interoperability) and give that account `roles/storage.objectUser` on the bucket; the HMAC access ID and secret are the credentials. Multipart uploads work; `x-amz-checksum` isn't supported, so Sonara verifies by reading back (see [Integrity](#integrity)). Storage classes work, and the `ARCHIVE` class needs no restore: it's readable at once, but reads are expensive, which cost estimates show.

### Other S3-compatible services (`generic`)

Path addressing; nothing is assumed beyond listing, metadata, reading (with ranges), writing and deleting. The test detects the rest. Ceph RGW, SeaweedFS and others work this way.

## Module adapters

Modules add storage Sonara doesn't speak itself. The official ones are in [Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules):

| Module | For |
|--------|-----|
| [WebDAV storage](https://github.com/Open-Sonara/Sonara-Modules/tree/main/webdav-storage) | Nextcloud, ownCloud, NAS WebDAV, Apache, nginx, rclone |
| [SFTP storage](https://github.com/Open-Sonara/Sonara-Modules/tree/main/sftp-storage) | Any SFTP (SSH) server; the host key fingerprint is required and always checked |
| [Azure Blob Storage](https://github.com/Open-Sonara/Sonara-Modules/tree/main/azure-blob-storage) | Azure containers, with an account key or SAS token; sovereign clouds through the endpoint suffix |

To use one:
1. Run the module's container next to Sonara (its README has a compose snippet).
2. **Settings → Modules**: install it from the registry and enter the shared secret.
3. Grant **`storage:adapter`** and enable the module.
4. **Settings → Storage → Add a storage location**: its adapter is now a provider kind. Fill in its settings, test and enable.

Module locations always stream through Sonara (no direct links), and get the same health checks, limits, usage counting and caching as Sonara's own. A paused or disabled module makes its locations unavailable; their files are never marked missing. To write your own adapter, see [MODULES.md, Storage adapters](MODULES.md#storage-adapters).

## Credentials

Credentials are encrypted with Sonara's secret key. They never appear in API responses, logs, audit entries, exports, Flow exports or registry templates: Sonara shows only a hint (the access key's last four characters) and where a credential comes from.

| Kind | What Sonara stores |
|------|--------------------|
| **Static** | The access key and secret, encrypted. |
| **Environment variables** | Only the variables' names (for example `MUSIC_S3_KEY` and `MUSIC_S3_SECRET`); the values are read from Sonara's environment each time they're used. |
| **Secret files** | Only the files' paths, read each time: Docker and Kubernetes secrets under `/run/secrets`, files in Sonara's config folder, or folders listed in `SONARA_STORAGE_SECRET_PATHS`. |
| **None** | For public test endpoints only. |

With Docker Compose secrets, in a `docker-compose.override.yml` next to Sonara's compose file:

```yaml
services:
  api:
    secrets: [music_s3_key, music_s3_secret]
  worker:
    secrets: [music_s3_key, music_s3_secret]
  scheduler:
    secrets: [music_s3_key, music_s3_secret]
secrets:
  music_s3_key:
    file: ./secrets/music_s3_key
  music_s3_secret:
    file: ./secrets/music_s3_secret
```

Then choose **Secret files** with `/run/secrets/music_s3_key` and `/run/secrets/music_s3_secret`. The api, worker and scheduler all need them.

**Rotating a key without downtime:**
1. Create the new key at the provider.
2. Provider → **Add credential**. It starts as *pending*; **Test** it.
3. **Activate** it. The previous one is retired at once, and Sonara drops its open connections.
4. Delete the retired credential, then revoke the old key at the provider.

Adding, activating and deleting credentials are recorded in the audit log, by name, never by value.

## Private endpoints

Sonara refuses endpoints on private networks (MinIO or Garage on your LAN, for example) unless all three of these allow it:
- the setting **Allow private endpoints** (`storage.allow_private_endpoints`, off by default);
- the provider's **Allow private network** switch;
- an administrator with `storage.manage` making the change.

`http://` is accepted only for allowed private endpoints; public endpoints need `https://`. Loopback addresses (127.0.0.1, `localhost`) are always refused: `SONARA_STORAGE_ALLOW_LOOPBACK` exists for development and tests only. Endpoints are checked again whenever Sonara connects, so a name that starts resolving to a forbidden address stops working. For a service with a private certificate authority, paste its CA certificate into the provider instead of using `http://`.

## Direct and proxied streaming

Each location has a **streaming mode**:

| Mode | How a listener gets the file |
|------|------------------------------|
| **Proxied** (default) | Sonara fetches the file and streams it through its own API, with range requests for seeking. Works everywhere; the traffic goes through your server. |
| **Direct** | Sonara checks the listener's permissions, then redirects the player to a short-lived signed link at the provider (valid for the location's link lifetime, 300 seconds by default, between 30 seconds and 7 days). The file doesn't pass through your server. |
| **Auto** | Direct when the player can play the original format, proxied otherwise. |

Direct streaming needs a provider with short-lived links (S3 flavors). It's never used when the file must be transcoded, and module locations are always proxied. Local copies and cached files are always served the usual way.

**Your browser must be allowed to load media from the provider.** Sonara's pages carry a Content Security Policy that only allows media from Sonara itself and from the storage locations set to **Direct** or **Auto**: the web server adds those locations' addresses by itself when it sends a page, so there's nothing to set in the environment. After you switch a location to direct streaming, reload the page once (pages loaded before still have the old list).

On the location's **Streaming** tab, **Check direct playback** loads a short silent test file through a signed link in your browser, to show whether direct playback really works there (CSP and CORS together) and what's missing. If a direct link fails, the player retries through Sonara (`?proxy=1`), so a problem costs one retry, never playback. Expired links are renewed by the player.

The web container asks the API for the addresses at `SONARA_API_URL` (`http://api:8000` by default, as in `docker-compose.yml`). If you run the containers differently and it can't reach the API, or you put a reverse proxy of your own in front of a bucket, list the origins in **`SONARA_CSP_MEDIA_ORIGINS`** (space-separated) on the web and gateway containers, for example:

```bash
SONARA_CSP_MEDIA_ORIGINS=https://my-music.s3.eu-central-1.amazonaws.com https://0123abcd.r2.cloudflarestorage.com
```

**CORS.** Plain playback doesn't need CORS. Visualizers that read the audio (Web Audio) do, and so does the direct playback check. On the location's **Streaming** tab, **Bucket CORS** lists the addresses you open Sonara from (the page's own address is filled in; add others, such as the address at home and the one from outside, separated by spaces) and **Configure CORS** adds one rule allowing `GET` and `HEAD` from exactly those, keeping the bucket's other rules. `SONARA_PUBLIC_URL` is added when it's set, but it isn't needed. Read-only locations and providers without CORS support are left alone. To set it yourself (AWS, R2, MinIO):

```json
[
  {
    "AllowedOrigins": ["https://music.example.org"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedHeaders": ["Range"],
    "ExposeHeaders": ["Content-Range", "Content-Length", "Accept-Ranges", "ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

## Remote libraries

A library can live on any location: in Settings → Library folders, choose "Add a library" and then "A storage location". Sonara indexes what's already there.

**Scans don't download everything.**
- Full scans list every object under the prefix, page by page; incremental scans look only at what changed (size, modification time, ETag or version).
- Tags come from a few ranged reads of each new or changed file, not the whole file. Audio is downloaded only when it's really needed (fingerprinting, analysis), within a daily budget per location (`storage.background_fetch_daily_gb`, 50 GB by default) and the location's own switch (*Fetch for analysis*).
- A file is marked missing only after Sonara asked the provider for it and got "not found". A failed listing, a timeout or an outage never marks anything missing.
- Request rates and parallel requests are limited per location (*Requests per second*, *Concurrency*, and `storage.default_scan_rps` for scans), and every request is counted (see [Usage and estimated costs](#usage-and-estimated-costs)).
- Scheduled library scans reconcile remote libraries too.

**Event notifications** make changes show up within seconds instead of at the next scan. Creating the location's event address shows a URL once (`https://music.example.org/api/v1/storage/locations/<id>/events?token=…`); creating a new one revokes the old. Sonara accepts S3-style event JSON (`ObjectCreated:*`, `ObjectRemoved:*`), rate-limited, and checks every removal with the provider before marking anything missing. Services without such notifications (R2, B2, Garage) rely on scheduled scans.

*MinIO:*

```bash
mc admin config set myminio notify_webhook:sonara \
  endpoint="https://music.example.org/api/v1/storage/locations/<id>/events?token=<token>"
mc admin service restart myminio
mc event add myminio/music arn:minio:sqs::sonara:webhook --event put,delete --prefix library/
```

*Amazon S3, through SNS:*
1. Create an SNS topic, and allow S3 to publish to it (the topic's access policy, with `s3.amazonaws.com` as the principal and your bucket as the source).
2. Bucket → Properties → **Event notifications** → create one for *All object create events* and *All object removal events*, with your prefix, sending to the topic.
3. In SNS, create a subscription with protocol **HTTPS** and the Sonara address as the endpoint. Sonara confirms it automatically, only when the confirmation comes from an `amazonaws.com` address.

## Caching

The cache keeps local copies of remote files in `/data/cache/storage`. It survives restarts, is never scanned and is never a library, and it never holds files that are already local.

**Settings → Storage → Cache** (the `storage_cache` settings group):

| Setting | Default | |
|---------|---------|---|
| Cache enabled | on | |
| Maximum size | 20 GB | |
| Minimum free disk space | 5 GB | Sonara evicts before the disk gets this full. |
| Expiration | 30 days | Unused entries are dropped after this (0: never). |
| Eviction | Least recently used | Or least frequently used. |
| Cache on play | on | A played remote track is kept. |
| Prefetch | on, every 60 minutes | Fills the cache from the policies below. |
| Simultaneous downloads | 2 | |
| Automatic clean-up | on | |
| Largest item | 2048 MB | |

**Policies** choose what to keep ahead of time: frequently played tracks, favorites, recently played music, and chosen playlists, artists or albums, optionally for one location only. **Pins** (from a track, album, artist or playlist menu: *Keep in the server cache*) are never removed by ordinary eviction. Each location also has a cache preference: default, always (cache everything read) or never.

Cached files play even when their location is down. Using `storage.cache_threshold_reached`, a workflow can react when the cache passes 90 % or the free-space minimum.

## Routing rules

Rules decide where content goes. **Settings → Storage → Rules**, evaluated by priority (lower first):

| Action | When it runs | What it does |
|--------|--------------|--------------|
| **Place** | When new content arrives (downloads, the Inbox, compilation splits) | Puts it on the rule's location. |
| **Keep a copy** (replicate) | After import, or hourly, daily or weekly | Copies matching files to the location as secondary, backup or replica copies. |
| **Move** (migrate) | Hourly, daily or weekly | Moves matching files there, as a migration job. This is how tiering works. |

**Content types:**

| Content | Can go to |
|---------|-----------|
| Audio, lossless audio (checked before audio), archived recordings (duplicate backups, compilation originals) | Any location |
| Music videos | Any location |
| Album and artist artwork | Any location; served through the cache |
| Backups | Any location |
| Temporary acquisitions, transcode cache | Local locations only: they need fast local disk |
| Lyrics | Not routable: lyrics files follow their audio |
| Audio analysis, waveforms, module assets | Not routable: they're stored in the database |

**Conditions** use the same builder as Sonara Flow (all, any, not): format, bitrate, file size, lossless, genre, artist, album, library, recording version, play count, last played (within or not within a period), favorite, tags, age in days, and the destination's free space. **Preview** shows what a rule would match before you turn it on.

Examples:
- *Place* lossless audio on a NAS location, everything else on the server's disk.
- *Keep a copy* (backup) of every favorite on Backblaze B2, after import.
- *Move* tracks not played in the last 180 days and larger than 30 MB to a cold location, weekly.

## Migrations, replication and tiering

**A migration** moves files to another location without rebuilding anything: **Settings → Storage → Migrations → New migration**, or *Move to storage…* on a track, album, artist or playlist.

1. Choose what to move (tracks, albums, artists, playlists, libraries, or everything, with optional conditions) and the destination.
2. Sonara estimates the size, checks the destination's free space and quota, and shows problems and a sample of what goes where.
3. Start it, or schedule it. Pause, resume or cancel at any time; a paused job finishes the file it's on.
4. For each file: copy (on the provider when possible), **verify**, switch the file's location in one database transaction, confirm it plays from the new place, and keep the old copy as a secondary copy.
5. The source is deleted only if you chose **Delete the source after verifying** (off by default), never on a read-only location, and always after the copy was verified. Every deletion is audited.

Failed files are retried up to three times, and a failure never deletes the source. **Rollback** switches completed files back while their source copy still exists. Migration history stays under Migrations.

**Replication** copies without moving: the primary stays, and the copy is recorded as **secondary**, **backup** (used only when nothing else works) or **read replica**. Replicas never appear as extra songs. On a track's storage panel you can pick the **preferred streaming copy**; when a copy's location is down, playback fails over to the next working copy, the cache included.

**Replication isn't a backup.** A deletion or a corrupted file can be replicated too. Keep Sonara's own database backups ([BACKUPS.md](BACKUPS.md)), and turn on object versioning or object lock at the provider for copies you want protected.

**Tiering** is a *Move* rule on a schedule: by listening frequency, last played date, file size, age and free space. Moving between tiers never changes a track's identity. Copies in archive classes that need a restore are marked **archived**, separate from files that play immediately; *Restore* (on the copy, the track, or the `action.storage.restore` workflow action) asks the provider for a temporary readable copy.

## Integrity

Sonara never takes an S3 multipart ETag for a checksum. It verifies a copy with the best method available:

1. **SHA-256**: computed while copying and compared with the provider's stored SHA-256 checksum, where the provider keeps one (`x-amz-checksum-sha256`).
2. **Content-MD5**: for single-part uploads to providers that check it.
3. **Reading back**: otherwise, Sonara reads the copy and hashes it (`storage.verify_by_readback`, on by default).
4. **Size only**: when you choose it for a migration.

Every day Sonara checks a sample of stored files (`storage.integrity_daily_sample`, 50 by default), and you can verify a location or a selection at any time (**Settings → Storage → Integrity → Verify now**). A failed check is listed there, notifies administrators, fires `storage.integrity_failed`, and moves that copy to the end of the list of copies to play from.

## Usage and estimated costs

Sonara counts, per location and day: stored data, uploads, downloads, requests (class A: PUT, COPY, POST, LIST; class B: GET, HEAD), cache hits and misses, and replication and migration traffic. **Settings → Storage → Usage and costs** shows them, with a downloadable report (JSON and CSV).

**Costs are estimates.** Enter each location's prices (currency, per GB-month stored, per GB downloaded and uploaded, per thousand class A and B requests, minimum storage days), and Sonara multiplies them with what it counted. It has no access to your provider's bill, which can differ (taxes, free tiers, minimums, other traffic in the bucket).

**Thresholds** per location: a monthly cost warning, a daily download limit, and **restrict background work**, which pauses prefetching, analysis downloads, replication and scheduled migrations on that location once a threshold is reached, while playback keeps working. The restriction and its reason show on the location.

## Outages: what still works

When a provider can't be reached, Sonara keeps working:

- **Browsing works**: the library, playlists, history, artwork and metadata are in Sonara's database and caches.
- **Cached files play**, and so do tracks with a working copy on another location (failover).
- **Nothing is deleted or marked missing.** Tracks on the unavailable location show as *Unavailable right now*, not missing.
- **Other locations aren't slowed down.** After repeated failures a circuit breaker opens: requests to that location fail at once instead of waiting, while Sonara probes it in the background (every 5 minutes by default, backing off from 30 seconds up to 15 minutes).
- Background jobs on that location wait and retry. Administrators are notified when it becomes unavailable and when it recovers (`storage.provider_unavailable`, `storage.provider_recovered`), and the location's health history shows what happened.

## Backups on remote locations

Sonara's backups can go to any location, with a *Place* rule for backups. Backups sent to a remote location leave out the secret key unless `storage.remote_backups_include_secret_key` is on: keep the key separately (in your password manager, or from `SONARA_SECRET_KEY`), so a leaked bucket can't decrypt the credentials in a backup.

## Workflows

Sonara Flow has storage triggers (quota exceeded, provider unavailable or recovered, cache threshold reached, replication and migration completed, integrity check failed), conditions (exists on a location, free space over a threshold, not played within a period, cached locally, has a verified replica) and actions (move, copy, replicate, cache, pin, evict, verify, restore, pause acquisitions, storage report). Storage actions run as system steps with `storage.manage`, and test runs only simulate them. Location fields are left out of exported workflows. See [FLOW.md](FLOW.md).

## Settings and environment

The `storage` settings group (Settings → Storage):

| Setting | Default | |
|---------|---------|---|
| `allow_private_endpoints` | off | See [Private endpoints](#private-endpoints). |
| `default_url_expiry_s` | 300 | Lifetime of short-lived links for new locations. |
| `health_check_interval_s` | 300 | How often locations are probed. |
| `failure_threshold` | 3 | Failures in a row before the circuit opens. |
| `circuit_base_s`, `circuit_max_s` | 30, 900 | The circuit's first wait, doubling up to the maximum. |
| `staging_max_gb` | 10 | Room for files downloaded temporarily (transcoding, analysis). |
| `background_fetch_daily_gb` | 50 | Downloads per location and day for analysis, fingerprints and prefetching (0: no limit). |
| `default_scan_rps` | 20 | Requests per second for scans, unless the location sets its own. |
| `integrity_daily_sample` | 50 | Files checked each day. |
| `verify_by_readback` | on | Read copies back when the provider has no checksum. |
| `remote_backups_include_secret_key` | off | See [Backups on remote locations](#backups-on-remote-locations). |

Environment variables (see [CONFIGURATION.md](CONFIGURATION.md)):

| Variable | |
|----------|---|
| `SONARA_STORAGE_LOCAL_BASES` | Extra container folders for local locations, comma-separated (mounted shares). |
| `SONARA_STORAGE_SECRET_PATHS` | Extra folders secret files may be read from, comma-separated. |
| `SONARA_CSP_MEDIA_ORIGINS` | Optional: more origins the browser may load media from (web and gateway). Locations set to direct streaming are allowed without it. |
| `SONARA_STORAGE_ALLOW_LOOPBACK` | Development and tests only: allows loopback endpoints. |
