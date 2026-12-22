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
| `TZ` | `Etc/UTC` | The containers' time zone. Backup schedules don't follow it: Sonara Vault's policies run in `vault.timezone` (or a policy's own), and Storage's transfer windows in `storage_background.timezone`. |
| `SONARA_GATEWAY_TRUSTED_PROXIES` | `private_ranges` | Proxies the gateway trusts for `X-Forwarded-*` (Caddy syntax: CIDRs or `private_ranges`). |
| `SONARA_MAX_UPLOAD_SIZE` | `200MB` | Maximum request body size through the gateway. Raise it (e.g. `2GB`) to upload larger music videos; the `videos.max_upload_mb` setting applies too. |
| `SONARA_MIGRATION_MAX_UPLOAD_SIZE` | `2GB` | Largest export file the gateway lets through to [Sonara Migration](MIGRATION.md)'s upload (`/api/v1/migration/uploads` only; every other request keeps `SONARA_MAX_UPLOAD_SIZE`). Sonara's own cap is the `migration.max_upload_mb` setting (2048 MB by default): keep this at least as large. |
| `SONARA_CSP_MEDIA_ORIGINS` | — | Optional extra origins (space-separated) the browser may load audio and video from, added to the pages' Content Security Policy by the web and gateway containers. Not needed for direct streaming from storage locations: the web server adds the addresses of locations set to direct or automatic streaming by itself (it asks the API at `SONARA_API_URL`, `http://api:8000` in `docker-compose.yml`). Use it when the web container can't reach the API that way, or for a reverse proxy of your own in front of a bucket. Cloud gateways set up on enabled locations are added the same way. See [STORAGE.md](STORAGE.md#streaming-modes). |

### Server (`SONARA_*`, read by api / worker / scheduler)

**API keys for other services** (Last.fm, with its shared secret for scrobbling, AcoustID, AudD, ACRCloud, Jamendo, TIDAL, SoundCloud, the MusicBrainz contact and the single sign-on client secret) are entered on the website: **Settings → Integrations → API keys** (administrators; also on the Recognition, Single sign-on and TIDAL settings). Secrets are stored encrypted with Sonara's secret key and never shown again. The variables for them, marked *website* below, still work and win over the page, which then shows the key as set by the server's environment. `docker-compose.yml` doesn't pass them to the containers, so with Compose, use the page.

| Variable | Default | Description |
|----------|---------|-------------|
| `SONARA_DATABASE_URL` | — | Full SQLAlchemy URL (`postgresql+psycopg://user:pass@host:5432/db`). If unset, the `SONARA_DB_*` parts are used. |
| `SONARA_DB_HOST` / `_PORT` / `_USER` / `_PASSWORD` / `_NAME` | `postgres` / `5432` / `sonara` / — / `sonara` | Database connection parts (safe for passwords with special characters). |
| `SONARA_DATABASE_POOL_SIZE` | `10` | Connections per process (plus equal overflow). |
| `SONARA_REDIS_URL` | `redis://redis:6379/0` | Redis/Valkey URL. |
| `SONARA_AUTO_MIGRATE` | `true` | The api applies migrations at startup. When `false`, run `sonara migrate` yourself. |
| `SONARA_LIBRARY_BASES` | `/data/music` | Comma-separated container paths library roots may live under. The directory browser cannot leave them. |
| `SONARA_DATA_DIR` | `/data` | Base for config, artwork, cache and backups. Time Machine's memory and chapter images are kept in `<SONARA_DATA_DIR>/timemachine/images` (backed up by Sonara Vault with the kept originals). Fonts for the pictures and PDF files Sonara draws go into `<SONARA_DATA_DIR>/fonts` (not backed up): see [Fonts for pictures and PDF files](#fonts-for-pictures-and-pdf-files). |
| `SONARA_CONFIG_DIR` / `SONARA_ARTWORK_DIR` / `SONARA_CACHE_DIR` / `SONARA_BACKUP_DIR` | under `SONARA_DATA_DIR` | Override individual locations (e.g. cache on fast disk). The backup folder holds Sonara Vault's built-in destination (`<SONARA_BACKUP_DIR>/vault/repo`) and its work folder; the config folder holds the deletion records (`vault/deletions.jsonl`). See [BACKUPS.md](BACKUPS.md). |
| `SONARA_VAULT_PREUPGRADE_BACKUP` | `on` | Before Sonara applies database migrations (an update), it writes a recovery point of the database and configuration to the backup folder, kept 30 days (`vault.operation_points_days`). If that backup fails, Sonara doesn't start and says why. `off` updates without it and logs a warning (not advised). See [BACKUPS.md](BACKUPS.md#the-pre-upgrade-backup). |
| `SONARA_DOWNLOADS_DIR` / `SONARA_INBOX_DIR` / `SONARA_QUARANTINE_DIR` / `SONARA_VIDEOS_DIR` | under `SONARA_DATA_DIR` (`/data/downloads`, `/data/inbox`, `/data/quarantine`, `/data/videos`) | Acquisition staging, the main Sonara Inbox folder, files waiting for review, and music videos. A location outside `/data` must be mounted into the api, worker and scheduler containers too. Extra watched folders are added in Settings → Inbox and must be inside `SONARA_LIBRARY_BASES`, the data folder or the downloads folder. |
| `SONARA_VIDEO_VAAPI_DEVICE` | `/dev/dri/renderD128` | The VA-API render device used when the `videos` settings choose `vaapi` hardware transcoding. Pass the device to the container (`devices: [/dev/dri:/dev/dri]`). |
| `SONARA_SECRET_KEY` | auto | ≥ 32 characters. If unset, generated once and stored in `$SONARA_CONFIG_DIR/secret.key`. Changing it invalidates stored third-party credentials. Sonara Vault backs up the `secret.key` file when a policy includes it, never this variable: keep its value safe yourself. When it's set, it wins over a restored `secret.key`. |
| `SONARA_SETUP_TOKEN` | — | Required by the wizard to create the first admin, if set. |
| `SONARA_PUBLIC_URL` | — | External URL (used in links, shown as the server address in Settings → Subsonic apps and used for the artwork links Subsonic apps get, and accepted as a browser origin for the Connect WebSocket when a proxy rewrites the `Host` header; also added to a bucket's CORS rule by Configure CORS, which otherwise uses the addresses entered on the location's Streaming tab). |
| `SONARA_ACOUSTID_API_KEY` | — | *Website.* Your own AcoustID application key ([register one](https://acoustid.org/new-application)). Lets recognition look unidentified music up on AcoustID (free for non-commercial use). Without it, only Sonara's own fingerprint database is used. |
| `SONARA_AUDD_API_TOKEN` | — | *Website.* Your own [AudD](https://dashboard.audd.io) API token (a paid service). Recognition sends AudD a 15-second clip of a file only when Sonara's database and AcoustID weren't conclusive, within `paid_daily_limit`; it also identifies music through the microphone. |
| `SONARA_ACRCLOUD_HOST` / `SONARA_ACRCLOUD_ACCESS_KEY` / `SONARA_ACRCLOUD_ACCESS_SECRET` | — | *Website.* Your own [ACRCloud](https://www.acrcloud.com) "Audio & Video Recognition" project (a paid service): its host (such as `identify-eu-west-1.acrcloud.com`), access key and secret. Used like AudD, after it. |
| `SONARA_JAMENDO_CLIENT_ID` | — | *Website.* Your own [Jamendo](https://developer.jamendo.com) client ID (free for non-commercial use). Enables the Jamendo integration: Creative Commons music to search, import and listen to, and downloads where artists allow them. |
| `SONARA_TIDAL_CLIENT_ID` / `SONARA_TIDAL_CLIENT_SECRET` | — | *Website.* Your own TIDAL app ([developer.tidal.com](https://developer.tidal.com)). Enables the TIDAL integration: catalog search and importing tracks, albums, artists' top tracks and public playlists. Metadata only: TIDAL's audio is never streamed or downloaded. |
| `SONARA_TIDAL_COUNTRY` | — (US) | *Website.* The TIDAL catalog's country (two letters). |
| `SONARA_SOUNDCLOUD_CLIENT_ID` / `SONARA_SOUNDCLOUD_CLIENT_SECRET` | — | *Website.* Your own SoundCloud app ([developers.soundcloud.com](https://developers.soundcloud.com); SoundCloud issues apps to Artist Pro subscribers). Enables search, importing playlists and artists' tracks, and downloads of tracks their artists made downloadable. Without it, single track links are still described. |
| `SONARA_LASTFM_API_KEY` | — | *Website.* Your own Last.fm API key ([create one](https://www.last.fm/api/account/create)). With `lastfm` in the library enrichment providers, Last.fm tags fill in genres and suggest moods. In Discover it also powers Similar to Your Favorite Songs, Rediscover Your Favorite Era, sections in the languages people choose, and mood signals. With the shared secret below, people can also connect their Last.fm accounts for [scrobbling](#scrobbling-scrobbling). Since 1 December 2026 Last.fm makes new keys only for accounts with Last.fm Pro, and a key whose owner doesn't have it may still send plays (and connect accounts for that), but is refused the rest, tags and similar songs included. Kept out of the settings API on purpose. |
| `SONARA_LASTFM_API_SECRET` | — | *Website.* The shared secret of the same Last.fm API account, shown beside its API key. Only scrobbling to Last.fm uses it; without it nobody can connect a Last.fm account. Since 1.15.0. |
| `SONARA_STORAGE_LOCAL_BASES` | — | Extra container folders (comma-separated) where local storage locations may live, for mounted SMB/CIFS or NFS shares used for backups, archives and copies. Music libraries stay under `SONARA_LIBRARY_BASES`. See [STORAGE.md](STORAGE.md). |
| `SONARA_STORAGE_SECRET_PATHS` | — | Extra folders (comma-separated) that storage credentials may be read from as secret files, besides `/run/secrets` and Sonara's config folder. |
| `SONARA_STORAGE_ALLOW_LOOPBACK` | `false` | Development and tests only: lets storage providers use loopback addresses (`127.0.0.1`). Never set it on a real server. |
| | | **Module directories** (the next six): all three directories are the Sonara project's by default (the server's own defaults; `docker-compose.yml` passes the same values). An address set to nothing turns its directory off; a directory of your own takes its keys from its own variables. Administrators can set each directory on the website instead (Settings → Modules → Directory → Directory addresses), which replaces its variables without a restart; see [MODULES.md](MODULES.md#the-sonara-registry). |
| `SONARA_REGISTRY_URL` | the project's | The Sonara registry (`registry.json`, registry_version 2): modules, themes and templates in one index; the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/registry.json`. `docker-compose.yml` uses the project's registry and keys unless you set these three; an empty `SONARA_REGISTRY_URL=` turns the registry off. Administrators install modules and themes from it, and everyone can apply templates. Nothing is installed or applied automatically. See [MODULES.md](MODULES.md#the-sonara-registry). |
| `SONARA_REGISTRY_PUBLIC_KEY` | the project's | Ed25519 public key the registry's index must be signed with (`registry.json.sig`); the project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_OFFICIAL_PUBLIC_KEY` | `SONARA_OFFICIAL_MODULES_PUBLIC_KEY` | The official key: registry entries (and their releases) signed with it count as **Official**. The project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_OFFICIAL_MODULES_URL` | the project's | (Older setup, still read.) Address of the official module directory (`registry.json`); the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Modules/main/registry.json`. Administrators browse it and install from it in Administration → Modules. Nothing is ever installed or updated automatically. See [MODULES.md](MODULES.md#module-directories-older-setup). |
| `SONARA_OFFICIAL_MODULES_PUBLIC_KEY` | the project's | Ed25519 public key (base64 of the 32 raw bytes, or PEM) that the official directory must be signed with (`registry.json.sig`). Only a verified official directory marks modules as **Official**. Without it the directory is shown as unverified. The project's key is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_COMMUNITY_MODULES_URL` | the project's | (Older setup, still read.) Address of the community module directory; the project's is `https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/community.json`. Community entries are never official, and can't take over an id the official directory lists. |
| `SONARA_COMMUNITY_MODULES_PUBLIC_KEY` | the project's | Ed25519 public key the community directory must be signed with (`community.json.sig`); the project's is `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=`. |
| `SONARA_MAX_TRANSCODES` | `2` | FFmpeg transcodes running at once per API process. When all are busy, listeners get the original file if their browser can play it. |
| `SONARA_OIDC_CLIENT_SECRET` | — | *Website.* Client secret for single sign-on, if your identity provider gives the client one (confidential client). Leave it unset for public clients, which use PKCE alone. |
| `SONARA_MUSICBRAINZ_CONTACT` | project page | *Website.* Contact (URL or e-mail) included in the User-Agent sent to MusicBrainz, the Cover Art Archive and ListenBrainz (Discover's similar artists), as their usage policies ask. |
| `SONARA_COOKIE_SECURE` | `auto` | `auto` (HTTPS detected via trusted proxy headers), `true`, `false`. |
| `SONARA_TRUSTED_PROXIES` | private ranges | CIDRs whose `X-Forwarded-For`/`-Proto` headers the API trusts. Behind a reverse proxy, this also decides whether Sonara sees listeners' own addresses, which tell local listeners from remote ones (see [STORAGE.md](STORAGE.md#network-aware-routing)). |
| `SONARA_CORS_ORIGINS` | — | Extra allowed origins (only needed for third-party web clients). Doesn't apply to `/rest`, which any origin may call because it never uses cookies. |
| `SONARA_DEMO_MODE` | `false` | `true`/`1` turns the server into a public demo: visitors press **Try the demo** and get a temporary guest account. See [DEMO.md](DEMO.md). |
| `SONARA_DEMO_GUEST_HOURS` | `3` | How long a guest lasts (1–72). Then it, and everything it created, is deleted. |
| `SONARA_DEMO_MAX_GUESTS` | `100` | Guests at once; beyond that new visitors are asked to try again later. |
| `SONARA_DEMO_GUESTS_PER_IP` | `5` | New guests per address per hour. |
| `SONARA_DEMO_PLAYLIST` | — | A playlist the demo downloads and shows to every guest: a YouTube playlist or channel, a Jamendo, Internet Archive or SoundCloud playlist, or a feed. See [DEMO.md](DEMO.md#the-demo-playlist). |
| `SONARA_DEMO_PLAYLIST_MAX_TRACKS` | `50` | At most this many tracks of the demo playlist are downloaded (1–500). |
| `SONARA_SESSION_IDLE_DAYS` | `30` | Sessions expire after this much inactivity. |
| `SONARA_SESSION_ABSOLUTE_DAYS` | `90` | Maximum session lifetime. |
| `SONARA_LOGIN_RATE_LIMIT_PER_USER` | `10` | Failed logins per username per window (Subsonic apps' sign-ins too). |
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
| `audio` | Preferred formats (ordered), `default_streaming_quality` (`original` by default; also `lossless`, `high`, `standard`, `data_saver`), `default_remote_streaming_quality` (the default for listeners outside `storage_streaming.local_networks` who chose no remote quality of their own; `null`, the default, means the same as `default_streaming_quality`), transcoding (on/off, codec, bitrates, `cache_limit_gb` for the transcode cache, default 10 GB), storage limit for managed acquisitions, and `offline_downloads` (default on: listeners may keep tracks in their browser for offline listening). Transcoding needs FFmpeg (included in the Docker image). |
| `library` | Organization template for acquired files (default `{album_artist}/{album}/{disc_track} - {title}`), excluded patterns, and metadata enrichment: `enabled`, `providers` (`musicbrainz` and `coverartarchive` are on by default; `lastfm` needs `SONARA_LASTFM_API_KEY`), `fetch_artwork`, `prefer_embedded_artwork`, and `version_templates` (a folder template per version type, such as nightcore → `{original_artist}/Nightcore/{title}`, used when a track's main type matches). Existing files are never reorganized without explicit action. |
| `background` | Scan schedule, filesystem watching, default playlist sync frequency, download concurrency, metadata refresh interval, automatic categorization. Since 1.12.0 the website no longer offers a maintenance hour: backups run on their Sonara Vault policy's schedule (Vault → Scheduled backups). `maintenance_enabled` and `maintenance_hour` are still accepted but do nothing. |
| `accounts` | Public registration (off by default) and the role given to self-registered users. |
| `matching` | Confidence thresholds for linking imported tracks: `auto_threshold` (default 95) links automatically, `review_threshold` (default 80) proposes a match for review. |
| `acquisition` | Enable/pause acquisition, require approval, destination managed library, file-size and duration limits, minimum free disk space, `archive_open_license_only`, and `admins_any_source` (default on: administrators download from any source they ask for themselves, without authorizing it first). Everyone else, and automatic downloads, can only acquire from administrator-authorized sources (Settings → Acquisition → Authorized sources). |
| `integrations` | `spotify_client_id` (your Spotify developer app's client ID), optional `spotify_redirect_uri` and `tidal_redirect_uri` (where TIDAL sends people back after connecting their account; register it in your TIDAL app), and `disabled_providers` (music services that must never be contacted). Edited in *Settings → Integrations*. |
| `analysis` | Local audio analysis: `enabled` (default on; needs FFmpeg, included in the Docker image) and `max_minutes` analyzed per file. CPU only. Automatic mood/activity inference follows `background.auto_categorize`. |
| `metadata` | `precedence`: which source wins for each metadata field after hand-edited (locked) fields — default `authoritative` (identifier-verified provider data), `embedded` (file tags), `enrichment` (provider data found by search), `inferred` (e.g. titles from filenames). Changing it re-resolves the library in the background. Editable with `metadata.edit`. |
| `oidc` | Single sign-on: `enabled`, `provider_name` (button label), `issuer`, `client_id`, `scopes`, `username_claim`, `auto_register` (create accounts on first sign-in, default off) with `default_role`, `link_by_email` (link to an account with the same address when both the provider and Sonara consider it verified, never for administrators or two-factor accounts; default off), `groups_claim` and `allowed_groups`. Register `<SONARA_PUBLIC_URL>/api/v1/auth/oidc/callback` at your provider; the secret goes in `SONARA_OIDC_CLIENT_SECRET`. |
| `backups` | The scheduled backups of Sonara 1.11: `enabled` (default on), `interval` (`daily`/`weekly`), `keep` (default 7, 1 to 100), `include_secret_key` (on), `include_artwork` (on), `keep_local_copy` (off). Since 1.12.0 they are read **once**, the first time Sonara Vault starts with no policy, to create the *Essential Protection* policy; changing them afterwards does nothing. Backups are set up in Vault → Policies. See [BACKUPS.md](BACKUPS.md#essential-protection-from-your-old-settings). |
| `vault` | Sonara Vault: the time zone of its schedules, Vault jobs at once, where protected operations keep their files and points and how long, the protection for risky operations, recycle bin and revision retention, and the default Vault notifications. Policies, destinations and keys aren't settings: they're in the Vault center. Editable with `vault.manage` (in Vault → Settings). See [below](#sonara-vault-vault). |
| `timemachine` | Sonara Time Machine: on for everyone, one Time Machine job at a time, and sharing with people on this server allowed. Each person's own Time Machine settings aren't server settings: they're in Time Machine → Settings. Editable with `system.manage` (in Settings → Time Machine). See [below](#sonara-time-machine-timemachine). |
| `blend` | Sonara Blend: on, invitation links allowed, guests off, music from outside the library and comparing how music sounds on; limits on people, tracks, Blends per person, refreshes, jobs, past playlists, invitations and guests; routine notifications at once. Each person's Blend preferences aren't server settings: they're in Blends → Settings. Editable with `system.manage` (in Settings → Blend). See [below](#sonara-blend-blend). |
| `insights` | Sonara Insights: on; a play counts from 30 seconds or half the track and is complete from 90 %; limits for questions, dashboards, reports and files; links and public pages off; what is measured; and how long data is kept (listening for good). Each person's Insights preferences aren't server settings: they're on the same page, under **Your preferences**. Editable with `system.manage` (in Settings → Insights). See [below](#sonara-insights-insights). |
| `visualizer` | Sonara Visualizer: on; songs prepared for it when asked, in 256 MB of space; displays, overlays and programs with an API key on, at most 30 updates a second; lights off; people may count which presets they use; 500 presets and 200 pictures per person. Editable with `system.manage`; see [below](#sonara-visualizer-visualizer). |
| `scrobbling` | Sending people's plays to their own ListenBrainz and Last.fm accounts: allowed for both services and for people's own servers on the internet, not on private networks. Nothing is sent before someone connects an account. Editable with `system.manage` (in Settings → Integrations → Scrobbling). See [below](#scrobbling-scrobbling). |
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
| `collections` | Sonara Collections: on by default, with monitoring, automatic acquisition and automatic monitoring off; catalog request budgets, limits per server and per person, priority weights, preview thresholds, digests, history and monitoring defaults. See [below](#sonara-collections-collections). Editable with `acquisition.manage` (in Collections → Settings). |
| `watch` | Sonara Watch: batched detection (on, but it asks only while someone monitors an artist), the adaptive refresh schedule, daily request limits per catalog service, retries after a release, limits per person, YouTube channel feeds and calendar feeds (both allowed), reminder days, Release Radar defaults, the Watch digest (daily) and retention. Monitoring itself and the catalog request budget stay in `collections`. Editable with `acquisition.manage` (in Watch → Settings). See [below](#sonara-watch-watch). |
| `quality` | Sonara Quality: scheduled analysis and verification, monitoring for upgrades, automatic upgrades, backup maintenance, automatic cleanup and digests all off; how deep each kind of check goes, the window and limits of background work, the search budget, the default replacement strategy, backup retention, protection and quota, playing another version, notifications and history. Editable with `system.manage`. See [below](#sonara-quality-quality). |
| `migration` | Sonara Migration: server sources may reach the local network but not this machine, the largest upload (2048 MB) and how long uploads (72 hours) and temporary files (24 hours) are kept, two migrations at once, the default automation policy (hold back), the duplicate tolerance for imported plays (60 seconds), the batch size (1,000), and whether server credentials are kept for later synchronizations (off). Editable with `migration.manage` (in Migration → Settings). See [below](#sonara-migration-migration). |
| `subsonic` | Subsonic apps (Settings → Server settings → Subsonic apps, `system.manage`): `enabled` (default on; off turns `/rest` off for everyone and every app is told "Subsonic apps are turned off on this server.", while app passwords and API keys are kept) and `token_auth` (default on: older apps sign in with a salted md5 token of the app password; off refuses it with code 41, and those apps must send the app password as is or use an API key). No environment variables of its own: failed sign-ins use the `SONARA_LOGIN_RATE_LIMIT_*` limits. See [SUBSONIC.md](SUBSONIC.md). |
| `storage`, `storage_cache` | Sonara Storage and the cache of remote files: see [STORAGE.md](STORAGE.md#settings-and-environment) and [Caching](STORAGE.md#caching). Editable with `storage.manage`. |
| `storage_streaming` | Settings → Storage → Streaming. `local_networks` (CIDRs whose clients count as local, everyone else as remote, at most 64; default `127.0.0.0/8`, `::1/128`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `169.254.0.0/16`, `fe80::/10`; it decides only which copy and quality a listener gets), `variants_enabled` (stored streaming variants, default off), `variant_profiles` (up to 10: `key`, `label`, `codec` `opus`/`aac`/`mp3`, `bitrate_kbps` 32–512, `sample_rate_hz` `44100`/`48000`/`null` for the source's, `channels` 1 or 2, `quality` served (`high`, `standard`, `data_saver` or none; one enabled profile per quality), `location_id` (a general-purpose location, or `null` for `<SONARA_DATA_DIR>/variants`), `enabled`; two ship as examples, "Remote Opus 128" for Standard and "Data saver Opus 64" for Data saver), `variants_on_import` (off), `variants_on_request` (off: keep a variant after an on-demand transcode), `variant_daily_limit` (500). Editable with `storage.manage`. See [STORAGE.md](STORAGE.md#network-aware-routing). |
| `storage_budget` | Settings → Storage → Cloud Usage → Budget and alerts. Everything is off until set: `billing_cycle_day` (1; 29–31 mean the last day of shorter months; a provider's prices can set their own), `currency` (null), `monthly_allowance` (null) and `provider_allowances` (`{provider id: amount}`, empty): estimated cost allowances per billing period, never a spending cap; `warning_percents` (`[50, 75, 90, 100]`), `emergency_suspend_percent` (null; 50–1,000: suspend cloud playback at that share of an allowance), `max_replication_storage_gb` (null), `max_background_requests` (null, per billing period), `transfer_alerts` and `request_alerts` (empty lists of report-only alerts: `scope` installation/provider/location/user, `scope_id`, `period` day/week/month/billing, `limit_gb` or `limit`, `count_estimated` false), `cache_hit_rate_floor` (null, percent), `cache_hit_rate_days` (7), `cache_hit_rate_min_lookups` (100). Editable with `storage.manage`. See [STORAGE.md](STORAGE.md#budgets-and-alerts). |
| `storage_protection` | Settings → Storage → Usage protection. Every limit is 0 (off) and detection is off by default: `stream_requests_per_minute` (0) and `signed_urls_per_minute` (0) per account, `stream_lease_s` (90: how long a device counts as streaming after its last request or playback report), `proxy_open_range_cap_mb` (0), `proxy_min_read_kb` (0), `reservation_step_kb` (1024: how much a strict allowance reserves at a time), `detection_enabled` (off), `detection_window_minutes` (15), `detection_persistence` (2 flagged windows in a row), `detection_score` (2 indicators at once), `household_devices` (4), `thresholds` per window (`transfer_mb` 4096, `distinct_tracks` 300, `full_downloads` 150, `parallel_streams` 6, `signed_urls` 300, `requests` 5000, `sessions` 8, `seeks` 1500), `responses` (`["notify"]`; also `reduce_concurrency`, `disable_prefetch`, `suspend_cloud`, `require_reauth`, `force_proxy`, `restrict_account`), `response_minutes` (60), `reduced_streams` (1). Values that would act on a single event are refused. Allowances themselves aren't settings: they're kept on Settings → Storage → Allowances. Editable with `storage.manage`. See [STORAGE.md](STORAGE.md#allowances-and-usage-protection). |
| `storage_background` | Settings → Storage → Background transfers. `enabled` (off: nothing below applies; pauses work either way), `timezone` (`UTC`, for the transfer windows), `total_mbps` (null: no limit for all kinds together), and `kinds`: for `replication`, `migration`, `scanning`, `metadata`, `fingerprinting`, `analysis`, `backups`, `restores` and `cache_warming`, each `{ mbps, max_jobs, window_start, window_end, pause_during_remote_streams }` (null, null, null, null, false; `max_jobs` applies to replication, migration and backups, windows and the remote-streams switch to the kinds that can wait, backups included). `backups` covers Sonara Vault's uploads and Sonara Quality's audio backups; `restores` ("Restores from backups", `mbps` only) covers Vault's downloads for restores, verification and restore tests. Vault's transfers are paced on local folders and SMB or NFS shares too. Editable with `storage.manage`. See [STORAGE.md](STORAGE.md#background-transfers). |
| `lyrics` | `lrclib_enabled` (default on: LRCLIB is free and needs no key), `prefetch` (background lookups, default on), `write_sidecar` (also save fetched synced lyrics as `.lrc` files in managed roots, without word timings, default off), `sharing` (let people with the `lyrics.share` permission publish lyrics to LRCLIB and report wrong ones; public and permanent, default off), `provider_order` (which source wins: embedded, sidecar, LRCLIB, lrc.red, retimed from the original; synced lyrics still beat plain text), `retimed_lyrics` (`apply` or `suggest`: whether a speed edit keeps its original's lyrics retimed automatically or only offers them), `lrcred_enabled` and `lrcred_contact` (lrc.red, off by default; its terms require a contact email address on every request, and a credit and link wherever its lyrics are shown). Editable with `metadata.edit`. |

### Sonara Collections (`collections`)

Edited in Collections → Settings → Server settings (people with `acquisition.manage` or `system.manage`) or with
`PUT /api/v1/settings/collections`; Watch → Settings → Server edits the monitoring switch, the catalog budget, the
refresh interval and the monitoring limits too. There are no environment variables for Collections. Everything that
acts on its own is off by default; turning `monitoring_enabled`, `auto_acquire_enabled` or `enrollment_enabled` on
starts its scheduled pass. A person's limits can't exceed the server's, and every limit here comes on top of the
acquisition engine's and Sonara Storage's own, never instead of them. See [COLLECTIONS.md](COLLECTIONS.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | Off: nobody can create collections and no Collections background work runs; existing collections stay readable. |
| `monitoring_enabled` | off | Monitoring artists, releases and Sonara Watch's targets: the catalog refresh and the target checks run every 10 minutes while it's on, and batched detection daily. Off: nothing is checked and Watch works from the library and stored catalog data. |
| `auto_acquire_enabled` | off | Automatic acquisition for collections set to Automatic (every 15 minutes while it's on). While it's on, Sonara Flow's and Discover's automatic requests are refused past the counts below too. |
| `enrollment_enabled` | off | Lets people turn on automatic monitoring rules (a daily pass; needs monitoring on). |
| `refresh_interval_hours` | 168 | The shortest refresh interval a profile may choose (6 hours to 90 days); profiles can ask for less often, never more often. Artists and releases whose profiles don't choose follow Sonara Watch's adaptive schedule (`watch.interval_*`). |
| `catalog_requests_per_run`, `catalog_requests_per_day` | 60, 2000 | The catalog request budget for refreshes, collection scans, tracklist checks and Sonara Watch's checks; every service's requests count against this total, and `watch.provider_requests_per_day` limits each service under it. 0 a day stops all checks. MusicBrainz allows one request a second for the whole server. |
| `max_collections_per_user` | 200 | |
| `max_monitored_artists_per_user`, `max_monitored_releases_per_user` | 50, 200 | Lowering them pauses the newest monitoring beyond them; it resumes when there's room. |
| `max_requirements_per_collection` | 5000 | |
| `max_auto_acquisitions_per_day`, `max_auto_acquisitions_per_week` | 25, 100 | Automatic acquisitions for the whole server, Collections', Flow's and Discover's counted together. |
| `max_auto_acquisitions_per_user_day`, `max_auto_acquisitions_per_user_week` | 10, 40 | The same, per person. |
| `max_concurrent_acquisitions` | 2 | Collections' downloads at the same time. |
| `max_storage_gb` | 25 | Audio Collections acquired that's still in the library (copies and variants don't count). 0: no extra limit. |
| `max_video_storage_gb` | 10 | Music videos downloaded from Collections → Missing videos, within the videos quota. 0: no extra limit. |
| `max_download_mbps` | 0 | Bandwidth cap for automatic downloads from yt-dlp sources. 0: no limit. |
| `max_versions_per_composition` | 3 | Collections stop acquiring other versions of a song automatically once the library has this many. |
| `min_free_space_gb`, `min_cloud_free_gb` | 20, 0 | Free space to keep where acquisitions go, and on cloud locations. |
| `min_match_confidence` | 0.9 | Sources less close than this wait for a person before they're requested; verifying what arrives uses the higher of this and `matching.auto_threshold`. |
| `priority_weights` | | Points for each priority factor: `explicit_request` 50, `favorite_artist` 30, `almost_complete` 25, `wishlist` 20, `missing_original` 15, `frequently_played_artist` 15, `frequently_played_release` 10, `recent_release` 10, `collection_importance` 10, `high_confidence` 10, `source_available` 5, `large_file` −10, `low_storage` −15, `low_bandwidth` −10, and `age_per_day` 1 (added for every day a recording waits). Each −100 to 100 (`age_per_day` 0 to 20). API only. |
| `confirm_over_requirements`, `confirm_over_gb` | 50, 5 | Completing more recordings, or more estimated gigabytes, than this needs a confirmed preview. |
| `digest_frequency` | `daily` | Collections notifications for people who didn't choose: `daily` or `weekly` digest; `off` sends them as they happen to everyone, whatever they chose. Since Sonara Watch, the digest counts missing recordings found, acquisitions, completions and replications only; release and monitoring news is in Watch's digest (`watch.digest_frequency`), and other Collections notifications arrive at once. |
| `history_days` | 400 | How long collection history (with Sonara Watch's activity) is kept (30 to 3,650 days); rows a milestone refers to stay. 400 days so a January Rewind still reads the whole previous year. |
| `monitoring_defaults` | see below | The last level of monitoring settings, after the artist or release, its profile and the person's library defaults. |

`monitoring_defaults`: `mode` `full` (also `manual`, `selected`, `studio`, `existing`, `future`, `completionist`,
`custom`), `release_types` `["album", "ep"]`, `existing` true, `future` true, `alternatives` false, `videos` false,
`acquisition_mode` `disabled` (also `suggest`, `wishlist`, `ask`, `auto`), `notify` true. `existing`, `future`,
`alternatives` and `videos` count only when `mode` is `custom`; the other modes preset them.

### Sonara Watch (`watch`)

Edited in Watch → Settings (the **Server** section and the server parts of the other sections, for people with
`acquisition.manage` or `system.manage`) or with `PUT /api/v1/settings/watch`. There are no environment variables for
Watch. Monitoring itself (`monitoring_enabled`), the catalog request budget and the monitored artists and releases per
person stay in [`collections`](#sonara-collections-collections). Nothing here makes requests on its own while nobody
monitors anything. Lowering a limit per person deletes nothing: targets beyond a lower limit are paused (the newest
first) and resume when there's room, and otherwise nothing new can be added until there's room. See
[WATCH.md](WATCH.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `batch_detection` | on | Once a day, one ListenBrainz request for fresh releases finds the monitored artists with a release Sonara doesn't know, so their discography is read only when something changed. It runs only while someone monitors an artist with a MusicBrainz identity in a mode other than Manual. |
| `batch_detection_days` | 30 | How far back and ahead it looks (1 to 90 days). |
| `provider_requests_per_day` | `musicbrainz` 2000, `deezer` 2000, `listenbrainz` 24 | Daily requests per catalog service, under the `collections.catalog_requests_per_day` total (0 to 86,400 each, at most 50 services; a module's provider id is `mod_` and a hash). A service not listed has only the total; 0 keeps Watch from asking it. |
| `interval_due_hours` | 4 | How often an artist or release is checked around a release date (1 to 48 hours). |
| `due_window_days` | 3 | "Around" means within this many days of the date, before or after (0 to 14). |
| `interval_near_hours` | 24 | How often while a release is announced within `near_days` (2 to 168 hours). |
| `near_days` | 30 | (1 to 365.) |
| `interval_far_hours` | 168 | How often for an active artist: a release within `active_days`, or something announced (6 to 720 hours). |
| `active_days` | 180 | (7 to 3,650.) |
| `interval_inactive_hours` | 336 | How often for everyone else (24 to 2,160 hours). The intervals must grow in this order: due ≤ near ≤ far ≤ inactive. |
| `jitter_pct` | 15 | Spreads checks by up to this share of the interval, so they don't all happen at once (0 to 50 %). |
| `backoff_min_minutes` | 60 | The first wait after a failed check, doubling each time; also how long a service that answered "too many requests" is left alone (5 to 1,440 minutes). |
| `backoff_max_hours` | 168 | The longest wait (1 to 720 hours). The last verified catalog data is kept meanwhile. |
| `release_retry_hours` | `[1, 6, 24, 72]` | Hours after a release when Sonara looks again for its missing recordings (1 to 6 values, each 1 to 336, increasing), then the weekly search; within Collections' searches per run. |
| `max_followed_artists_per_user` | 500 | Followed artists per person (0 to 100,000; 0: nobody can follow). |
| `max_targets_per_user` | 100 | Monitoring targets per person, every kind together (0 to 10,000). |
| `max_compositions_per_user`, `max_labels_per_user` | 50, 25 | Per kind (0 to 10,000). |
| `max_credit_targets_per_user`, `max_searches_per_user` | 10, 10 | Per kind (0 to 1,000). |
| `max_feeds_per_user`, `max_channels_per_user`, `max_module_targets_per_user` | 25, 25, 25 | Per kind (0 to 1,000). |
| `max_monitored_playlists_per_user` | 25 | External playlists Watch acts on for a person: notifications about changes, a playlist of new finds, or a missing-songs mode chosen in Watch (0 to 1,000). |
| `max_discoveries_per_refresh` | 50 | New release groups one check stores, and matches one target gets per check (1 to 1,000); the rest come with the next check. |
| `search_results_per_run` | 25 | Results a discovery search offers per run (1 to 100). |
| `search_min_interval_hours` | 24 | How often a discovery search may run at most (24 to 720 hours). |
| `feed_interval_minutes` | 360 | How often feeds and YouTube channels are read at most (60 to 10,080 minutes). |
| `channel_feeds_enabled` | on | Off: nobody can watch a YouTube channel and no channel is read. Videos of monitored artists still come through video matching. |
| `enrollment_confirm_over` | 10 | When automatic monitoring would start more artists than this for a person in one run, it proposes them in the Discovery Inbox instead (0 to 1,000; 0: always propose). |
| `calendar_feeds_enabled` | on | Off: no new calendar feeds, and every feed address answers "not found". |
| `max_calendar_feeds_per_user` | 5 | (0 to 100.) |
| `reminder_offsets_days` | `[7, 1, 0]` | Reminder days before a release for people who didn't choose (up to 5, each 0 to 365; 0 is release day). |
| `radar_refresh_hours` | 24 | How often Release Radar is rebuilt for people who didn't choose (1 to 168 hours). |
| `radar_size` | 50 | Release Radar's length for people who didn't choose (10 to 500 tracks). |
| `radar_age_days` | 14 | Release Radar's window for people who didn't choose (1 to 90 days). |
| `snapshot_keep_weeks` | 8 | How long weekly Radar copies are kept for people who didn't choose (1 to 104 weeks). |
| `digest_frequency` | `daily` | Watch notifications for people who didn't choose: `daily` or `weekly` summary. `off`: no summaries for anyone, everyone gets Watch notifications as they happen. Monitoring problems and administrator alerts never wait. |
| `change_events_days` | 400 | Days of release and catalog changes kept (30 to 3,650). |
| `ledger_days` | 400 | Days Sonara remembers which news it already sent someone, so nothing is sent twice (30 to 3,650). |
| `inbox_state_days` | 365 | Days dismissed, snoozed and ignored Discovery Inbox items stay remembered (30 to 3,650). |
| `usage_days` | 90 | Days of per-service request counts kept (7 to 3,650). |

### Sonara Quality (`quality`)

Edited in Quality → Settings (people with `system.manage`) or with `PUT /api/v1/settings/quality`. There are no
environment variables for Quality. Everything that acts on its own is off by default: a server that never uses Quality
only reads the headers of newly imported files. Turning on `monitoring_enabled`, `auto_upgrade_enabled`,
`replace_without_backup_allowed`, `backup_maintenance_enabled` or `automatic_cleanup` asks for a confirmation in the
settings page. See [QUALITY.md](QUALITY.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `probe_on_import` | on | Read the technical headers (codec profile, bitrate mode, encoder, a FLAC file's audio checksum) of each imported file. Never a decode. |
| `analysis_scan_enabled` | off | Analyse the library in the background (every 15 minutes, inside the window). Off: files are analysed only when someone asks, and during upgrades. |
| `verification_scan_enabled` | off | Verify the library in the background at `verification.library_scan`. |
| `analyze_non_primary` | on | Scheduled analysis also covers a recording's other files, after the primary ones. |
| `window_start`, `window_end` | `01:00`, `06:00` | When scheduled analysis and verification may start (HH:MM; the end may be after midnight); a scheduled scan stops at the window's end. Both or neither; `null` for both: any time. Upgrade monitoring isn't limited to the window. |
| `timezone` | `UTC` | The window's time zone (an IANA name such as `Europe/Berlin`; saving one Sonara doesn't know is refused). |
| `max_concurrency` | 1 | Files a scan (scheduled or started by someone) works on at once (1 to 8). |
| `max_minutes_per_run`, `max_files_per_run` | 60, 500 | How long, and how many files, one scheduled run may take (a run also stops at the window's end). |
| `max_temp_gb` | 5 | Temporary space a scan may use for copies of remote files. |
| `low_priority` | on | Run the decoders of every analysis and verification at a low CPU priority, below playback. |
| `verification` | see below | How deep each kind of verification goes. |
| `spectrogram_cache_mb` | 512 | The space for drawn spectrograms (16 MB and up); the least recently used go first. |
| `monitoring_enabled` | off | Search for upgrades of the recordings on the quality watchlist in the background (hourly, while something is on it or would join it: a recording a shared profile that looks for upgrades applies to, or a temporary fallback), and let shared profiles that look for upgrades add their recordings. |
| `searches_per_run`, `searches_per_day` | 20, 200 | The upgrade search budget, per pass and per UTC day. Searches people and workflows start count too; 0 a day stops searching. |
| `search_backoff_hours`, `max_backoff_days` | 24, 30 | After an empty search, how long before the next one; it doubles each time, up to the maximum. |
| `max_search_attempts` | 10 | How many times a recording is searched before Sonara gives up, unless its profile sets **Searches per recording**. |
| `auto_upgrade_enabled` | off | Let recordings a manager allowed to upgrade automatically be upgraded without asking, within the shared automatic acquisition limits (`collections.max_auto_acquisitions_*`, `max_concurrent_acquisitions`). |
| `inbox_candidates_to_review` | off | On: the upgrade candidate made from a file the Inbox quarantines as another quality of a recording you own waits in Quality review for a person (never used automatically; the Inbox item says it's held there). Off: it's offered like any other candidate. Either way the file stays quarantined until it's used. |
| `replacement_default` | `replace_with_backup` | What happens to the old file when a profile doesn't choose: `keep_both`, `replace_with_backup`, `replace_after_retention`, `manual_cleanup`, `never_replace`, or `replace_without_backup` (only while allowed). |
| `replace_without_backup_allowed` | off | Allow profiles to delete the old file without a backup. Off: a backup is kept anyway. |
| `backup_maintenance_enabled` | off | The daily backup pass: checks backups, announces and marks expiring ones, and runs automatic cleanup. |
| `backup_retention` | `90d` | How long backups are kept unless a shared profile says otherwise: `7d`, `30d`, `90d`, `1y`, `custom` (`backup_retention_days`), `indefinite`, `keep_latest`, `keep_versions` (`backup_keep_versions`), `preserve_originals` (the first backup of a recording for good, later ones `backup_retention_days`). |
| `backup_retention_days` | 90 | For `custom` and `preserve_originals` (1 to 36,500). |
| `backup_keep_versions` | 1 | For `keep_versions` (1 to 100). |
| `backup_protection` | `protected` | Protected backups can't be deleted before their retention ends except by an administrator, and Storage's deletion, migration and replication skip them. Enforced by Sonara, not by a provider's object lock. `standard`: managers can delete them at any time. |
| `backup_quota_gb` | 0 | The most space backups may use (0: no separate quota). When it's full, upgrades that need a backup wait. |
| `backup_verify_interval_days` | 30 | How often the daily pass checks each backup again. |
| `backup_expiring_notice_days` | 7 | How far ahead managers are told about backups that expire (0 to 365). |
| `automatic_cleanup` | off | The daily pass deletes expired backups without a preview, at most `cleanup_confirm_over` in a run, and tells managers about the rest (needs `backup_maintenance_enabled`). |
| `cleanup_confirm_over` | 20 | A cleanup of more backups than this needs an administrator, and is the most automatic cleanup deletes in a run. |
| `alternate_asset_fallback` | on | When every copy of a track's preferred file is unreachable, another file of the recording may play (each person can turn it off for themselves; never in *Original quality only* mode). |
| `digest_frequency` | `off` | Quality digests: `daily` or `weekly` as the default for people who didn't choose. `off`: no digests for anyone. |
| `notification_min_severity` | `info` | The default threshold for Quality notifications (`info`, `warning`, `error`) for people who didn't choose: notifications below it aren't sent. |
| `history_days` | 0 | How long Quality history is kept: 0 for good, otherwise at least 30 days. |

`verification`: `acquisition` `container` (every download is checked at this level before it's catalogued; a damaged one
fails), `upgrade_candidate` `full_decode` (a staged upgrade before it may replace anything), `library_scan`
`partial_decode` (scheduled verification), `restore` `full_decode` (recorded after a rollback, never a reason to refuse
the original bytes back). Levels: `metadata`, `container`, `partial_decode`, `full_decode`, `checksum`,
`comprehensive`.

### Sonara Migration (`migration`)

Edited in Migration → Settings (people with `migration.manage`) or with `PUT /api/v1/settings/migration`. Apart from
the gateway's `SONARA_MIGRATION_MAX_UPLOAD_SIZE` there are no environment variables for Migration; bandwidth, transfer
windows and budgets for copies are Sonara Storage's (`storage_background`, `storage_budget`). See
[MIGRATION.md](MIGRATION.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `allow_private_networks` | on | Server sources (administrators only) may reach private network addresses, such as a Navidrome, Plex or Jellyfin on your network. Personal sources only ever reach public addresses. |
| `allow_loopback` | off | Server sources may reach this machine itself (`localhost`). |
| `max_upload_mb` | 2048 | The largest export file one upload may be, in MB (1 to 65,536). The gateway's `SONARA_MIGRATION_MAX_UPLOAD_SIZE` must let it through. |
| `upload_retention_hours` | 72 | Hours an upload is kept, unless a job in progress still reads it (1 to 2,160). |
| `max_concurrent_jobs` | 2 | Migration jobs that run at once; others wait for resources (1 to 16). |
| `default_automation_policy` | `suppress` | What a new plan starts with: `suppress` (nothing reacts to imported data) or `defer` (events workflows would react to are kept for a follow-up review). Each plan can change it or let its owner's chosen workflows react; letting every automation react is chosen only when approving, by someone with `migration.manage`. |
| `history_dedupe_seconds` | 60 | Imported plays of the same recording from different sources (or played in Sonara) within this many seconds are the same play (0 to 3,600). A plan can set its own. |
| `batch_size` | 1000 | Records handled per batch, each its own transaction and checkpoint (50 to 1,000). |
| `keep_credentials_default` | off | **Keep passwords for later synchronizations**: used when whoever connects a source leaves **Keep the credential** at *As this server does by default*. Off: a password is deleted when the migration that used it finishes. On: passwords are kept too. API keys and tokens are kept either way, until the source is disconnected, unless the person connecting it chooses otherwise. |
| `temp_retention_hours` | 24 | Hours temporary files under `<data>/migration/tmp` are kept (1 to 720). |

### Sonara Vault (`vault`)

Edited in Vault → Settings → Server settings (people with `vault.manage`; `system.manage` holders reach it too), or with
`PUT /api/v1/settings/vault` (or `/api/v1/vault/settings`). Every change is recorded in the audit log. The only
environment variable is `SONARA_VAULT_PREUPGRADE_BACKUP` (above). Policies, destinations and encryption keys aren't
settings: they're in the Vault center. Bandwidth and transfer windows for backups and restores are Storage's
(`storage_background` kinds `backups` and `restores`). See [BACKUPS.md](BACKUPS.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `timezone` | `UTC` | **Time zone**: the time zone schedules, retention periods and reports use when a policy doesn't choose its own. Any IANA time zone, such as `Europe/Berlin`. |
| `max_concurrent_jobs` | 1 | **Vault jobs at once** (1 to 4). Others wait their turn. |
| `operation_destination_id` | none | **Where operations keep files**: the destination protected operations store files and database points on. None: this server's backup folder. Must be an existing destination. |
| `operation_points_days` | 30 | **Keep operation recovery points (days)**: how long retention keeps points made before an operation and before Sonara updates its database, and one-off backups made without a policy (1 to 3,650). Pinned points stay. |
| `operation_point_max_age_min` | 60 | **Reuse a database point up to (minutes old)**: a protected operation that needs a database point reuses one this recent instead of making a new one (1 to 1,440). |
| `protection` | `{}` | **Protection for risky operations**: an operation kind → `required`, `best_effort` or `off`. Kinds left out keep their default (see [Protected operations](BACKUPS.md#protected-operations)). Unknown kinds are refused, and `flow.checkpoint` always stays `off`. Edited in Vault → Settings → Protection for risky operations. |
| `recycle_bin_days` | 30 | **Keep recycle bin entries (days)** (1 to 3,650). |
| `recycle_bin_purge_files` | off | **Delete files when bin entries expire**. Off: an expired recording, album or audio file stays restorable until someone deletes it permanently, and Sonara never deletes its audio on its own. |
| `revision_days` | 365 | **Keep revisions (days)** (1 to 36,500). An item's newest revision is always kept. |
| `revision_max_per_entity` | 100 | **Revisions kept per item** (1 to 10,000). |
| `revision_window_min` | 10 | **One revision per item every (minutes)**: changes within this many minutes fold into one revision (0 to 1,440; 0 keeps one per change). Significant changes always get their own. |
| `metadata_history_days` | 0 | **Keep metadata history (days)**: how long the metadata editor's history is kept (0 to 36,500; 0 keeps it). |
| `notification_min_severity` | `info` | **Notification defaults → Which ones**: the server's default threshold for Vault notifications (`info`, `warning`, `critical`). Each person can choose their own; critical ones are always sent. |
| `digest_frequency` | `off` | **Notification defaults → Digest**: whether routine Vault notifications arrive at once (`off`) or as a `daily` or `weekly` digest by default. Each person can choose their own. |
| `weekly_report` | on | **Weekly backup summary**: makes a backup summary report once a week and tells the administrators. |

The `backups` group of 1.11 (`enabled`, `interval`, `keep`, `include_secret_key`, `include_artwork`,
`keep_local_copy`) is read only once, to create Essential Protection (see [BACKUPS.md](BACKUPS.md#upgrading-from-sonara-111)).

### Sonara Time Machine (`timemachine`)

Edited in Settings → Time Machine, which opens Time Machine → Settings → **This server** (people with
`system.manage`), or with `PUT /api/v1/settings/timemachine`. Unknown fields and values out of range are refused. Time
Machine has no environment variables; its jobs run on the worker's `timemachine` queue. See
[TIME-MACHINE.md](TIME-MACHINE.md#for-administrators).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | **Time Machine on this server**. Off: Time Machine is hidden for everyone, its pages and routes answer that it's off (409 `timemachine_disabled`), and its background jobs end as cancelled. Nobody's data is deleted. People can still change their Time Machine settings, delete their Time Machine data, and list and stop their shares. |
| `max_concurrent_jobs` | 1 | **Time Machine jobs at once** (1 to 4), for the whole server: counting histories, era analyses, large soundtracks and long Rewinds. Others wait for a free slot. |
| `allow_sharing` | on | **Sharing**: people may share frozen copies of Time Machine pages with people or roles on this server (never public links). Off: nobody can share, the Share buttons disappear and recipients see nothing; owners can still list and stop their shares. |

### Sonara Blend (`blend`)

Edited in Settings → Blend, which opens Blends → Settings → **Server settings** (people with `system.manage`), or with
`PUT /api/v1/settings/blend`. Unknown fields and values out of range are refused. Blend has no environment variables.
Its jobs run on the worker's `blend` queue: a worker consumes every queue unless you limit it, so a worker started with
its own list (`sonara worker --queues …` or Celery's `-Q`) must include `blend`, or Blend's jobs wait. See
[BLEND.md](BLEND.md#for-administrators).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | **Blend is on for this server**. Off: Blend pages say it's off, its routes answer 409 `blends_disabled` and nothing runs. Nothing is deleted. These settings can still be changed. |
| `max_participants` | 10 | **People in one Blend** (2 to 50). Guests and viewers count; a Duo's two leave its viewers out. |
| `max_tracks` | 200 | **Tracks in a playlist** (10 to 500): the longest playlist a Blend may ask for, and the most tracks people may add to one. |
| `max_blends_per_person` | 20 | **Blends one person may own** (1 to 200). Archived and ended ones don't count. |
| `min_interval_hours` | 1 | **Hours between automatic refreshes** of one Blend (1 to 168). |
| `manual_cooldown_minutes` | 5 | **Minutes between refreshes people ask for** (0 to 1,440; 0: no wait). After a failure people can always try again. |
| `max_concurrent_jobs` | 1 | **Blend jobs at once** (1 to 4), for the whole server: taste profiles, playlists and comparisons. Others wait for a free slot. |
| `refreshes_per_tick` | 5 | **Scheduled refreshes started every 15 minutes** (1 to 100), the ones waiting longest first. |
| `snapshots_kept` | 30 | **Past playlists kept per Blend** (5 to 365). Playlists marked to keep don't count, and the last one of every month stays. |
| `allow_links` | on | **Invitation links**. Off: people can only be invited by name, and links that exist stop working. |
| `invitation_max_days` | 30 | **Days an invitation may work** (1 to 365), for people and for links. |
| `guests_enabled` | off | **Guests**: people without an account, through guest links, where a Blend allows them too. Off suspends the guests who joined until it's on again. |
| `guests_per_blend` | 10 | **Guests in one Blend** (1 to 50). They count towards the people in a Blend. |
| `guest_max_days` | 30 | **Days a guest link may work** (1 to 365), and how long its guests stay. |
| `external_discovery` | on | **Music from outside the library**: Blends that ask for it may look for new music at this server's discovery providers, which get artist and genre names and nothing else. |
| `advanced_analysis` | on | **Compare how music sounds**. Off: comparisons use genres and artists only, without loading the library's sound index (for small machines). |
| `digest_frequency` | `off` | **Routine Blend notifications**: `off` (each at once), `daily` or `weekly` (one summary per Blend and period). People can choose otherwise for themselves; invitations, messages, endings, problems and ownership always come at once. |

### Sonara Insights (`insights`)

Edited in Settings → Insights, under **For administrators** (people with `system.manage`), or with
`PUT /api/v1/settings/insights`. Unknown fields and values out of range are refused. They can be changed while Insights is
off, too. Insights has no environment variables. Its jobs (reports, files, large questions, counts of the library) run on
the worker's `insights` queue: a worker consumes every queue unless you limit it, so a worker started with its own list
(`sonara worker --queues …` or Celery's `-Q`) must include `insights`, or these jobs wait. See [INSIGHTS.md](INSIGHTS.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | **Insights is on**. Off: its pages are gone for everyone, the Statistics page is in their place, its routes answer 409 `insights_disabled`, shares, links, public pages and cards on websites open nothing, and reports, files and playlists that Insights keeps up to date wait. Plays are still recorded, and Statistics, Rewind, Time Machine, Blend and scrobbling go on. Nothing is deleted, but the limits below still apply. |
| `play_min_seconds` | 30 | **Heard for at least** (1 to 600 seconds): from then on a play counts, everywhere in Sonara. |
| `play_min_percent` | 50 | **Or at least this share of the track** (1 to 100 %), whichever comes first: for short tracks. |
| `complete_percent` | 90 | **Completed from** (50 to 100 %): the share of a track after which it counts as heard to the end. |
| `query_timeout_s` | 10 | **Longest wait for a number** (1 to 120 seconds). What takes longer can be counted in the background, for up to two minutes. |
| `query_rate_per_minute` | 60 | **Questions a minute, per person** (5 to 600). Numbers counted a moment ago don't use any. |
| `max_concurrent_jobs` | 1 | **Background jobs at once** (1 to 4), for the whole server. Others wait for a free slot. |
| `aggregation_interval_min` | 60 | **Days and months are summed up every** (15 to 1,440 minutes). Numbers are right in between, too; they only take longer to count. |
| `max_dashboards` | 12 | **Dashboards** one person may keep (1 to 100). |
| `max_reports` | 50 | **Reports** one person may keep (1 to 500). |
| `max_exports` | 3 | **Exports at once**: how many files one person may have in the making (1 to 20). |
| `public_sharing` | off | **Links anyone can open**: people may show statistics they choose to anyone, with links, on a public page and as cards on other websites. Off: all of these stop working at once. Turned on again, the ones that haven't ended work again. |
| `link_max_days` | 365 | **Links work for at most** (1 to 3,650 days). People who choose nothing get 30 days. |
| `meter_local_streams` | on | **Count the data of every stream**, for the traffic pages. Off: a server without an enabled remote storage location records no traffic at all. With one, all streams are counted either way. |
| `diagnostics` | on | **Let players report problems**: how long playing took to start, stalls and errors, added up per day without the person or the track. People can turn it off for themselves. |
| `record_offers` | on | **Remember what was recommended**: which recommendations were offered, shown and chosen, for each person's own statistics. |
| `completeness_drop_points` | 5 | **Tell when completeness drops by** (0 to 100 points; 0: never): when the library's completeness score is this much lower than on the last day it was counted, workflows, webhooks and modules get the event `insights.completeness_dropped`. |
| `digest_frequency` | `off` | **Achievements**, for people who turned notifications about them on and chose nothing else: `off` (each at once), `daily` or `weekly` (one summary). |
| `retention` | see below | How long data is kept. |

A change of the three numbers that decide what counts as a play applies to new plays only. The page that explains how
numbers are calculated keeps saying what they were before, and people can have their older plays judged again by the new
ones (Insights → Settings → Data quality).

`retention` has a limit in days for each kind of data. `null` keeps it for good. The limits are applied once a day, also
while Insights is off; **Apply now** does it at once. The page says what a limit would take before you save it. What is
gone stays gone when you raise the limit later.

| Field | Default | What goes when it's older |
|-------|---------|---------------------------|
| `play_details` | `null` | **Details of plays** (30 to 36,500 days, or kept): pauses, jumps, the device and the clock correction. The kind of app stays. |
| `raw_plays` | `null` | **Single plays** (400 to 36,500 days, or kept): whole months are summarized, after their sums were checked against the plays, and then the plays are deleted. Totals, rankings and first plays stay what they were. What ends for that time: the list of plays, which songs a session had, and questions such as "this song on my phone". It's for servers that shouldn't keep single plays, not for saving space. Only restoring a backup brings them back. |
| `sessions` | `null` | **Listening sessions** of summarized months (90 to 36,500 days, or kept). Others are worked out from the plays. |
| `transfers` | `null` | **Traffic per person** (30 to 36,500 days, or kept): whose traffic it was and on which device. The server's totals per day stay. |
| `report_runs` | `null` | **Finished reports** (7 to 36,500 days, or kept). The report itself, its newest run and runs somebody marked to keep stay. |
| `exports` | 7 | **Exported files** (1 to 90 days). They can be made again. |
| `offers` | 180 | **Recommendations shown** (30 to 3,650 days). Sums per day stay. |
| `metrics` | 730 | **Server measurements** (30 to 36,500 days): data sent, storage used, jobs. |
| `acquisition` | 730 | **Steps of downloads** (30 to 36,500 days) of finished downloads and imports. |

How many reports, files, playlists and cards a workflow may make from Insights a day is a setting of Sonara Flow:
`flow.daily_insights`, see [FLOW.md](FLOW.md#limits-and-loop-protection).

### Sonara Visualizer (`visualizer`)

Edited in Settings → Server → **Visualizer** (people with `system.manage`), or with
`PUT /api/v1/settings/visualizer`. Unknown fields and values out of range are refused. The Visualizer has no
environment variables. It draws in each person's browser; the server keeps the presets, prepares songs for it and
runs the lights. See [VISUALIZER.md](VISUALIZER.md#for-administrators).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | **Visualizer**. Off: its pages are gone for everyone, its routes answer 409 `visualizer_disabled` (all but the settings and the lights), and nothing can be started. Music, module visualizers and the search for music videos of the kind "visualizer" go on. Nothing is deleted. |
| `max_presets` | 500 | **Presets** one person may keep (1 to 10,000): their own, not the ones that come with Sonara. |
| `max_images` | 200 | **Pictures** one person may upload for presets (0 to 5,000; 0: nobody can add any). |
| `stored_analysis` | on | **Prepare songs when asked**: "The server reads a song once when somebody needs it. It uses the processor for a few seconds a song." It's for where a browser can't listen to the music itself: an iPhone or iPad, another device, a display. |
| `stored_analysis_cache_mb` | 256 | **Space for it** (16 to 10,240 MB). The songs used longest ago go first. They can be made again. |
| `displays` | on | **Displays**: people can open the Visualizer on another screen, following what plays on one of their devices. |
| `overlays` | on | **Overlays**: people can make a page for OBS and other streaming software. Off: those that exist show nothing. |
| `external_streams` | on | **Programs with an API key**: programs and modules with the scope `visualizer:read` ("Read the visualizer") can follow the levels and beats of the person they belong to, never the music itself. |
| `max_hz` | 30 | **Updates a second** for each display, overlay and program, at most (1 to 30). |
| `lights_enabled` | off | **Use lights**. Off: the lights you added stay in the list, and nothing is sent to them. |
| `usage_statistics` | on | **People may count which presets they use**. Everyone switches it on for themselves; it's off until they do. |

Lowering a limit keeps what is there. Each person's own Visualizer settings aren't server settings: they're in
Visualizer → Settings.

- **The work behind it.** Songs are prepared in the Celery task `visualizer.envelopes`, on the worker's `analysis`
  queue, with FFmpeg at low priority; the hourly `visualizer.tick` runs there too. A worker consumes every queue unless
  you limit it, so a worker started with its own list must include `analysis`, or songs wait to be prepared and the
  picture moves on its own meanwhile.
- **The prepared songs** are kept in `<SONARA_CACHE_DIR>/visualizer/envelopes`, within **Space for it**, and never
  backed up. A file on a remote storage location is read for it like for any audio analysis (*Audio analysis and
  waveforms* in [STORAGE.md](STORAGE.md)).
- **Redis** tells the API processes who plays and who follows, so a display connected to one process can follow a
  player on another.
- **Lights** are reached from the server, never searched for: an administrator enters each address (Visualizer →
  Lights). Only addresses in private networks may use plain http, and the server itself is never an address. In
  Docker's bridge network a light is reached at its address in your network; for a light on the same machine as
  Sonara, use the machine's address in your network, not `localhost`. WLED's live mode sends UDP to the light's UDP
  port (21324 unless WLED says otherwise; 4048 as well for more than 489 LEDs).

### Scrobbling (`scrobbling`)

Edited in Settings → Integrations → Scrobbling, under **For the whole server** (people with `system.manage`), or with
`PUT /api/v1/settings/scrobbling`. It doesn't depend on Insights being on. Nothing leaves the server until a person
connects an account of their own; everybody sees only their own accounts. See [INSIGHTS.md](INSIGHTS.md).

| Setting | Default | What it does |
|---------|---------|--------------|
| `enabled` | on | **Allow scrobbling**. Off: nothing is sent for anyone. Accounts stay connected for when you turn it on again; plays that were waiting are dropped. |
| `listenbrainz` | on | **ListenBrainz**. People connect with their own user token. The server needs no key. |
| `lastfm` | on | **Last.fm**. Needs the API key and its shared secret (Settings → Integrations → API keys, or `SONARA_LASTFM_API_KEY` and `SONARA_LASTFM_API_SECRET`). |
| `custom_servers` | on | **People's own servers**: people may enter the address of a server that takes plays like ListenBrainz does, such as Maloja, over https on the internet. |
| `allow_private_networks` | off | **Own servers on private networks**: such an address may also be on your local network, and use plain http. Anyone who may connect an account could then make this server contact devices on that network. This machine itself is never contacted. |

Turning off one service also drops the plays that were waiting for it and keeps its accounts.

### Fonts for pictures and PDF files

Sonara draws some pictures itself: statistics cards, charts as PNG, reports as PDF and the PNG of the Now Playing widget.
It brings a font (Geist) with Latin and Cyrillic letters for them. For names in other scripts, such as Greek, Japanese,
Chinese, Korean, Arabic or Hebrew, put a font that has them into the folder `fonts` in Sonara's data directory
(`<SONARA_DATA_DIR>/fonts`, with Compose `./data/fonts`; create it if it isn't there).

- TTF, OTF, TTC and OTC files, at most 64 of them, up to 80 MB each. Folders inside it, and links that lead out of it,
  are ignored.
- With a regular and a bold file, headings use the bold one.
- New files are used within about ten seconds, without a restart.
- Check the font's license. A font that forbids embedding is used for pictures, not for PDF files.
- A name no font has letters for is drawn as `[…]`, and Sonara says so beside the picture or file. Scripts whose letters
  change shape or place, such as Devanagari or Bengali, are always `[…]` in PDF files.
- The website and SVG files aren't affected: they use the fonts of the device they're shown on.
- Sonara Vault doesn't back this folder up. Keep your own copy of the files.

### The cloud gateway's settings

The optional cloud gateway, a Cloudflare Worker for strict transfer limits on R2 (see [STORAGE.md](STORAGE.md#strict-limits-with-the-cloud-gateway)), has settings of its own, in its `wrangler.toml` and as Worker secrets rather than in Sonara's `.env`: the R2 and Durable Object bindings, `GATEWAY_SECRET` (and `GATEWAY_SECRET_PREVIOUS` during a rotation), `SONARA_URL`, `SONARA_LOCATION_ID`, `KEY_PREFIX`, `ALLOWED_ORIGINS` and optional limits. They're listed in [`deploy/cloud-gateway/README.md`](https://github.com/Open-Sonara/Sonara/blob/main/deploy/cloud-gateway/README.md#settings) in the Sonara repository. Sonara needs no environment variable for it: the gateway is set up on the location's Streaming tab.

### Connecting Spotify

Spotify access is metadata only (playlist names and tracks); audio for missing songs comes from YouTube under the authorized-source policy.

1. Sign in at developer.spotify.com and create an app (Web API). Under Spotify's 2026 rules a development-mode app needs its owner to have Premium, and only a few allowed users (5) can connect: add each person's Spotify account under *User Management*.
2. Add the redirect URI Sonara shows in *Settings → Integrations → Music services → Spotify → Settings*. It is `{SONARA_PUBLIC_URL}/api/v1/integrations/spotify/callback` when `SONARA_PUBLIC_URL` is `https://…`, otherwise `http://127.0.0.1:8080/api/v1/integrations/spotify/callback` (Spotify only accepts https or loopback addresses). Set `spotify_redirect_uri` if your address differs, e.g. another port.
3. Paste the app's client ID into Sonara. No client secret is needed (PKCE).
4. Each user clicks *Connect Spotify* (in the same Settings dialog; its playlists are listed there once connected). If the browser can't open the redirect address (a loopback URI while using Sonara from another device), copy the address of the page that failed to load and paste it into Sonara.

Only playlists you own or collaborate on can be imported or monitored. Tokens are encrypted with `SONARA_SECRET_KEY`; changing the key means users must reconnect.

### Organization template placeholders

`{artist}`, `{album_artist}`, `{album}`, `{year}`, `{disc}`, `{track}`, `{disc_track}` (e.g. `1-03` or `03`), `{genre}`, `{title}`, `{recording_id}`, and the version placeholders `{version_type}` (empty for originals), `{original_artist}`, `{original_title}`, `{performing_artist}`, `{remix_artist}`, `{editor}`, `{composition_id}`. The template must contain `{title}` and be a relative path; each segment is sanitized for Linux, Windows (SMB) and macOS file systems.
