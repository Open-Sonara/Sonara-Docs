# Sonara Storage

Sonara keeps your music on the server's own disks by default, and that doesn't change: a server with no storage settings works exactly as before. Sonara Storage lets you add other places, called **storage locations**, and use them for music libraries, backups, archives, replicas and cheaper tiers:

- folders on the server, including SMB/CIFS and NFS shares mounted into the container;
- S3-compatible services: Amazon S3, Cloudflare R2, Backblaze B2, Wasabi, MinIO, Garage, Google Cloud Storage (through its S3-interoperable API) and generic S3 endpoints;
- anything a module adds: WebDAV, SFTP and Azure Blob Storage are official modules.

**A track never changes identity when its file moves.** Playlists, likes, ratings and listening history refer to the track, not to where its file lives. Moving a file between locations, keeping extra copies, or caching it locally never creates a second track.

**Everything for bandwidth and costs is off by default.** Network-aware routing, stored streaming variants, budgets, allowances, usage protection, background transfer limits and the cloud gateway do nothing until an administrator sets them up, and Cloud Usage only counts and reports. A server that keeps everything on its own disks records no transfers, limits nothing and streams exactly as before.

Everything in this guide needs the `storage.manage` permission, which only administrators have. The screens are under **Settings → Storage**; every action is also in the REST API ([API.md, Storage](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md)).

## The pieces

| Piece | What it is |
|-------|------------|
| **Provider** | An account or endpoint plus its credentials: "This server" (built in, can't be removed), an S3 service, or a module's adapter. |
| **Location** | A place inside a provider: a folder on the server, a bucket and prefix, or a module adapter's folder. It has a mode (read-write or read-only), a quota, a priority, a tier (hot, warm, cold, archive), the content it accepts, streaming settings, limits, prices and a health status. |
| **Library location** | A location that holds one library (Settings → Library folders). Every existing library got a local location of its own when you updated. |
| **Copy** | Where a file physically is. Each file has one primary copy and can have more: secondary copies, backups, read replicas and archive copies. |
| **Cache** | Local copies of remote files in `/data/cache/storage`, so they play instantly and keep playing when the service is down. The cache is never scanned and never a library. |
| **Variant** | A transcode Sonara keeps (Opus 128 kbps, say) so it doesn't transcode the same file on every play. It belongs to the same track as its original, which never changes. |
| **Rule** | "When content matches, place it here, keep a copy there, or move it there." Tiering is a rule too. |
| **Job** | A migration or replication, with progress you can follow, pause and resume. |
| **Allowance** | A limit on how much someone (or a role, device, provider, location, library or kind of media) may stream in a period, and what happens when it runs out. |

## Adding a location

1. **Settings → Storage → Providers → Add provider.** Pick the kind and flavor (S3 flavors, module adapters), enter the endpoint and region where they apply, and the credentials. Local folders use the built-in "This server" provider: skip this step.
2. **Settings → Storage → Add a storage location.** Pick the provider, the bucket and prefix (or the folder), the mode, and what the location is for.
3. **Test.** Sonara checks, in order: the endpoint, the credentials, listing, writing a 64 KiB test object (read-write locations only), reading it back whole and as a byte range, a short-lived link (S3), a server-side copy, and deleting the test objects. It shows each step, what the service supports, and anything to fix.
4. **Enable.** A location can only be enabled after a successful test in the last 24 hours. New locations start disabled.
5. **Use it:** add a library on it (in Settings → Library folders, choose "A storage location" instead of a folder), point routing rules at it, replicate to it, or move files to it.

A location can be read-only: Sonara then never writes, moves or deletes anything there, and its write tests are skipped.

**Locations in use stay put.** A location that still stores something (a library, copies, cached files, videos, artwork, backups, archives, or a [Sonara Vault](BACKUPS.md#destinations) destination and its backups) can't be deleted, and its bucket, prefix or folder can't change. A location that stores anything but a library can't become a library. To free a location Vault uses, forget the destination in Vault (that deletes nothing at the location) and then delete the location.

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
- `s3:GetBucketCors` and `s3:PutBucketCors` on the bucket: the "Configure CORS" action (see [Streaming modes](#streaming-modes)).
- To keep listing inside the prefix, add a condition to the first statement: `"Condition": {"StringLike": {"s3:prefix": ["sonara/*"]}}`.

For a library Sonara should only read, make the location read-only and grant only `s3:ListBucket` and `s3:GetObject`: read-only locations skip the write, copy and delete tests.

**Storage classes.** `STANDARD_IA` and `GLACIER_IR` are read immediately. `GLACIER` (Flexible Retrieval) and `DEEP_ARCHIVE` must be restored first: Sonara marks such files **archived** (not missing, not playable), and you restore them from the track's storage panel or a workflow, for a number of days. Restore progress and the expected time are shown only as AWS reports them.

### Cloudflare R2 (`r2`)

Endpoint `https://<account id>.r2.cloudflarestorage.com`, region `auto`. Create an R2 API token with **Object Read & Write**, limited to the bucket; its Access Key ID and Secret Access Key are the credentials. No versioning and no archive classes (Infrequent Access needs no restore). CORS and short-lived links work, and R2 doesn't charge for egress, which suits direct streaming. R2 is also what the optional [cloud gateway](#strict-limits-with-the-cloud-gateway) reads, for strict limits without streaming through your server.

### Backblaze B2 (`b2`)

Endpoint `https://s3.<region>.backblazeb2.com` (the region is in the bucket's endpoint, for example `us-west-004`). Create an application key restricted to the bucket, with read and write access; the keyID is the access key and the applicationKey the secret. B2 keeps old versions of every object by default: set the bucket's lifecycle to "Keep only the last version" unless you want them. No archive classes. Checksum support is detected by the test.

### Wasabi (`wasabi`)

Endpoint `https://s3.<region>.wasabisys.com`. Use a sub-user with a policy like the AWS one above. Wasabi charges every object for at least 90 days, even when it's deleted sooner: the flavor sets `minimum_storage_days` to 90 in the location's prices, and cost estimates count it. Don't use Wasabi for short-lived data such as a migration's temporary copies. No storage classes.

### MEGA S4 (`mega`)

Since Sonara 1.15.0. Enter the endpoint, such as `https://s3.eu-amsterdam.megas4.com`: your MEGA account shows it under Object storage (put `https://s3.` in front). S4 has one storage class and no versioning, so a deleted or replaced file is gone. It doesn't take S3's checksums; uploads are checked with MD5 instead. The flavor follows MEGA's published description of S4 and hasn't been tried against the service itself: run the connection test before you put anything there.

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

## Streaming modes

Each location has a **streaming mode**, set on its **Streaming** tab. The modes differ in where the bytes travel and in what Sonara can enforce:

| Mode | How a listener gets the file | Limits |
|------|------------------------------|--------|
| **Through Sonara (proxied)** (default) | Sonara fetches the file and streams it through its own API, with range requests for seeking. Works everywhere; the traffic goes through your server. | **Strict**: Sonara counts every byte and stops a stream exactly where an allowance ends. |
| **Directly from the provider** (direct) | Sonara checks the listener's permissions, then redirects the player to a short-lived signed link at the provider (valid for the location's *Signed link lifetime*, 300 seconds by default, between 30 seconds and 7 days). The file doesn't pass through your server. | **Estimated**: Sonara never sees those bytes, so it counts an estimate when it signs the link. |
| **Automatic** | Direct when the player can play the original format, through Sonara otherwise. | Estimated for files sent direct, strict for the others. |
| **Through the cloud gateway** | Sonara checks permissions (and allowances, when there are any), then redirects the player to a Cloudflare Worker you deploy in front of a private R2 bucket, with a playback link that carries a byte budget. | **Strict**, without the traffic going through your server. See [Strict limits with the cloud gateway](#strict-limits-with-the-cloud-gateway). |

Direct streaming needs a provider with short-lived links (S3 flavors). The gateway needs an R2 bucket that Sonara reads with credentials (the Worker reads it through a binding). Neither is used when the file must be transcoded, and module locations always stream through Sonara. Local copies and cached files are always served the usual way.

**What a signed link can and can't do.** A direct link works for anyone who has it until it expires: it can be shared, it can't be made single-use, and Sonara can't revoke it early. Sonara estimates what it transfers from what it links to (the requested range, else the rest of the file, else the duration × bitrate), once, when it signs it. CORS settings decide which web pages may read the bucket from a browser; they aren't access control and don't limit bandwidth. Keep the link lifetime short: the location settings warn when it's over an hour. When a cloud location needs a hard limit, stream it through Sonara or through the cloud gateway. Sonara's logs never show what makes a link work: S3 signatures, credentials and session tokens, and the signature parameters of Google Cloud Storage, Azure, CloudFront and Backblaze links are removed from them.

Settings → Storage → Cloud Usage → **Quota enforcement** lists each remote location with its mode and whether its limits are strict or estimated.

**Your browser must be allowed to load media from the provider.** Sonara's pages carry a Content Security Policy that only allows media from Sonara itself, from the storage locations set to direct or automatic streaming, and from the cloud gateways set up on enabled locations: the web server adds those addresses by itself when it sends a page, so there's nothing to set in the environment. After you switch a location to direct streaming or set up its gateway, reload the page once (pages loaded before still have the old list).

On the location's **Streaming** tab, **Check direct playback** loads a short silent test file through a signed link in your browser, to show whether direct playback really works there (CSP and CORS together) and what's missing. If a direct link fails, the player retries through Sonara (`?proxy=1`), so a problem costs one retry, never playback. Expired links are renewed by the player. Streams through the cloud gateway recover the same way: a new playback link once the track had started, otherwise one retry through Sonara.

The web container asks the API for the addresses at `SONARA_API_URL` (`http://api:8000` by default, as in `docker-compose.yml`). If you run the containers differently and it can't reach the API, or you put a reverse proxy of your own in front of a bucket, list the origins in **`SONARA_CSP_MEDIA_ORIGINS`** (space-separated) on the web and gateway containers, for example:

```bash
SONARA_CSP_MEDIA_ORIGINS=https://my-music.s3.eu-central-1.amazonaws.com https://0123abcd.r2.cloudflarestorage.com
```

**CORS.** Plain playback doesn't need CORS. The live analysis of [Sonara Visualizer](VISUALIZER.md#what-the-picture-follows), which reads the audio (Web Audio), does, and so does the direct playback check. On the location's **Streaming** tab, **Bucket CORS** lists the addresses you open Sonara from (the page's own address is filled in; add others, such as the address at home and the one from outside, separated by spaces) and **Configure CORS** adds one rule allowing `GET` and `HEAD` from exactly those, keeping the bucket's other rules. `SONARA_PUBLIC_URL` is added when it's set, but it isn't needed. Read-only locations and providers without CORS support are left alone. To set it yourself (AWS, R2, MinIO):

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

## Network-aware routing

When a file has more than one copy (a library file at home and a replica on R2, say), Sonara can choose the copy by where the listener is.

**Local networks.** Settings → Storage → **Streaming** lists the networks whose clients count as local; everyone else is remote. The default is loopback, private IPv4, unique local IPv6 and link-local addresses: `127.0.0.0/8`, `::1/128`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `169.254.0.0/16` and `fe80::/10`. The page also says whether the browser you're using counts as local. Add `100.64.0.0/10` if listeners on a VPN such as Tailscale should count as home.

Behind a reverse proxy, Sonara reads the listener's address from `X-Forwarded-For` only when the proxy is trusted (`SONARA_TRUSTED_PROXIES`, private networks by default). A proxy on a public address has to be trusted there and in `SONARA_GATEWAY_TRUSTED_PROXIES` (see [INSTALLATION.md](INSTALLATION.md#4-reverse-proxy)); otherwise every listener has the proxy's address.

**Each location's preference.** On a location's Streaming tab, **For clients on your local network** and **For remote clients** each take one of:
- **Prefer**: try copies here first;
- **Allow** (default): the usual order;
- **Avoid**: only when nothing else can be read.

Every location starts at Allow, so nothing changes until you set one. Avoid only moves a copy to the end of the list: it still plays when nothing else can be read.

A typical hybrid setup:
- the library location at Prefer for local clients and Avoid for remote ones;
- an R2 replica set to stream directly from the provider (or through the cloud gateway), at Prefer for remote clients.

People at home then play the local files, and people away from home stream from R2 instead of through your home connection. Prefer works best with direct streaming or the gateway: with streaming through Sonara, a remote listener's audio still passes through your server.

The network decides only which copy and which quality a listener gets, never what they may play. A client that fakes its address can at most get a different copy.

**Quality on remote connections.** Listeners can choose a separate streaming quality for remote connections in Settings → Playback, and for each device in Settings → Devices; administrators set a server default in Settings → Server → Audio (*Default quality on remote connections*). On a remote connection Sonara uses the first of these that's set: the device's remote quality, the account's remote quality, the device's quality, the server's remote default, then the account's quality and the server default as usual. See [LISTENING.md](LISTENING.md#streaming-quality).

## Stored streaming variants

Transcoding on every play costs CPU and, for a remote file, a download. A **stored variant** is a transcode Sonara keeps, such as Opus 128 kbps for remote listening or Opus 64 kbps for data saving, and sends instead of transcoding again. Variants are off by default.

Settings → Storage → Streaming → **Stored streaming variants**:
- **Use stored variants** turns them on. While it's off, nothing is made and streams transcode on demand as before.
- **Profiles**, up to ten: a name, a codec (Opus, AAC or MP3; never lossless), a bitrate (32–512 kbps), the sample rate (44.1 kHz, 48 kHz or the source's; Opus is always 48 kHz), mono or stereo, the streaming quality it serves (High, Standard or Data saver; one profile per quality), and where the variants are stored: this server's variant folder (`<SONARA_DATA_DIR>/variants`) or a general-purpose storage location. Two profiles come as examples: *Remote Opus 128*, serving Standard, and *Data saver Opus 64*, serving Data saver.
- **Make them for new music** queues each profile's variant when a recording is imported. **Make one after an on-demand transcode** keeps the encoding a stream had to be transcoded to for a profile's quality. **Make for the whole library** (on each profile) queues every file without a current variant.
- **Variants made per day, at most**: 500 by default.

A profile that serves a quality replaces the transcoding settings' codec and bitrate for that quality. Listeners who choose that quality get the stored variant once it's made, and an on-demand transcode of the same encoding until then. Variants are made in the background; making a variant of a remote file downloads it once, within the background download limit.

Variants never:
- change the original (it stays as it is, and the variant belongs to the same track and recording);
- make a lossless file from a lossy one;
- exist for a lossy file that's already at or below the profile's bitrate.

**After a quality upgrade.** When [Sonara Quality](QUALITY.md#streaming-variants-after-an-upgrade) replaces a recording's preferred file (an upgrade or a rollback), its variants are made again from the new file, for the profiles the old file had (and every enabled one while **Make them for new music** is on). Until a new variant is ready, the previous one keeps streaming; old variants are deleted after a grace period (at least an hour, longer when signed links last longer). No variant is ever made of a replaced file, and replication copies only current variants.

A variant is **out of date** when its source file changes (by checksum) or its profile's encoding changes, including an FFmpeg upgrade, and it's then made again. Sonara checks every ten minutes, or now with **Check for outdated variants**, and deletes variant files nothing uses; removing a profile deletes its variants' files. Cleanup only ever deletes variant files, and the variant folder is safe to delete: everything in it is made again. Variants stored on a location can be replicated like other copies (see [Migrations, replication and tiering](#migrations-replication-and-tiering)).

**Media keys.** Every stream has a stable key made of the audio file, its content version and the encoding (the original, or a transcode's codec, bitrate, sample rate, channels and FFmpeg version). Every copy of a file has the same key, and it's never a URL, so players cache audio by the key, not by a temporary link. A changed file or another encoding gets a new key. The key is also the stream's `ETag`: a player that already has the file asks with `If-None-Match` and gets `304 Not Modified`, which costs no download and no storage request. The web player's streaming cache and offline downloads use these keys (see [LISTENING.md](LISTENING.md#the-streaming-cache-on-this-device)).

## Remote libraries

A library can live on any location: in Settings → Library folders, choose "Add a library" and then "A storage location". Sonara indexes what's already there.

**Scans don't download everything.**
- Full scans list every object under the prefix, page by page; incremental scans look only at what changed (size, modification time, ETag or version).
- Tags come from a few ranged reads of each new or changed file, not the whole file. Audio is downloaded only when it's really needed (fingerprinting, analysis), within a daily budget per location (`storage.background_fetch_daily_gb`, 50 GB by default) and the location's own switch (*Download for analysis*).
- A file is marked missing only after Sonara asked the provider for it and got "not found". A failed listing, a timeout or an outage never marks anything missing.
- Request rates and parallel requests are limited per location (*Requests per second*, *Requests at once*, and `storage.default_scan_rps` for scans), and every request is counted (see [Cloud Usage](#cloud-usage)).
- Scheduled library scans reconcile remote libraries too.
- While a location's background work is paused by its limits (*Pause background work above the limits*, see [Cloud Usage](#cloud-usage)) or scanning is held back (see [Background transfers](#background-transfers)), its library isn't scanned: the scan says why, and nothing is marked missing. Changes from event notifications are still read.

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
| Cache on play | on | A played remote track is kept once its play counts (30 seconds, or half of a short track), so skipping a track doesn't download it in full. |
| Prefetch | on, every 60 minutes | Fills the cache from the policies below. |
| Simultaneous downloads | 2 | |
| Automatic clean-up | on | |
| Largest item | 2048 MB | |

**Policies** choose what to keep ahead of time: frequently played tracks, favorites, recently played music, and chosen playlists, artists or albums, optionally for one location only. **Pins** (from a track, album, artist or playlist menu: *Keep in the server cache*) are never removed by ordinary eviction. Each location also has a cache preference (*Cache on this server*): follow the cache settings, always (cache everything read) or never.

Locations whose music streams directly from the provider or through the cloud gateway aren't cached on play unless their preference is *Always*: the player already downloads the file from the provider, so caching it would download every play a second time. Pins and policies still work for them.

Cached files play even when their location is down. Using `storage.cache_threshold_reached`, a workflow can react when the cache passes 90 % or the free-space minimum.

## Routing rules

Rules decide where content goes. **Settings → Storage → Rules**, evaluated by priority (lower first):

| Action | When it runs | What it does |
|--------|--------------|--------------|
| **Place** | When new content arrives (downloads, the Inbox, compilation splits) | Puts it on the rule's location. |
| **Keep a copy** (replicate) | On import (files that just entered the library, including files a library scan found), or hourly, daily or weekly | Copies matching files to the location as secondary, backup or replica copies. |
| **Move** (migrate) | Hourly, daily or weekly | Moves matching files there, as a migration job. This is how tiering works. |

Keep-a-copy and move rules work on audio, lossless audio and music videos. Rules for music videos take no conditions: they apply to every video file.

[Sonara Watch](WATCH.md#music-videos-and-channels)'s video policy **Download a copy and replicate it** ("Acquire and copy to the cloud" in a monitoring profile) needs an enabled **Keep a copy** rule for music videos that runs **On import**: Watch downloads the video, and that rule copies it. Without one, a channel can't be set to it, and videos a profile asks to replicate are kept on this server only, saying so.

A scheduled run (or **Run now**) takes up to 10,000 files. When more match, the next batch starts as soon as the run finishes, so a large library is worked through in one go instead of 10,000 files per scheduled run.

**Content types:**

| Content | Can go to |
|---------|-----------|
| Audio, lossless audio (checked before audio), archived recordings (duplicate backups, compilation originals) | Any location |
| Music videos | Any location |
| Album and artist artwork | Any location; served through the cache |
| Backups | Any location. Since Sonara 1.12.0, backups go to [Sonara Vault](BACKUPS.md#destinations) destinations instead; a *Place* rule for backups is read only once, to create Essential Protection |
| Backups of replaced audio (Sonara Quality) | General-purpose read-write locations, never a library; *Place* rules only (see [Backups of replaced audio](#backups-of-replaced-audio)) |
| Temporary acquisitions, transcode cache | Local locations only: they need fast local disk |
| Lyrics | Not routable: lyrics files follow their audio |
| Audio analysis, waveforms, module assets | Not routable: they're stored in the database |

**Conditions** use the same builder as Sonara Flow (all, any, not): format, bitrate, file size, lossless, genre, artist, album, library, recording version, play count, last played (within or not within a period), favorite, tags, age in days, and the destination's free space. With [Sonara Collections](COLLECTIONS.md), also **Collection** (the recording is one a collection needs and owns; the collections for everyone and shared collections are offered, since personal ones are private: replicate those from their page), **Album is complete** (as Collections counts it) and **Artist is monitored** (someone on this server monitors one of its artists). **Preview** shows what a rule would match before you turn it on.

Examples:
- *Place* lossless audio on a NAS location, everything else on the server's disk.
- *Keep a copy* (backup) of every favorite on Backblaze B2, after import.
- *Move* tracks not played in the last 180 days and larger than 30 MB to a cold location, weekly.
- *Keep a copy* (replica) on R2, on import, where *Collection* is "Soundtracks": a collection's new recordings are copied as they arrive.
- Two *Keep a copy* rules where *Album is complete* is true, one to B2 and one to Wasabi: completed albums on two providers.

## Migrations, replication and tiering

**A migration** moves files to another location without rebuilding anything: **Settings → Storage → Migrations → New migration**, or *Move to storage…* on a track, album, artist or playlist.

1. Choose what to move (tracks, albums, artists, playlists, collections, libraries, storage locations, or everything, with optional conditions), whether that means **Audio files**, **Music videos** or **Both**, and the destination. The music videos of tracks, albums, artists and playlists are their confirmed videos that have a file; a location's videos are the video files stored there; library folders hold no videos.
2. Sonara estimates the size, checks the destination's free space and quota, and shows problems and a sample of what goes where. When the destination has prices, the estimate also shows the **estimated cost**: uploading, write requests (multipart parts included), checks, downloads from priced sources in the same currency, and what keeping the copies costs per month. With a bandwidth limit for the job's kind (see [Background transfers](#background-transfers)) it shows how long the transfer takes at that limit. Both are estimates, never a quote or the provider's bill.
3. Start it, schedule it for a set time, or choose **Next billing period** under *When it starts*: it starts by itself when the next billing period begins. Pause, resume or cancel at any time; a paused job finishes the file it's on.
4. For each file: copy (on the provider when possible), **verify**, switch the file's location in one database transaction, confirm it plays from the new place, and keep the old copy as a secondary copy.
5. The source is deleted only if you chose **Delete the source after moving** (off by default), never on a read-only location, and always after the copy was verified and [Sonara Vault](BACKUPS.md#protected-operations) protected the original (this protection is required by default). When Vault can't protect it, the file is moved but the original is kept, with the note "Moved, but the original was kept: Sonara Vault couldn't protect it first (…)". Every deletion is audited.

Failed files are retried up to three times, and a failure never deletes the source. **Rollback** switches completed files back while their source copy still exists, music videos included. Migration history stays under Migrations.

**Sonara Migration** uses these jobs too. When an administrator brings another server's audio files in with *Copy*, *Cloud copy* or *Move* ([MIGRATION.md](MIGRATION.md#what-happens-to-the-files)), each library's files go through a storage migration job, with the same verification, budgets, transfer windows and allowances, and the Sonara Migration waits for it. Those jobs don't send Storage's own *Migration finished* and *Migration rolled back* notifications (the Sonara Migration's notification covers them; their events still go out), and rolling the Sonara Migration back rolls them back through Storage. Replicating adopted files waits for an administrator's approval on the Sonara Migration's page.

A music video in the videos folder moves only with **Delete the source after moving**: a copy left in the folder would be catalogued again by the next videos scan. Without it, the video is skipped with that reason.

**Replication** copies without moving: the primary stays, and the copy is recorded as **secondary**, **backup** (used only when nothing else works) or **read replica**. Replicas never appear as extra songs. On a track's storage panel you can pick the **preferred streaming copy**; when a copy's location is down, playback fails over to the next working copy, the cache included.

What replication copies and skips:
- **Music videos** are copied like audio files and verified before they're recorded.
- **Streaming variants too** also copies the [stored streaming variants](#stored-streaming-variants) of the selected files, when Sonara has made any: current ones only, never an outdated variant or one of a replaced file.
- A file with a [backup of replaced audio](#backups-of-replaced-audio) on the destination is skipped: a backup is never reused, replaced or promoted by replication or a migration.
- A copy already on the destination counts as already there, unless it **failed its integrity check**: then a new verified copy replaces it, and the old object is deleted afterwards.
- Audio with **the same content** as a file already on the destination (a primary or a verified copy) isn't copied a second time; the estimate counts it as identical.

**Replication isn't a backup.** A deletion or a corrupted file can be replicated too. Back up with [Sonara Vault](BACKUPS.md), whose recovery points keep earlier states, and turn on object versioning or object lock at the provider for copies you want protected.

**Tiering** is a *Move* rule on a schedule: by listening frequency, last played date, file size, age and free space. Moving between tiers never changes a track's identity. Copies in archive classes that need a restore are marked **archived**, separate from files that play immediately; *Restore* (on the copy, the track, or the `action.storage.restore` workflow action) asks the provider for a temporary readable copy.

## Collections

[Sonara Collections](COLLECTIONS.md) and Sonara Storage work together without either changing what the other counts.

- **What a collection selects.** Migrations, replications and integrity checks (and Flow's storage actions, with `what: collection`) can select collections. A collection's media are its **owned recordings**: the tracks that satisfy the requirements it counts. A recording in several collections is copied once, and one already on the destination isn't copied again.
- **Replicating a collection from its page.** On a collection's page, **Replicate…** (people with `storage.manage` who can manage the collection) chooses a location, the role (replica by default, backup or secondary), audio, music videos or both, whether to copy the stored streaming variants too, lossless files only, and when it may start: now, or with the next billing period. Sonara estimates it first (items, size, estimated cost with the cost notice, room at the destination); the job then waits until you start it under **Settings → Storage → Replications**. Every safeguard applies: quotas, budgets, transfer windows and pauses, and how many jobs run at once. The *Request collection replication* workflow action makes the same job but starts it by itself once it's estimated.
- **Replication is counted apart from ownership.** The page's **Cloud replication** panel says how many owned recordings have a copy on another location that passed its last check ("800 of 1,000 owned recordings have a verified copy elsewhere"), how many of those are in the cloud, the figures per location, and the replications asked for it. A copy never makes a recording owned, and a copy that can't be reached never makes one missing. The figures follow every replication and migration job. When all of a collection's owned recordings have a verified copy, `collection.threshold_reached` fires with the measure `replication` and the collection's history records it.
- **Where a collection plays from.** The workflow action *Prefer a storage location for a collection* makes the copies on a location the ones its recordings stream from first, the same as *Switch storage provider* for each of them; network-aware routing works as before.
- `storage.replication_completed` names the collection a replication was asked for (`collection_id`).

Collection profiles can hold storage preferences (keep the local original, replicate, cloud variants), but they don't copy anything by themselves: copies come from storage rules or from replicating the collection.

## Backups of replaced audio

When [Sonara Quality](QUALITY.md) replaces a file with a better one, it first keeps a verified backup of the old file on a storage location. Where those go is a Storage rule:

- **Where.** A *Place* rule for **Backups of replaced audio** (Settings → Storage → Rules) chooses the location. It must be a general-purpose read-write location; a library location is refused. A local location on the same disk as the library works, and Quality's Backup manager warns that it won't help if that disk fails. Without such a rule, upgrades that would replace a file wait for one (or keep both files). Keep-a-copy and move rules don't apply to this content.
- **Backup-only locations.** On a general-purpose location's page, turn off **Playback may read from here**. Streams, playback fallbacks and stored streaming variants then never read from it, so a cloud bucket used for backups isn't charged for listening; the location is marked *Backup-only*. Analysis, checks and restores still read it. A library location always allows playback.
- **Protected copies.** A backup copy is protected until its retention ends (`retain_until`; none means indefinitely), when Quality's backup protection is on. Until then, deleting the copy from Storage is refused ("delete it from the Backup Manager"), and replication and migrations skip the file rather than replace or reuse the copy. Protection is enforced by Sonara, not by the provider: someone with access to the bucket can still delete the object, so turn on object versioning or object lock there for copies that must survive that. Deleting an unprotected backup copy from Storage means its backup can no longer restore.
- **Replicas become backups.** When the backup location already holds a copy of the file (a replica), that copy becomes the backup once its checksum matches, instead of uploading again; it goes back to being a replica if the backup is deleted while the file is still in the library.
- **Playback.** Backup copies, protected copies and replaced files never play and never make a track playable; only someone who manages Quality can play one on purpose (to compare versions).
- **Optimization.** Quality's Storage optimization page estimates what obsolete or oversized streaming variants, duplicated encodings, redundant copies and files to archive cost, and removes variants after a preview (with `quality.manage` and `storage.manage`); see [QUALITY.md](QUALITY.md#storage-optimization). Since 1.15.0 it also finds songs played often that aren't on remote storage, remote copies of songs nobody plays, large music videos hardly anybody watches, storage with many requests and storage that is nearly full. **Insights → Storage** shows the same list. Original files are never deleted there.

Quality's analysis, integrity checks and spectrograms of remote files, and the Visualizer's stored analysis, count as *Audio analysis and waveforms* in [Background transfers](#background-transfers): they follow the location's analysis fetch setting, the daily fetch budget, transfer windows and cost restrictions. Copies to a backup location count as *Backups*: they take that kind's bandwidth limit and transfer window and wait (never fail) while backups are paused or wait for remote streams, or while a cloud location's budget, cost restriction or transfer allowance stops background work. Checking a backup again reads it back without waiting for those.

## Background transfers

Replication, migrations, scans, analysis, backups and restores move data to and from remote storage in the background. **Settings → Storage → Background transfers** limits how fast and when, so they don't get in the way of playback or run up costs. Playback is never limited or paused. It's off by default: **Limit background transfers** turns the limits on (pauses work either way).

| Kind | What it covers | Limits that apply |
|------|----------------|-------------------|
| Library replication | Replication jobs | Bandwidth, jobs at once, transfer window, waiting during remote streams |
| Storage migration | Migration jobs | Bandwidth, jobs at once, transfer window, waiting during remote streams |
| Remote library scanning | Listing remote libraries | Bandwidth, transfer window, waiting during remote streams |
| Metadata extraction | Tags read while scanning | Bandwidth |
| Fingerprinting and recognition | Downloads for fingerprints and recognition | Bandwidth, transfer window, waiting during remote streams |
| Audio analysis and waveforms | Downloads for analysis | Bandwidth, transfer window, waiting during remote streams |
| Backups | [Sonara Vault](BACKUPS.md)'s backups, and Sonara Quality's backups of replaced audio | Bandwidth, jobs at once (Vault's backup jobs), transfer window, waiting during remote streams |
| Restores from backups | Sonara Vault's downloads for restores, verification and restore tests | Bandwidth |
| Cache warming (prefetching) | The cache's prefetching and cache-on-play downloads | Bandwidth, transfer window, waiting during remote streams |

- **Bandwidth** (Mbps) is shared by every worker. **All background work together** caps the kinds' total. A whole-file upload waits for its size before it starts, so the average stays at the limit. A copy between two remote providers streamed through Sonara counts in both directions.
- **Jobs at once** (replication, migration and Vault's backup jobs): the next waiting job starts when one finishes.
- **Sonara Vault's transfers** are paced on local folders and SMB or NFS shares too, so a backup to a NAS doesn't fill the network. A Vault job waiting for the window or a slot says so in Vault → Active jobs ("Waiting for the transfer window").
- **Transfer window** (*Runs from* … *Until*, such as 22:00–06:00): in the time zone you choose; it may run past midnight. Outside it the kind doesn't start new work, and running jobs pause after the file in progress.
- **Wait while someone streams from outside the home network**: the kind waits while anyone streams remotely (see [Network-aware routing](#network-aware-routing)). Sonara keeps track of the streams playing now only while something is set up under [Allowances or Usage protection](#allowances-and-usage-protection); without that, this switch has no effect.
- **Pauses**: pause one kind or all of them until you resume them, for some hours, or until the next billing period. Pauses work whether the limits are on or not.

Jobs that wait continue by themselves within a minute of being allowed again; the page says what may run now and why not, and waiting jobs say what they wait for. With the limits on, each location's *Requests per second* and *Requests at once* are kept strictly for background work: a call waits for its turn (at most 15 minutes, then the job waits and tries again).

## Integrity

Sonara never takes an S3 multipart ETag for a checksum. It verifies a copy with the best method available:

1. **SHA-256**: computed while copying and compared with the provider's stored SHA-256 checksum, where the provider keeps one (`x-amz-checksum-sha256`).
2. **Content-MD5**: for single-part uploads to providers that check it.
3. **Reading back**: otherwise, Sonara reads the copy and hashes it (`storage.verify_by_readback`, on by default).
4. **Size only**: when you choose it for a migration.

Every day Sonara checks a sample of stored files (`storage.integrity_daily_sample`, 50 by default), and you can verify a location or a selection at any time (**Settings → Storage → Integrity → Verify now**). A failed check is listed there, notifies administrators, fires `storage.integrity_failed`, and moves that copy to the end of the list of copies to play from.

## Cloud Usage

**Settings → Storage → Cloud Usage** shows what Sonara stored, transferred and requested, and what that is estimated to cost.

**Every cost is an estimate.** Sonara multiplies its own counts by the prices you enter. It has no access to your provider's bill, which can differ (taxes, free tiers you didn't enter, minimums, other traffic in the bucket) and arrives later. Budgets and alerts are estimates too, never a spending cap.

**What Sonara counts.**
- Per location and day: stored data, uploads, downloads, write, list and read requests, archive restores, requests made by background work, cache hits and misses, and replication and migration traffic.
- The bytes delivered to listeners: per user, device, provider and location, audio or video, purpose (playback, the next track preloaded, offline downloads, library sync, background work), delivery (this server's disks, the cache, through Sonara, direct links, the cloud gateway, converted copies) and whether the listener was local or remote. Servers with only local storage record this too since 1.15.0, unless **Count the data of every stream** is off (in the server's part of Insights' settings, `insights.meter_local_streams`). As soon as a remote location is enabled, everything is recorded, whatever that setting says: costs and allowances need it.
- Streams through Sonara count what reached the player. Direct links count the estimate made when they're signed. Traffic the cloud gateway reports counts once, in the totals and in the costs.
- Days are UTC days. Deleting an account takes the person and the device out of its transfers; the sums stay.

What Sonara can't count: what a content delivery network or a caching proxy answers from its own copies, and what other programs read from the same bucket. When a proxy in front of Sonara doesn't send the listener's address, transfers are recorded without saying whether they were local or remote (see [INSTALLATION.md](INSTALLATION.md#4-reverse-proxy)).

**What the page shows**, for Today, 7 days, 30 days, the billing period or a custom range, and for every location or one:
- totals, and transfer per day;
- transfer by provider, user, device, audio and video, delivery, local and remote listeners, and purpose;
- the cache hit ratio and what the cache saved;
- read, write and list requests, and signed links handed out;
- replication and migration traffic;
- estimated costs per provider for the billing period, with the projection for the whole period and what was billed;
- the budget and its alerts;
- **Quota enforcement**: each remote location's streaming mode and whether its limits are strict or estimated; and, once allowances or usage protection are set up, the streams playing now (and how many are remote), every allowance with what it has left, and abnormal-usage alerts (what the detector did, and the accounts it flagged).

Every figure has a badge: **Exact** (counted by Sonara), **Estimated** (direct links, costs), **Reported by gateway** or **Billed** (entered from a bill). **Export** downloads the chosen period as JSON, a usage CSV per location and day, and a transfers CSV grouped the way you choose (by day, provider, location, user, device, media, purpose, delivery or network). Reports never contain credentials.

**Insights shows the same numbers over time.** Cloud Usage is where you set prices, budgets and allowances, and where a billing period is looked at closely. [Sonara Insights](INSIGHTS.md) has three pages for people with `storage.manage`, for any period and with a comparison:
- **Insights → Storage**: what takes the space (by kind, location, provider and type of storage), how it grew, how much space is left on each disk and each location with a limit and when it will be full, files kept more than once, the size of the database, and **What could be saved**. Sizes are measured once a day, so the pages begin on the day the server was updated to 1.15.0. The day a place will be full is estimated from at least 14 and at most 90 days of growth, and isn't said when nothing grows or when it's more than five years away.
- **Insights → Bandwidth**: what was sent and which way, where it came from, who received it (never what they played), the cache hit rate, requests, conversions, and how well playing worked as the players reported it.
- **Insights → Costs**: the estimates over time, by kind, provider and location; each provider's billing period with what it cost so far (estimated), what it will probably cost (projected) and what the bill said (entered by you), always apart; the budgets and alerts set here; and what [modules](MODULES.md#sonara-insights-extensions) say a provider charged, which Sonara neither checks nor adds to anything. Amounts in different currencies are never added up.

Insights has no prices, budgets or limits of its own. Workflows can use the numbers too: see [FLOW.md](FLOW.md#insights).

### Prices

Sonara never assumes a provider's prices: without them there's no cost estimate. Set them once per provider, under **Providers → the provider → Prices**; a location's own prices (its *Prices and warnings*) override its provider's, price by price.

A provider's prices can hold:
- storage per GB-month, downloads per GB and uploads per GB;
- write, list and read requests per 1,000, and archive restore requests;
- retrieval fees per storage class;
- a minimum storage duration: files Sonara deletes sooner are charged for the days left (Wasabi's 90 days, for example);
- free allowances per billing period (storage, downloads, write and list requests, read requests, or downloads up to a multiple of what's stored), shared by all of the provider's locations;
- download and storage price tiers;
- what a gigabyte on the bill is: GiB (1,073,741,824 bytes, the default) or GB (1,000,000,000 bytes), for every price, allowance and tier;
- a **fixed fee** per billing period, spread over its days, and a **minimum charge**: the least that is charged, however little is used;
- **your own formula**, for prices the fields can't say;
- the cloud gateway's charges per million requests.

**A formula** (up to 500 characters) says what a billing period is charged, in place of the single prices. It can use numbers, `+ - * / ( )`, `min(…, …)`, `max(…, …)` and these names, all for the billing period so far: `stored_gb` (GB-months), `download_gb`, `upload_gb`, `write_requests`, `list_requests`, `read_requests`, `restore_requests`, `gateway_requests`, `days` (in the period) and `prices` (what the single prices come to). For example `max(6.99, prices) * 1.19`: at least 6.99, with 19 % tax. The fixed fee and the minimum charge come on top. Sonara says what is wrong with a formula, and at which character, before it's saved.

**When prices change**, choose from which day the new ones apply (**When changed prices apply**: from today, from another day, or for all days, also past ones). Days before keep the prices they had, so their estimates stay as they were, and the earlier prices are listed. Days before the first prices, or with prices in another currency, have no estimate: they're missing from the sums, not counted as free.

The gigabyte, the fees, the formula and the days belong to the provider's whole bill, so a location's own prices can't have them.

**Start from a provider's published prices** fills the form from a dated copy of Cloudflare R2, Backblaze B2, Amazon S3 Standard (US East) or Wasabi list prices. They're labelled "check your provider's current prices": prices and free allowances change, and Sonara never applies a price list by itself.

### Billing periods and billed charges

Month-to-date estimates, projections, cost warnings and budgets follow the **billing period**, which starts on the 1st of the month unless you set another day: for the installation in Cloud Usage → Budget and alerts (*Billing period starts on day*), and for a provider in its prices. Days 29–31 mean the last day of shorter months.

To compare an estimate with reality, enter what a provider's bill said under **Billed charges** on the provider's card in Cloud Usage (the billing period, the amount and its currency). Sonara shows the last six billed periods next to its estimates. It never reads billing data itself.

### Limits on a location

A location's *Prices and warnings* also hold:
- **Warn above this monthly cost**: notifies administrators when the billing period's estimate passes it.
- **Daily download limit**: notifies administrators when the day's downloads pass it.
- **Count direct streaming's estimates**: both limits count exact bytes only (Sonara's own downloads and traffic the cloud gateway reports) unless this is on; then they add what signed links are estimated to have transferred.
- **Pause background work above the limits**: once a limit is passed, scans, prefetching, analysis downloads, replication and migrations on that location wait until the next day (downloads) or billing period (cost). Playback is never paused. The restriction and its reason show on the location.

### Budgets and alerts

Cloud Usage → **Budget and alerts** (*Change the budget and alerts*). Nothing is set by default.
- **Monthly estimated allowance** for the installation, and one per provider: estimated cost allowances per billing period. Crossing each of the **warning percentages** (50, 75, 90 and 100 % by default) notifies administrators once per billing period and fires a workflow trigger.
- **Suspend cloud playback at** a percentage (50 % or more): the emergency suspension. When the estimate reaches it, cloud playback stops for that provider's locations, or for every remote location when it's the installation's allowance, and background work pauses. Music on this server and in its cache keeps playing; nothing is deleted or marked missing. It lifts when the billing period ends or the allowance is raised.
- **Most storage replication may use**: replication pauses when stored copies reach it.
- **Most requests background work may make** per billing period: background work pauses for the rest of the period once it made that many.
- **Transfer alerts**: report-only transfer limits for the installation, a provider, a location or a user (one user, or each user separately), per day, week, calendar month or billing period, optionally counting direct streaming's estimates. They notify at each warning percentage and never block anything; to limit transfers, use [allowances](#allowances).
- **Request alerts**: the same for storage requests.
- **Warn when the cache hit rate drops below** a percentage over a number of days (7 by default, with at least 100 lookups), at most once a day.

Sonara Quality's backup copies to cloud locations wait while a budget suspension, the background request allowance, a location's cost restriction or an exhausted transfer allowance stops background work.

Sonara checks these every five minutes. A new billing period lifts the budget's suspension and pauses, and jobs that waited continue by themselves. Each crossing is also a Sonara Flow trigger (see [Workflows](#workflows)).

## Allowances and usage protection

**Nothing is limited by default.** Allowances, protective actions, rate limits and unusual-usage detection are all off until an administrator sets them up.

### Allowances

**Settings → Storage → Allowances**. Each allowance has:

| Setting | Choices |
|---------|---------|
| Who or what it covers | Everyone, a role, one person, one device, a storage provider, a storage location, a library, or a kind of media (music or music videos). For shared scopes, each person can have their own counter (the full allowance each) or share one. |
| What counts | **Playback** (streams and next-track prefetching), **Offline downloads** (and sync), or **Both**. |
| Count music on this server too | Off: only cloud copies count (direct links, streams through Sonara, the gateway, transcodes of cloud files), which is what costs money. On: files on this server and in its cache count too, to limit your server's own upload bandwidth. |
| Period | Per day (UTC), per week (Monday to Sunday), per calendar month, or per billing period. |
| Limits (at least one) | **Transfer**, **Streams at once** (devices), **Requests a minute**, **Requests a period**, **Fastest transfer** (streams through Sonara only), and an **Emergency allowance**. |
| Warning level, reduced quality | When less than the warning level is left (20 % by default), the "while some is left" actions apply; *Lower the quality* uses the reduced quality (Data saver by default). |

**When an allowance runs out**, Sonara tries its actions in the order you put them, until something can play:
- **Play a copy on this server**: music on this server or in its cache keeps playing.
- **Use a paid fallback location**: another location plays instead, only if it's marked **May serve as a paid fallback** (its Streaming tab), and it counts against that location's own allowances. Sonara never switches to another paid provider because an allowance ran out unless you marked it. Failover during an outage doesn't need the mark.
- **Use the emergency allowance**: playback continues from the emergency bytes, and administrators are told.
- **Ask an administrator**: the stream is refused and administrators are notified; they can grant more for the rest of the period on the Allowances page.
- **Stop cloud streaming**: refuse; actions after it are ignored.

Two actions start earlier, below the warning level: **Lower the quality while some is left** and **Stream through Sonara while some is left** (direct links stop, so the end of the allowance is counted exactly). Four apply once it's used up, whatever plays: **Turn off prefetching**, **Turn off offline downloads**, **Turn off music videos** and **Pause background work** on the locations it covers, until the period ends. If nothing in the list can play the track, the player shows why and when the allowance resets. Administrators are notified once per counter and period when an allowance runs out.

**Exact or estimated.** Files Sonara sends and streams through it are counted exactly: Sonara reserves the bytes before they're sent, so requests in parallel can't pass a limit together, and a stream that reaches the end of an allowance stops there. Direct streaming is estimated: Sonara counts the size of what it links to, once per device and link lifetime, but a signed link works for anyone who has it until it expires (see [Streaming modes](#streaming-modes)). For a hard limit on a cloud location, stream it through Sonara, use *Stream through Sonara while some is left*, or use the [cloud gateway](#strict-limits-with-the-cloud-gateway).

**Streams at once** counts devices: the Connect device, or else the sign-in. A device keeps its place for 90 seconds after its last request or playback report, so skipping tracks doesn't take another place, and preloading the next track doesn't count.

**Restarts and Redis.** Counters live in Redis and are saved to the database every minute, so after a restart or the loss of Redis they continue from the saved values (at most the last minute is lost). While Redis can't be reached, exact limits refuse streams and estimated ones let them through.

**Allowances set by a workflow.** The Sonara Flow action *Apply user bandwidth restrictions* keeps one allowance per person, named "Set by a workflow", and changes or removes only that one: allowances made by hand are never touched (see [FLOW.md](FLOW.md#storage-bandwidth-and-costs)).

### Usage protection

**Settings → Storage → Usage protection** shows what's in force now (allowances, protective actions, the streams playing now and how many are remote, and how each location's limits are enforced), and holds:

- **Protective actions** on an account: notify administrators, reduce simultaneous streams, turn off prefetching, suspend cloud playback, require signing in again, stream through Sonara (no direct links), or restrict streaming. **Suspend cloud playback** can also apply to everyone: cloud copies don't play, music on this server and in its cache does, and nothing is marked missing. Every action ends by itself (you choose when, from a minute to 30 days at a time), is in the audit log, and can be lifted early or extended. Suspensions of cloud playback made by a workflow (for everyone, from one location or from every remote location) show here too, where you can lift them. The budget's emergency suspension shows here as well, but lifts only when the billing period ends or the allowance is raised.
- **Limits for playback**, each off until you set it: stream requests per minute and signed links per minute for each account; the most an open-ended range request of a stream through Sonara returns (players ask for the rest as they play); and the smallest provider read, so tiny reads (such as Safari's two-byte probe) cost one provider request, kept briefly and shared by identical reads at the same time.
- **Detect unusual usage** (off by default): Sonara looks at each account in windows (15 minutes by default) for data sent, different recordings requested, whole-file requests, requests in flight at once, signed links, stream requests, devices and seeks. A window is flagged when two of these are over their thresholds; the thresholds grow with each device the account used, up to four, so households aren't flagged for being several. The responses you choose (a notification by default) are taken only after two flagged windows in a row, for an hour by default. Offline downloads and sync never count, and the settings refuse values that would act on a single event.

### What listeners see

A stream refused on purpose (an allowance used up, too many devices, a protective action, suspended cloud playback) isn't retried. The web player shows the server's explanation, which says what ran out and when it resets, or what to do, and skips to the next track when another one may still play (music on this server, say), or stops. See [LISTENING.md](LISTENING.md#when-a-stream-is-refused).

## Strict limits with the cloud gateway

The cloud gateway is an optional Cloudflare Worker, in [`deploy/cloud-gateway`](https://github.com/Open-Sonara/Sonara/tree/main/deploy/cloud-gateway) in the Sonara repository, that streams music from a private R2 bucket within limits Sonara sets. It gives strict limits without the traffic passing through your server. Nothing runs unless you deploy it and choose it for a location.

**How it works.** When a player asks for a track, Sonara checks the listener's permissions (and allowances, when there are any) and sends the player to the gateway with a playback link. The link names one file, the listener, their device and an expiry, and carries a byte budget; it's signed with a secret only Sonara and your Worker know. The gateway checks the link, serves the requested part of the file only within the budget, and tells Sonara what it sent. Each byte counts once per link: seeking back, a repeated or overlapping range, or a retry after a dropped connection costs nothing more (repeats stay under twice the budget), and a cancelled download counts only what was sent. Each account's requests go through one Durable Object at a time, so requests sent in parallel can't get more than the budget or more devices streaming at once than allowed. Long tracks get more budget from Sonara as they play; Sonara reserves it from the listener's allowance first, or says no.

**What it doesn't do.**
- A playback link still works for anyone who has it until it expires, within what's left of its budget. Sonara can refuse it more budget, and a new secret stops every link at once.
- It can't tell whether your bucket is public. Keep the bucket's public `r2.dev` address and any custom domain on the bucket itself turned off, or files can be fetched around the gateway. Sonara refuses gateway streaming for a location it reads without credentials.
- It isn't a spending cap: Cloudflare bills you directly, and Sonara's figures are estimates.

**Setting it up:**
1. Make a secret of at least 32 characters (for example `openssl rand -base64 48`).
2. In Sonara: Settings → Storage → the location → **Streaming** → **Cloud gateway**. Enter the Worker's address and the secret (stored encrypted, shown afterwards only as a fingerprint), optionally how many devices of one account may stream at once, save, and copy the Worker settings shown.
3. Deploy the Worker from `deploy/cloud-gateway`, following its [README](https://github.com/Open-Sonara/Sonara/blob/main/deploy/cloud-gateway/README.md): `wrangler.toml` from `wrangler.toml.example`, `npx wrangler secret put GATEWAY_SECRET`, `npx wrangler deploy`. Sonara must be reachable at its public https address (the Worker's `SONARA_URL`) for usage reports and top-ups.
4. Use **Check the gateway** on the Streaming tab (it loads a silent test file through the Worker in your browser, the way the player does), then choose **Through the cloud gateway** and save.

The location's *Signed link lifetime* also sets how long a playback link works.

**Rotating the secret:** give the Worker the new secret as `GATEWAY_SECRET` and the old one as `GATEWAY_SECRET_PREVIOUS`, and enter the new secret in Sonara. Sonara keeps accepting the previous one, so nothing stops in between. Once old links have expired, delete `GATEWAY_SECRET_PREVIOUS` from the Worker and choose **Stop accepting the previous secret** in Sonara.

**Costs.** Cloudflare bills Worker requests, Durable Object requests and duration, and R2 operations: each media request is one Worker request, two Durable Object requests and one R2 read operation, and R2 egress is free. Check Cloudflare's current prices, and add the gateway's charges to the provider's prices in Sonara to see them in the estimates (which stay estimates).

## Outages: what still works

When a provider can't be reached, Sonara keeps working:

- **Browsing works**: the library, playlists, history, artwork and metadata are in Sonara's database and caches.
- **Cached files play**, and so do tracks with a working copy on another location (failover).
- **Nothing is deleted or marked missing.** Tracks on the unavailable location show as *Unavailable right now*, not missing.
- **Other locations aren't slowed down.** After repeated failures a circuit breaker opens: requests to that location fail at once instead of waiting, while Sonara probes it in the background (every 5 minutes by default, backing off from 30 seconds up to 15 minutes).
- Background jobs on that location wait and retry. Administrators are notified when it becomes unavailable and when it recovers (`storage.provider_unavailable`, `storage.provider_recovered`), and the location's health history shows what happened.

## Backups on remote locations

[Sonara Vault](BACKUPS.md) stores backups on any read-write location that isn't a library, as a destination with a prefix (see [Destinations](BACKUPS.md#destinations)). A *Place* rule for backups no longer decides where backups go: it's read only once, when Vault creates Essential Protection. An unencrypted Vault destination off this server leaves out the secret key unless `storage.remote_backups_include_secret_key` is on: keep the key separately (in your password manager, or from `SONARA_SECRET_KEY`), so a leaked bucket can't decrypt the credentials in a backup. Encrypted destinations can hold it.

## Workflows

Sonara Flow can react to storage and act on it:
- **Triggers:** quota exceeded, provider unavailable or recovered, cache threshold reached, replication and migration completed, integrity check failed; for bandwidth and costs, a transfer, request or estimated budget threshold reached, the cache hit rate below its floor, a new billing period, unusual usage detected, a transfer allowance used up, and a streaming variant made.
- **Conditions:** exists on a location, free space over a threshold, not played within a period, cached locally, has a verified replica, has a cloud copy, has a current streaming variant, the bandwidth and budget left, remote streams now, whether the person has allowance left, and in runs started by playback whether the listener was local or remote and played their own cached copy. The check **Storage location enforces strictly** branches on whether a location's limits are strict or estimated.
- **Actions:** move, copy or replicate media (the entire library, everything on a location, music videos, only lossless or only favorites), cache, pin, evict, verify, restore, pause acquisitions, storage report, find what could save storage; generate a streaming variant, change someone's streaming quality, change a location's streaming mode, switch storage provider (stream a location's copies first), pause and resume background transfers, turn prefetching off, suspend and resume cloud playback, and apply a person's bandwidth allowance.

Storage actions run in system workflows, need `storage.manage`, and test runs only simulate them. Location fields are left out of exported workflows. Eleven official templates cover hybrid setups, from Hybrid Music Library to Monthly Cloud Budget Protection. See [FLOW.md](FLOW.md#storage-bandwidth-and-costs). Since 1.15.0 a storage report also says what the billing period cost so far, what it will probably cost and whether that is over the allowance; the template Monthly Storage Report uses it (see [FLOW.md](FLOW.md#insights)).

For collections, the Collections actions *Request collection replication*, *Prefer a storage location for a collection* and *Generate streaming variants for a collection*, the condition *Replication allowed now* (no budget allowance reached, no pause, inside the replication window), and the templates Hybrid Cloud Collection and Collection Budget Protection. See [FLOW.md](FLOW.md#collections).

For Sonara Quality, the condition *Room left for audio backups*, the actions *Back up audio file*, *Verify audio backup* and *Restore previous audio file*, the backup triggers (created, failed, expiring, expired, quota reached), and the templates Preserve Original Audio, Hybrid Quality Streaming and Quality Budget Protection. See [FLOW.md](FLOW.md#quality).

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

The other storage settings groups, each with its own page (their keys and defaults are in [CONFIGURATION.md](CONFIGURATION.md#server-settings-ui--api)):

| Group | Page | |
|-------|------|---|
| `storage_cache` | Settings → Storage → Cache | See [Caching](#caching). |
| `storage_streaming` | Settings → Storage → Streaming | Local networks and stored variants. See [Network-aware routing](#network-aware-routing) and [Stored streaming variants](#stored-streaming-variants). |
| `storage_budget` | Settings → Storage → Cloud Usage (Budget and alerts) | Billing period, budgets and alerts. See [Budgets and alerts](#budgets-and-alerts). |
| `storage_protection` | Settings → Storage → Usage protection | Limits for playback and unusual-usage detection. Allowances themselves are kept on the Allowances page. See [Usage protection](#usage-protection). |
| `storage_background` | Settings → Storage → Background transfers | See [Background transfers](#background-transfers). |

The server default for remote connections is `audio.default_remote_streaming_quality` (Settings → Server → Audio).

Environment variables (see [CONFIGURATION.md](CONFIGURATION.md)). Bandwidth and cost protection added none:

| Variable | |
|----------|---|
| `SONARA_STORAGE_LOCAL_BASES` | Extra container folders for local locations, comma-separated (mounted shares). |
| `SONARA_STORAGE_SECRET_PATHS` | Extra folders secret files may be read from, comma-separated. |
| `SONARA_CSP_MEDIA_ORIGINS` | Optional: more origins the browser may load media from (web and gateway). Locations set to direct streaming, and cloud gateways, are allowed without it. |
| `SONARA_TRUSTED_PROXIES` | Proxies whose `X-Forwarded-For` the API trusts. Behind a reverse proxy, it decides whether Sonara sees listeners' own addresses, and so whether they count as local or remote. |
| `SONARA_STORAGE_ALLOW_LOOPBACK` | Development and tests only: allows loopback endpoints. |

The cloud gateway's own settings (bindings, secrets, `SONARA_URL`, `SONARA_LOCATION_ID`, `KEY_PREFIX`, `ALLOWED_ORIGINS` and optional limits) are in its [README](https://github.com/Open-Sonara/Sonara/blob/main/deploy/cloud-gateway/README.md#settings).
