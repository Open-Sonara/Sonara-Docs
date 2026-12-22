# Building on Sonara

Sonara has a documented REST API, a real-time event stream and embeddable Now Playing widgets. This page
covers how to authenticate, what each API key scope allows, the event protocol, widgets and limits. The full
endpoint reference is [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md); the interactive OpenAPI documentation is served by your server at
`/api/docs` (machine-readable at `/api/openapi.json`).

The [Python and TypeScript SDKs](SDK.md) wrap the API, the event stream and the module protocol, and include a mock
server for tests. Modules (extensions that run as their own services) are covered in [MODULES.md](MODULES.md).

## Authentication

| Method | Use it for | How |
|--------|-----------|-----|
| Session cookie | The web app | Sign in; writes need the `X-CSRF-Token` header |
| Session token | Apps that sign in as a user | `POST /api/v1/auth/login` with `"issue_token": true`, then `Authorization: Bearer <token>` |
| API key | Scripts, bots, home automation, overlays | Settings → Developer → API keys, then `Authorization: Bearer snr_…` |
| Widget token | Public widgets on websites and streams | Settings → Developer → Widgets; the token is part of the widget URL |

API keys act as you, limited to their scopes. They are shown once and stored only as a hash. You can give a
key an expiry date and revoke it at any time. Keys can never manage accounts, sessions, keys, widgets,
privacy, scrobbling or server settings.

| Scope | Allows |
|-------|--------|
| `playback:read` | `/me/now-playing`, `/me/recently-played`, `/me/playback`, devices and queue (read) |
| `playback:write` | Controlling devices and the queue |
| `library:read` / `library:write` | Tracks, albums, artists, search, artwork, lyrics, recommendations, favorites and ratings, and [Sonara Collections](COLLECTIONS.md) (`/collections`, `/collection-profiles`, `/collection-jobs`, `/release-groups`, `/release-editions`, `/recording-matches`, `/releases/upcoming`, `/me/monitored-artists`, `/me/monitored-releases`, `/me/collection-preferences`, and the album and artist routes such as discographies and monitoring), and [Sonara Quality](QUALITY.md) (`/quality`, `/audio-files`, and the track and collection routes such as `/tracks/{id}/quality`, `/tracks/{id}/audio-files`, `/tracks/{id}/preferred-audio-file` and `/collections/{id}/quality/upgrade-requests`), and [Sonara Watch](WATCH.md) (`/watch`, and the personal discovery routes `/discover/external`, `/me/wishlist`, `/me/following` and `/me/discovery-preferences`); writes need `library:write` and the matching permission (Quality's: `quality.use` or `quality.manage`) |
| `playlists:read` / `playlists:write` | Playlists, folders and smart playlists |
| `statistics:read` | Statistics, Rewind and listening history, and reading [Sonara Time Machine](TIME-MACHINE.md) (`GET /timemachine…`; its images, shares, Shared with me, historical playlists and recovery points never answer a key) and [Sonara Insights](INSIGHTS.md) (`GET /insights…` about your own listening and the library, and asking questions with `POST /insights/query`, `/insights/items` and `/insights/compare`; see [Sonara Insights](#sonara-insights)) |
| `downloads:read` / `downloads:write` | Acquisition jobs, and acquiring a wishlist item (`POST /me/wishlist/{id}/acquire`) |
| `imports:write` | Playlist imports and subscriptions |
| `library:scan` | Starting library scans and reading their progress |
| `inbox:write` | Handing audio files to the Sonara Inbox (`POST /inbox/uploads`) |
| `flow:run` | Running a Sonara Flow workflow you can run (`POST /flow/workflows/{id}/run`; see [FLOW.md](FLOW.md)) |
| `visualizer:read` | Reading [Sonara Visualizer](VISUALIZER.md)'s presets, collections, palettes and stored analyses (`GET` only), the `visualizer` channel, and following what you play on `/ws/visualizer` (see [Sonara Visualizer](#sonara-visualizer)) |

Two scopes exist only on modules' service keys: `analysis:write` (storing analysis results) and `automation:events`
(firing the module's workflow triggers); see [MODULES.md](MODULES.md).

The event stream (`/api/v1/ws`, `/api/v1/events`) opens with any read scope and delivers only the channels
that scope covers (playback with `playback:read`, library with `library:read`, visualizer with `visualizer:read`, and
so on).

A request outside the key's scopes gets `403` with `error.details.missing_scope`. Your account's own
permissions still apply.

## Now Playing

`GET /api/v1/me/now-playing` returns what you are playing:

```json
{
  "playing": true,
  "status": "playing",
  "track": {
    "id": "…", "title": "Midnight Reverie",
    "artists": [{ "id": "…", "name": "Example Artist" }],
    "album": { "id": "…", "name": "After Hours", "release_year": 2026, "artwork_url": "https://…" },
    "duration_ms": 242000, "genres": ["Electronic"], "explicit": false, "url": "https://…"
  },
  "playback": { "position_ms": 84200, "started_at": "…", "updated_at": "…", "playback_rate": 1.0,
                "shuffle": false, "repeat": "off" },
  "music_video": { "available": false }
}
```

Positions are not pushed every second. To compute the current position, take `position_ms` and, while
`status` is `playing`, add the time since `updated_at`.

**Public sharing is off by default.** In Settings → Privacy, choose a public handle and switch on what to share:
Now Playing, listening history and 30-day statistics. You can also hide explicit tracks (hidden by default),
hide artists or playlists, and start a private listening session. A hidden artist is left out everywhere, also
where they are a guest or credited, and so are their albums. Statistics take in new plays once an hour. Shared
data is then available without signing in:

- `GET /api/v1/public/users/{handle}/now-playing`
- `GET /api/v1/public/users/{handle}/recently-played`
- `GET /api/v1/public/users/{handle}/statistics`
- `GET /api/v1/public/users/{handle}/now-playing.svg`

Public responses never include devices, file paths, usernames or server details. Artwork links in them are
signed and only work for covers Sonara handed out.

## Real-time events

Connect to `wss://<your server>/api/v1/ws` with a session cookie (same origin), a bearer token or an API key
(any read scope; you get the channels it covers), or with `?widget=wgt_…` for public Now Playing only.

1. The server sends `hello` `{ version, seq, heartbeat_s, reconnect: { min_ms, max_ms }, channels }`, then
   `snapshot` `{ now_playing }`.
2. You send `{"type": "subscribe", "channels": ["playback", "library", "playlist", "download"], "since": <seq>}`.
   The reply `subscribed` lists the granted and the `denied` channels. With `since`, events you missed are
   replayed in order; if too many were missed you get `resync`, so fetch the state again.
3. Events look like `{ id, type, version, ts, seq, session_id, payload }`. `seq` increases per user.
4. The server sends `ping` every 25 seconds when idle; you may send `ping` (answered with `pong`). Reconnect
   with a growing delay between `reconnect.min_ms` and `reconnect.max_ms` and pass the last `seq` you saw.

| Channel | Events | Needs |
|---------|--------|-------|
| `playback` | `playback.started`, `.paused`, `.resumed`, `.stopped`, `.seeked`, `.track_changed`, `.completed`, `.queue_updated`, `.device_changed` | `library.stream` (keys: `playback:read`) |
| `library` | `library.track_added`, `library.track_removed` (per import, or a count per scan) | `library.view` (keys: `library:read`) |
| `playlist` | `playlist.updated` (playlists you own or collaborate on) | `library.view` (keys: `playlists:read`) |
| `download` | `download.progress` (every few seconds while downloading), `.completed`, `.failed` | `acquisition.request` (keys: `downloads:read`) |
| `workspace` | `workspace.updated` (`{ what }`: your library sidebar, layout or panels changed on another device) | `library.view` (keys: `library:read`) |
| `collection` | `collection.progress` (a scan, preview or completion moving along, at most one every 2 seconds per job), `.updated` (completeness changed, once per run), `.review_changed`, `.monitoring_changed`, for collections you own or that are shared with you by name (collections for everyone and role shares: fetch again) | `collections.use` (keys: `library:read`) |
| `quality` | `quality.progress` (a quality job moving along, at most one every 2 seconds per job), `.job_updated` (`job_id`, `kind`, `state`, `step`, `waiting_for`, `progress`, `track_id`, `candidate_id`; for jobs you started, or every job with `quality.manage`), `.status_changed` and `.candidates_changed` (`track_ids`, `count`), `.review_changed` (`count`), `.backup_updated` (`backup_id`, `state`, `track_id`): fetch again for the details | `quality.use` (keys: `library:read`) |
| `watch` | `watch.progress` (`job_id`, `kind`, `state`, `progress`; a Watch job moving along, throttled), `.release_changed` (`release_group_ids`, `count`, `change`; batched per pass), `.discoveries_changed` (`count`, `kinds`), `.reminder_due`, `.monitoring_changed`, `.radar_updated`: hints to fetch again, sent only to the people concerned. After a reconnect, fetch the state again | `library.stream` (keys: `library:read`) |
| `migration` | `migration.progress` (a migration job moving along, at most one every 2 seconds per job), `.job_updated`, `.stage_updated`, `.review_changed`, `.upload_ready`, `.source_updated`: hints to fetch again, for the job's owner and the people with `migration.manage`. After a reconnect, fetch the state again | `migration.use`, signed-in sessions only (never API keys) |
| `visualizer` | `visualizer.settings.updated` (`{ what }`: your settings, a device's, presets, favorites, collections, rules or timelines changed), `.started`, `.stopped`, `.preset.changed`, `.palette.changed`, `.session.updated`, `.companion.connected`, `.companion.disconnected`, `.error`, `.analysis.ready`: ids, references, codes and counts only, for your own pages. Nothing is sent per beat: that is `/ws/visualizer` | `library.stream` (keys: `visualizer:read`) |
| `insights` | `insights.updated` (`data_version`, `again_in_s`; there are newer numbers, at most every five minutes), `.aggregation_completed`, `.milestone_reached`, `.dashboard_updated`, `.report_started`, `.report_completed`, `.report_failed`, `.export_completed`, `.job_updated` (at most one every 2 seconds per job), and for people with `storage.manage` `.threshold_reached` (a limit of a disk, the cache, bandwidth, requests or a budget): hints to fetch again, with ids, counts and codes only. After a reconnect, fetch the state again | `library.stream`, signed-in sessions only (never API keys) |

Limits: 10 connections per user per server process; more than 60 messages in 10 seconds closes the socket
(code 1008). Close codes: 4401 not signed in, 4403 not allowed, 4429 too many connections.

**Server-sent events** are a listen-only alternative: `GET /api/v1/events?channels=playback,library&since=<seq>`
(or the `Last-Event-ID` header) returns `text/event-stream` with the same events (`id:` is the `seq`) and a
heartbeat comment every 25 seconds.

### JavaScript example

```js
const ws = new WebSocket("wss://music.example.com/api/v1/ws?widget=wgt_yourWidgetToken");
ws.onmessage = (message) => {
  const data = JSON.parse(message.data);
  if (data.type === "snapshot" || data.type === "now_playing") {
    const track = data.now_playing?.track;
    document.querySelector("#np").textContent = track ? `${track.title} — ${track.artists.map((a) => a.name).join(", ")}` : "";
  }
};
```

### Python example

```python
import asyncio, json, websockets  # pip install websockets

async def main() -> None:
    headers = {"Authorization": "Bearer snr_yourApiKey"}
    async with websockets.connect("wss://music.example.com/api/v1/ws", additional_headers=headers) as ws:
        await ws.send(json.dumps({"type": "subscribe", "channels": ["playback"]}))
        async for raw in ws:
            event = json.loads(raw)
            if event.get("type", "").startswith("playback."):
                print(event["type"], event["payload"].get("track_id"))

asyncio.run(main())
```

## Widgets

Create widgets in Settings → Developer → Widgets. Each one has its own token, appearance and list of allowed
domains. Each widget can be embedded in several ways:

| Format | URL (`/api/v1/public/widgets/<token>…`) | Notes |
|--------|------------------------------------------|-------|
| HTML (iframe, OBS browser source) | `.html` | Refreshes itself; transparent backgrounds work in OBS |
| JavaScript | `.js` | `<script src="…/widgets/<token>.js" data-width="480px" data-height="128px"></script>` inserts the iframe |
| SVG (Markdown, READMEs) | `.svg` | `![Now playing](https://…/widgets/<token>.svg)`; the cover is embedded |
| PNG snapshot | `.png` | For places that don't show SVG |
| JSON | `.json` | `{ now_playing, last_played, options }` |
| Events | `/events` | Server-sent events with fresh JSON whenever playback changes |

Options: light or dark theme, background color or transparent, accent color, corner radius, compact or
expanded layout, font (system, serif, mono, rounded), and whether to show artwork, progress, artist, album and
duration. When nothing is playing a widget can show the last played track, a message, or nothing. It can also
link back to Sonara.

Widgets show only what your public profile shares; turn public Now Playing off and every widget goes quiet.
With allowed domains set, the HTML widget can only be framed by those sites and the JSON and event endpoints
answer only their origins. Images (SVG, PNG) can't be limited by domain. Revoking a widget token breaks every
embed that uses it.

Cards with listening statistics are embedded in a similar way, with addresses of their own: see [Cards on other
websites](#cards-on-other-websites). For a stream with moving pictures, a [Visualizer overlay](VISUALIZER.md#overlays-for-streaming-software)
is a see-through page with the picture, made in Visualizer → Displays and overlays.

## Deprecations

When an endpoint is deprecated, its answers carry a `Deprecation` header (the time it was deprecated,
`Deprecation: @<unix time>`, RFC 9745), a `Sunset` header once a removal date is known (RFC 8594), and a
`Link: <…>; rel="deprecation"` to a page explaining what to use instead. Nothing is deprecated in API v1 so far.

## Rate limits

Public endpoints: 240 requests per minute per address and endpoint group; what people share from Insights
(`/public/insights`): 120. Authenticated endpoints follow the server's normal limits. Questions to Insights that have
to be counted are limited to 60 a minute per person, unless the administrator changed that; answers from the cache
don't count towards it, up to ten times as many. When you go over a limit you get `429` with a `Retry-After` header.
Please cache Now Playing for a few seconds and use the event stream instead of polling quickly.

## Collection files

[Collections](COLLECTIONS.md#import-and-export) and collection profiles travel as JSON files, so you can back them up, move them to another server, share them or make them with your own tools.

### The collection file

`GET /api/v1/collections/{id}/export` gives a file named `<name> <date>.sonara-collection.json`:

```json
{
  "format": "sonara-collection",
  "format_version": 1,
  "name": "Road trip classics",
  "description": "…",
  "kind": "recording_set",
  "definition": {},
  "subject": {},
  "artwork_url": "https://…",
  "profile": { "name": "Album Collector", "official_key": "album_collector" },
  "monitoring": "disabled",
  "acquisition_mode": "suggest",
  "scope": "personal",
  "requirements": [
    { "kind": "recording", "title": "…", "artist": "…", "release": "…", "disc_number": 1, "position": 4,
      "length_ms": 241000, "isrc": "…", "musicbrainz_recording_id": "…", "musicbrainz_release_id": "…",
      "provider_ids": { "spotify": "…" }, "versions": [], "version_constraint": {}, "quality_constraint": {},
      "state": "eligible", "exclusion_reason": null, "source": "user" }
  ],
  "public": true,
  "exported_at": "…",
  "sonara_version": "1.7.0"
}
```

- `kind` is one of the collection kinds (`artist`, `release`, `release_group`, `recording_set`, `version_set`, `video_set`, `dynamic`, `custom`). `subject` names what the collection is about (`artist`, `album`, `release_group`, `edition`, `editions`, `composition`) by name and public identifiers such as MusicBrainz ids and barcodes. Rule-based collections name genres, moods and tags by slug, and artists and albums by name and MusicBrainz id.
- A requirement's `kind` is `recording`, `edition_track`, `composition` or `video`, and its `state` is `eligible`, `excluded` or `ignored`. Give the strongest identifiers you have: a MusicBrainz recording id or an ISRC names the recording itself; without them, a service's id (in `provider_ids`), else the exact title and artist, is kept as a recording Sonara still has to find. Sonara never picks a library track by its title alone; its matching checks what the library really has.
- `needs_setup` lists the rules of a rule-based collection whose value couldn't be named in a portable way; set them again after importing.
- **Public or backup.** The default export (`public=true`) leaves out everything about this server: its ids, the owner, shares, history and decisions. With `public=false` (the owner or a manager only) the file also keeps this server's ids, so importing it here links straight back. Neither ever holds file paths, storage keys, signed links or credentials; an artwork link that looks signed is dropped.
- **CSV.** `?format=csv` gives one requirement per row with the columns `title, artist, album, duration_ms, isrc, musicbrainz_recording_id, disc, position, kind, state, exclusion_reason, provider_ids` (`provider_ids` as `service:id;service:id`), for editing by hand. It reads back as a playlist file.

`POST /api/v1/collections/import` takes exactly one of:
- `content`: a collection file (at most 4 MB; `413` above, `422` for another format, a newer `format_version` or invalid fields; unknown fields are refused);
- `text` (with `filename`): a playlist file (CSV, M3U or M3U8, `Artist - Title` lines, a Spotify or Sonara playlist export) or a collection file, which becomes a recording set;
- `url`: a service's playlist or album link (needs `imports.create`).

Whatever comes in becomes a **paused** collection with monitoring and acquisition off, marked for review, owned by you (a `system` file stays for everyone only if you have `collections.manage`). Subjects are found by MusicBrainz id (or by this server's id in a backup made here); a subject that isn't on the server never widens the collection, so the import becomes a recording set of the file's recordings instead. Lists of more than 300 recordings are added by a background job. The answer's `review` says what changed and what was skipped.

### The profile file

`GET /api/v1/collection-profiles/{id}/export` gives:

```json
{ "format": "sonara-collection-profile", "format_version": 1, "name": "…", "description": "…", "min_sonara": "1.7.0", "settings": { … } }
```

`settings` are the profile's settings without this server's ids (storage location, excluded artists and releases). `POST /api/v1/collection-profiles/import { content, name? }` (at most 64 KB) makes a personal profile marked for review: automatic acquisition is lowered to "suggest", a music video policy that downloads (`acquire`, `replicate`) to `notify`, replication is switched off, values above the server's limits are lowered, and settings this server doesn't know are ignored. A file whose `min_sonara` is newer than the server is refused.

Since Sonara 1.9.0 a profile is also a [Sonara Watch](WATCH.md#monitoring-profiles) monitoring profile, and `settings` can hold Watch's keys: `actions` (discovery type → `auto`, `ask`, `wishlist`, `notify` or `ignore`), `reminders`, `reminder_offsets` (up to five, 0 to 365 days), `video_policy` (`notify`, `external`, `wishlist`, `acquire`, `replicate`), `video_kinds`, `collaboration_roles`, `regions` (two-letter country codes), `refresh_priority` (−100 to 100), `playlist_behaviour`, and Watch's notification kinds in `events`. Watch's names for existing settings are accepted and stored under the existing key: `version_types` (`versions`), `version_confidence` (`min_confidence`), `max_versions` (`max_versions_per_composition`), `priority` (`refresh_priority`) and `collaborations` (`collaboration_roles`); giving both names with different values is refused.

### Templates

Two [registry](MODULES.md#the-sonara-registry) template kinds carry these files:

| Kind | Content | Creates | Needs |
|------|---------|---------|-------|
| `collection` | a collection file | a paused collection with monitoring and acquisition off, marked for review | `collections.use` |
| `collection_profile` | a profile file | a personal profile marked for review, imported as above | `collections.use` |

## Sonara Quality

Every [Sonara Quality](QUALITY.md) route is listed in API.md, "Sonara Quality". API keys reach them with `library:read` (reads) and `library:write` (everything else), on top of your account's `quality.use` or `quality.manage`; Quality's settings (`/settings/quality`) are server settings, which keys never reach.

### Quality profile files

`GET /api/v1/quality/profiles/{id}/export` gives a profile's portable form (the web app saves it as `<name>.sonara-quality.json`):

```json
{ "format": "sonara.quality_profile", "version": 1, "name": "…", "description": "…", "settings": { "tiers": [ … ], "fallback": { … }, "monitoring": { … }, "improvement": { … }, "mastering": { … }, "integrity_min": "…", "authenticity_min": "…", "replacement": "…", "retention": { … } } }
```

`settings` hold no ids. `POST /api/v1/quality/profiles/import { content, name? }` (at most 64 KB) makes a personal profile marked for review, which isn't used until `POST /api/v1/quality/profiles/{id}/review`: upgrade monitoring is turned off, "replace without a backup" becomes "replace with a backup", and settings this server doesn't know are ignored. The answer's `review` lists what was turned off and ignored. A file of a newer format version is refused. You can have up to 100 profiles of your own; a profile has 1 to 12 tiers of up to 8 rules each.

The [registry](MODULES.md#the-sonara-registry) template kind `quality_profile` carries such a file and creates the same personal profile marked for review (it needs `quality.use`).

### Quality history exports

`GET /api/v1/quality/history/export?format=csv` (or `json`) streams the history you may see as `sonara-quality-history-YYYYMMDD.csv` (or `.json`), with the same filters as `GET /quality/history`: `track_id`, `action` (repeatable), `actor_id` (only yourself without `quality.manage`), `outcome`, `verified`, `since`, `until`. CSV columns: `created_at`, `action`, `outcome`, `verified`, `count`, `track_id`, `track_title`, `artist_name`, `audio_file_id`, `actor`, `origin`, `before_codec`, `before_bitrate_kbps`, `before_sample_rate_hz`, `before_bit_depth`, `before_lossless`, `before_tier`, the same six `after_…` columns, and `details`. Cells starting with `=`, `+`, `-`, `@`, a tab or a carriage return are escaped so spreadsheets don't run them. Without `quality.manage`, people are "you", "someone" or "Sonara" and other people's profile changes are left out. Entries never hold paths or signed links.

### Stream information

`GET /api/v1/tracks/{id}/stream-info` also says which file plays and why: `audio_file_id`, `bit_depth` (of what's delivered; null for a lossy delivery), `verified_lossless`, `authenticity`, `fallback` and `fallback_reason` (`preferred_unreachable`: another file of the recording because the preferred one can't be reached; `previous_variant`: the previous streaming variant while the new one is made) and `mode` (the person's playback quality mode). Pass `metered=true` on `/stream` and `/stream-info` when the device is on a metered connection or saving data: the *Automatic* mode then streams Data saver. `GET /api/v1/audio-files/{id}/stream` plays one particular file of a recording (`quality.use` and `library.stream`; a replaced file or a backup copy needs `quality.manage`).

## Sonara Watch

Every [Sonara Watch](WATCH.md) route is listed in API.md, "Sonara Watch". API keys reach `/watch` and the personal
discovery routes (`/discover/external`, `/me/wishlist`, `/me/following`, `/me/discovery-preferences`) with
`library:read` (reads) and `library:write` (everything else), on top of your account's permissions (`library.stream`
for following, reminders and the Discovery Inbox, `collections.use` for monitoring and targets). Acquiring a wishlist
item (`POST /me/wishlist/{id}/acquire`) is a download request and needs `downloads:write`. Watch's settings
(`/settings/watch`) are server settings, which keys never reach; neither are the administrators' acquisition rules
(`/discover/acquisition-rules`).

### Calendar feeds

`GET /api/v1/public/calendar/<token>.ics` serves a person's release calendar to calendar apps, with no session or key:
the token is the access. Make a feed with `POST /api/v1/watch/calendar-feeds { name, filters }`; the answer's `token`
and `url` are the only time the address is shown (Sonara keeps a SHA-256 hash), and `DELETE
/api/v1/watch/calendar-feeds/{id}` revokes it at once.

- `text/calendar; charset=utf-8`, `Cache-Control: private, max-age=900`; the public limiter allows 240 requests a
  minute per address.
- RFC 5545, written by hand: `PRODID:-//Sonara//Release calendar//EN`, `METHOD:PUBLISH`, the feed's name as
  `X-WR-CALNAME`, its owner's time zone as `X-WR-TIMEZONE`, and `REFRESH-INTERVAL` and `X-PUBLISHED-TTL` of 12 hours.
- One all-day event (`DTSTART;VALUE=DATE`) per release with a known day, from 30 days back to a year ahead, as the
  owner may see them when it's fetched. `UID` is `<release group id>@sonara` and `SEQUENCE` grows with each date
  change, so a moved release updates the event. `SUMMARY` is "Artist – Title"; `STATUS` is `CONFIRMED`, `TENTATIVE`
  (an unconfirmed or conflicting date) or `CANCELLED` (cancelled and withdrawn releases, so calendars remove them).
  Releases known only to a month or a year aren't events. No artwork, and no stream, download, storage or service
  links.
- An unknown or revoked token, an owner who was deactivated or can no longer listen, and every feed while the server
  turned feeds off all answer the same `404`.

### Your Watch data

`GET /api/v1/me/export` includes a `watch` part: your follows, targets, reminders, the notifications Watch sent you,
Discovery Inbox decisions, music videos Watch found for you, calendar feeds (never a token), generated playlists,
Release Radar's weekly copies, history and preferences. `DELETE /api/v1/me/watch-data?scope=history` (the default)
deletes your monitoring history, sent or cancelled reminders, the notification record, Inbox decisions, video
discoveries and Radar copies; `scope=all` also stops your monitoring (collections are archived, never their music) and
deletes your follows, targets, reminders, calendar feeds and Watch preferences. Generated playlists stay as ordinary
smart playlists. Music, playlists, likes, listening history and collections stay either way.

## Sonara Migration

Every [Sonara Migration](MIGRATION.md) route is listed in API.md, "Sonara Migration", under `/api/v1/migration`. **API
keys never reach these routes, whatever their scopes**, and neither do widget tokens: use a session (the web app's
cookie, or a session token from `POST /api/v1/auth/login` with `"issue_token": true`). The real-time `migration`
channel is the same: signed-in sessions only. Migration's settings (`/settings/migration`) are server settings.

`POST /api/v1/me/history/import` (Settings → Privacy → Import listening history) is now a thin wrapper around a
ListenBrainz migration and needs `migration.use`; its job, report and rollback are Migration's.

### Export files

`POST /api/v1/migration/exports { scope, format, categories, options? }` writes an export in the background (at most
three queued or running per person) and `GET /api/v1/migration/exports/{id}/download` returns it for 7 days. Only the
person who made a personal export can download it.

- **JSON**: one document, `{ "format": "sonara-export", "format_version": 1, "sonara_version", "instance_id",
  "exported_at", "scope", "categories": { "<category>": [records] } }`.
- **CSV**: playlists, favorites, ratings, follows, history, counts, tags, library and relationships; one file, or a ZIP
  with one file per category. Cells starting with `=`, `+`, `-`, `@`, a tab or a carriage return begin with `'` so spreadsheets don't run them.
- **M3U8** and **XSPF**: playlists only; one file, or a ZIP with one file per playlist. `options.paths` is `relative`
  (to the library folder; the default), `mapped` (with `path_prefix`, the folder another app sees the library in) or
  `absolute` (administrators only). An entry without a file is kept as `# Missing: <artist> - <title> (no audio file |
  not in this library)` in M3U8; XSPF entries carry `urn:isrc:` identifiers and MusicBrainz recording URLs, and a
  `location` only when there's a file.
- **Bundle** (`POST /api/v1/migration/bundles`): a `*.sonara-migration.zip` with `manifest.json` (`"format":
  "sonara-migration-bundle"`, `format_version` 1, `sonara_version`, `instance_id`, `exported_at`, `scope`,
  `categories`, `counts`, `members` with each file's SHA-256, `member_info`, `media`, `exported_by`),
  `data/<category>.jsonl` (server bundles: `data/<category>/<account id>.jsonl` and `users.jsonl`),
  `data/relationships.jsonl` and `media/`. Every source id names the installation it started on
  (`<instance id>:<id>`), so importing it back where it came from adds nothing. Bundles aren't encrypted.
  `GET /api/v1/migration/instance` (`migration.manage`) gives this server's `instance_id` and the bundle format.

Exports never hold credentials, and lyrics only when a person entered them or they came from LRCLIB. `GET
/api/v1/me/export` still returns your data at once as one JSON document, and a playlist's `GET
/api/v1/playlists/{id}/export?format=m3u8` keeps entries without a file as `# Missing:` lines.

### Migration plan files

A plan template travels as a `.sonara-migration-plan.json` file, or as the `content` of a `migration_plan`
[registry](MODULES.md#the-sonara-registry) template (at most 64 KB):

```json
{ "format": "sonara-migration-plan", "format_version": 1, "name": "Plex to Sonara", "description": "…", "version": "1.0.0",
  "author": "…", "min_sonara": "1.10.0",
  "plan": { "adapters": ["plex"], "mode": "simple", "categories": { "playlists": { "enabled": true, "options": {} } },
            "media_mode": "zero_copy", "matching": {}, "metadata_policy": { "mode": "preserve" },
            "playlist_conflict": "separate", "automation_policy": { "mode": "suppress" }, "sync": { "mode": "manual" } } }
```

Sonara refuses a plan file that holds secret-looking keys, URLs or `www.` addresses, absolute paths, ids (UUIDs,
`user_id` and similar keys), `enc:` values, JWTs or long token-like strings, and an automation policy other than
`suppress` or `defer`. `POST /api/v1/migration/plans/{id}/template { content }` applies one to a draft; applying a
`migration_plan` template from the templates page (`migration.use`) makes a draft plan without a source.

## Sonara Insights

Every [Sonara Insights](INSIGHTS.md) route is listed in API.md, "Sonara Insights", under `/api/v1/insights`. While
Insights is turned off, by the administrator or by you, they answer `409 insights_disabled` with `details.reason`
`server` or `person`.

**What an API key may read.** With `statistics:read`, what is about your own listening and the library: the overview,
rankings, history, sessions, taste, discovery, achievements, your devices, the pages about the library and quality
that need no other permission, your dashboards, reports and finished runs, and answers to questions of its own. A key
changes nothing and never reaches:

- numbers about the server or other people (storage, bandwidth, costs, downloads, automation, the server), whatever
  you may see yourself. A dashboard or a report with such numbers answers `403` with `details: { "api_key": true }`;
- exports, cards, shares, links, the public profile, cards on other websites and who gets a report;
- preferences, jobs, checking or counting data again, how long data is kept, and deleting;
- what modules add.

### Asking a question

```bash
curl -s https://sonara.example.com/api/v1/insights/query \
  -H "Authorization: Bearer snr_…" -H "Content-Type: application/json" \
  -d '{ "dataset": "listening", "metrics": ["plays", "listened_ms"], "dimensions": ["artist"],
        "period": { "preset": "last_30" }, "compare": "previous",
        "filters": { "field": "weekday", "op": "in", "value": ["6", "7"] },
        "sort": [{ "by": "plays", "direction": "desc" }], "limit": 10 }'
```

This asks for the artists you played most on weekends in the last 30 days, and how that compares with the 30 days
before.

- `GET /insights/datasets` lists the datasets, metrics, dimensions, filter fields and operators you may use. Build a
  question from that list: anything else answers `422` and names the place.
- A question has 1 to 6 metrics, up to 3 dimensions and at most 500 rows. Days are yours, in the time zone of your
  account.
- The answer has `columns`, `rows`, `totals`, `coverage` and `warnings`. `value: null` means that something isn't
  known, never 0, and `coverage` says how many plays a number rests on. Show both.
- `422 query_too_heavy` means that counting takes longer than the server allows. Ask for a shorter period or fewer
  dimensions: with `background=true` a job counts on, but a key can't read its answer.
- `GET /insights/methodology` says how each number is calculated, with this server's rules for what counts as a play.

### Dashboard and report files

`GET /insights/dashboards/{id}/file` and `GET /insights/reports/{id}/file` answer `{ file, filename, left_out }`. The
`file` is the definition without any numbers (an imported one may have at most 512 KB):

```json
{ "format": "sonara-insights", "format_version": 1, "kind": "dashboard", "name": "…", "description": "…", "icon": null,
  "config": { "sections": [ … ] },
  "entities": { "@1": { "kind": "artist", "name": "…", "by": null, "mbid": "…" } } }
```

Artists, albums, genres, tracks and songs in filters are named in `entities` (a filter has only the `@1` that stands
for them) and looked for by name on the other server. People, devices, playlists and storage locations are never
named. `POST /insights/dashboards/import` and `/insights/reports/import { file, name?, preview? }` (signed in) answer
a `review` of what wasn't found: such a condition stays in place and matches nothing until somebody chooses it again.
An imported report doesn't run by itself until it is turned on. A card design travels as `{ "format":
"sonara.insights_card", "version": 1, "name", "description", "design" }`.

All three are also contents of [registry](MODULES.md#the-sonara-registry) templates: see [Dashboards, reports and card
designs](MODULES.md#dashboards-reports-and-card-designs).

### The listening history file

An export of your listening history (**Save as a file** in Insights → **History**, or `POST /insights/exports` with
`kind: "history"`, signed in) is a documented format, `sonara-history` version 1. Fields may be added, but none
changes its meaning or goes away within a version. It comes as JSON Lines (one play a line), CSV (one a row, `artists`
joined with `; `) or JSON (`{ "format": "sonara-history", "version": 1, "exported_at", "instance", "time_zone",
"period", "plays": [ … ] }`), the oldest play first:

```json
{ "v": 1, "id": "<server>:<play>", "started_at": "2026-12-01T18:04:11Z", "ended_at": "2026-12-01T18:07:31Z",
  "time_precision": "second", "local_date": "2026-12-01", "played_ms": 200000, "duration_ms": 212000, "counted": true,
  "completed": true, "skipped": false, "title": "…", "artists": ["…"], "album": "…", "isrc": "…",
  "musicbrainz_recording_id": null, "origin": "sonara", "imported_with": null, "device": "Phone", "client": "web",
  "source": "playlist", "offline": false, "continued_in": null, "hidden": false }
```

`id` stays the same when the file is imported elsewhere and exported again, so
[Migration](MIGRATION.md#exports-and-files) recognizes plays that are already there. `null` means not known. API.md,
"The history file", explains every field.

### Cards on other websites

Made in Insights (**Cards and sharing**, then **Put on a website**) when the administrator allows sharing without an
account. One token opens one card, in these forms under `/api/v1/public/insights/embeds/<token>`:

| Format | URL | Notes |
|--------|-----|-------|
| HTML (iframe) | `.html` | The picture as wide as the frame, without scripts |
| JavaScript | `.js` | `<script async src="…/embeds/<token>.js"></script>` puts the frame where the script stands |
| Picture | `.svg`, `.png` | For Markdown and places that take no frames |
| JSON | `.json` | The card's texts and numbers, for drawing it yourself |

The allowed sites limit who may frame the page and read the JSON; pictures can't be limited. The token is part of the
address: it opens this card and nothing else, and no Now Playing widget. A wrong, ended or revoked token, and sharing
that is turned off, all answer the same `404`. Answers are sent with `Cache-Control: no-store`.

### Players of your own

A player reports what it plays with `POST /playback/events` (`playback:write`). Servers whose `features` say
`playback_events: 2` also take what is listed below. `features` is in the answer to signing in and in `GET /auth/me`,
which an API key can't read.

- more about each play: when it ended by the device's clock, the device, what started it, time on the clock, the parts
  heard, speed, pauses, jumps, shuffle, repeat, whether it was played without a connection, and the play it goes on
  from;
- `POST /playback/events/batch` with up to 100 plays that waited on the device. A play older than 30 days isn't taken;
- `POST /playback/diagnostics` with how long a song took to start, stalls and errors. Don't say which song: Sonara
  adds the numbers up without it.

All of it is optional. Servers before 1.15.0 refuse a report with these fields. The fields and the rules are in
API.md, "Reporting plays".

## Sonara Visualizer

Every [Sonara Visualizer](VISUALIZER.md) route is listed in API.md, "Visualizer", under `/api/v1/visualizer`. While
the Visualizer is turned off, by the administrator or by you, they answer `409 visualizer_disabled` with
`details.reason` `server` or `person`; `features.visualizer` in `GET /auth/me` says so too.

**What an API key may read.** With `visualizer:read`, `GET` of presets, collections, palettes and the stored analysis
of a song (`GET /visualizer/analysis?track_id=`: 20 frames a second of levels and bands, which are measured, and
beats, tempo and sections, which are estimated; `202` while it's being made). Everything else under `/visualizer`
answers `403` to a key: making and changing things, displays, overlays and lights need a signed-in person.

### Following the music live

A program with a key that has `visualizer:read` (a lamp, an LED strip, a desk display) follows what you play on
`wss://<your server>/ws/visualizer` as a `reader`. It gets the player's state, preset and colors, and the levels,
frequency bands and beats as they are heard: never the sound itself. It needs the server's **Programs with an API key**
(`external_streams`), and it's off in recovery mode.

1. Send a `hello` within 5 seconds: `role: "reader"`, the key as `Authorization: Bearer snr_…` (or `key` in the
   hello), `session` (a device of yours, or null for whatever plays), the `streams` you want (`state`, `preset`,
   `palette`, `performance`, `levels`, `bands`, `beats`, and `waveform` only when you allowed programs the waveform)
   and `hz` (1 to the server's **Updates a second**, 30 at most).
2. The answer `hello` says what was granted (`denied` lists the rest), then `sessions`, `session`, `state`, `preset`
   and `palette` follow.
3. `frame` messages carry `lv` (12 bytes, base64: bass, mid, treble, energy, rms, peak, flux, centroid and width
   0–255; balance and lift around 128; loudness as `(LUFS + 70) / 70 × 255`, 0 when unknown), `bd` (32 bands, 30 Hz
   to 16 kHz) and `bt` (beats so far, onsets so far, tempo × 10 with 0 when unknown, confidence and phase 0–255). Beats
   and tempo are estimates. The newest wins: a slow program gets the newest frame, never a queue.
4. While you play in a private session, `state` is null and nothing else comes; the connection stays open.

At most 5 programs follow one person at a time (close 4429, try again after 30 seconds). Close 4423 means it's
switched off now; try again every 60 seconds. The program is listed under Visualizer → Displays and overlays →
**Connected now**, where you can end it. It gets titles only when the key also has `playback:read`.

```python
import asyncio, base64, json, websockets  # pip install websockets

async def main() -> None:
    headers = {"Authorization": "Bearer snr_yourApiKey"}  # a key with visualizer:read
    async with websockets.connect("wss://music.example.com/ws/visualizer", additional_headers=headers) as ws:
        await ws.send(json.dumps({"type": "hello", "version": 1, "role": "reader", "name": "Desk lamp",
                                  "session": None, "streams": ["state", "levels", "beats"], "hz": 10}))
        async for raw in ws:
            message = json.loads(raw)
            if message["type"] == "frame" and "lv" in message:
                energy = base64.b64decode(message["lv"])[3] / 255
                beats, _onsets, tempo, _confidence, _phase = message.get("bt", [0, 0, 0, 0, 0])
                print(f"energy {energy:.2f}, beat {beats}, {tempo / 10:.0f} BPM" if tempo else f"energy {energy:.2f}")
            elif message["type"] == "state" and message.get("state") is None:
                print("Nothing may be shown now.")

asyncio.run(main())
```

The whole protocol, the other roles (players, displays, overlays) and every close code are in API.md,
"`/ws/visualizer`".

### Overlays

An overlay is a page at `https://<your server>/overlay#viz_…` that anyone with the address can open, made in
Visualizer → Displays and overlays. The secret is after the `#`, so it never stands in a server's log: the page
sends it in the header `X-Visualizer-Overlay`, which the gateway leaves out of its log. "New address"
(`POST /visualizer/overlays/{id}/rotate`) stops the old one at once. See
[Overlays for streaming software](VISUALIZER.md#overlays-for-streaming-software).

### Preset files

A preset is data: a JSON document with `format: "sonara.visualizer.preset"` and `version: 1`, its pictures inside. Its
only code is shader text for the browser's graphics driver, which waits for "Run" when it comes from somebody else.
The JSON Schema is
[docs/visualizer-preset-schema-v1.json](https://github.com/Open-Sonara/Sonara/blob/main/docs/visualizer-preset-schema-v1.json),
and [web/docs/VISUALIZER.md](https://github.com/Open-Sonara/Sonara/blob/main/web/docs/VISUALIZER.md) describes the
layers, connections, nodes and shader dialects. `GET /visualizer/presets/{ref}/export` gives the file of a preset,
`POST /visualizer/presets/import` takes one. A MilkDrop, Butterchurn, Shadertoy or ISF file is turned into a document
by the page, which sends the original text along (`source_format`, `source_text`). Collections and timelines have the
same. Modules can bring presets and read other formats: see
[MODULES.md](MODULES.md#sonara-visualizer-extensions).

## Modules and event webhooks

- **Modules.** To extend Sonara with your own service (hooks, interface extensions, music services, recognition), write a module. See [MODULES.md](MODULES.md).
- **Event webhooks.** To receive Sonara events on your own server without writing a module, create an event webhook in Settings. See API.md, "Event webhooks". The `insights.*` events (an achievement, a listening streak, a new favorite artist, a genre that's new to you, a report or file that's ready) and the `visualizer.*` events (the Visualizer opened or closed, a preset chosen or failed, a display connected) are among them: see [MODULES.md](MODULES.md#hooks).
- **API key scope `imports:write`.** It allows starting imports and subscriptions, and resolving or importing links.
