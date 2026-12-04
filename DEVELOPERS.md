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
privacy or server settings.

| Scope | Allows |
|-------|--------|
| `playback:read` | `/me/now-playing`, `/me/recently-played`, `/me/playback`, devices and queue (read) |
| `playback:write` | Controlling devices and the queue |
| `library:read` / `library:write` | Tracks, albums, artists, search, artwork, lyrics, recommendations, favorites and ratings, and [Sonara Collections](COLLECTIONS.md) (`/collections`, `/collection-profiles`, `/release-groups`, `/release-editions`, `/recording-matches`, and the album and artist routes such as discographies and monitoring); writes need `library:write` and the matching permission |
| `playlists:read` / `playlists:write` | Playlists, folders and smart playlists |
| `statistics:read` | Statistics, Rewind and listening history |
| `downloads:read` / `downloads:write` | Acquisition jobs |
| `imports:write` | Playlist imports and subscriptions |
| `library:scan` | Starting library scans and reading their progress |
| `inbox:write` | Handing audio files to the Sonara Inbox (`POST /inbox/uploads`) |
| `flow:run` | Running a Sonara Flow workflow you can run (`POST /flow/workflows/{id}/run`; see [FLOW.md](FLOW.md)) |

In 1.7.0, a few Collections routes aren't open to API keys yet: collection jobs (`/collection-jobs/…`), upcoming releases (`/releases/upcoming`), and your monitoring lists and preferences (`/me/monitored-artists`, `/me/monitored-releases`, `/me/collection-preferences`). Use a session token for those.

Two scopes exist only on modules' service keys: `analysis:write` (storing analysis results) and `automation:events`
(firing the module's workflow triggers); see [MODULES.md](MODULES.md).

The event stream (`/api/v1/ws`, `/api/v1/events`) opens with any read scope and delivers only the channels
that scope covers (playback with `playback:read`, library with `library:read`, and so on).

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
hide artists or playlists, and start a private listening session. Shared data is then available without
signing in:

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

## Deprecations

When an endpoint is deprecated, its answers carry a `Deprecation` header (the time it was deprecated,
`Deprecation: @<unix time>`, RFC 9745), a `Sunset` header once a removal date is known (RFC 8594), and a
`Link: <…>; rel="deprecation"` to a page explaining what to use instead. Nothing is deprecated in API v1 so far.

## Rate limits

Public endpoints: 240 requests per minute per address and endpoint group. Authenticated endpoints follow the
server's normal limits. When you go over a limit you get `429` with a `Retry-After` header. Please cache
Now Playing for a few seconds and use the event stream instead of polling quickly.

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

`settings` are the profile's settings without this server's ids (storage location, excluded artists and releases). `POST /api/v1/collection-profiles/import { content, name? }` (at most 64 KB) makes a personal profile marked for review: automatic acquisition is lowered to "suggest", replication is switched off, values above the server's limits are lowered, and settings this server doesn't know are ignored. A file whose `min_sonara` is newer than the server is refused.

### Templates

Two [registry](MODULES.md#the-sonara-registry) template kinds carry these files:

| Kind | Content | Creates | Needs |
|------|---------|---------|-------|
| `collection` | a collection file | a paused collection with monitoring and acquisition off, marked for review | `collections.use` |
| `collection_profile` | a profile file | a personal profile marked for review, imported as above | `collections.use` |

## Modules and event webhooks

- **Modules.** To extend Sonara with your own service (hooks, interface extensions, music services, recognition), write a module. See [MODULES.md](MODULES.md).
- **Event webhooks.** To receive Sonara events on your own server without writing a module, create an event webhook in Settings. See API.md, "Event webhooks".
- **API key scope `imports:write`.** It allows starting imports and subscriptions, and resolving or importing links.
