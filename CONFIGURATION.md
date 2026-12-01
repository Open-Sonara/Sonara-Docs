# Configuration

Sonara has two kinds of configuration:

1. **Environment variables** — deployment facts (paths, database, ports, limits). Set them in `.env` next to `docker-compose.yml`. Changes need `docker compose up -d`.
2. **Server settings** — preferences edited in the UI (*Settings → Server*) and stored in the database. Changes apply immediately.

## Environment variables

### Compose-level (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `SONARA_DB_PASSWORD` | — (**required**) | Password for the bundled PostgreSQL. |
| `SONARA_PORT` | `8080` | Host port of the gateway (UI + API). |
| `SONARA_MUSIC_PATH` | `./music` | Host folder mounted at `/data/music`. |
| `SONARA_DATA_PATH` | `./data` | Host folder mounted at `/data` (config, artwork, cache, backups, downloads, inbox, quarantine). |
| `SONARA_VERSION` | `latest` | Image tag: `latest`, a version (`1.0.0`) or `edge`. |
| `PUID` / `PGID` | `1000` / `1000` | User/group the server processes run as. `0` is refused. |
| `TZ` | `Etc/UTC` | Time zone (used for schedules such as the maintenance hour). |
| `SONARA_GATEWAY_TRUSTED_PROXIES` | `private_ranges` | Proxies the gateway trusts for `X-Forwarded-*` (Caddy syntax: CIDRs or `private_ranges`). |
| `SONARA_MAX_UPLOAD_SIZE` | `200MB` | Maximum request body size through the gateway. Raise it (e.g. `2GB`) to upload larger music videos; the `videos.max_upload_mb` setting applies too. |
| `SONARA_CSP_MEDIA_ORIGINS` | — | Optional extra origins (space-separated) the browser may load audio and video from, added to the pages' Content Security Policy by the web and gateway containers. Not needed for direct streaming from storage locations: the web server adds the addresses of locations set to direct or automatic streaming by itself (it asks the API at `SONARA_API_URL`, `http://api:8000` in `docker-compose.yml`). Use it when the web container can't reach the API that way, or for a reverse proxy of your own in front of a bucket. See [STORAGE.md](STORAGE.md#direct-and-proxied-streaming). |

### Server (`SONARA_*`, read by api / worker / scheduler)

**API keys for other services** (Last.fm, AcoustID, AudD, ACRCloud, Jamendo, TIDAL, SoundCloud, the MusicBrainz contact and the single sign-on client secret) are entered on the website: **Settings → Integrations → API keys** (administrators; also on the Recognition, Single sign-on and TIDAL settings). Secrets are stored encrypted with Sonara's secret key and never shown again. The variables for them, marked *website* below, still work and win over the page, which then shows the key as set by the server's environment. `docker-compose.yml` doesn't pass them to the containers, so with Compose, use the page.

| Variable | Default | Description |
|----------|---------|-------------|
| `SONARA_DATABASE_URL` | — | Full SQLAlchemy URL (`postgresql+psycopg://user:pass@host:5432/db`). If unset, the `SONARA_DB_*` parts are used. |
| `SONARA_DB_HOST` / `_PORT` / `_USER` / `_PASSWORD` / `_NAME` | `postgres` / `5432` / `sonara` / — / `sonara` | Database connection parts (safe for passwords with special characters). |
| `SONARA_DATABASE_POOL_SIZE` | `10` | Connections per process (plus equal overflow). |
| `SONARA_REDIS_URL` | `redis://redis:6379/0` | Redis/Valkey URL. |
| `SONARA_AUTO_MIGRATE` | `true` | The api applies migrations at startup. When `false`, run `sonara migrate` yourself. |
| `SONARA_LIBRARY_BASES` | `/data/music` | Comma-separated container paths library roots may live under. The directory browser cannot leave them. |
| `SONARA_DATA_DIR` | `/data` | Base for config, artwork, cache and backups. |
| `SONARA_CONFIG_DIR` / `SONARA_ARTWORK_DIR` / `SONARA_CACHE_DIR` / `SONARA_BACKUP_DIR` | under `SONARA_DATA_DIR` | Override individual locations (e.g. cache on fast disk). |
| `SONARA_DOWNLOADS_DIR` / `SONARA_INBOX_DIR` / `SONARA_QUARANTINE_DIR` / `SONARA_VIDEOS_DIR` | under `SONARA_DATA_DIR` (`/data/downloads`, `/data/inbox`, `/data/quarantine`, `/data/videos`) | Acquisition staging, the main Sonara Inbox folder, files waiting for review, and music videos. A location outside `/data` must be mounted into the api, worker and scheduler containers too. Extra watched folders are added in Settings → Inbox and must be inside `SONARA_LIBRARY_BASES`, the data folder or the downloads folder. |
| `SONARA_VIDEO_VAAPI_DEVICE` | `/dev/dri/renderD128` | The VA-API render device used when the `videos` settings choose `vaapi` hardware transcoding. Pass the device to the container (`devices: [/dev/dri:/dev/dri]`). |
| `SONARA_SECRET_KEY` | auto | ≥ 32 characters. If unset, generated once and stored in `$SONARA_CONFIG_DIR/secret.key`. Changing it invalidates stored third-party credentials. |
| `SONARA_SETUP_TOKEN` | — | Required by the wizard to create the first admin, if set. |
| `SONARA_PUBLIC_URL` | — | External URL (used in links, and accepted as a browser origin for the Connect WebSocket when a proxy rewrites the `Host` header; also added to a bucket's CORS rule by Configure CORS, which otherwise uses the addresses entered on the location's Streaming tab). |
| `SONARA_ACOUSTID_API_KEY` | — | *Website.* Your own AcoustID application key ([register one](https://acoustid.org/new-application)). Lets recognition look unidentified music up on AcoustID (free for non-commercial use). Without it, only Sonara's own fingerprint database is used. |
| `SONARA_AUDD_API_TOKEN` | — | *Website.* Your own [AudD](https://dashboard.audd.io) API token (a paid service). Recognition sends AudD a 15-second clip of a file only when Sonara's database and AcoustID weren't conclusive, within `paid_daily_limit`; it also identifies music through the microphone. |
| `SONARA_ACRCLOUD_HOST` / `SONARA_ACRCLOUD_ACCESS_KEY` / `SONARA_ACRCLOUD_ACCESS_SECRET` | — | *Website.* Your own [ACRCloud](https://www.acrcloud.com) "Audio & Video Recognition" project (a paid service): its host (such as `identify-eu-west-1.acrcloud.com`), access key and secret. Used like AudD, after it. |
| `SONARA_JAMENDO_CLIENT_ID` | — | *Website.* Your own [Jamendo](https://developer.jamendo.com) client ID (free for non-commercial use). Enables the Jamendo integration: Creative Commons music to search, import and listen to, and downloads where artists allow them. |
| `SONARA_TIDAL_CLIENT_ID` / `SONARA_TIDAL_CLIENT_SECRET` | — | *Website.* Your own TIDAL app ([developer.tidal.com](https://developer.tidal.com)). Enables the TIDAL integration: catalog search and importing tracks, albums, artists' top tracks and public playlists. Metadata only: TIDAL's audio is never streamed or downloaded. |
| `SONARA_TIDAL_COUNTRY` | — (US) | *Website.* The TIDAL catalog's country (two letters). |
| `SONARA_SOUNDCLOUD_CLIENT_ID` / `SONARA_SOUNDCLOUD_CLIENT_SECRET` | — | *Website.* Your own SoundCloud app ([developers.soundcloud.com](https://developers.soundcloud.com); SoundCloud issues apps to Artist Pro subscribers). Enables search, importing playlists and artists' tracks, and downloads of tracks their artists made downloadable. Without it, single track links are still described. |
| `SONARA_LASTFM_API_KEY` | — | *Website.* Your own Last.fm API key ([create one](https://www.last.fm/api/account/create)). With `lastfm` in the library enrichment providers, Last.fm tags fill in genres and suggest moods. In Discover it also powers Similar to Your Favorite Songs, Rediscover Your Favorite Era, sections in the languages people choose, and mood signals. Kept out of the settings API on purpose. |
| `SONARA_STORAGE_LOCAL_BASES` | — | Extra container folders (comma-separated) where local storage locations may live, for mounted SMB/CIFS or NFS shares used for backups, archives and copies. Music libraries stay under `SONARA_LIBRARY_BASES`. See [STORAGE.md](STORAGE.md). |
| `SONARA_STORAGE_SECRET_PATHS` | — | Extra folders (comma-separated) that storage credentials may be read from as secret files, besides `/run/secrets` and Sonara's config folder. |
| `SONARA_STORAGE_ALLOW_LOOPBACK` | `false` | Development and tests only: lets storage providers use loopback addresses (`127.0.0.1`). Never set it on a real server. |
| | | **Module directories** (the next six): all three directories are the Sonara project's by default (the server's own defaults; `docker-compose.yml` passes the same values). An address set to nothing turns its directory off; a directory of your own takes its keys from its own variables. Administrators can set each directory on the website instead (Settings → Modules → Directory → Directory addresses), which replaces its variables without a restart; see [MODULES.md](MODULES.md#the-sonara-registry). |
| `SONARA_REGISTRY_URL` | the project's | The Sonara registry (`registry.json`, registry_version 2): modules, themes and templates in one index; the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/registry.json`. `docker-compose.yml` uses the project's registry and keys unless you set these three; an empty `SONARA_REGISTRY_URL=` turns the registry off. Administrators install modules and themes from it, and everyone can apply templates. Nothing is installed or applied automatically. See [MODULES.md](MODULES.md#the-sonara-registry). |
| `SONARA_REGISTRY_PUBLIC_KEY` | the project's | Ed25519 public key the registry's index must be signed with (`registry.json.sig`); the project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_OFFICIAL_PUBLIC_KEY` | `SONARA_OFFICIAL_MODULES_PUBLIC_KEY` | The official key: registry entries (and their releases) signed with it count as **Official**. The project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_OFFICIAL_MODULES_URL` | the project's | (Older setup, still read.) Address of the official module directory (`registry.json`); the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Modules/main/registry.json`. Administrators browse it and install from it in Administration → Modules. Nothing is ever installed or updated automatically. See [MODULES.md](MODULES.md#module-directories). |
| `SONARA_OFFICIAL_MODULES_PUBLIC_KEY` | the project's | Ed25519 public key (base64 of the 32 raw bytes, or PEM) that the official directory must be signed with (`registry.json.sig`). Only a verified official directory marks modules as **Official**. Without it the directory is shown as unverified. The project's key is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_COMMUNITY_MODULES_URL` | the project's | (Older setup, still read.) Address of the community module directory; the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/community.json`. Community entries are never official, and can't take over an id the official directory lists. |
| `SONARA_COMMUNITY_MODULES_PUBLIC_KEY` | the project's | Ed25519 public key the community directory must be signed with (`community.json.sig`); the project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_MAX_TRANSCODES` | `2` | FFmpeg transcodes running at once per API process. When all are busy, listeners get the original file if their browser can play it. |
| `SONARA_OIDC_CLIENT_SECRET` | — | *Website.* Client secret for single sign-on, if your identity provider gives the client one (confidential client). Leave it unset for public clients, which use PKCE alone. |
| `SONARA_MUSICBRAINZ_CONTACT` | project page | *Website.* Contact (URL or e-mail) included in the User-Agent sent to MusicBrainz, the Cover Art Archive and ListenBrainz (Discover's similar artists), as their usage policies ask. |
| `SONARA_COOKIE_SECURE` | `auto` | `auto` (HTTPS detected via trusted proxy headers), `true`, `false`. |
| `SONARA_TRUSTED_PROXIES` | private ranges | CIDRs whose `X-Forwarded-For`/`-Proto` headers the API trusts. |
| `SONARA_CORS_ORIGINS` | — | Extra allowed origins (only needed for third-party web clients). |
| `SONARA_DEMO_MODE` | `false` | `true`/`1` turns the server into a public demo: visitors press **Try the demo** and get a temporary guest account. See [DEMO.md](DEMO.md). |
| `SONARA_DEMO_GUEST_HOURS` | `3` | How long a guest lasts (1–72). Then it, and everything it created, is deleted. |
| `SONARA_DEMO_MAX_GUESTS` | `100` | Guests at once; beyond that new visitors are asked to try again later. |
| `SONARA_DEMO_GUESTS_PER_IP` | `5` | New guests per address per hour. |
| `SONARA_DEMO_PLAYLIST` | — | A playlist the demo downloads and shows to every guest: a YouTube playlist or channel, a Jamendo, Internet Archive or SoundCloud playlist, or a feed. See [DEMO.md](DEMO.md#the-demo-playlist). |
| `SONARA_DEMO_PLAYLIST_MAX_TRACKS` | `50` | At most this many tracks of the demo playlist are downloaded (1–500). |
| `SONARA_SESSION_IDLE_DAYS` | `30` | Sessions expire after this much inactivity. |
| `SONARA_SESSION_ABSOLUTE_DAYS` | `90` | Maximum session lifetime. |
| `SONARA_LOGIN_RATE_LIMIT_PER_USER` | `10` | Failed logins per username per window. |
| `SONARA_LOGIN_RATE_LIMIT_PER_IP` | `20` | Failed logins per IP per window. |
| `SONARA_LOGIN_RATE_LIMIT_WINDOW_S` | `900` | Rate-limit window (seconds). |
| `SONARA_MAX_DOWNLOAD_CONCURRENCY` | `4` | Ceiling for the download concurrency setting. |
| `SONARA_WORKER_CONCURRENCY` | `4` | Celery worker processes. |
| `SONARA_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`. |
| `SONARA_LOG_FORMAT` | `json` | `json` or `console`. |
| `SONARA_ENVIRONMENT` | `production` | `production`, `development`, `test`. |

## Server settings (UI / API)

Edited in *Settings → Server* or via `PUT /api/v1/settings/{group}`. See [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#settings-administration) for exact fields and limits.

| Group | Highlights |
|-------|-----------|
| `audio` | Preferred formats (ordered), default streaming quality, transcoding (on/off, codec, bitrates, `cache_limit_gb` for the transcode cache, default 10 GB), storage limit for managed acquisitions, and `offline_downloads` (default on: listeners may keep tracks in their browser for offline listening). Transcoding needs FFmpeg (included in the Docker image). |
| `library` | Organization template for acquired files (default `{album_artist}/{album}/{disc_track} - {title}`), excluded patterns, and metadata enrichment: `enabled`, `providers` (`musicbrainz` and `coverartarchive` are on by default; `lastfm` needs `SONARA_LASTFM_API_KEY`), `fetch_artwork`, `prefer_embedded_artwork`, and `version_templates` (a folder template per version type, such as nightcore → `{original_artist}/Nightcore/{title}`, used when a track's main type matches). Existing files are never reorganized without explicit action. |
| `background` | Scan schedule, filesystem watching, default playlist sync frequency, download concurrency, metadata refresh interval, automatic categorization, maintenance window. |
| `accounts` | Public registration (off by default) and the role given to self-registered users. |
| `matching` | Confidence thresholds for linking imported tracks: `auto_threshold` (default 95) links automatically, `review_threshold` (default 80) proposes a match for review. |
| `acquisition` | Enable/pause acquisition, require approval, destination managed library, file-size and duration limits, minimum free disk space, `archive_open_license_only`, and `admins_any_source` (default on: administrators download from any source they ask for themselves, without authorizing it first). Everyone else, and automatic downloads, can only acquire from administrator-authorized sources (Settings → Acquisition → Authorized sources). |
| `integrations` | `spotify_client_id` (your Spotify developer app's client ID), optional `spotify_redirect_uri` and `tidal_redirect_uri` (where TIDAL sends people back after connecting their account; register it in your TIDAL app), and `disabled_providers` (music services that must never be contacted). Edited in *Settings → Integrations*. |
| `analysis` | Local audio analysis: `enabled` (default on; needs FFmpeg, included in the Docker image) and `max_minutes` analyzed per file. CPU only. Automatic mood/activity inference follows `background.auto_categorize`. |
| `metadata` | `precedence`: which source wins for each metadata field after hand-edited (locked) fields — default `authoritative` (identifier-verified provider data), `embedded` (file tags), `enrichment` (provider data found by search), `inferred` (e.g. titles from filenames). Changing it re-resolves the library in the background. Editable with `metadata.edit`. |
| `oidc` | Single sign-on: `enabled`, `provider_name` (button label), `issuer`, `client_id`, `scopes`, `username_claim`, `auto_register` (create accounts on first sign-in, default off) with `default_role`, `link_by_email` (link to an account with the same address when both the provider and Sonara consider it verified, never for administrators or two-factor accounts; default off), `groups_claim` and `allowed_groups`. Register `<SONARA_PUBLIC_URL>/api/v1/auth/oidc/callback` at your provider; the secret goes in `SONARA_OIDC_CLIENT_SECRET`. |
| `backups` | Scheduled backups: `enabled` (default on), `interval` (`daily`/`weekly`), `keep` (default 7), `include_secret_key`, `include_artwork`. See [BACKUPS.md](BACKUPS.md). |
| `maintenance` | `maintenance_mode` with a `message` (only administrators can use Sonara meanwhile), and `check_for_updates` (daily GitHub release check, default off). |
| `notifications` | `webhooks_enabled` (default on) lets users send their notifications to Discord or other services; `allow_private_networks` (default off) also allows `http://` and private-network addresses for services on your own network. Loopback and link-local addresses are always refused. |
| `videos` | Music videos: `enabled`, `auto_match` (search YouTube for official videos of new tracks; default off), `allow_uploads`, `max_upload_mb`, `quota_gb` for local and uploaded videos, `transcode` (convert files browsers can't play, with FFmpeg), `hardware_acceleration` (`none`, `nvenc`, `qsv`, `vaapi` or `videotoolbox`; the GPU must be passed to the container, and a failing encoder falls back to software). Local videos live in `SONARA_VIDEOS_DIR` (default `/data/videos`). Editable with `library.manage`. |
| `inbox` | The Sonara Inbox (off by default): `mode` (continuous, every 5 minutes, hourly, daily, manual), `readiness` (`stable` for `stable_seconds`, or a `marker_name` file), `operation` (`move`, `copy`, `hardlink`, `reflink`; moves across filesystems are copied and verified first), `default_root_id`, routing `rules`, folder `templates` (default and conditional), `identify`, what to do with `unidentified` files and `duplicates`, `quarantine_operation`, `remove_empty_folders`, `watch_method` (`auto` reacts to filesystem events in the scheduler process; `polling` checks every minute, which is also what network filesystems get), `unsupported` (`leave` or `quarantine` files that aren't audio, video or sidecars), `lookup_metadata` (MusicBrainz by recording id or ISRC before routing, when enrichment uses MusicBrainz), and the `album` and `music_video` templates. Extra watched folders (`/inbox/folders`) have their own mode, operation and default library. Editable with `library.manage`. See [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#sonara-inbox--librarymanage). |
| `recognition` | Recognizing unidentified music: `enabled`, `auto_queue` (find unidentified tracks automatically), `acoustid` (allow AcoustID lookups when `SONARA_ACOUSTID_API_KEY` is set), `audd` and `acrcloud` (allow those paid services when their keys are set), `paid_daily_limit` (paid requests a day, library and microphone together; default 100), `microphone` (let listeners identify music playing nearby; needs AudD or ACRCloud), `auto_apply` with `auto_apply_score` (default 0.9). Editable with `metadata.edit`. |
| `duplicates` | `action` for tier 1–2 duplicates (`ask` by default; `keep_both`, `keep_best`, `keep_original`, `keep_smallest`, `prefer_lossless`, `quarantine` (the same as `keep_best` with `move_files`), `ignore`), `min_confidence` (default 0.97), `show_related`, `move_files` (automatic merges move the other copies out of the library, default off; merging by hand asks each time) and `backup_folder` (where moved copies go, sorted by date and library; empty: `duplicates` in the quarantine folder). The backup folder must be inside `/data`, `SONARA_LIBRARY_BASES` or the quarantine folder, outside every library, inbox folder and the downloads folder, and writable; in Docker, mount it first (for example `/mnt/user/media/music-duplicates:/data/duplicates` on the api, worker and scheduler services). Moved copies are listed on the duplicates page (*Backed up*) and can be put back. Files are never deleted. Editable with `library.manage`. |
| `versions` | Alternative versions and recording relationships: `enabled`, `use_musicbrainz` (read MusicBrainz relationships when enrichment is on), `tempo_detection`, `type_auto_confirm` (0.8), `auto_confirm` (0.9), `review_floor` (0.5), `max_title_group` (30), `audio_matches_per_run` (40: how many pairs of recordings each pass compares by sound after undoing a speed or pitch change; needs FFmpeg; 0 turns it off). Editable with `metadata.edit`. See [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#recording-versions-and-relationships-). |
| `compilations` | The compilation importer: `enabled` (off: no new imports, processing or materializing; existing ones stay readable), `default_mode` (`virtual` or `split`, what the process dialog starts on), `min_segment_s`, `silence_noise_db`, `silence_min_ms`. Splitting, silence and transition detection need FFmpeg; virtual tracks don't. Editable with `library.manage`. |
| `subscriptions` | `default_schedule` (`daily` by default; `hourly`, `every_6_hours`, `every_12_hours`, `weekly`, `manual`, or `custom` with `default_cron`): what new subscriptions start with. Settings → Subscriptions can also apply it to every existing subscription. Editable with `system.manage`. |
| `discovery` | External discovery: `enabled`, `refresh_hours` (24), `hidden_gem_fans` (50,000), `new_release_days` (30), `originals_enabled`, `originals_per_run` (100), `auto_acquire_quota_gb` (25: the total size of files automatic discovery acquisitions may keep; 0 turns them off), `default_original_mode` and `default_original_overrides` (what people who never chose get), `min_confidence_floor` (0.7: nothing below it is acted on automatically), `max_auto_per_day` (10) and `max_auto_per_week` (40) (caps on each person's automatic requests). Last.fm suggestions use `SONARA_LASTFM_API_KEY`. Editable with `acquisition.manage`. |
| `lyrics` | `lrclib_enabled` (default on: LRCLIB is free and needs no key), `prefetch` (background lookups, default on), `write_sidecar` (also save fetched synced lyrics as `.lrc` files in managed roots, without word timings, default off), `sharing` (let people with the `lyrics.share` permission publish lyrics to LRCLIB and report wrong ones; public and permanent, default off), `provider_order` (which source wins: embedded, sidecar, LRCLIB, lrc.red, retimed from the original; synced lyrics still beat plain text), `retimed_lyrics` (`apply` or `suggest`: whether a speed edit keeps its original's lyrics retimed automatically or only offers them), `lrcred_enabled` and `lrcred_contact` (lrc.red, off by default; its terms require a contact email address on every request, and a credit and link wherever its lyrics are shown). Editable with `metadata.edit`. |

### Connecting Spotify

Spotify access is metadata only (playlist names and tracks); audio for missing songs comes from YouTube under the authorized-source policy.

1. Sign in at developer.spotify.com and create an app (Web API). Under Spotify's 2026 rules a development-mode app needs its owner to have Premium, and only a few allowed users (5) can connect: add each person's Spotify account under *User Management*.
2. Add the redirect URI Sonara shows in *Settings → Integrations → Music services → Spotify → Settings*. It is `{SONARA_PUBLIC_URL}/api/v1/integrations/spotify/callback` when `SONARA_PUBLIC_URL` is `https://…`, otherwise `http://127.0.0.1:8080/api/v1/integrations/spotify/callback` (Spotify only accepts https or loopback addresses). Set `spotify_redirect_uri` if your address differs, e.g. another port.
3. Paste the app's client ID into Sonara. No client secret is needed (PKCE).
4. Each user clicks *Connect Spotify* (in the same Settings dialog; its playlists are listed there once connected). If the browser can't open the redirect address (a loopback URI while using Sonara from another device), copy the address of the page that failed to load and paste it into Sonara.

Only playlists you own or collaborate on can be imported or monitored. Tokens are encrypted with `SONARA_SECRET_KEY`; changing the key means users must reconnect.

### Organization template placeholders

`{artist}`, `{album_artist}`, `{album}`, `{year}`, `{disc}`, `{track}`, `{disc_track}` (e.g. `1-03` or `03`), `{genre}`, `{title}`, `{recording_id}`, and the version placeholders `{version_type}` (empty for originals), `{original_artist}`, `{original_title}`, `{performing_artist}`, `{remix_artist}`, `{editor}`, `{composition_id}`. The template must contain `{title}` and be a relative path; each segment is sanitized for Linux, Windows (SMB) and macOS file systems.
