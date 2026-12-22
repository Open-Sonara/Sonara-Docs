# Writing Sonara modules

A module adds functionality to Sonara without changing Sonara's code. Examples:
- a NAS scanner;
- Discord notifications;
- an extra metadata source;
- a music service;
- a custom dashboard card.

A module is a small web service that you run next to Sonara, usually as its own container.

**What Sonara never does:**
- runs module code in its own process;
- gives a module the database, the Docker socket, host directories, user credentials, other modules or administrator keys;
- installs or updates a module by itself.

An administrator starts the module and registers it in Sonara. The module gets exactly the permissions the administrator grants. A module that fails never affects playback.

This guide covers the protocol, version 1 (`sonara_api_version: "1"`). The [Python and TypeScript SDKs](SDK.md) implement it, with a mock server and test harness, and [Listening Journal](https://github.com/Open-Sonara/Sonara-Modules/tree/main/listening-journal) in Sonara-Modules is a complete module to start from. For the general REST API and real-time events, see [DEVELOPERS.md](DEVELOPERS.md).

## The pieces

```
sonara-example-module/
  manifest.json      # what the module is and what it needs
  README.md
  LICENSE
  Dockerfile
  module/            # your code, any language
  tests/
```

**Sonara → module.** Sonara sends signed HTTP requests to `<entrypoint>/sonara/v1/...`:
- hooks (events);
- health checks;
- user-interface content;
- actions;
- provider and recognition calls;
- workflow actions (Sonara Flow);
- storage calls, for modules that are storage adapters;
- questions about taste for Sonara Blend and numbers for Sonara Insights, for modules that extend them;
- lifecycle calls.

**Module → Sonara.** The module calls the normal REST API (`/api/v1`) with its **service API key**, which is limited to the scopes behind its granted permissions. Sonara Vault (`/api/v1/vault`) never answers an API key, whatever its scopes (403): it's only for people who are signed in. Sonara Time Machine (`/api/v1/timemachine`) answers only reads (`GET`) to a key with `statistics:read`, about the module account's own history; its images, shares, Shared with me, historical playlists and recovery points never answer a key (403). [Sonara Insights](INSIGHTS.md) (`/api/v1/insights`) answers a key with `statistics:read` questions about the module account's own listening only; what a module adds to Insights goes through [its extensions](#sonara-insights-extensions). It can also listen to real-time events over the WebSocket or server-sent events (see [Real-time events](#real-time-events)), hand audio files to the Inbox and store analysis results (see [Handing things to Sonara](#handing-things-to-sonara)), and start workflows with its own triggers (see [Automation](#automation-sonara-flow)).

## Manifest

```json
{
  "id": "community.example.scanner",
  "name": "Example Music Scanner",
  "version": "1.0.0",
  "description": "Adds an external music scanner to Sonara.",
  "author": "Community Developer",
  "license": "MIT",
  "homepage": "https://example.org",
  "repository": "https://github.com/example/sonara-example-module",
  "sonara_api_version": "1",
  "minimum_sonara_version": "1.0.0",
  "runtime": "container",
  "capabilities": ["library_scanner", "ui_extension"],
  "permissions": ["library:read", "imports:create", "events:subscribe"],
  "events": ["track.discovered", "library.scan_completed"],
  "network": { "required": true },
  "entrypoint": "http://example-module:8080",
  "hooks": { "timeout_ms": 5000, "retries": 3 },
  "config_schema": {
    "folder": { "type": "string", "title": "Folder to scan", "required": true },
    "token": { "type": "string", "title": "NAS token", "secret": true },
    "depth": { "type": "integer", "title": "Depth", "minimum": 1, "maximum": 5, "default": 2 }
  },
  "frontend": {
    "sidebar": [{ "id": "scanner", "title": "Scanner", "icon": "folder", "source": "/pages/scanner" }],
    "dashboard_cards": [{ "id": "status", "title": "Scanner status", "source": "/cards/status", "refresh_s": 300 }],
    "context_actions": [{ "id": "rescan", "title": "Rescan folder", "targets": ["album"], "action": "rescan" }]
  }
}
```

Validation is strict: unknown keys are refused and every list is bounded.

| Field | Rules |
|-------|-------|
| `id` | Reverse-DNS style, lower case, at least one dot. Unique per server. |
| `version`, `minimum_sonara_version`, `maximum_sonara_version` | `1.2.3` style. A module that needs a newer Sonara, or another API version, registers as `incompatible` and can't be enabled. |
| `runtime` | `container` or `remote`: HTTP services. `static`: no service at all, only interface items, custom components and their files (see [Static modules](#static-modules)). In-process code is not supported. |
| `capabilities` | Module categories (see below). |
| `permissions` | What the module asks for. An administrator grants or denies each one. |
| `events` | Hook events to receive. Needs `events:subscribe`. |
| `entrypoint` | `http(s)://host[:port][/path]`. Private and container-network addresses are fine. Loopback and link-local addresses are refused. Static modules have none. |
| `hooks` | `timeout_ms`: 500–10 000. `retries`: 0–5. |
| `network` | `{ "required": true }` (the default) when the module reaches services outside Sonara. Shown to administrators when they review the module and on its page ("Needs network access"). Sonara doesn't run modules, so it can't enforce this: limit the module's network where it runs, for example with an internal-only Docker network. |
| `config_schema` | Up to 40 settings, keyed by names of lower-case letters, digits and `_` (starting with a letter, up to 40 characters). Each has a `type` (string, integer, number, boolean), a `title` (up to 80 characters), and optionally `description` (300), `default`, `enum` (up to 50 values), `minimum`, `maximum`, `max_length` (1–10 000), `pattern` (200), `secret` and `required`. The SDKs' manifest checks apply the same rules. |
| `provider` | Makes the module a music service (see [Providers](#providers)). |
| `frontend` | Declarative user-interface extensions (see [User interface](#user-interface)). |
| `assets` | The files of the module's custom components (see [Custom components](#custom-components)). |
| `automation` | Workflow triggers and actions for Sonara Flow (see [Automation](#automation-sonara-flow)). |
| `storage` | Storage adapters: places Sonara can keep media in (see [Storage adapters](#storage-adapters)). |
| `watch_targets` | Kinds of monitoring targets for Sonara Watch that the module checks (see [Sonara Watch](#sonara-watch)). |
| `migration_adapters` | Sources Sonara Migration can read through the module (see [Migration adapters](#migration-adapters)). |
| `blend_extensions` | What the module adds to Sonara Blend (see [Sonara Blend extensions](#sonara-blend-extensions)). Needs `blend:extend`. |
| `insights_extensions` | What the module adds to Sonara Insights (see [Sonara Insights extensions](#sonara-insights-extensions)). Needs `insights:extend`, and `minimum_sonara_version` `1.15.0` or later. |
| `visualizer_extensions` | What the module adds to Sonara Visualizer: presets and readers of other preset files (see [Sonara Visualizer extensions](#sonara-visualizer-extensions)). Needs `visualizer:extend`, and `minimum_sonara_version` `1.16.0` or later. |

### Capabilities

| Capability | How it plugs in |
|------------|-----------------|
| `discovery_provider`, `metadata_provider`, `external_service`, `recommendation_engine` | The music-service provider interface (`provider` section) and events |
| `music_video_provider` | The provider interface's `get_music_videos` operation: videos of a track, used in video matching (see [Music videos](#music-videos)) |
| `recognition_provider` | The recognition interface: Sonara sends fingerprints (and audio clips, with `recognition:audio`) to be identified |
| `acquisition_provider`, `filesystem_integration` | Events plus the Sonara Inbox: authorized files are uploaded to the Inbox over the API (`inbox:upload`), and Sonara sorts them in. Modules never get the inbox folder or other host directories. |
| `library_scanner` | Events and the REST API: library scans (`library:scan`), files to the Inbox (`inbox:upload`) |
| `audio_analysis` | Events and the REST API: analysis results (`analysis:write`), kept next to Sonara's own |
| `automation_integration` | Events, the REST API, and Sonara Flow: workflow triggers and actions (`automation` section, see [Automation](#automation-sonara-flow)) |
| `export_provider` | Events, the REST API and context actions |
| `notification_integration` | Events: `notification.created` (`notifications:read`) |
| `ui_extension`, `theme` | Declarative interface extensions and theme colors |
| `storage_integration` | Storage adapters (`storage` section, `storage:adapter`): Sonara lists, reads, writes, copies and deletes media through the module, and streams it through Sonara (see [Storage adapters](#storage-adapters)) |
| `migration_integration` | Migration adapters (`migration_adapters` section, `migration:adapter`): Sonara Migration reads a source's records through the module's signed migration calls, one way into Sonara (see [Migration adapters](#migration-adapters)) |
| `authentication_integration` | Not available: modules can't sign people in |

### Permissions

| Permission | What it allows | Service account (Sonara permissions; API key scopes) |
|------------|----------------|-------------------------------------------------------|
| `library:read` | Read the library: tracks, albums, artists, artwork, lyrics, search | `library.view`, `library.stream`; `library:read` |
| `library:write` | Edit metadata, tags, ratings and favorites | `metadata.edit`; `library:read`, `library:write` |
| `versions:write` | Add its own version types and suggest version types for tracks; people's decisions always win | `library.view`; `versions:write` (module-only) |
| `playback:read` | See what is playing (only for people who share their activity with modules) | `library.stream`; `playback:read` |
| `playback:write` | Control playback on devices | `library.stream`; `playback:write` |
| `playlists:read` / `playlists:write` | Read, or create and edit, playlists | `playlists.create`; `playlists:read`/`write` |
| `statistics:read` | Read listening statistics | `library.stream`; `statistics:read` |
| `imports:create` | Start playlist imports | `imports.create`; `imports:write` |
| `downloads:read` / `downloads:request` | See downloads, or request them from authorized sources | `acquisition.request`; `downloads:read`/`write` |
| `events:subscribe` | Receive hooks | none |
| `users:read` | Receive `user.created` (user name only) | none |
| `recognition:audio` | Receive short audio clips (about 15 seconds) of music being recognized, including microphone recordings | none |
| `ui:custom_code` | Show its own interface code (custom components) in people's browsers, in a sandbox without network access or access to Sonara; only the files listed in its manifest, checked by checksum | none |
| `library:scan` | Start library scans and see their progress | `library.view`, `library.scan`; `library:scan` |
| `inbox:upload` | Hand audio files to the Inbox, which checks them and sorts them into the library like any other file | `inbox.upload`; `inbox:write` |
| `analysis:write` | Store audio analysis results for tracks; Sonara keeps them apart from its own analysis | `library.view`; `analysis:write` (only modules' keys have this scope) |
| `notifications:read` | Receive `notification.created` for people who share their activity with modules (never account and security notifications) | none |
| `automation:triggers` | Start workflows with its own events (the triggers in its manifest); events about a person only reach that person's workflows, and only when they share their activity with modules | none; `automation:events` (only modules' keys have this scope) |
| `automation:actions` | Be called by workflows as a step, with the step's settings; Sonara only calls an action for workflows whose owner holds the permission it declares | none |
| `storage:adapter` | Act as a storage adapter: Sonara keeps media on the module's storage service and sends the storage location's settings, credentials included, with each storage call | none |
| `migration:adapter` | Act as a migration adapter (the manifest's `migration_adapters`): Sonara Migration sends a migration source's settings, credentials included, with each migration call and imports the records it returns, one way into Sonara, after a person approved a preview | none |
| `watch:targets` | Add its own kinds of monitoring targets to Sonara Watch (the manifest's `watch_targets`): Sonara sends a target's settings, never who watches it, to the module's `watch_check` operation within Watch's request budget, and keeps what comes back as plain text | none |
| `blend:extend` | Take part in Sonara Blend (the manifest's `blend_extensions`) where a Blend's owner or administrator chooses it: Sonara sends the musical taste, as proportions without names, titles or numbers of plays, of the participants who allow extensions. Taste profile extensions are asked only for people who turned the module on for themselves | none |
| `visualizer:read` | Follow what the Visualizer hears and shows (levels, frequency bands, beats, colors, the preset), for lights, displays and other hardware: the `visualizer.*` events, the `visualizer` channel, `/ws/visualizer` as a reader, and reading presets, collections, palettes and stored analyses. Never the sound itself, and only for people who share their listening with modules | `library.stream`; `visualizer:read` |
| `visualizer:extend` | Add to Sonara Visualizer (the manifest's `visualizer_extensions`): presets it brings along, and reading preset files of other programs. Presets are data: Sonara checks each one, and the module's own code never runs in the page. Static modules may ask for it | none |
| `insights:extend` | Add to Sonara Insights (the manifest's `insights_extensions`): numbers, labels for recordings, widgets, reports, file formats and what a storage provider charged. Sonara asks from background jobs and keeps the answers. What is about a person is asked only after they turned that extension on, with the totals they chose, never single plays | none |

**The service account:**
- Enabling a module creates a **service account** for it. The account can't sign in, isn't listed among users, and can't be shared with.
- The account gets a role holding only the Sonara permissions in the table above.
- It also gets an API key limited to the matching scopes.
- Changing the grants replaces the key. Disabling the module disables the account, so the key stops working at once.

**Personal activity:**
- Events about one person's activity reach modules only for people who turned on **Share my activity with modules** (`PUT /api/v1/me/module-sharing`). It is off by default.
- These events are: playback, playlists, Rewind, discovery, Time Machine, Blend, Insights, the Visualizer and notifications (never account and security notifications, nor Time Machine, Blend or scrobbling notifications). The same goes for the playback and playlist channels of the event stream.
- While someone's listening history is off, modules get no playback events about them, unless that person turned on **Send plays to connected services while my history is off** (Settings → Integrations → Scrobbling, since 1.15.0). A private session hides plays from other people, not from modules the person shares their activity with.

## Requests from Sonara

Every request carries these headers:

```
X-Sonara-Module: community.example.scanner
X-Sonara-Timestamp: 1767225600
X-Sonara-Signature: sha256=<hex HMAC-SHA256(secret, "<timestamp>.<METHOD>.<path>.<body>")>
X-Sonara-Request-Id: <hex>
X-Sonara-User: <uuid>          # when a person caused the request (UI content, actions)
```

`<path>` is the path from `/sonara/v1` on, **including the query string** exactly as sent, such as `/sonara/v1/hooks` or `/sonara/v1/ui/slots/facts?album_id=…` (slots and markers send their context as query parameters). When the entrypoint has its own path prefix (`http://host/mod`), the request goes to `/mod/sonara/v1/…` but `<path>` still starts at `/sonara/v1`: remove the prefix before verifying. A proxy in front of the module must not re-encode the query string. `<body>` is the raw request body (empty for GET).

**Verifying requests:**
- Check the signature in constant time.
- Refuse timestamps older than five minutes.

Example in Python:

```python
expected = "sha256=" + hmac.new(secret.encode(), f"{ts}.{method}.{path}.".encode() + body, "sha256").hexdigest()
if not hmac.compare_digest(expected, request.headers["X-Sonara-Signature"]) or abs(time.time() - int(ts)) > 300:
    reject()
```

**Answers:**
- Answers must be JSON objects of at most 1 MB, except component files (`GET /sonara/v1/assets/<path>`), which are the file's raw bytes, at most 2 MB, and storage reads (`POST /sonara/v1/storage/<key>/read`), which stream an object's bytes.
- A module that fails five calls in a row is paused for a minute (calls fail fast) and marked unhealthy.

**Endpoints a module may implement:**

| Endpoint | When | Answer |
|----------|------|--------|
| `POST /sonara/v1/activate` | When the module is enabled or reloaded, when grants change, after an update, after the administrator sets the module's secret | `{}`. The body has `module_id`, `api_url` (from `SONARA_PUBLIC_URL`, if set), `api_key`, `secret`, `granted`, `scopes`, `config` (secret settings included) and `events`. Signed like every request: refuse it (`401`) when the signature doesn't verify (see above). |
| `POST /sonara/v1/configure` | After an administrator saves settings | `{}`. The body is `{ config }`. |
| `POST /sonara/v1/deactivate` | When it is disabled | `{}` |
| `POST /sonara/v1/uninstall` | When it is removed | `{}`. The body is `{ remove_data }`. |
| `GET /sonara/v1/health` | Every five minutes, and on request | `{ status: "ok" \| "degraded" \| "error", message?, version? }` |
| `POST /sonara/v1/hooks` | For each subscribed event | Any 2xx. 5xx, 429 and timeouts are retried. |
| `GET /sonara/v1/ui/<source>` | When someone opens a page, card, panel or slot (slots and markers add their context as query parameters) | A [UI page](#user-interface), or [markers](#seek-bar-markers) |
| `GET /sonara/v1/assets/<path>` | Once per version, for custom component files without `assets.base_url` | The file's bytes (status 200), checked against the manifest's SHA-256 |
| `POST /sonara/v1/actions/<action>` | Context actions and import providers | `{ message, blocks? }` |
| `POST /sonara/v1/provider/<operation>` | Music-service calls | See [Providers](#providers) |
| `POST /sonara/v1/recognition/identify` | Recognition | See [Recognition](#recognition) |
| `POST /sonara/v1/automation/actions/<id>` | A workflow reaches one of the module's actions | `{ outputs, would? }` or `{ error: { code, message, retry } }`; see [Automation](#automation-sonara-flow) |
| `POST /sonara/v1/storage/<key>/<operation>`, `PUT /sonara/v1/storage/<key>/objects` | Sonara uses a storage location on one of the module's adapters | See [Storage adapters](#storage-adapters) |
| `POST /sonara/v1/migration/<key>/<operation>` | Sonara Migration tests or reads a source of one of the module's migration adapters | See [Migration adapters](#migration-adapters) |
| `POST /sonara/v1/blend/<key>/<operation>` | Sonara Blend asks one of the module's extensions | See [Sonara Blend extensions](#sonara-blend-extensions) |
| `POST /sonara/v1/insights/<key>/<operation>` | Sonara Insights asks one of the module's extensions | See [Sonara Insights extensions](#sonara-insights-extensions) |

**Connection details:**
- If the module couldn't be reached (or refused the activation) when it was enabled, an administrator can copy the connection details from the module page into its environment (`GET /api/v1/modules/{id}/connection`). Viewing them is recorded in the audit log.
- Or give Sonara the module's own secret (Connection tab → "The module's own secret"), or start the module and press **Reload**.

### Activation and the module's secret

The module must refuse anything it can't verify, **including the first `POST /sonara/v1/activate`**. Otherwise whoever reaches a freshly started module first could activate it with their own secret and key. So the module and Sonara share the secret before the first activation, in either direction:

- **Sonara's secret into the module.** Register the module, copy the signing secret from its page (Connection tab), start the module with `SONARA_MODULE_SECRET=<secret>`, then enable it.
- **The module's secret into Sonara.** Start the module with your own random `SONARA_MODULE_SECRET` (for example `openssl rand -base64 32`, at least 32 characters of letters, digits and `- _ + / = . ~`), then enter the same value as the module's secret when registering it (`POST /api/v1/modules { …, secret }`) or later (`PUT /api/v1/modules/{id}/secret`). This suits Docker Compose: the value goes in both places once.

A module that refuses an activation answers `401`; Sonara then tells the administrator to share the secret. The activation body still carries `secret`, so a correctly signed activation can rotate it. The SDKs implement this; for local development only, they can accept the first activation unsigned (`insecure_activation=True` in Python, `insecureActivation: true` in TypeScript, or `SONARA_INSECURE_ACTIVATION=1`).

## Hooks

The hook body:

```json
{ "id": "3f2a…", "type": "track.discovered", "version": 1, "ts": "2026-11-30T12:00:00+00:00",
  "user_id": null, "payload": { "track_id": "…", "file": "Band/Album/01 Song.flac" } }
```

**Delivery:**
- Hooks are asynchronous: the action that caused them never waits for a module.
- Deliveries are kept with their outcome, so administrators see them on the module page.
- Failed deliveries are retried after 30 s, 2 min, 10 min and 1 h, up to the manifest's `retries`.

| Event | Scope | Needs | Payload |
|-------|-------|-------|---------|
| `track.discovered` | library | `library:read` | `track_id`, `file` |
| `track.imported` | library | `library:read` | `track_id`, `source` (`inbox`, `download`), `job_id?` |
| `track.identification_requested` | library | `library:read` | `track_id`, `reason` |
| `track.metadata_updated` | library | `library:read` | `track_id`, `fields?`, `source` |
| `track.analysis_completed` | library | `library:read` | `track_id`, `bpm`, `key` |
| `track.duplicate_detected` | library | `library:read` | `group_id`, `kind`, `tier`, `confidence`, `track_ids`, `duplicate_class` (`identical_files`, `re_encode`, `quality_variant`, `similar_metadata`, or for related groups `mastering`, `modified_performance`, `independent_performance`, `other_version`, `different_recording`) |
| `library.scan_requested` / `library.scan_completed` | library | `library:read` | `scan_id`, `root_id`/`kind`, or `added`/`missing` |
| `download.requested` / `download.completed` | library | `downloads:read` | `job_id`, `provider`, `state`, `media`, `title`, `artist`, or `track_id` |
| `playlist.created` / `playlist.updated` / `playlist.sync_completed` | person | `playlists:read` | `playlist_id` with `name`/`version`/`entry_count`, or `subscription_id` with counts |
| `playback.started` / `playback.completed` | person | `playback:read` | `track_id`, `event_id`, `started_at`, `duration_ms`, `played_ms`, and for `completed` also `counted`, `completed`, `skipped`; and when known, `client` (`web`, `desktop`, `subsonic`: the kind of app), `source` (what started the track: a mix, a radio…), `continues` (the play this one goes on with), `network` (`local`, `remote`: where the listener was, from their address and the server's local networks), `client_cached` (the player played its own cached copy), and since 1.16.0 `device_id` and `device_type` (`browser`, `desktop`, `mobile`, `tablet`, `tv`, `speaker`, `other`: the person's device, when the player says which one it is) |
| `discovery.requested` | person | `library:read` | `mixes` |
| `rewind.generated` | person | `statistics:read` | `period` |
| `user.created` | system | `users:read` | `user_id`, `username` |
| `system.started` | system | `events:subscribe` | `version` |
| `notification.created` | person | `notifications:read` | `notification_id`, `category`, `title`, `body` (new notifications, not merges into an unread one; never `account`, `timemachine`, `blend` or `scrobbling` notifications) |
| `track.removed` | library | `library:read` | `track_id`, `title`, `reason` (`files_gone`, `import_undone`, `merged`), `merged_into?` (the track no longer exists) |
| `track.identified` / `track.identification_failed` | library | `library:read` | `track_id`, and `recording_id`, `score`, `providers`, `automatic`, or `outcome` (`no_match`, `failed`), `best_score`, `providers` |
| `track.genre_assigned` | library | `library:read` | `track_id`, `genres`, `genre_ids`, `source` (`automatic`, `user`) |
| `track.file_missing` | library | `library:read` | `track_id`, `audio_file_id`, `file`, `root_id` |
| `track.original_missing` | library | `library:read` | `track_id`, `original_title`, `original_artist`, `version_types` |
| `track.alternative_imported` | library | `library:read` | `track_id`, `version_types`, `main_type`, `source` (`download`, `inbox`, `scan`): a recording that just arrived turned out to be an alternative version (after detection) |
| `track.original_discovered` | library | `library:read` | `track_id`, `candidate` (`title`, `artist`, `provider`, `external_id`, `recording_id`), `confidence`, `resolved`, `original_track_id?` |
| `track.alternative_version_discovered` | person | `library:read` | `track_id` (the original), `candidate` (as above), `version_types`, `confidence` (reverse discovery, for one person) |
| `track.relationship_established` | library | `library:read` | `track_id`, `relationship_id`, `kind`, `composition_id`, `related_track_id`, `original_track_id`, `confidence`, `origin`, `method`, `how` (`confirmed`, `linked`, `automatic`) |
| `track.relationship_review_requested` | library | `library:read` | `track_id`, `subject` (`relationship`, `version_type`), `relationship_id`, `kind`, `composition_id`, `related_track_id`, `original_track_id`, `confidence`, `version_type` |
| `track.alternative_discovered` | library | `library:read` | `track_id`, `kind` (`derived_from`, `recording_of`), `original_track_id?`, `composition_id?`, `status`, `confidence`, `origin`, `method` |
| `album.added` / `artist.added` | library | `library:read` | `album_id`, `title`, `artist_id`, or `artist_id`, `name` (first appearance in the library) |
| `download.started` / `download.failed` | library | `downloads:read` | `job_id`, `provider`, `media`, `title`, `artist`, and `attempt`, or `failure_kind`, `message`, `attempts` |
| `acquisition.approval_requested` | library | `downloads:read` | `job_id`, `provider`, `media`, `title`, `artist`, `requested_by_id` |
| `subscription.entry_added` | person | `playlists:read` | `subscription_id`, `playlist_id`, `title`, `artists`, `album`, `status` (`matched`, `acquiring`…), `track_id?`, `job_id?`, `url` |
| `source.discovered` | person | `downloads:read` | `wishlist_item_id`, `title`, `artists`, `provider`, `source_title`, `channel`, `url`, `score`, `related_track_id?` |
| `playback.skipped` / `playback.paused` | person | `playback:read` | `track_id`, and what `playback.started` carries (the play ended before it counted), or `device_id`, `position_ms` |
| `playback.queue_finished` / `playback.device_changed` | person | `playback:read` | `track_id`, and `tracks`, `context_type`, `context_id`, or `device_id`, `previous_device_id`, `position_ms` |
| `listening.milestone` | person | `statistics:read` | `kind` (`track_plays`, `listening_hours`), `value`, `track_id?` |
| `track.liked` / `track.disliked` | person | `library:read` | `track_id`, `via?` (dislike: "Don't recommend") |
| `playlist.track_added` | person | `playlists:read` | `playlist_id`, `track_id`, `entry_id`, `added_by_id` |
| `artist.followed` | person | `library:read` | `artist_id`, `name`, `provider` |
| `user.preference_changed` | person | `library:read` | `area` (`general`, `account`, `discovery`, `versions`, `videos`), `changed` (setting names, never their values) |
| `maintenance.completed` | system | `events:subscribe` | `task`, `status` (`succeeded`, `failed`), `error?` |
| `storage.threshold_reached` | system | `events:subscribe` | `location`, `free_bytes`, `total_bytes`, `threshold_bytes`, `free_percent` (when a location becomes low) |
| `backup.completed` | system | `events:subscribe` | `backup_id` (since 1.12.0 a Sonara Vault recovery point's id), `kind` (`scheduled`, `manual`), `filename`, `size_bytes` (for every point that holds the database) |
| `integration.unavailable` | system | `events:subscribe` | `integration`, `name`, `kind` (`module`, `provider`), `detail` (when it becomes unavailable) |
| `module.installed` / `module.updated` | system | `events:subscribe` | `module_id`, `name`, `version`, `source`, and `status`, or `previous_version` |
| `job.failed` | system | `events:subscribe` | `task`, `error` (at most once per task every ten minutes) |
| `storage.quota_exceeded` | system | `events:subscribe` | `location` (`id`, `name`), `used_bytes`, `quota_bytes` |
| `storage.provider_unavailable` / `storage.provider_recovered` | system | `events:subscribe` | `location` (`id`, `name`, `kind`, `flavor`), and `error`, `since`, or `unavailable_for_s` |
| `storage.cache_threshold_reached` | system | `events:subscribe` | `used_bytes`, `max_bytes`, `percent`, `free_bytes` (once per crossing of 90 % or the minimum free space) |
| `storage.replication_completed` | system | `events:subscribe` | `job` (`id`, `name`), `location` (`id`, `name`), `items_done`, `items_failed`, `bytes`, `collection_id?` (the collection the replication was asked for) |
| `storage.migration_completed` | system | `events:subscribe` | `job` (`id`, `name`), `destination` (`id`, `name`), `state`, `items_done`, `items_failed`, `bytes` |
| `storage.integrity_failed` | system | `events:subscribe` | `asset_type`, `asset_id`, `track_id`, `location` (`id`, `name`), `result`, `detail` |
| `storage.bandwidth_threshold_reached` | system | `library:read` | `scope` (`installation`, `provider`, `location`, `user`), `scope_id`, `period` (`day`, `week`, `month`, `billing`), `percent`, `used_bytes`, `limit_bytes` (transfer passed a percentage of a transfer alert, or a location's daily download limit, where `percent` says how far over; once per crossing) |
| `storage.request_threshold_reached` | system | `library:read` | `scope` (`installation`, `provider`, `location`), `scope_id`, `period`, `percent`, `requests`, `limit` (storage requests passed a percentage of a request alert; once per crossing) |
| `storage.budget_threshold_reached` | system | `library:read` | `scope` (`installation`, `provider`), `scope_id`, `percent`, `estimated_cost`, `allowance`, `currency` (the billing period's estimated cost passed a warning percentage; an estimate, never the bill; once per crossing and period) |
| `storage.cache_hit_rate_low` | system | `library:read` | `rate`, `threshold`, `period_days` (the cache's hit rate, in percent, fell below the floor; at most once a day) |
| `storage.billing_period_reset` | system | `library:read` | `provider_id` (null for the installation), `period_start`, `period_end` (exclusive) |
| `storage.abnormal_usage_detected` | system | `library:read` | `user_id`, `indicators`, `score`, `actions` (unusual media requests; the configured responses were taken) |
| `storage.user_quota_exhausted` | system | `library:read` | `user_id`, `scope`, `period`, `limit_bytes`, `actions` (someone used up a transfer allowance) |
| `storage.variant_generated` | system | `library:read` | `track_id`, `audio_file_id`, `profile`, `location_id` (null when kept on the server) (a stored streaming variant was made) |
| `collection.created` | person | `library:read` | `collection_id`, `name`, `kind`, `scope`, `origin` (`user`, `template`, `import`, `flow`, `enrollment`…) |
| `collection.updated` | person | `library:read` | `collection_id`, `name`, `changed` (the fields: `name`, `definition`, `monitoring`, `profile`…; also on pause, resume and restore) |
| `collection.completed` / `collection.incomplete` | person | `library:read` | `collection_id`, `name`, `kind`, `eligible`, `satisfied`, and for `incomplete` also `missing` (when it changes; never for a collection with nothing to count) |
| `collection.archived` | person | `library:read` | `collection_id`, `name` |
| `collection.threshold_reached` | person | `library:read` | `collection_id`, `name`, `measure` (`ownership`, `playable`, `quality`, `replication`, `videos`), `value`, `threshold` (percent; once per crossing) |
| `collection.quota_reached` | person | `library:read` | `collection_id`, `limit`, `scope` (`server`, `user`, `collection`), `value`, `maximum` (at most once a day per limit) |
| `collection.requirement_discovered` | person | `library:read` | `collection_id`, `count`, `requirement_ids` (at most 100), `source` (`catalog`, `user`, `rule`, `import`, `module`, `flow`) |
| `collection.requirement_satisfied` | person | `library:read` | `collection_id`, `requirement_id`, `track_id`, `job_id`, `missing_recording_id`, `count` (many at once: `count` and null ids) |
| `collection.requirement_unavailable` | person | `library:read` | `collection_id`, `requirement_id`, `missing_recording_id`, `title`, `artist`, `reason` (`no_source`, `not_released`) |
| `collection.review_required` | person | `library:read` | `collection_id`, `count`, `kind` (`match`, `candidate`, `import`, `acquisition`) |
| `artist.monitoring_enabled` / `artist.monitoring_disabled` | person | `library:read` | `artist_id`, `name`, `followed_artist_id`, and `mode`, `profile_id`, or `previous_mode` |
| `artist.discography_updated` | library | `library:read` | `artist_id`, `name`, `musicbrainz_artist_id`, `release_groups`, `new_release_groups`, `provider` (after a successful refresh) |
| `release.discovered` | library | `library:read` | `release_group_id`, `title`, `artist_id`, `artist`, `release_type`, `release_date`, `upcoming`, `provider` |
| `release.edition_discovered` | library | `library:read` | `release_group_id`, `edition_id`, `title`, `edition_label`, `country`, `release_date` |
| `album.completed` / `album.incomplete` | library | `library:read` | `album_id`, `title`, `artist_id`, `expected`, `owned`, `edition_id`, `provisional` (true while the expected count comes from the album's tags, not a catalog tracklist), and for `incomplete` also `missing` (when it changes) |
| `album.liked` / `artist.liked` | person | `library:read` | `album_id`, or `artist_id` (added to the person's favorites) |
| `quality.analysis_completed` | system | `library:read` | `track_id`, `audio_file_id`, `quality_job_id` (null when no job), `authenticity` (`no_indicators`, `possible_lossy_origin`, `likely_lossy_origin`, `confirmed_by_source`, `not_assessable`), `lossless`; a scan sends one event with `quality_job_id`, `count`, `track_ids` |
| `quality.analysis_failed` | system | `library:read` | `track_id`, `audio_file_id`, `quality_job_id`, `reason` (`undecodable`, `unsupported`); a scan: `quality_job_id`, `count`, `track_ids`, `reason` (a storage outage never counts) |
| `quality.integrity_failed` | system | `library:read` | `track_id`, `audio_file_id`, `level`, `failure` (`unreadable_header`, `no_audio_stream`, `decode_errors`, `truncated`, `duration_mismatch`, `checksum_mismatch`, `audio_md5_mismatch`, `unsupported`, `empty`), `trigger` (`acquisition`, `upgrade`, `scan`, `manual`, `flow`, `backup`), `quality_job_id`; a scan: one event with `quality_job_id`, `level`, `trigger`, `count`, `track_ids`, and `failure` only when every file failed the same way |
| `quality.suspected_transcode` | system | `library:read` | `track_id`, `audio_file_id`, `verdict` (`likely_lossy_origin`), `confidence` (0–100 or null), `codec`; a scan: one event with `verdict`, `count`, `track_ids` |
| `quality.profile_violation` | system | `library:read` | `track_id`, `profile_id`, `compliance` (`below_minimum`), `previous_compliance`, `tier_key`, `count` (1), `track_ids`; more than 20 at once: one event with `track_id` null, `count` and `track_ids` |
| `quality.target_achieved` | system | `library:read` | `track_id`, `profile_id`, `tier_key`, `audio_file_id` |
| `quality.fallback_accepted` | system | `library:read` | `track_id`, `audio_file_id`, `tier_key`, `permanent` |
| `quality.fallback_available` | system | `library:read` | `track_id`, `candidate_id`, `tier_key`, `tier_kind` (`acceptable`, `temporary`); any source, instead of `quality.upgrade_available`, once per search for the recording's best |
| `quality.upgrade_available` | system | `library:read` | `track_id`, `candidate_id`, `source` (`provider`, `inbox`, `library`, `duplicate`, `module`), `provider`, `tier_key`, `current_tier_key`, `requires_approval` (an acceptable or temporary candidate sends `quality.fallback_available` instead unless something preferred is offered) |
| `quality.approval_required` | system | `library:read` | `track_id`, `candidate_id`, `quality_job_id` (null when no job waits yet), `reason` |
| `quality.upgrade_started` | system | `library:read` | `track_id`, `candidate_id`, `quality_job_id`, `strategy`, `automatic` |
| `quality.upgrade_completed` | system | `library:read` | `track_id`, `candidate_id`, `quality_job_id`, `audio_file_id`, `previous_audio_file_id`, `strategy`, `tier_key`, `previous_tier_key`, `verified` (true), `promoted` (whether it's now the preferred file) |
| `quality.upgrade_failed` | system | `library:read` | `track_id`, `candidate_id`, `quality_job_id`, `step`, `reason` |
| `quality.preferred_changed` | system | `library:read` | `track_id`, `audio_file_id`, `previous_audio_file_id`, `reason` (`upgrade`, `rollback`, `manual`) |
| `quality.backup_created` | system | `library:read` | `backup_id`, `track_id`, `audio_file_id`, `location_id`, `size_bytes` |
| `quality.backup_failed` | system | `library:read` | `backup_id`, `track_id`, `audio_file_id`, `reason` (`checksum_mismatch`, `size_mismatch`, `missing`, `interrupted`, `location_unavailable`, `no_capacity`, `no_backup_location`; the last two with `backup_id` null, at most once a day per file), `message` (a sentence, at most 300 characters) |
| `quality.backup_expiring` | system | `library:read` | `count`, `backup_ids`, `expires_before` |
| `quality.backup_expired` | system | `library:read` | `count`, `backup_ids`, `deleted`, `reason` (`expired`, `automatic_cleanup`, `cleanup`, `deleted`) |
| `quality.backup_quota_reached` | system | `library:read` | `location_id` (or null), `used_bytes`, `quota_bytes` (or null); at most once a day per location |
| `quality.rollback_completed` | system | `library:read` | `track_id`, `quality_job_id`, `audio_file_id`, `previous_audio_file_id`, `backup_id` (or null) |
| `watch.release_date_changed` / `watch.release_delayed` | system | `library:read` | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `old_date`, `new_date`, `old_precision`, `new_precision` (`day`, `month`, `year`, `unknown`), `confidence` (`official`, `catalog`, `unconfirmed`, `conflicting`), `provider` (a delay sends both events) |
| `watch.release_cancelled` | system | `library:read` | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `previous_lifecycle`, `lifecycle` (`cancelled`, `withdrawn`), `provider` |
| `watch.release_available` | system | `library:read` | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `lifecycle` (`released`: its day began; `available`: a catalog lists its tracklist), `release_date`, `date_precision`, `provider` (a catalog listing isn't a download source) |
| `watch.catalog_changed` | system | `library:read` | `change_event_id`, `change_type` (`addition`, `update`, `removal`, `correction`, `announcement`, `lifecycle`…), `subject_kind`, `field`, `release_group_id`, `edition_id`, `artist_id`, `musicbrainz_artist_id`, `provider`, `confidence`, `is_new_release` (false for an older release found late) |
| `watch.collaboration_discovered` | system | `library:read` | `change_event_id`, `artist_id`, `musicbrainz_artist_id`, `collaborator_musicbrainz_artist_id`, `collaborator`, `role`, `release_group_id`, `title` |
| `watch.music_video_discovered` | system | `library:read` | `change_event_id`, `music_video_id`, `artist_id`, `track_id`, `kind`, `title`, `provider` |
| `watch.monitoring_failed` | system | `library:read` | `provider`, `reference_kind`, `reference_id`, `failures`, `error_code`, `next_attempt_at` (after three failures in a row) |
| `watch.quota_reached` | system | `library:read` | `quota` (a service's daily requests, the catalog total, `max_discoveries_per_refresh`), `provider`, `limit`, `used`, `deferred`, `resets_at` (at most once a day per budget) |
| `watch.monitoring_paused` / `watch.monitoring_resumed` | person | `library:read` | `followed_artist_id` or `target_id`, `artist_id`, `musicbrainz_artist_id`, `name`, and for a pause `reason` (`person`, `cap`) |
| `watch.release_approaching` | person | `library:read` | `release_group_id`, `reminder_id`, `title`, `artist_id`, `release_date`, `date_precision`, `days_before` |
| `watch.release_due` | person | `library:read` | `release_group_id`, `reminder_id`, `title`, `artist_id`, `release_date` (release day where the person is) |
| `watch.discovery_matched` | person | `library:read` | `target_id`, `target_kind`, `item_key`, `release_group_id`, `external_recording_id`, `music_video_id`, `title`, `confidence` |
| `watch.playlist_changed` | person | `library:read` | `subscription_id`, `playlist_id`, `sync_run_id`, `added`, `removed`, `reordered`, `newly_available`, `metadata_changed`, `replaced`, `available?` |
| `migration.created` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `plan_id` |
| `migration.preview_completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `records`, `matched`, `unmatched`, `conflicts`, `unsupported`, `destructive`, `expires_at` |
| `migration.approved` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `approved_by_id`, `automation_policy` |
| `migration.started` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind` |
| `migration.stage_completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `category`, `stage`, `state`, `imported`, `matched`, `skipped`, `failed`, `review` |
| `migration.records_imported` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `category`, `stage`, `count`, `imported`, `matched`, `skipped`, `failed` (one per batch) |
| `migration.match_required` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `review_items`, `categories` and `kinds` (of the items waiting for review) |
| `migration.paused` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `reason` (`person`, or what the job now waits for: `storage`, `window`, `source` or `resources`; once per new wait; a limit sends `migration.quota_reached` instead) |
| `migration.resumed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind` |
| `migration.quota_reached` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `quota` (`quota`: the storage destination is full; `budget`: Sonara Storage's budget or a restriction on background work holds the copies back) |
| `migration.completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `imported`, `matched`, `skipped`, `duplicates_prevented` |
| `migration.partially_completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `imported`, `matched`, `skipped`, `failed`, `review` |
| `migration.failed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `step`, `error` |
| `migration.rollback_started` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `rollback_of_id` |
| `migration.rollback_completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `rollback_of_id`, `removed`, `restored`, `kept`, `review` |
| `migration.sync_completed` | person | `library:read` | `migration_job_id`, `migration_source_id`, `adapter`, `kind`, `imported`, `updated` (what already existed and took the source's changes), `removed_at_source` |
| `vault.backup_started` | system | `events:subscribe` | `job_id`, `policy_id`, `policy_name`, `kind`, `categories`, `destination_ids`, `origin` |
| `vault.backup_completed` | system | `events:subscribe` | `job_id`, `policy_id`, `policy_name`, `point_id`, `kind`, `status` (`complete`, `partial`), `categories`, `destination_ids`, `assets`, `bytes_total`, `bytes_new`, `duration_s`, `origin` |
| `vault.backup_failed` | system | `events:subscribe` | `job_id`, `policy_id`, `policy_name`, `kind`, `error`, `attempts`, `will_retry`, `origin` |
| `vault.backup_overdue` | system | `events:subscribe` | `policy_id`, `policy_name`, `last_success_at`, `overdue_minutes`, `expected_every_minutes` (when a policy becomes overdue, not on every check) |
| `vault.verification_completed` | system | `events:subscribe` | `job_id`, `point_id`, `policy_id`, `policy_name`, `destination_id`, `level`, `checked` |
| `vault.verification_failed` | system | `events:subscribe` | `job_id`, `point_id`, `policy_id`, `policy_name`, `destination_id`, `level`, `checked`, `failed`, `error` |
| `vault.restore_test_completed` | system | `events:subscribe` | `test_id`, `job_id`, `point_id`, `policy_id`, `policy_name`, `scope`, `duration_s`, `checks_passed`, `checks_failed`, `media_sampled`, `media_ok` |
| `vault.restore_test_failed` | system | `events:subscribe` | `test_id`, `job_id`, `point_id`, `policy_id`, `policy_name`, `scope`, `duration_s`, `checks_passed`, `checks_failed`, `error` |
| `vault.recovery_point_created` | system | `events:subscribe` | `point_id`, `policy_id`, `policy_name`, `kind`, `status`, `categories`, `instance_complete`, `destination_ids`, `operation_id`, `created_at` |
| `vault.recovery_point_expiring` | system | `events:subscribe` | `point_id`, `policy_id`, `policy_name`, `kind`, `expires_at`, `pinned` (a verified point retention removes within 7 days) |
| `vault.retention_threshold_reached` | system | `events:subscribe` | `policy_id`, `policy_name`, `destination_id`, `points`, `removable`, `reason` (such as `storage_80_percent`) |
| `vault.backup_quota_reached` | system | `events:subscribe` | `policy_id`, `policy_name`, `destination_id`, `reason` (`quota_reached`, `transfer_limit`, `cost_limit`), `limit`, `used` (once a month) |
| `vault.recovery_objective_violated` | system | `events:subscribe` | `policy_id`, `policy_name`, `objective` (`rpo`, `rto`), `target_minutes`, `actual_minutes` |
| `vault.restore_completed` | system | `events:subscribe` | `restore_id`, `job_id`, `point_id`, `kind`, `source`, `status` (`completed`, `partial`), `restored`, `skipped`, `failed`, `duration_s`, `requested_by_id` |
| `vault.restore_failed` | system | `events:subscribe` | `restore_id`, `job_id`, `point_id`, `kind`, `source`, `error`, `requested_by_id` |
| `vault.protection_blocked` | system | `events:subscribe` | `operation_id`, `kind`, `requirement`, `reason`, `origin`, `actor_id`, `summary` |
| `timemachine.memory_available` | person | `statistics:read` | `date`, `years` (the earlier years with plays on that date), `recordings` (how many were played on it) |
| `timemachine.anniversary_reached` | person | `statistics:read` | `kind` (the milestone's kind), `subject_id`, `milestone_id`, `date`, `years` |
| `timemachine.forgotten_favorite_discovered` | person | `statistics:read` | `forgotten_id`, `track_id`, `recording_key`, `plays`, `last_played_on` |
| `timemachine.era_detected` | person | `statistics:read` | `analysis_id`, `era_ids`, `count` |
| `timemachine.chapter_created` | person | `statistics:read` | `chapter_id`, `start_day`, `end_day` |
| `timemachine.milestone_discovered` | person | `statistics:read` | `milestone_id`, `kind`, `subject_id`, `date` |
| `timemachine.historical_mix_generated` | person | `statistics:read` | `mix_id`, `snapshot_id`, `strategy`, `entries`, `references`, `origin` (`user`, `flow`, `preset`, `on_this_day`) |
| `timemachine.historical_recording_missing` | person | `statistics:read` | `count`, `recording_keys` (at most 20), `track_ids` |
| `timemachine.history_import_completed` | person | `statistics:read` | `job_id`, `source_ids`, `events` (dated plays), `aggregates` (play-count totals), `first_day`, `last_day` |
| `timemachine.memory_rediscovered` | person | `statistics:read` | `forgotten_id`, `track_id`, `recording_key`, `date` |
| `blend.created` | person | `playlists:read` | `blend_id`, `occurrence_id`, `type` |
| `blend.member_joined` | person | `playlists:read` | `blend_id`, `occurrence_id`, `participants` |
| `blend.member_left` | person | `playlists:read` | `blend_id`, `occurrence_id`, `participants` (also when someone was removed) |
| `blend.refreshed` | person | `playlists:read` | `blend_id`, `occurrence_id`, `snapshot_id`, `trigger`, `tracks`, `new_tracks` |
| `blend.generation_failed` | person | `playlists:read` | `blend_id`, `occurrence_id`, `code` (the last playlist stays) |
| `blend.track_suggested` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id`, `suggestion_id`, `kind` (`track`, `version`) |
| `blend.track_approved` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id`, `suggestion_id` |
| `blend.shared_favorite` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id`, `participants` (once per track) |
| `blend.compatibility_reached` | person | `playlists:read` | `blend_id`, `occurrence_id`, `threshold` (50 or 75, the first time), `score` |
| `blend.discovery_liked` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id`, `discovery_id`, `likes`, `participants`, `state` |
| `blend.track_unavailable` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id`, `state` |
| `blend.track_available` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recording_key`, `track_id` |
| `blend.milestone_reached` | person | `playlists:read` | `blend_id`, `occurrence_id`, `kind`, `value`, `date` |
| `blend.recap_ready` | person | `playlists:read` | `blend_id`, `occurrence_id`, `recap_id`, `kind` (`month`, `year`, `lifetime`), `period_key` |
| `insights.milestone_reached` | person | `statistics:read` | `key`, `value`, `achievement_id`, `date` (only for people who have achievements on) |
| `insights.streak_reached` | person | `statistics:read` | `days` (7, 30, 100 or 365 in a row), `date` |
| `insights.favorite_artist_changed` | person | `statistics:read` | `artist_id`, `previous_artist_id`, `plays` (the most played artist of the last 90 days) |
| `insights.genre_discovered` | person | `statistics:read` | `genre_id`, `track_id`, `date` (music of a genre for the first time) |
| `insights.report_ready` | person | `statistics:read` | `run_id`, `report_id`, `scope` (`personal`, `administrative`), `warnings` (how many) |
| `insights.report_failed` | person | `statistics:read` | `run_id`, `report_id`, `scope`, `code` |
| `insights.export_ready` | person | `statistics:read` | `export_id`, `kind`, `format` |
| `insights.completeness_dropped` | system | `events:subscribe` | `check` (`completeness`), `before`, `after` (the library's completeness, in points of 100), `missing` (tracks that aren't complete) |
| `visualizer.started` | person | `visualizer:read` | `device_id`, `device_type`, `preset_ref`, `mode` (`view`, `immersive`, `ambient`) |
| `visualizer.stopped` | person | `visualizer:read` | `device_id`, `device_type`, `preset_ref`, `mode`, `seconds` |
| `visualizer.preset.changed` | person | `visualizer:read` | `device_id`, `device_type`, `preset_ref`, `previous_preset_ref` (only when somebody chose it: a rule, a rotation or a workflow doesn't count) |
| `visualizer.companion.connected` / `visualizer.companion.disconnected` | person | `visualizer:read` | `session_id`, `device_id` (the player it follows), `role` |
| `visualizer.error` | person | `visualizer:read` | `device_id`, `device_type`, `preset_ref`, `code`, `backend` (a preset couldn't be drawn and a simpler picture took its place) |

Person-scoped events carry `user_id`. The sixteen `vault.*` events came with [Sonara Vault](BACKUPS.md) (Sonara 1.12.0) and are workflow triggers too. They're about the server and carry no person: modules need `events:subscribe`, and event webhooks and personal or shared workflows receive them only for people with `system.manage` (system workflows always do). Payloads hold ids, names, kinds, states, counts and sizes, never paths, addresses, object names, credentials or keys; `vault.restore_completed` also announces the approval of a whole-server restore. Modules can't call Sonara Vault: `/api/v1/vault` answers 403 to every API key whatever its scopes, so a module follows backups only through these events. The sixteen `migration.*` events came with [Sonara Migration](MIGRATION.md) (Sonara 1.10.0) and are workflow triggers too. They're about the person who owns the migration job: they reach that person's webhooks and workflows (and system workflows), and modules only for people who share their activity with modules. One is sent per job step, never per record (`migration.records_imported` once per batch); every payload starts with `migration_job_id`, `migration_source_id`, `adapter` and `kind` (`import`, `sync`, `rollback`; `export_bundle` for an export's), and never holds credentials, addresses, paths, tokens or listening details. `migration.created` is sent for imports and syncs; exports send none of these events except `migration.paused` (an export waiting for other migrations, or paused by a person) and `migration.resumed`. Events a migration causes (a playlist created, a favorite added) carry `migration: { job_id, historical, bulk }` in `payload` and on the envelope, and reach modules and webhooks only when the person approving it allowed every automation (which needs `migration.manage`; never for imported listening history); events replayed to workflows after a follow-up review carry `migration: { job_id, replayed: true, workflow_ids }`. The fifteen `watch.*` events came with [Sonara Watch](WATCH.md) (Sonara 1.9.0) and
are workflow triggers too. The nine system ones are about the shared catalog and are sent once however many people
watch the release; modules need `library:read`, and event webhooks receive them only for people with
`collections.use`. The six person ones reach only that person's webhooks and workflows, and modules only for people who
share their activity with modules: a person's follows, targets and reminders are never sent as a system event. Watch
payloads carry ids, names, dates, states and counts, never addresses, file paths, tokens or listening data, and lists
of ids hold at most 100 with the full `count`. Dates keep their precision (`YYYY`, `YYYY-MM` or `YYYY-MM-DD`). The
existing `artist.followed`, `artist.monitoring_enabled`, `artist.monitoring_disabled`, `release.discovered` (the
announcement), `release.edition_discovered`, `artist.discography_updated` and `album.completed` stay; unfollowing no
longer stops monitoring, so it no longer sends `artist.monitoring_disabled`. The twenty `quality.*` events came with [Sonara Quality](QUALITY.md) (Sonara 1.8.0) and are workflow triggers too. They're about the shared library and carry no person; modules need `library:read`, while event webhooks receive them only for people with `quality.use`. Scans send one event with a count; payloads hold ids, keys and counts, never paths, signed links or names, lists hold at most 100 ids with the full `count`, and a quality job's id is `quality_job_id` (`job_id` stays a download's). An upgrade's download sends `download.requested` and `download.started` but never `download.completed` or `track.imported`: it lands in a staging folder, and its outcome is `quality.upgrade_completed` or `quality.upgrade_failed`. The twenty events from `collection.created` to `artist.liked` came with [Sonara Collections](COLLECTIONS.md) and are workflow triggers too. Events about a collection are its owner's; events about collections for everyone carry no person, so they reach system workflows and no module. Payloads carry ids, names and counts, never addresses or secrets, and bulk work sends one event per collection and run, never one per requirement. The `storage.*` events came with Sonara Storage (see [STORAGE.md](STORAGE.md)); the eight bandwidth and cost events, from `storage.bandwidth_threshold_reached` to `storage.variant_generated`, need only `library:read` and are workflow triggers too. The events from `track.removed` to `job.failed` came with Sonara Flow (Phase 29), where each is also a workflow trigger (see [FLOW.md](FLOW.md)). Events caused by a workflow carry `origin` (`execution_id`, `workflow_id`, `correlation_id`, `depth`).

The ten `timemachine.*` events came with [Sonara Time Machine](TIME-MACHINE.md) (Sonara 1.13.0) and are workflow triggers too. They're about one person's listening history: they reach that person's webhooks and workflows (and system workflows), and modules only for people who share their activity with modules. Payloads hold ids, codes, day dates (`YYYY-MM-DD`, in the person's time zone) and counts, never titles, names, notes, chapter names, devices or times. Recording keys are `t:<track id>`, `x:<external recording id>` or `s:<hash>` (a recording known only by title and artist). The first computation of each list sends nothing, and an import of listening history sends only `timemachine.history_import_completed` (once per person and import), never an event per item; forgotten favorites, rediscoveries and milestones send at most three a run. Time Machine notifications (category `timemachine`) are never sent to modules: `notification.created` leaves them out.

The fourteen `blend.*` events came with [Sonara Blend](BLEND.md) (Sonara 1.14.0) and are workflow triggers too. Each goes to every participant of the Blend who has an account, one copy each with the same `occurrence_id`: it reaches that person's workflows, and modules only for people who share their activity with modules. Payloads hold ids, codes, recording keys, counts and days, never names, titles or who did something; a copy for someone who may not see a track doesn't name it. `blend.discovery_liked` carries `likes` and `participants`, so a workflow can wait until everyone likes a discovery. `blend.track_unavailable` is sent once per recording, and not at all when more than five tracks stop playing at once (a drive or storage location is gone). Blend notifications (category `blend`) are never sent to modules: `notification.created` leaves them out.

The eight `insights.*` events came with [Sonara Insights](INSIGHTS.md) (Sonara 1.15.0) and are workflow triggers too.
Seven are about one person: they reach that person's webhooks and workflows, and modules only for people who share their
activity with modules. `insights.completeness_dropped` is about the server and carries no person. Nothing is sent while
Insights is off, for the server or for the person. Payloads hold ids, codes, counts and days, never titles, names or the
numbers of a report. Plays that were imported or reported late send no achievement, streak or new genre. Insights
notifications (category `insights`) do reach modules, when the person's quiet hours are over: their texts name no music
and no numbers.

The six `visualizer.*` events came with [Sonara Visualizer](VISUALIZER.md) (Sonara 1.16.0) and are workflow triggers
too. They're about one person's devices: they reach that person's webhooks and workflows, and modules with
`visualizer:read` only for people who share their activity with modules. Payloads hold ids, preset references
(`builtin:<id>`, `preset:<uuid>`), codes and counts, never names, titles, shader code or addresses. Nothing is sent per
beat: what moves with the music goes over `/ws/visualizer` (see [Real-time events](#real-time-events)).

**A play is told once** (since 1.15.0). `playback.started` comes with the first report of a play and
`playback.completed` with its last. Songs played offline send only `playback.completed`, when the player reports them. A
play that goes on on another device, or after the page was loaded again, is told as one, with the first part's
`started_at` and the time of all parts; if the first part had counted before it was cut off, it was told already and the
rest says `counted: false`. A module that scrobbles or analyzes listening uses these events; `counted` says whether the
play counts by the server's rules.

## User interface

Modules describe interface extensions as data, never code.

**Extension types:**

| `frontend` key | What it is |
|----------------|------------|
| `sidebar` | Destinations people can add to Your Library (`module:<id>:<item>`) |
| `settings_panels` | Panels in Settings (see [Settings panels](#settings-panels)): with a `source`, the module's blocks for each person; without one, the module's settings form (`config_schema`) for administrators |
| `dashboard_cards` | Cards for Home and the management center |
| `context_actions` | Track, album, artist or playlist menu items |
| `page_actions` | Actions that `button` blocks on the module's own pages run (no targets; `confirm` and `destructive` like context actions) |
| `import_providers` | Entries in the import page; they send a URL or text to an action |
| `discovery_sections` | Shelves on Discover |
| `metadata_fields` | Custom fields on tracks, albums or artists. Sonara stores the values, and people with `metadata.edit` edit them. |
| `rewind_cards` | Extra Rewind cards |
| `right_panels` | Extra views of the right panel |
| `themes` | Named color sets (`background`, `surface`, `text`, `accent`… as `#rrggbb`). For full themes, see [THEMES.md](THEMES.md). |
| `slots` | Content in the web app's places: Home, album, artist and playlist pages, track details, Now Playing, the player bar… (see [Slots](#slots)) |
| `seek_bar_markers` | Marks and ranges on the seek bar for the track being played (see [Seek bar markers](#seek-bar-markers)) |
| `components` | Custom components: the module's own HTML, CSS and JavaScript in a sandbox (see [Custom components](#custom-components)) |

**Common fields:**
- Every item has `id`, `title`, an optional `description`, and an optional `permission` (a Sonara permission the viewer needs).
- Pages, cards, sections, panels and slots have either a `source` or a `component`; Rewind cards always use a `source` (they're part of the Rewind story). Sonara fetches a `source` from the module as `GET /sonara/v1/ui<source>`. A `component` names one of the module's `embed` components.
- A workspace layout can use a module page as Home (`home: "module:<id>:<item>"`).

**Page content:**

```json
{ "title": "Scanner", "refresh_s": 300, "blocks": [
  { "type": "heading", "text": "Today" },
  { "type": "stats", "items": [{ "label": "Files", "value": "42", "hint": "since noon" }] },
  { "type": "list", "items": [{ "title": "Last scan", "subtitle": "a minute ago", "href": "/manage", "badge": "ok" }] },
  { "type": "tracks", "track_ids": ["…"] },
  { "type": "table", "columns": ["Folder", "Files"], "rows": [["/nas", "42"]] },
  { "type": "badge", "text": "Healthy", "tone": "good" },
  { "type": "link", "text": "Documentation", "href": "https://example.org" },
  { "type": "button", "text": "Rescan", "action": "rescan" },
  { "type": "divider" },
  { "type": "chips", "items": [{ "text": "FLAC" }, { "text": "Jazz", "href": "/genres/jazz" }] },
  { "type": "properties", "items": [{ "label": "Pressing", "value": "1959, Columbia" }] },
  { "type": "progress", "label": "Scanned", "value": 42, "max": 100, "hint": "42 of 100 folders" },
  { "type": "callout", "tone": "warning", "title": "Heads up", "text": "Two folders couldn't be read." },
  { "type": "albums", "album_ids": ["…"] },
  { "type": "artists", "artist_ids": ["…"] },
  { "type": "input", "action": "note", "placeholder": "Add a note", "button": "Save" },
  { "type": "columns", "columns": [[{ "type": "heading", "text": "Left" }], [{ "type": "text", "text": "Right" }]] }
] }
```

`albums` and `artists` show Sonara's own cards. `input` runs a page action with what was typed as `value`; its optional `value` field pre-fills the text (up to 500 characters). `columns` holds two or three lists of blocks (no columns inside columns) and stacks them on narrow screens. Tones are `neutral`, `good`, `warning` and `bad`.

**Limits on content:**
- There is no HTML and no script.
- Links must be `https://` addresses or Sonara paths.
- Track lists use Sonara track ids, and the app shows them with their artwork and play buttons.
- Content that doesn't follow the schema is refused and logged.

**Actions:**
- An action is sent as `POST /sonara/v1/actions/<action>` with `{ action, kind, user_id, target_type, target_ids, value }`. `kind` is `context_action`, `page_action` or `import_provider`.
- A `button` block runs a declared page action (or an import provider). Context actions always need targets, so a button can't run them.
- It answers `{ message, blocks? }`.

## Settings panels

```json
"settings_panels": [
  { "id": "me", "title": "Your scanner", "source": "/settings/me" },
  { "id": "server", "title": "Scanner settings" }
]
```

- **With a `source`**: a section of Settings → Module settings for everyone the item's `permission` allows. Sonara asks `GET /sonara/v1/ui/settings/me` with `X-Sonara-User`, so the module answers with that person's settings as [blocks](#user-interface). `input` and `button` blocks run the module's page actions (declare them in `page_actions`) with the person's `user_id` and the typed `value`; the module stores per-person settings itself.
- **Without a `source`**: the module's own settings form, built from `config_schema`, shown to administrators only (the same settings as on the module's page).
- A settings panel can't have a `component`, and static modules can't have settings panels.

## Slots

A slot item puts declarative content (or an `embed` component) in one of the web app's places. Sonara asks for it with the place's context as a query parameter: `GET /sonara/v1/ui<source>?album_id=…`.

```json
"slots": [
  { "id": "pressings", "title": "Pressings", "slot": "album.header", "source": "/slots/pressings", "refresh_s": 3600 },
  { "id": "board", "title": "Board", "slot": "home.top", "component": "board" }
]
```

| Slot | Context | The module needs |
|------|---------|------------------|
| `home.top`, `home.bottom`, `library.top`, `search.top`, `stats.top`, `stats.bottom`, `queue.top` | none | nothing more |
| `album.header`, `album.footer` | `album_id` | `library:read` |
| `artist.header`, `artist.footer` | `artist_id` | `library:read` |
| `playlist.header`, `playlist.footer` | `playlist_id` | `playlists:read` |
| `track.details` | `track_id` | `library:read` |
| `now_playing.top`, `now_playing.bottom`, `player.extra`, `full_screen.bottom` | `track_id` of what is playing | `playback:read`, and the person shares their listening with modules |

Slots about what someone is playing appear only for people who turned on **Share my activity with modules**; for everyone else the module never learns what they play. `player.extra` is a small space: badges, links and buttons fit best.

## Seek bar markers

```json
"seek_bar_markers": [{ "id": "chapters", "title": "Chapters", "source": "/markers/chapters" }]
```

Sonara asks `GET /sonara/v1/ui/markers/chapters?track_id=…` for the track being played (needs `playback:read` and shared listening) and the module answers:

```json
{ "markers": [{ "position_ms": 61000, "label": "Verse 2", "kind": "chapter" }],
  "ranges": [{ "start_ms": 0, "end_ms": 4200, "label": "Silence", "tone": "warning" }] }
```

`kind` is `chapter`, `cue` or `highlight`; up to 100 markers and 50 ranges.

## Custom components

When declarative blocks aren't enough (a different seek bar, a visualizer, spinning artwork, an animated background, a page with its own interactions), a module can ship **custom components**: its own HTML, CSS and JavaScript. They need the `ui:custom_code` permission, which an administrator grants like any other.

```json
"permissions": ["ui:custom_code"],
"assets": {
  "base_url": "https://raw.githubusercontent.com/you/sonara-bars/v1.0.0/assets/",
  "files": [
    { "path": "index.html", "sha256": "…" },
    { "path": "js/bars.js", "sha256": "…" }
  ]
},
"frontend": {
  "components": [
    { "id": "bars", "title": "Neon bars", "target": "seek_bar", "entry": "index.html",
      "capabilities": ["playback.state", "track.waveform"] }
  ]
}
```

**Files.** Sonara downloads every listed file once: when the module is enabled with `ui:custom_code` granted, after an update or a new grant, and on reload. It downloads them from `base_url` (https, public addresses), or without `base_url` from the module itself (`GET /sonara/v1/assets/<path>`, signed like every request). It checks each SHA-256, stores the files and serves them itself. The module never learns who loads what. A registry release's manifest is signed, so what an administrator approves is exactly what runs.

**Limits:**
- Up to 30 files, 2 MB each and 5 MB together.
- Types: `.html .js .mjs .css .json .svg .png .jpg .jpeg .webp .gif .woff2 .wasm .txt`.
- Paths: letters, digits, `_ . -`, and up to four folders.

**The sandbox.** Components run in a frame with `sandbox="allow-scripts"`, and their files are served with this policy:

```
sandbox allow-scripts; default-src 'none'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'; style-src 'self' 'unsafe-inline';
img-src 'self' data: blob:; font-src 'self' data:; connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'; …
```

So a component:
- runs in an opaque origin, with no cookies, no storage of Sonara's and no access to Sonara's pages or API;
- can load scripts, styles, fonts and images only from its own files;
- has no network at all: no `fetch`, no WebSocket, no forms, no navigation, no pop-ups;
- talks to Sonara only through the bridge below.

Frames are transparent, so a component draws over Sonara's own colors (use the theme `tokens` from `init`). Leave your page's `color-scheme` undeclared (or `light`) and its background transparent: a page that declares a dark color scheme gets an opaque backdrop from the browser.

**Targets:**

| `target` | Where it appears |
|----------|------------------|
| `embed` | Wherever a sidebar page, card, right panel or slot names it (`"component": "<id>"`); `height` (40–1200) is its starting height |
| `seek_bar` | Instead of the seek bar, when a theme or a person chooses it. It only draws: Sonara keeps an accessible slider on top and handles the mouse, touch and keyboard. |
| `visualizer` | In Now Playing and the full-screen player; since 1.16.0 also as a module visualizer in Sonara Visualizer (see [Components for the Visualizer](#components-for-the-visualizer)) |
| `artwork` | Instead of the artwork in Now Playing |
| `background` | Behind the main content (it receives no clicks) |

**Capabilities** (each must be declared):

| Capability | The component may |
|------------|-------------------|
| `playback.state` | Receive what is playing: track title, artists, album, duration, artwork (as an image file), position, playing or paused |
| `track.waveform` | Receive the playing track's waveform bars |
| `audio.spectrum` | Receive 64 frequency bands, up to 30 times a second while music plays |
| `audio.analysis` | Receive what Sonara Visualizer's own analysis hears, up to 60 times a second (only for the target `visualizer`, since 1.16.0; see [Components for the Visualizer](#components-for-the-visualizer)) |
| `playback.control` | Play, pause, skip and seek |
| `navigate` | Open a page of Sonara (a path like `/albums/…`) |
| `module.actions` | Run the module's page actions (needs `frontend.page_actions`) |
| `storage` | Keep small values for the person in their browser (up to 4 KB each, 64 KB per component). They stay on that device: they don't follow the person to other devices or browsers |

A component that receives what someone listens to (`playback.state`, `track.waveform`, `audio.spectrum`, `audio.analysis`) only gets `module.actions` when the module has `playback:read` and the person shares their listening with modules; otherwise it could pass the music on to its module. People can switch custom components off in their appearance settings.

### The bridge

Components and Sonara exchange messages with `postMessage`. Every message is a flat object: `sonara: 1`, a `type`, and the fields listed below next to them. Sonara only accepts messages from the component's own frame.

From the component:

| Message | Meaning |
|---------|---------|
| `{ sonara: 1, type: "ready" }` | Sent once when loaded. Sonara answers with `init`. |
| `{ sonara: 1, type: "resize", height }` | Embeds only: 40–1200 pixels |
| `{ sonara: 1, type: "request", id, method, params }` | `id` is a number or string the component chooses. Sonara answers `{ sonara: 1, type: "response", id, ok: true, result }` or `{ …, ok: false, error: { code, message } }` |

Requests:

| `method` | Capability | `params` | `result` |
|----------|------------|----------|----------|
| `playback.play`, `playback.pause`, `playback.toggle`, `playback.next`, `playback.previous` | `playback.control` | none | `null` |
| `playback.seek` | `playback.control` | `{ position_ms }` | `null` |
| `navigate` | `navigate` | `{ path }` (starts with `/`) | `null` |
| `action.run` | `module.actions` | `{ action, value? }` | `{ message, blocks }` |
| `storage.get` / `storage.set` / `storage.remove` | `storage` | `{ key }` / `{ key, value }` (any JSON value) / `{ key }` | the value (or `null`) / `null` / `null` |

From Sonara:

| Message | When |
|---------|------|
| `init` | `{ protocol: 1, component: { module, id, target }, capabilities, context, theme, reduced_motion, locale }`. `context` carries a slot's ids (`{}` outside slots); `theme` is `{ mode, tokens, radius, font, components }`, where `tokens` are the active mode's colors under the theme token names |
| `theme` | The person changed theme or mode |
| `context` | An embed's slot context changed (another album, another track) |
| `playback` | `{ track: { id, title, artists, album, duration_ms, artwork } \| null, position_ms, playing }` on every change and every second while playing (`playback.state`). `artists` is a list of names and `album` a name or null; `artwork` is an image `Blob` with the first message for a track (null without artwork) and left out after that |
| `waveform` | `{ track_id, bars }` (`track.waveform`; `bars` is null when the track isn't analyzed) |
| `spectrum` | `{ bins }`: 64 values 0–255 (`audio.spectrum`) |
| `analysis` | What the Visualizer hears (`audio.analysis`, up to 60 a second; see [Components for the Visualizer](#components-for-the-visualizer)) |
| `pointer` | Seek bars: `{ position_ms }` while the pointer is over the bar, `{ position_ms: null }` when it leaves |

The TypeScript SDK has a small helper for this bridge (`sonara-sdk/component`).

### Components for the Visualizer

Since 1.16.0 a component with the target `visualizer` is also a **module visualizer** in
[Sonara Visualizer](VISUALIZER.md#module-visualizers): its gallery lists it under **Module visualizers** while the
person has custom components on, and once started it fills the picture's place in the full-screen player, immersive
and ambient, held like a preset the person chose. It isn't a preset: it has no layers or palette, Sonara's limits on
flashing and motion and its brightness and intensity don't reach into the frame, and nothing of it can be saved as a
picture or clip. The page names the module and what the component hears. Sonara can't hold a module's frame back, so
respect `reduced_motion` from `init` and from the `theme` messages that follow (it can change while the frame is open),
and keep large flashes under three a second.

With the capability `audio.analysis` (only for this target; servers before 1.16.0 refuse it, so
`minimum_sonara_version` must be `1.16.0`), the component gets `analysis` messages from the page's own analysis, up to
60 a second, while something plays and the frame can be seen, and for 0.6 seconds after a pause while the values fall
to zero. While another device plays, they come from the song's stored analysis when there is one. The arrays are
transferred, so each message's are the component's own.

| Field | What it holds |
|-------|---------------|
| `seq`, `track_id`, `position_ms`, `playing` | Which frame, of which song, where in it, and whether it plays |
| `basis`, `beat_basis` | Where the numbers and the beats come from: `measured`, `estimated`, `stored` or `none` |
| `reason` | With `basis: "none"`: why there is nothing, as a sentence for people. It's sent once, and again when it changes; every other field is then null |
| `bands` | `Float32Array` of 32 values 0–1, log-spaced from 30 Hz to 16 kHz |
| `waveform`, `left`, `right` | `Float32Array`s of 512 values −1…1, only when the person lets apps have the waveform (Visualizer → Settings → Privacy, `privacy.waveform_to_apps`), otherwise null. A stored analysis has none |
| `levels` | `bass`, `mid`, `treble`, `energy`, `rms`, `peak`, `flux`, `centroid`, `loudness`, `balance`, `width` |
| `beat` | `count` and `onsets` (they go up by one each time, so compare them and no beat is lost), `bpm`, `confidence`, `phase` |

`levels.loudness`, `levels.balance`, `levels.width` and `beat.bpm` are null when they aren't known. A component never
gets made-up numbers: while the editor's sample signal plays, `basis` is `none`.

A component may ask for `audio.spectrum` beside `audio.analysis`: it then gets both, the `spectrum` messages only while
this page plays. The official [Spectrum](https://github.com/Open-Sonara/Sonara-Modules/tree/main/spectrum) module
(1.1.0) draws the analysis and falls back to the spectrum when no analysis arrives; Spectrum 1.0.0 stays in the registry
for servers before 1.16.0.

### Static modules

A module that only changes the interface doesn't need a service. With `"runtime": "static"` there is no `entrypoint`, and the module can't have `events`, a `provider`, `config_schema`, actions, import providers, settings panels, markers or `source` items. It may ask only for `ui:custom_code` and `visualizer:extend` (for [presets](#sonara-visualizer-extensions)), and its files come from `assets.base_url`. Its health is always "healthy" unless its files couldn't be downloaded.

## Providers

A `provider` section makes the module a music service. The service appears in Settings → Integrations, in universal link import, and wherever catalog search or recommendations are used.

```json
"provider": {
  "name": "Example Music",
  "capabilities": ["track_search", "playlist_import"],
  "url_patterns": [{ "kind": "playlist", "pattern": "^https://music\\.example\\.com/p/(?P<id>[a-z0-9]+)$" }]
}
```

Patterns are anchored `https` regular expressions with a named `id` group.

Operations are `POST /sonara/v1/provider/<operation>`:

| Operation | Capability | Body | Answer |
|-----------|------------|------|--------|
| `search_tracks` | `track_search` | `{ query, limit }` | `{ tracks: [Track] }` |
| `search_albums` / `search_artists` | `album_search` / `artist_search` | `{ query, limit }` | `{ collections: [Collection] }` |
| `get_track` | `catalog_metadata` | `{ id }` | `{ track: Track }` |
| `get_album` / `get_artist` | `catalog_metadata` | `{ id }` | `{ collection: Collection }` |
| `get_playlist` | `playlist_import` | `{ id }` | `{ collection: Collection }` |
| `get_recommendations` | `recommendations` | `{ seed, limit }` | `{ tracks: [Track] }` |
| `get_preview` | `audio_previews` | `{ id }` | `{ url }` |
| `get_tracklist` | `tracklists` | `{ url?, title, duration_ms?, artist? }` | `{ chapters: [Chapter] }` |
| `get_music_videos` | `music_videos` | `{ track: { title, artists, album, duration_ms, isrc, musicbrainz_recording_id }, limit }` | `{ videos: [Video] }` |
| `get_artist_discography` | `artist_discography` | `{ id, release_types, limit, offset }` | `{ collections: [Collection] }` (release groups or releases, without tracks) |
| `get_release_group` | `release_groups` | `{ id }` | `{ collection: Collection }` (`kind: "release_group"`, with its `editions`) |
| `get_release` | `release_tracklists` | `{ id }` | `{ collection: Collection }` (`kind: "album"`, with its `tracks`) |
| `get_upcoming_releases` | `upcoming_releases` | `{ id, limit }` | `{ collections: [Collection] }` (announced releases, without tracks) |
| `watch_check` | `watch_targets` | `{ type, filters, since, cursor }` | `{ items: [WatchItem], cursor }` |

`get_artist_discography` to `get_upcoming_releases` are for [Sonara Collections](COLLECTIONS.md); see
[Catalogs for collections](#catalogs-for-collections). `watch_check` is for [Sonara Watch](WATCH.md); see
[Sonara Watch](#sonara-watch).

The data shapes:
- A Track is `{ id, title, artists, album?, duration_ms?, isrc?, explicit?, release_year?, url?, artwork_url?, preview_url?, disc_number?, position?, musicbrainz_recording_id? }`.
- A Collection is `{ id, name, kind?, owner?, description?, url?, artwork_url?, tracks?, total?, release_date?, release_type?, secondary_types?, status?, country?, barcode?, release_group_id?, disc_count?, edition_label?, editions? }`.
- URLs must be `https://`.
- A Chapter is `{ title, start_ms | start, end_ms? | end?, artist? }`: times in milliseconds (`*_ms`), seconds or
  `h:mm:ss`. The compilation importer offers "Ask <module>" for a recording and checks every chapter against its length;
  `url` is the recording's link when it came from one (`https://` only).
- A Video is `{ url, title, channel?, duration_ms?, official?, kind? (official \| lyric \| live \| acoustic \| visualizer \| user \| alternate), confidence? (0–1) }`.
- Malformed entries are dropped. A 404 means "not found", and other failures mean "unavailable".

### Music videos

When Sonara looks for a track's videos (automatic matching or "Find videos"), it asks every enabled module with the `music_videos` provider capability, after the videos MusicBrainz lists and Sonara's YouTube search, and up to 10 videos per module.

- A video must be a YouTube, Vimeo or Dailymotion video (`https`): Sonara plays those in the service's own embedded player. Other addresses are dropped. A module can't stream its own video files.
- Sonara scores each video like its own YouTube results (title, artist, channel, version, duration, album) and never above the module's `confidence`. A clearly official video (0.85 or more, an official channel) is confirmed when nothing else is; everything else is suggested and waits for review. Rejected suggestions don't come back.
- A module that fails is skipped. Switching the module's service off in Integrations (or YouTube, Vimeo or Dailymotion) skips its videos.

### Catalogs for collections

A module can tell [Sonara Collections](COLLECTIONS.md) what an artist released, which editions a release has and what is on each, and what is announced. Each operation has its own provider capability, so declare only what your service really knows:

| Capability | Operation | What Sonara wants |
|------------|-----------|-------------------|
| `artist_discography` | `get_artist_discography` | The artist's releases, a page at a time (`limit` up to 500, `offset`); `release_types` narrows them when it isn't empty |
| `release_groups` | `get_release_group` | One release with its `editions` (up to 200, without tracks) |
| `release_tracklists` | `get_release` | One edition with its tracks; give each track `disc_number` and `position` |
| `upcoming_releases` | `get_upcoming_releases` | Releases announced for later |

The fields:
- `kind` is `release_group` (a release across its editions) or `album` (one edition).
- `release_type` is `album`, `single`, `ep`, `broadcast` or `other`, and `secondary_types` are short words such as `live`, `compilation` or `soundtrack` (up to 10).
- `status` is `official`, `promotion`, `bootleg`, `pseudo`, `withdrawn` or `cancelled`.
- `release_date` is `YYYY`, `YYYY-MM` or `YYYY-MM-DD`; a date after today makes a release upcoming.
- An edition can also carry `country`, `barcode`, `disc_count`, `edition_label` (such as "Deluxe Edition") and `release_group_id`.
- A track's `musicbrainz_recording_id` must be a MusicBrainz UUID, and `isrc` a valid ISRC.
- Anything malformed is dropped, as with the other operations.

How Sonara uses the answers:
- It asks MusicBrainz first, then Deezer, then other services that know the artist, such as the module the person followed the artist through. The first that answers fully is used.
- It stores the answers and shows only what is stored, so pages never wait for your module. A failure keeps what was stored before and is tried again later, waiting longer each time.
- Services without real release groups (like most stores) can list every edition as its own album. Sonara groups those with the artist's release of the same base title (words such as "Deluxe Edition" removed, "Live" kept) and, when that isn't enough, by barcode. An edition your module and MusicBrainz both know (the same barcode) becomes one edition.
- Every request counts against the server's catalog budget (Collections settings), shared with the built-in services.
- A catalog answer never means Sonara may download anything. It tells collections what exists. What is acquired, and from where, is decided by the person's acquisition settings and the download sources.
- [Sonara Watch](WATCH.md) checks the same references on its adaptive schedule. An administrator can give a module provider its own daily request limit under the server's total (`watch.provider_requests_per_day`, keyed by the provider id shown on Watch → Provider status: `mod_` followed by a hash).

### Sonara Watch

A module can add its own kinds of **monitoring targets** to Sonara Watch: things people can watch that only your service knows about (a label's store page, a radio show's playlist, a venue's announcements). People create targets of your kinds on Watch → Labels, credits and feeds, fill in the settings you ask for, and see what your module finds in their Discovery Inbox.

It takes three things together, or the manifest is refused: a `watch_targets` list, the `watch:targets` permission, and a `provider` section with the `watch_targets` capability. Static modules can't have them.

```json
"permissions": ["watch:targets"],
"provider": { "name": "Example Label Store", "capabilities": ["watch_targets"] },
"watch_targets": [{
  "key": "label_store",
  "label": "Label store",
  "description": "New releases in a label's store.",
  "fields": { "label": { "type": "string", "title": "Label name", "required": true } },
  "min_interval_minutes": 720
}]
```

| Key | Rules |
|-----|-------|
| `key` | Lower-case letters, digits and `_`, starting with a letter, 2–32 characters; unique in the module. A target's type is `<module id>:<key>`. |
| `label`, `description` | Up to 60 and 300 characters. |
| `fields` | Up to 10 settings, written like `config_schema` (string, integer, number, boolean). Never `secret`: a target's settings belong to a person. |
| `min_interval_minutes` | How often one target may be checked at most: 60 to 10,080 minutes, 360 by default. |

Up to 10 kinds per module. A kind is offered while the module is enabled and an administrator granted `watch:targets`.

**The check.** Sonara calls `POST /sonara/v1/provider/watch_check` with `{ "type": "<key>", "filters": { …the target's settings… }, "since": "<ISO 8601 time of the previous check, or null>", "cursor": "<your cursor from last time, or null>" }` and expects `{ "items": [WatchItem], "cursor": "…" }`.
- **It never says who watches.** Everyone who watches the same kind with the same settings shares one target reference and one check, so your module sees each set of settings once.
- **Within Watch's budget.** Each check is one request against your provider's daily limit and the server's catalog total. When either is spent, the check waits for the next run.
- **Your cursor** (up to 500 characters) comes back with the next check, so you can answer only what's new.

A WatchItem is `{ id, kind, title, artist?, release_title?, release_date?, published_at?, musicbrainz_artist_id?, musicbrainz_release_group_id?, isrc?, url?, confidence? }`:
- `kind` is `release`, `recording`, `video`, `announcement` or `event`; `id` (up to 200 characters) and `title` are required. The same `id` is never recorded twice for a target reference.
- `release_date` is `YYYY`, `YYYY-MM` or `YYYY-MM-DD`; `published_at` an ISO 8601 date or time; MusicBrainz ids must be UUIDs and `isrc` a valid ISRC; `confidence` is 0–1. Malformed values are dropped, items without a kind, id or title are skipped, and at most 25 items are kept per check.
- Text is kept as plain text: markup is removed, lengths are capped, and anything that looks like an address is removed from titles and names. `url`, when given, must be `https`; Sonara checks it, then neither keeps nor shows it, and never fetches or follows it. Nothing in an item is run.

**What Sonara makes of it.** Everything a module says is recorded as *unconfirmed*:
- a `release` names a release in the catalog only when `musicbrainz_release_group_id` is one the catalog already has (a search match in the Inbox);
- a `recording` becomes an external recording, offered like a search result (it can go on the wishlist or a playlist);
- everything else is an announcement.

Each person gets the items their target's filters keep, without what their content restrictions hide, as Discovery Inbox items and `watch.discovery_matched` events.

The other Watch provider capabilities (`catalog_changes`, `release_availability`, `regional_availability`, `event_notifications`, `label_releases`, `catalog_search`) can be declared and show on Provider status, but no module operation uses them yet: Sonara's own MusicBrainz, Deezer and ListenBrainz support does that work.

## Recognition

With the `recognition_provider` capability, Sonara asks the module about tracks it can't identify itself, after its own fingerprint database and AcoustID and before the paid services. The request is `POST /sonara/v1/recognition/identify` with:

```json
{ "source": "library", "duration_s": 213.4, "fingerprint": "<base64 of little-endian uint32 Chromaprint values>", "checksum": "<sha256 hex>" }
```

**Audio.** Only a module an administrator granted `recognition:audio` also receives `"audio": { "format": "mp3", "data": "<base64>", "duration_s": 15.0 }`: a mono MP3 clip from about a third into the track. Such modules are also asked about microphone recordings ("Identify a song"), with `"source": "microphone"`, the recording as `audio` (up to 20 seconds), and `null` fingerprint, checksum and duration. The SDKs decode it: `request.audio()` in Python, `audioClip(request)` in TypeScript. Explain in your README where the audio goes.

It answers `{ "candidates": [{ "score": 0.93, "recording_id": "<MusicBrainz uuid>"?, "title"?, "artist"?, "album"?, "duration_s"?, "isrc"?, "link"? }] }`. A candidate needs a recording id, or a title and an artist. `isrc` helps Sonara find the song in the library; `link` (`https` only) is shown as the service's page for the song. A module that fails or takes longer than 20 seconds (10 without audio) is skipped for that request.

## Real-time events

Besides hooks, a module can listen live: its service key opens `GET /api/v1/ws` (WebSocket) or `GET /api/v1/events` (server-sent events) exactly like other API clients (see [DEVELOPERS.md](DEVELOPERS.md#real-time-events)). It gets the channels its grants cover:

| Channel | Needs | What arrives |
|---------|-------|--------------|
| `library` | `library:read` | Library events (`library.track_added`, `library.track_removed`), like everyone who sees the library |
| `download` | `downloads:read` | Events about the downloads the module requested |
| `playback` | `playback:read` | Playback events of people who share their activity with modules, each a copy with the person's `user_id` in `payload` |
| `playlist` | `playlists:read` | Playlist events of people who share their activity with modules, with `user_id` |

The `collection` channel (Sonara Collections' progress, changes, review and monitoring updates) and the `quality` channel (Sonara Quality's job progress, status, candidate, review and backup updates) need the `collections.use` and `quality.use` permissions, which no module grant gives, so a module follows them through the `collection.*` and `quality.*` hooks above. The `watch` channel carries hints to people about their own Watch data only, so a module's account never receives anything on it; follow Watch through the `watch.*` hooks. The `migration` channel opens only for signed-in sessions, never for API keys, so modules follow Sonara Migration through the `migration.*` hooks. The `vault` channel (Sonara Vault's job, point, alert, restore and recycle bin hints) is the same: signed-in sessions with `vault.use` only, so modules follow Sonara Vault through the `vault.*` hooks. The `timemachine` channel (Sonara Time Machine's job, coverage, soundtrack, era and memory hints) opens only for the signed-in person it's about, never for API keys, so modules follow Time Machine through the `timemachine.*` hooks. The `blend` channel (Sonara Blend's playlist, vote, job and membership hints) opens only for signed-in people in that Blend, never for API keys, so modules follow Sonara Blend through the `blend.*` hooks. The `insights` channel (newer numbers, finished reports and files, Insights' jobs) opens only for the signed-in person it's about, never for API keys, so modules follow Insights through the `insights.*` hooks. The `visualizer` channel (hints that a person's settings, presets or pictures changed) opens for the person's signed-in pages and for keys with `visualizer:read`, never with copies for modules, so a module follows the Visualizer through the `visualizer.*` hooks. What moves with the music comes over `/ws/visualizer`: a module's key with `visualizer:read` opens it as a `reader` and names the person with `user_id`, only somebody who shares their listening with modules (see [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md)).

Hooks stay the reliable way to receive events (they are stored and retried); the event stream keeps the last 200 events per account for a day, for resuming with `since`. The SDKs have clients for both (`socket_events()` and `events()` in Python, `socketEvents()` from `sonara-sdk/socket` and `events()` in TypeScript).

## Handing things to Sonara

**Library scans** (`library:scan`): `POST /api/v1/library/scan { root_id?, kind? }` starts a scan of all or one library folder; `GET /api/v1/library/scans` follows it. A module can't add, change or browse library folders.

**Files for the Inbox** (`inbox:upload`): `POST /api/v1/inbox/uploads` (multipart: `file`, optional `batch`, optional `complete`).
- The file must be an audio type the Inbox imports, up to 2 GB.
- It is stored under `<inbox>/<batch>/` without replacing anything. Files of one album should share a `batch` (a folder name); the default is `upload-<module id>`.
- When the Inbox waits for a marker file, `complete=true` (the default) marks the batch complete; send `complete=false` for all but the last file of an album.
- The Inbox then processes it like any file put in its folder: it identifies it, looks for duplicates, and sorts it into the library or quarantines it. Only authorized sources may be used to get files, as for Sonara itself.
- `409` while the Inbox is switched off.

**Audio analysis results** (`analysis:write`): `PUT /api/v1/tracks/{id}/analysis/module` with any of `bpm`, `key` (`A`–`G` with `#` or `b`), `mode` (`major`, `minor`), `energy`, `danceability`, `valence`, `acousticness`, `instrumentalness`, `speechiness`, `confidence` (0–1 each), `loudness_lufs`, `labels` (up to 20, such as genres from a classifier) and `extra` (up to 20 named values). `DELETE` the same path removes it.
- Each module has its own result per track, stored with the module's id and version; storing again replaces only that module's result.
- **Conflicts:** Sonara's own analysis is never changed by a module and stays what Sonara uses (smart playlists, mixes, transitions). People see a module's values beside Sonara's, labelled with the module, and where both have a value that differs noticeably (tempo by more than 2 BPM, key or mode, energy or danceability by more than 0.15, loudness by more than 1.5 LU) the difference is shown instead of being resolved silently.
- `GET /api/v1/tracks/{id}/analysis/modules` lists every module's results.

## Automation (Sonara Flow)

Sonara Flow is Sonara's workflow engine (see [FLOW.md](FLOW.md)). A module can add its own steps to it: **triggers** that start workflows with the module's events, and **actions** that workflows call. They appear in the workflow editor next to Sonara's own nodes, grouped under the module's name, while the module is enabled and holds the permission.

| Manifest | Permission | Node type in workflows |
|----------|------------|------------------------|
| `automation.triggers` | `automation:triggers` | `trigger.module.<module id>.<trigger id>` |
| `automation.actions` | `automation:actions` | `module.<module id>.<action id>` |

```json
{
  "permissions": ["automation:triggers", "automation:actions"],
  "automation": {
    "triggers": [
      { "id": "new_episode", "label": "New episode", "description": "A show you follow published an episode.",
        "produces": [{ "path": "title", "type": "text", "label": "Title" }, { "path": "show", "type": "text", "label": "Show" }] }
    ],
    "actions": [
      { "id": "tag", "label": "Tag the episode", "description": "Adds a tag at the podcast service.",
        "fields": [
          { "key": "tag", "label": "Tag", "type": "text", "required": true },
          { "key": "token", "label": "Personal token", "type": "text", "secret": true }
        ],
        "produces": [{ "path": "tagged", "type": "boolean", "label": "Tagged" }],
        "idempotent": true, "dry_run": true, "timeout_ms": 5000 },
      { "id": "purge", "label": "Delete old downloads", "destructive": true, "permission": "library.manage",
        "scopes": ["system"],
        "fields": [{ "key": "confirm_permanent", "label": "Delete them for good", "type": "boolean", "default": false }] }
    ]
  }
}
```

**The rules** (the server and the SDKs check them):
- Trigger and action ids are 1–40 lower-case letters, digits, `_` or `-`, **without dots** (node types put them after the module's id). Up to 20 triggers and 30 actions.
- `label` (up to 80 characters) and `description` (up to 500) are what people see in the editor.
- `produces` lists the values for autocomplete: an action's outputs (`{{nodes.<node id>.tagged}}` in later steps) or a trigger's payload values (`{{trigger.title}}`). `path` is a name or a dotted path (`episode.title`), `type` one of `text`, `number`, `boolean`, `date`, `duration`, `bytes`, `list`, `object`.
- `fields` (up to 30 per action) are the action's settings, in the shape of Flow's own node fields: `key` (lower-case letters, digits and `_`; `retry` is reserved), `label`, `type`, and optionally `required`, `expressions` (default true: the value may hold `{{ expressions }}`), `help`, `default`, `options` (`[{ value, label }]`, required for `select` and `multiselect`), `min`, `max`, `placeholder`, `secret` and `show_if` (`{ field, equals }`, another field of the same action). Types are a safe subset: `text`, `textarea`, `number`, `boolean`, `select`, `multiselect`, `duration` (seconds), `datetime`, `template`, `track`, `album`, `artist`, `playlist`, `genre`, `mood` (pickers: the value is an id), `key_value` and `list`. Only `text` fields can be `secret`: they are stored encrypted, never shown again and never exported.
- `permission` (optional) is a Sonara permission the workflow's owner must hold for the step to run (`library.view`, `library.manage`, `playlists.create`…, the same list as for interface items). `scopes` limits where the action can be used (`personal`, `shared`, `system`; default all three).
- `destructive: true` marks actions that change things for good. Give their "for good" choices a boolean field named `confirm…` (or containing `permanent` or `delete`): when someone imports a workflow file or uses a template, Sonara turns those off, so nothing is deleted until the new owner turns it on.
- `idempotent: true` says calling the action again for the same step is safe (Sonara may retry it, and runs it again after a restart; otherwise an interrupted call fails the step).
- `dry_run: true` says the action handles test runs (below). `timeout_ms`: 1000–60 000, default 10 000.
- **Conditions** are actions too: an action whose output holds a boolean (`{ "matched": true }`), followed by an If node (`{{nodes.check.matched}}`). That keeps one interface for everything.
- Static modules can't have `automation`.

### Actions: Sonara calls the module

When a workflow reaches an action step, Sonara calls the module, signed like every request (see [Requests from Sonara](#requests-from-sonara)):

```
POST /sonara/v1/automation/actions/tag
X-Sonara-User: <the workflow's owner>       # absent for system workflows

{ "action": "tag",
  "config": { "tag": "news", "token": "…" },
  "context": { "execution_id": "…", "workflow_id": "…", "node_id": "n3", "step_id": "…", "attempt": 1,
               "test": false, "dry_run": false, "scope": "personal", "user_id": "…" } }
```

- `config` holds the step's settings with expressions already rendered and secrets decrypted.
- `context.user_id` is the workflow's owner (`null` for system workflows, which act as the system). Sonara has already checked that the owner may use the step (`permission`, and that the owner still has `flow.use`).
- `step_id` and `attempt` identify the call: use them to recognize a retry of the same step.

**The answer** is a JSON object of at most 256 KB, within the action's `timeout_ms`:
- `{ "outputs": { "tagged": true } }`: the step succeeded; `outputs` is its output (`{{nodes.<node id>.tagged}}`). Secrets are removed from stored outputs.
- `{ "error": { "code": "quota", "message": "Out of quota for today.", "retry": false } }`: the step failed with that code (a short lower-case code). With `"retry": true` the node's retry policy applies.
- Timeouts, unreachable modules, HTTP 429 and 5xx answers are retried by the node's retry policy (`module_timeout`, `module_unreachable`, `module_error`). Other HTTP errors, answers that aren't JSON objects, or are too large, fail the step (`module_error`, `module_bad_response`). A module that fails five calls in a row is paused for a minute (`module_paused`), like for any call.
- When the workflow has connected the step's **Failed** output, the failure continues there with `{ error: { code, message } }`.

**Test runs.** People test workflows with simulated actions. An action that declares `dry_run: true` is called with `"dry_run": true` (and `"test": true`) in the context: **it must not change anything** and should answer what it would do, `{ "outputs": {…}, "would": "Tag “Episode 12” as news" }`. An action that doesn't declare it is skipped in test runs (its step shows as skipped). Only declare it when your code really checks the flag.

### Triggers: the module starts workflows

A module granted `automation:triggers` fires one of its triggers with its service key (the scope `automation:events` is added to its key for this):

```
POST /api/v1/modules/self/automation/events
Authorization: Bearer snr_…

{ "trigger": "new_episode", "payload": { "title": "Episode 12", "show": "Night Shift" },
  "user_id": null, "execution_id": null }
```

→ `202 { "accepted": true, "event_id": "…" | null, "listening": true | false, "trigger": "trigger.module.<module id>.new_episode" }`

- `trigger` must be one of the module's declared triggers (`422` otherwise).
- `payload` is a JSON object of at most 64 KB (`413`). Workflows read it as `trigger.<key>`. `user_id` and `event` are set by Sonara and can't be in it.
- Without `user_id` it's a **system** event: system workflows receive it, and personal ones whose owner may see the library.
- With `user_id` it's an event **about that person**: only that person's workflows (and system workflows) receive it, and only if the person shares their activity with modules (Settings → Privacy, `PUT /api/v1/me/module-sharing`); otherwise `403` with `details.reason: "not_shared"`.
- `execution_id`: when the event is the result of one of your action calls, pass that call's `context.execution_id`. Sonara then treats the event as caused by that run, so its loop protection applies (events caused by workflows only start workflows that allow it, up to a depth limit).
- `listening` is false (and `event_id` null) when no enabled workflow uses the trigger: nothing is stored.
- At most 120 events a minute per module (`429` beyond).

### What administrators see

The two permissions are reviewed like the others when the module is registered or updated (`POST /api/v1/modules/validate` also lists the triggers and actions under `automation`, and warns about destructive actions). Disabling the module, or denying a permission, makes its nodes unavailable at once: the editor shows them as unavailable with the reason, workflows using them can't be published or turned on, and running steps fail. Nothing else changes in the workflows; enabling the module again brings the nodes back.

The SDKs implement both sides: `@module.automation_action(...)` / `module.automationAction(...)` declare and handle actions, `module.fire(...)` fires triggers, and the test harnesses call actions as Sonara does (see [SDK.md](SDK.md)).

## Storage adapters

A module can be a place where Sonara keeps media. Sonara's own storage covers the server's disks, SMB and NFS shares mounted into its container, and S3-compatible services (see [STORAGE.md](STORAGE.md)). A storage adapter adds anything else: WebDAV, SFTP and Azure Blob Storage are official modules built this way ([Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules)). Once an administrator grants `storage:adapter`, the adapter appears in **Settings → Storage** as a provider kind, and its locations work like any other: libraries, backups, archives, replicas, routing rules, migrations, caching and health checks. Sonara needs no changes for a new adapter.

```json
{
  "capabilities": ["storage_integration"],
  "permissions": ["storage:adapter"],
  "storage": {
    "providers": [
      { "key": "webdav", "name": "WebDAV", "description": "A folder on a WebDAV server.",
        "config_schema": {
          "base_url": { "type": "string", "title": "Folder address", "required": true },
          "username": { "type": "string", "title": "User name" },
          "password": { "type": "string", "title": "Password", "secret": true }
        },
        "capabilities": ["list", "head", "read", "range_read", "write", "delete", "server_side_copy", "usage"],
        "max_object_mb": 0 }
    ]
  }
}
```

**The manifest** (the server and the SDKs check it):
- Up to 10 providers. `key` is 2–32 lower-case letters, digits and `_`, starting with a letter; in Sonara the provider kind is `module` and its flavor `<module id>:<key>`. `name` is up to 80 characters, `description` up to 300.
- `config_schema` is the storage location's settings form, in the same format as the module's own `config_schema`. Fields with `"secret": true` are credentials: Sonara stores them encrypted (as the location's credential, so they can be rotated), never shows them again, and leaves them out of every export.
- `capabilities` says honestly what the adapter can do: `list`, `head` and `read` (all required), `range_read` (efficient byte ranges), `write`, `delete`, `server_side_copy` (the storage service copies without the bytes passing through Sonara; otherwise Sonara copies by reading and writing) and `usage`. Sonara checks a capability before using it.
- `max_object_mb` refuses larger uploads; `0` means no limit.
- Static modules can't have `storage`.
- `<module id>:<key>` must fit in 64 characters (Sonara stores it as the provider's flavor).
- While providers use a module's adapters, the module can't be removed (`DELETE /modules/{id}` answers `409` with the providers); disabling or pausing it makes their locations unavailable, never their files missing.

**The calls.** Every call is signed like any other request (see [Requests from Sonara](#requests-from-sonara)) and carries the location's settings as `config`, secrets included, so one module serves any number of locations. Keys are full object keys under the adapter's root, with the location's prefix already part of them; they're relative POSIX paths without `.`, `..` or empty segments, at most 1024 bytes. Timestamps are ISO 8601 in UTC.

| Call | Body | Answer |
|------|------|--------|
| `POST /sonara/v1/storage/<key>/test` | `{ config, prefix }` | `{ ok, detail, capabilities }`: `capabilities` is what the test checked, `{ "usage": false, … }`. A failed test answers 200 with `ok: false` and a `detail` for the administrator. |
| `POST /sonara/v1/storage/<key>/list` | `{ config, prefix, cursor, limit }` | `{ objects: [Object], cursor }`: every object whose key starts with `prefix`, at any depth, at most `limit` (1000 at most); `cursor` is opaque, `null` at the end. |
| `POST /sonara/v1/storage/<key>/head` | `{ config, key }` | An Object, or `404 { "error": "not_found" }` |
| `POST /sonara/v1/storage/<key>/read` | `{ config, key, start, end }` | The bytes, streamed: `200` for the whole object, `206` with `Content-Range` for a range (`end` inclusive, `null` for the rest), `416` past the end; `Content-Length` always. |
| `PUT /sonara/v1/storage/<key>/objects` | The object's bytes | An Object. See below. |
| `POST /sonara/v1/storage/<key>/copy` | `{ config, source_key, dest_key }` | The new Object |
| `POST /sonara/v1/storage/<key>/delete` | `{ config, key }` | `{}` (deleting what's already gone is fine) |
| `POST /sonara/v1/storage/<key>/usage` | `{ config }` | `{ used_bytes, object_count }` (`object_count` may be `null`), when `usage` is declared |

An Object is `{ key, size, etag, last_modified, version }`, optionally with `storage_class`, `archived` (it must be restored before it can be read) and `content_type`. `etag` is opaque: Sonara never treats it as a checksum, but a change means the object changed.

**Uploads.** The body of `PUT …/objects` is the object itself, with no size limit beyond `max_object_mb`. Its description travels in a header, and the signature covers that header instead of the body:

```
PUT /sonara/v1/storage/webdav/objects
X-Sonara-Storage-Request: <base64url of JSON { config, key, size, sha256 }>     # sha256 in lower-case hex
X-Sonara-Signature: sha256=<hex HMAC-SHA256(secret, "<timestamp>.PUT.<path>.<X-Sonara-Storage-Request value>")>
Content-Length: <size>
```

The module must check that the body has exactly `size` bytes and that its SHA-256 matches, and answer `400` (`size_mismatch`, `checksum_mismatch`) **without keeping anything** when it doesn't. The SDKs do this before your code sees the upload.

**Errors** are `{ "error": code, "message": text }` with these statuses. The message is shown to administrators: it must never contain a credential.

| Code | Status | Meaning |
|------|--------|---------|
| `not_found` | 404 | The object doesn't exist. Use it only for objects: Sonara marks a file missing only after `head` says `not_found`. |
| `access_denied` | 403 | The credentials or permissions don't allow it. |
| `unavailable` | 503 | The service can't be reached, or failed for now. Sonara retries with backoff, and opens a circuit breaker after repeated failures. **A missing root folder or container is `unavailable`, never an empty listing.** |
| `invalid_request`, `invalid_key`, `size_mismatch`, `checksum_mismatch` | 400 | |
| `archived` | 409 | The object must be restored first. |
| `precondition_failed` | 412 | The service refused the change. |
| `too_large` | 413 | Larger than `max_object_mb`. |
| `not_supported` | 501 | The adapter can't do that. |
| `quota_exceeded` | 507 | No space left. |
| `bad_signature` | 401 | The request isn't signed by Sonara. |

**What Sonara does around the calls:**
- JSON answers are at most 1 MB and arrive within the provider's read timeout (30 seconds by default).
- Module locations never hand out direct links: Sonara always streams their media through itself, with range requests for seeking.
- The calls go through the same machinery as Sonara's own adapters: usage counters, rate and concurrency limits, health checks and the circuit breaker.
- A paused or disabled module makes its locations **unavailable**. It never makes their files missing, and cached copies keep playing.
- Removing a module that has storage locations is refused while locations use it.

**With the SDKs** you write the storage part only; signatures, ranges, upload verification, error mapping and streaming are done for you:

```python
from sonara_sdk import ListPage, Module, ObjectNotFound, StorageObject

module = Module("community.example.store")


class Store:
    def list(self, config, prefix, cursor, limit): ...       # -> ListPage(objects, next_cursor)
    def head(self, config, key): ...                         # -> StorageObject, or raise ObjectNotFound
    def read(self, config, key, start, end): ...             # yield the bytes start..end (end inclusive)
    def write(self, config, key, stream, size, sha256): ...  # stream: the verified upload
    def delete(self, config, key): ...


module.storage_provider("store", Store(), name="Store", config_schema={...},
                        capabilities=["list", "head", "read", "range_read", "write", "delete"])
MANIFEST["storage"] = module.storage_manifest()
```

In TypeScript, `module.storageProvider(key, spec, provider)` takes the same functions. The test harnesses call adapters as Sonara does (`harness.storage("store")`), and `MemoryStorage` is an in-memory adapter to test against. See [SDK.md](SDK.md) and the SDK READMEs.

## Migration adapters

A module can add source types to [Sonara Migration](MIGRATION.md): an app, service or server Sonara doesn't read
itself. Its sources appear in the Migration center's wizard like the built-in ones, with the connection form your
manifest describes, and go through the same capability report, preview, approval, matching, review queue, rollback
and synchronization. Sonara needs no change for a new adapter. Data only ever flows one way, into Sonara.

```json
{
  "capabilities": ["migration_integration"],
  "permissions": ["migration:adapter"],
  "migration_adapters": [
    { "key": "musicapp", "name": "Example Music App", "description": "Playlists and likes from Example Music App.",
      "scope": "personal",
      "config_schema": {
        "username": { "type": "string", "title": "User name", "required": true },
        "token": { "type": "string", "title": "Access token", "secret": true }
      },
      "categories": {
        "playlists": { "support": "full" },
        "favorites": { "support": "partial", "reason": "Albums only, no dates.", "incremental": true },
        "history": { "support": "unsupported", "reason": "The app keeps no listening history." }
      },
      "supported_versions": "Example Music App 3 and later",
      "limitations": ["Private playlists need the access token."] }
  ]
}
```

**The manifest** (the server checks it):
- `migration_adapters`, the `migration:adapter` permission and the `migration_integration` capability go together;
  static modules can't have them. Up to 10 adapters.
- `key`: 2–32 lower-case letters, digits and `_`, starting with a letter, unique in the module. The source type is
  `module:<module id>:<key>`, at most 160 characters. `name` up to 80 characters, `description` up to 300,
  `supported_versions` up to 200.
- `scope`: `personal` (people with `migration.use` connect it for themselves) or `server` (the default; only
  administrators with `migration.manage`).
- `config_schema`: the connection form, in the format of the module's own `config_schema` (string, integer, number,
  boolean). Fields with `"secret": true` are kept encrypted with the source's credential and sent only in migration
  calls; they're never logged, shown again or exported.
- `categories`: at least one, keyed by Sonara Migration's categories (`users`, `media`, `storage`, `library`,
  `metadata`, `artwork`, `tags`, `playlists`, `smart_playlists`, `favorites`, `ratings`, `follows`, `play_counts`,
  `history`, `wishlist`, `collections`, `monitoring`, `quality_profiles`, `music_videos`), each
  `{ support: full | partial | unsupported, reason, incremental }`. A partial or unsupported category needs a `reason`
  people can read. `automation`, `lyrics`, `preferences` and `settings` come only from Sonara bundles: declare them
  `unsupported`.
- `limitations`: up to 20 sentences of at most 300 characters, shown in the wizard.

A module's source types are offered while the module is enabled and an administrator granted `migration:adapter`.

**The calls.** Sonara calls `POST /sonara/v1/migration/<key>/<operation>`, signed like every request (see [Requests
from Sonara](#requests-from-sonara)). `config` holds the source's settings, the secret fields included, so one module
serves any number of sources. Answers are JSON of at most 1 MB within 30 seconds.

| Operation | Body | Answer |
|-----------|------|--------|
| `test` | `{ config }` | `{ ok, detail, version, installation_id, account_ref }`: a failed test answers `ok: false` with a `detail` for the person |
| `capabilities` | `{ config }` | `{ version, categories: { <category>: { level, reason, incremental } }, areas, notes }`. `level` is `full`, `partial`, `unsupported`, `needs_permission`, `needs_export`, `needs_setup` or `unknown`; a category can't be reported above what the manifest declares. `areas` describe `libraries`, `users`, `media_files`, `playlists`, `favorites`, `history`, `ratings`, `collections`, `monitoring`, `incremental`, `export_limits` and `required_permissions` |
| `users` | `{ config }` | `{ users: [{ id, name, display_name, is_admin }] }`: the source's accounts, for a server source's user mappings |
| `records` | `{ config, category, cursor, source_user_id, limit }` | `{ records: [{ type, … }], cursor, total }`: at most `limit` (500) records of one category, for one source account when `source_user_id` is set; `cursor` comes back with the next call, and `null` ends the category |

**Records.** Each record has a `type` and that type's fields (the full lists are in the module protocol,
[`docs/module-protocol-v1.json`](https://github.com/Open-Sonara/Sonara/blob/main/docs/module-protocol-v1.json)):

| Category | Record `type` |
|----------|---------------|
| `users` | `user` (`source_user_id`, `name`, `display_name`, `email`, `is_admin`, `created_at`) |
| `media`, `storage`, `library`, `metadata`, `artwork`, `wishlist`, `music_videos` | `track` (`source_id`, `title`, `artists`, `album`, `album_artist`, track and disc number, `duration_ms`, `year`, `isrc`, MusicBrainz ids, `provider_ids`, `path`, `size_bytes`, `checksum`, `genres`, `explicit`, `added_at`, `extra`) |
| `tags` | `tag` (`source_id`, `name`, `tracks`) |
| `playlists` | `playlist` (`source_id`, `name`, `source_user_id`, `description`, `items`, `folder_path`, `visibility`, `collaborative`, `smart`, dates, `artwork_url`, `owner_name`, `extra`) |
| `smart_playlists` | `smart_playlist` (`source_id`, `name`, `source_user_id`, `format`, `rules`, `rules_text`, `items`, `created_at`) |
| `favorites` | `favorite` (`source_id`, `kind`, `source_user_id`, `track`, `name`, `artist`, `musicbrainz_id`, `created_at`) |
| `ratings` | `rating` (`source_id`, `value`, `scale_max`, `scale_min`, `kind`, `source_user_id`, `track`, `name`, `created_at`) |
| `follows` | `follow` (`source_id`, `name`, `source_user_id`, `musicbrainz_artist_id`, `provider_ids`, `followed_at`) |
| `play_counts` | `aggregate` (`source_key`, `track`, `as_of`, `source_user_id`, `play_count`, `skip_count`, first and last played, `last_skipped_at`, `listened_ms`) |
| `history` | `listen` (`source_event_id`, `started_at`, `track`, `source_user_id`, `time_precision`, `played_ms`, `duration_ms`, `skipped`, `counted`, `device_label`) |
| `collections`, `monitoring` | `monitor` (`source_id`, `kind`, `name`, `source_user_id`, `musicbrainz_id`, `provider_ids`, `monitored`, `profile_source_id`, `options`) |
| `quality_profiles` | `quality_profile` (`source_id`, `name`, `raw`, `upgrade_allowed`) |

Libraries a source has are `library` records (`source_id`, `name`, `kind`, `paths`, `item_count`). Sonara validates
every record: text is cleaned, unknown fields are dropped, and a record that doesn't fit is one item failure in the
report, not a failed job. Give stable `source_id`s: they're how later runs and synchronizations recognize what was
imported, and how decisions in the review queue stick. A listen without how long it played should leave `played_ms`
out rather than guess.

**Privacy.** Listening history and personal data are read only for the person who owns the source (or the people an
administrator mapped on a server source), and nothing is written back to the source.

## Sonara Blend extensions

A module with the permission `blend:extend` and a `blend_extensions` list in its manifest adds to [Sonara
Blend](BLEND.md#extensions-from-modules): scores, ways to rank and leave out tracks, voting, statistics cards, challenge
questions, covers and taste profiles. Sonara asks it from background jobs only, never while someone waits for a page. A
Blend uses an extension only when someone who may change its settings chooses it (at most 10 per Blend, and one each of
`compatibility`, `strategy`, `voting` and `artwork`). A `taste_profile` is different: each person turns it on for
themselves on their My taste page, and no Blend chooses it. Static modules can't have extensions. Servers before 1.14.0
refuse the manifest key, so set `minimum_sonara_version` to `1.14.0`.

```json
"permissions": ["blend:extend"],
"blend_extensions": [
  { "key": "vibe_score", "kind": "compatibility", "label": "Vibe score",
    "description": "Scores how close the participants' tastes are.",
    "fields": { "strict": { "type": "boolean", "title": "Strict", "default": false } },
    "timeout_ms": 5000 }
]
```

| Field | Rules |
|-------|-------|
| `key` | `^[a-z][a-z0-9_]{1,31}$`, once per manifest. A manifest has at most 16 extensions. |
| `kind` | `compatibility`, `strategy`, `rule`, `voting`, `statistics`, `challenge`, `artwork` or `taste_profile`. |
| `label`, `description` | Up to 60 and 300 characters. |
| `fields` | The form a Blend's owner or administrator fills in: up to 10, like `config_schema` (string, integer, number, boolean), never `secret`, because they're kept with the Blend's settings. Only people who may change the Blend's settings see them. A `taste_profile` has none: a person's settings belong in the module's own settings panel. |
| `timeout_ms` | 500 to 10,000 (5,000 unless it says otherwise). |

**Calls.** `POST /sonara/v1/blend/<key>/<operation>`, signed like every [request from Sonara](#requests-from-sonara).
The body is `{ "version": 1, "kind": "…", "blend": { "type": "…", "mode": "…" }, "config": { … }, … }` with what the
kind needs:

| Kind | Operation | Sonara sends | The module answers |
|------|-----------|--------------|--------------------|
| `compatibility` | `score` | `participants` | `overall`, `categories` (`artists`, `tracks`, `genres`, `subgenres`, `eras`, `sound`, `languages`, `habits`, `recordings`, `discovery`) and `pairs` (`members`, `overall`, `categories`): 0 to 100, or `null` for "not enough to say" |
| `strategy` | `rank` | `participants`, `recordings` (the candidates), `length` | `scores`: recording ref → 0 to 1; a recording left out counts as 0 |
| `rule` | `filter` | `recordings`, `length` | `exclude`: the recording refs to leave out |
| `voting` | `decide` | `recordings` (`ref` and `counts` of `like`, `love`, `dislike`, `skip`, `more`, `less`, `veto`, `approve`, `reject`; the latest 500), `voters` (how many) | `keep`: recording ref → `true` or `false`; recordings left out follow the Blend's own rule |
| `statistics` | `cards` | `participants` | `cards` (up to 12): `label`, `value`, `detail`, `member` (a ref, or `null` for nobody in particular) |
| `challenge` | `questions` | `participants`, `recordings`, `count` | `questions` (up to 20): `prompt`, `options` (2 to 6, each a `text`, a `member` ref or a `recording` ref), `correct`, `explanation` |
| `artwork` | `draw` | `participants`, `size` (1000), `colors` | `png`: base64 of a square PNG of 256 to 2,048 pixels (the answer at most 1 MB) |
| `taste_profile` | `profile` | only `version` and `kind`, with `X-Sonara-User` naming the person | `artists`, `genres`, `decades`, `languages`, `moods`: items with `id`, `musicbrainz_id` or `name`, and a `weight` |

**What a module gets.** Only participants who turned **Modules** on in that Blend, and only what their other switches
allow: a compatibility extension also needs their **Musical compatibility** switch, statistics **Listening statistics**,
challenges **Listening statistics** and **Your name beside tracks**, and nobody anonymous is in a challenge. Guests are
never sent. A participant is a reference (`m1`) with `confidence` and the parts of their taste the kind needs
(`artists`, `albums`, `genres`, `subgenres`, `decades`, `languages`, `moods`, `keys`, `version_types`, `recordings`,
`sound`, `habits`), as proportions, at most the top 100 artists, 50 albums, 30 genres, 50 subgenres, 15 decades, 15
languages, 30 moods, 24 keys, 20 version types and 200 recordings. A recording is `ref`, `artist`, `genres`, `decade`,
`language`, `version_type`, `in_library`, `sound` and `weights`, at most 500 per call. References (`m1` people, `r1`
recordings, `a1` artists, `b1` albums) mean something in that one call only: don't keep them. A module never gets names,
accounts, roles, titles, numbers of plays, the Blend's name or id, or how many people are in it. A call that would have
nobody to speak about isn't made.

**Answers** are JSON objects of at most 300 KB (1 MB for `artwork`), read strictly. Text is kept as plain text, and
references are resolved only against what people may see. No answer within `timeout_ms`, an error, a module that was
turned off or an answer that doesn't fit: nothing of it is used, Sonara uses its own way and the Blend shows
`module_failed:<key>`. What Sonara keeps of an answer (statistics cards, questions) counts only while the people it was
about still allow what they allowed then; cards about a person are also in that person's data export. Sonara draws a
cover again from its pixels and keeps nothing else of the file.

**When Sonara asks.** `compatibility` when the participants' tastes are compared; `strategy` and `rule` while a playlist
is made; `voting` once per playlist, with the votes of people who allow extensions (everyone else's votes go through the
Blend's own rule, and a track stays only when both keep it; vetoes and tracks added by hand follow the Blend's rule
only); `statistics` once a day; `challenge` when someone makes a challenge with questions from extensions (up to half of
a quiz's questions, or all of a "Questions from extensions" challenge); `artwork` with each new playlist, when the
Blend's cover is a drawn layout; `taste_profile` when that person's taste is worked out again. Questions show the
module's name.

**Cover designs.** The [registry](#the-sonara-registry) template kind `blend_artwork` carries a Blend cover design: data
only, no pictures, addresses or code; unknown fields are refused.

```json
{
  "format": "sonara.blend_artwork", "version": 1, "name": "Record shelf", "description": "",
  "design": {
    "layout": { "kind": "row", "tiles": 6, "gap": 14, "margin": 50, "radius": 6 },
    "sources": ["covers", "artists"],
    "gradient": { "source": "covers", "colors": ["#1c1917", "#44403c"], "angle": 180, "shade": 70 },
    "text": { "show": true, "position": "top", "align": "left", "size": "medium", "color": "#ffffff" }
  }
}
```

`layout.kind` is `grid`, `row`, `circles` or `plain`, with 1 to 16 tiles on a 1000 × 1000 picture. `sources` fill the
tiles, the first that has something: `covers`, `artists` or `initials`. `gradient.source` is `covers`, `genre`,
`participants` or `fixed` (its `colors`). Applying one from the templates page needs `blend.use` and keeps it among the
person's designs (up to 50). The official designs (Record shelf, Round table, Gig poster) are maintained in
[Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates).

The SDKs have helpers for writing and testing extensions: see [SDK.md](SDK.md#sonara-blend-extensions).

## Sonara Insights extensions

A module with the permission `insights:extend` and an `insights_extensions` list in its manifest adds to [Sonara
Insights](INSIGHTS.md): numbers per day, labels that sort the library's tracks, parts of dashboards and reports, what a
storage provider charged, and file formats. Everything from a module is marked with the module's name. Sonara asks it
from background jobs only and keeps the answers, so a page never waits for a module. Static modules can't have
extensions. Servers before 1.15.0 refuse the manifest key, so `minimum_sonara_version` must be `1.15.0` or later.

```json
"minimum_sonara_version": "1.15.0",
"permissions": ["insights:extend", "statistics:read", "library:read"],
"insights_extensions": [
  { "key": "mood", "kind": "metric", "scope": "personal", "label": "Mood", "unit": "score", "combine": "average",
    "inputs": ["listening_days"], "fields": { "city": { "type": "string", "title": "City" } }, "refresh_hours": 24 },
  { "key": "tempo", "kind": "dimension", "label": "Tempo class" },
  { "key": "sleep", "kind": "widget", "scope": "personal", "label": "Sleep and music" },
  { "key": "year", "kind": "report", "scope": "server", "permission": "library.manage", "label": "The library's year" },
  { "key": "bills", "kind": "billing", "label": "Provider's bill" },
  { "key": "sheet", "kind": "export", "label": "Excel file", "file": "xlsx" }
]
```

| Field | For | Rules |
|-------|-----|-------|
| `key` | all | `^[a-z][a-z0-9_]{1,31}$`, once per manifest. A manifest has at most 16 extensions. In questions, dashboards and reports it's `module:<module id>:<key>`. |
| `kind` | all | `metric`, `dimension`, `widget`, `report`, `billing` or `export`. |
| `label`, `description` | all | Up to 60 and 300 characters. |
| `scope` | `metric`, `widget`, `report` (needed) | `personal`: about one person, for each who turned it on. `server`: about the server. |
| `permission` | `scope: server` | Who may see it: `system.manage` (the default), `storage.manage`, `library.manage`, `quality.manage`, `acquisition.manage` or `flow.manage`. |
| `inputs` | `metric`, `widget`, `report` | The totals the module would like with each call. Personal: `listening_days`, `top_artists`, `top_tracks`, `top_genres` (they need `statistics:read`). Server: `library_totals` (needs `library:read`). |
| `fields` | personal ones and `export` | Up to 10 settings a person fills in, like `config_schema` (string, integer, number, boolean), never `secret`. Settings of the whole server belong in `config_schema`. |
| `refresh_hours` | all but `export` | How long an answer is good: 1 to 720, 24 unless it says otherwise. |
| `timeout_ms` | all | 500 to 10,000 (5,000 unless it says otherwise). |
| `unit`, `combine`, `first_days` | `metric` | `unit` (needed): `count`, `ms`, `percent`, `ratio`, `score`, `days`, `bytes`, `bytes_per_second`, `money`, `bpm`, `lufs`, `hz`, `kbps` or `rating`. `combine`: how days become weeks, months and a total: `sum` (the default), `average` or `last`. `first_days`: how far back the first question goes, 1 to 3,650 (365). |
| `multiple` | `dimension` | `true`: a recording may have up to 5 of the labels instead of one. |
| `file` | `export` (needed) | `csv`, `tsv`, `txt`, `md`, `json`, `jsonl`, `xml`, `yaml`, `ics`, `pdf`, `parquet`, `sqlite`, `zip`, `xlsx` or `ods`. |

A `dimension` needs `library:read`, because it's sent titles and artists.

**Calls.** `POST /sonara/v1/insights/<key>/<operation>`, signed like every [request from
Sonara](#requests-from-sonara). The body is `{ "version": 1, "kind": "…", "scope": "personal" | "server" | null,
"config": { … }, … }` with what the kind needs. `config` holds the person's settings for that extension, and
`X-Sonara-User` names the person, only for personal extensions and file formats.

| Kind | Operation | Sonara sends | The module answers |
|------|-----------|--------------|--------------------|
| `metric` | `values` | `from`, `to`, `inputs`, `withheld` | `values`: `[{ "day": "2026-12-18", "value": 7.5 }]`, and `currency` for the unit `money` |
| `dimension` | `labels` | `recordings` (at most 200): `ref`, `title`, `artists`, `album`, `year`, `duration_ms`, `isrc`, `musicbrainz_recording_id` | `values`: `[{ "id": "fast", "label": "Fast" }]`, at most 50 for the whole library; `labels`: recording ref → list of ids |
| `widget` | `content` | `from`, `to`, `inputs`, `withheld` | `title?`, `blocks` (1 to 6, at most 2 charts) |
| `report` | `document` | `from`, `to`, `inputs`, `withheld` | `title?`, `blocks` (1 to 40, at most 12 charts) |
| `billing` | `charges` | `from`, `to` (the last 400 days), `providers`: `ref` (the storage provider's id), `kind`, `flavor` | `charges` (at most 200): `provider` (a `ref`), `from`, `to` (1 to 366 days), `amount`, `currency`, `final` (the bill is closed) |
| `export` | `file` | `title`, `period`, `columns` (`key`, `label`, `kind`, `unit`, `basis`), `rows` (at most 5,000), `totals`, `currency` | exactly one of `text` and `base64`: the file, at most 700,000 bytes |

Days are written `2026-12-18` and both ends are included. They're the person's days, and UTC for the server.

**The totals a module gets** (`inputs`), each for the days it's asked about:

| Input | What it holds |
|-------|---------------|
| `listening_days` | `day`, `plays`, `listened_ms` for each day with plays |
| `top_artists` | The 100 most played: `name`, `musicbrainz_id`, `plays`, `listened_ms` |
| `top_tracks` | The 200 most played: `title`, `artists`, `album`, `year`, `duration_ms`, `isrc`, `musicbrainz_recording_id`, `plays`, `listened_ms` (a track that isn't in the library has only what the history knows) |
| `top_genres` | The 50 most played: `name`, `plays`, `listened_ms` |
| `library_totals` | `tracks`, `albums`, `artists`, `duration_ms` of the whole library |

A person may keep any of them: those are named in `withheld` and aren't in `inputs`, so an extension has to work
without them. What someone may not see in the library isn't in their totals.

**Blocks** of widgets and reports are the ones of the [user interface](#user-interface) that lead nowhere: `heading`,
`text`, `stats`, `list`, `table`, `badge`, `divider`, `chips`, `properties`, `progress` and `callout`. Links, buttons,
forms and track ids are refused, because a report may be shared, printed and sent. `chart` is for numbers that Sonara
draws:

```json
{ "type": "chart", "chart": "bar", "title": "Share of evenings", "unit": "percent", "along": "month",
  "points": ["2026-10", "2026-11", "2026-12"], "series": [{ "label": "Evening", "values": [38, 41, null] }] }
```

`chart` is `line`, `area`, `bar`, `donut`, `radar` or `table`, with 1 to 6 series (a `donut` has one). `along` is
`name`, `day`, `week` (named by its first day), `month`, `quarter` (`2026-Q4`) or `year`: up to 50 names, or up to 1,000
points in time in their order; `line` and `area` need time. Each series has one value per point, and `null` is "not
known". `estimated: true` says so beside the chart, and the unit `money` needs a `currency`.

A question for `export` can be long: a module's server has to accept a request of up to 20 MB there.

**Answers** are JSON objects of at most 300 KB (1 MB for `export`), read strictly:
- Text becomes plain text. Unknown keys are ignored.
- **A day that is left out, or whose value is `null`, isn't known.** Sonara never shows it as 0.
- An answer that doesn't fit is dropped whole, and the module's log says what was wrong. So is one that comes too late.
  The last good answer stays, with a note that the module didn't answer, and Sonara waits longer before each new try: a
  quarter of an hour at first, then up to a day (or up to `refresh_hours`, when that's longer).

**When Sonara asks.**
- `metric`: every `refresh_hours`. The first time for `first_days`, afterwards for the last 35 days again.
- `dimension`: new recordings within about an hour, all of them again every `refresh_hours`. Labels need to be named once
  per round.
- `widget` and `report`: when someone opens one and the last answer is older than `refresh_hours`, and when a report with
  it is made. Until the answer is there, the page says it waits.
- `billing`: every `refresh_hours`.
- `export`: when someone makes a file in that format.
- People may also ask again by hand.

**Who turns it on.** What is about the server, and labels for the library's recordings, is there as soon as an
administrator grants the permissions. What is about a person (`scope: personal`, and file formats) is off until that
person turns it on, one extension at a time, in **Insights → Settings → What modules add, and what they get**, where they
also choose which totals it gets. The totals are the person's own: private sessions and what they hide from others are
in them, and the choice says so. When they turn it off, Sonara deletes what the module said about them. The same happens
when they delete listening history or when what they may see in the library changes; then Sonara asks again.

**What a module never gets:**
- single plays, times of day, devices or places;
- names of people or accounts, or numbers about several people;
- anything about a person while Insights is off, for the server or for them.

A file format is the exception: it gets the table the person asked to have written, without ids. That may be any answer of
Insights, but never the listening history itself, and never an answer about other people: what each person received, or on
which device, is refused, with or without their names.

**What Sonara does with it.** Numbers and labels can be used in dashboards and reports like Sonara's own. Sonara didn't
count them, so a missing day is never filled in, and Insights says which module a number is from. Charges are shown
beside Sonara's own cost estimates on **Insights → Costs**, never added to them, and Sonara doesn't check them.

Two things have a place of their own: a module that scrobbles or looks at each play uses the [playback
events](#hooks), and a module that brings a listening history from elsewhere is a [migration
adapter](#migration-adapters).

The SDKs have helpers for writing and testing extensions: see [SDK.md](SDK.md#sonara-insights-extensions).

### Dashboards, reports and card designs

The [registry](#the-sonara-registry) template kinds `insights_dashboard`, `insights_report` and `insights_card` (since
1.15.0) carry a dashboard, a report or a design for statistics cards. They're data only. Applying one from the templates
page needs `insights.use` and works only while Insights is on.

- **Dashboards and reports** hold the file that Insights writes when you export one: `format` `sonara-insights`,
  `format_version` 1, `kind` (`dashboard` or `report`), `name`, `description`, `config` and `entities`. Music is named,
  never given by id (at most 500 names), and people, devices, playlists and storage locations never leave the server
  they're on. After applying one, Sonara lists what it didn't find in this library. A report from a template is off until
  its owner turns it on. A template may be up to 600 KB.
- **Card designs** hold `format` `sonara.insights_card`, `version` 1, `name`, `description` and `design`: no pictures,
  addresses or code. Unknown fields are refused.

```json
{
  "format": "sonara.insights_card", "version": 1, "name": "Liner notes", "description": "",
  "design": {
    "format": "square", "layout": "poster", "align": "left", "artwork": "tile",
    "colors": { "background": ["#12392c", "#0c2a21"], "angle": 180, "text": "#f7efd9", "accent": "#e8b13f" },
    "show_period": true, "show_name": false, "show_mark": true
  }
}
```

In `design`, `format` is `story` (1080 × 1920), `square` (1080 × 1080) or `wide` (1200 × 630), `layout` is `stack` or
`poster`, `align` is `left` or `center`, and `artwork` is `none`, `tile` or `backdrop`. `background` has one to three
colors. Colors nobody could read are refused: text needs a contrast of 4.5:1 with the background, the accent 3:1. A design
file may be up to 16 KB.

The official ones are maintained in [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates): the dashboards
Listening habits and Devices and data, the reports My month in music and New and not yet heard, and the card designs
Postcard, Neon night and Liner notes.

## Sonara Visualizer extensions

A module with the permission `visualizer:extend` and a `visualizer_extensions` list in its manifest adds to [Sonara
Visualizer](VISUALIZER.md): presets it brings along (`presets`) and readers of other programs' preset files
(`importer`). Neither runs code in the page or in the server. Servers before 1.16.0 refuse the manifest key, so
`minimum_sonara_version` must be `1.16.0` or later. A manifest has at most 8 extensions.

```json
"minimum_sonara_version": "1.16.0",
"permissions": ["visualizer:extend"],
"assets": { "base_url": "https://…/assets/", "files": [{ "path": "presets/ember.json", "sha256": "…" }] },
"visualizer_extensions": [
  { "key": "ember", "kind": "presets", "label": "Ember", "files": ["presets/ember.json"] },
  { "key": "avs", "kind": "importer", "label": "Winamp AVS", "suffixes": [".avs"], "timeout_ms": 10000 }
]
```

| Field | For | Rules |
|-------|-----|-------|
| `key` | all | `^[a-z][a-z0-9_]{1,31}$`, once per manifest |
| `kind` | all | `presets` or `importer` |
| `label`, `description` | all | Up to 60 and 300 characters |
| `files` | `presets` (needed) | `.json` files of the module's `assets`, one preset each, at most 30 |
| `suffixes` | `importer` (needed) | The file endings it reads, like `.avs` (`^\.[a-z0-9]{1,12}$`), at most 8 |
| `timeout_ms` | `importer` | 500 to 30,000 (10,000 unless it says otherwise) |

**Presets.** Each file is a preset document (`format: "sonara.visualizer.preset"`, version 1), with its pictures inside.
The JSON Schema is `docs/visualizer-preset-schema-v1.json` in the Sonara repository, and
[web/docs/VISUALIZER.md](https://github.com/Open-Sonara/Sonara/blob/main/web/docs/VISUALIZER.md) describes what it can
hold. Sonara checks each one when the module is turned on, updated or reloaded, or gets the permission; one that doesn't
fit is left out, and the module's page says why. The presets belong to the module's service account and everybody on
the server can use them, marked with the module's name. A new version of the module replaces them in place, so
collections, rules and favorites that name one keep working. Nobody sees them while the module is off, and removing the
module removes them. Static modules can bring presets.

The SDKs check preset files offline the way Sonara does (`visualizer.preset_file_problems` in Python,
`presetFileProblems` in TypeScript; see [SDK.md](SDK.md#sonara-visualizer-extensions)).

**Importers.** **Import presets** offers the module's suffixes. For each file somebody chooses, Sonara calls
`POST /sonara/v1/visualizer/<key>/import`, signed like every [request from Sonara](#requests-from-sonara), with
`{ "version": 1, "name": "<file name>", "text": "<the file's text>" }` (at most 512 KB of text). It names nobody: the
module gets the file, not who asks. The module answers within `timeout_ms`, with at most 3 MB of JSON:

- `{ "document": { … }, "notes": ["…"] }`: the preset it made, with up to 30 notes of up to 300 characters each
  about what the file has that a preset can't have; or
- `{ "error": "…" }`: why it can't read this file, a sentence for the person.

Sonara checks the document like any import and shows it with the notes. Nothing is kept until the person saves it. An
answer that isn't a preset is refused with the module's name. Static modules can't have importers: they have no service
to ask.

**Module visualizers** are custom components with the target `visualizer`, not extensions: see [Components for the
Visualizer](#components-for-the-visualizer). Templates of the kinds `visualizer_preset`, `visualizer_collection`,
`visualizer_timeline` and `visualizer_overlay` come from the [Sonara registry](#the-sonara-registry).

`GET /api/v1/visualizer/modules` lists the importers (with `healthy`) and module visualizers (with `hears`: `analysis`,
`spectrum` or null) a person may use.

## Version types

A module can add its own kinds of versions and suggest version types for tracks (Sonara 1.5.0 and later).

```json
"permissions": ["library:read", "versions:write"],
"version_types": [
  { "slug": "phonk", "name": "Phonk remix", "description": "A phonk remix of a song.", "category": "derivative",
    "same_performance": false, "keywords": ["phonk", "phonk remix"] }
]
```

- `version_types`: up to 20. `slug`: 2–32 lower-case letters, digits and `_`, starting with a letter. `name`: up to 60
  characters. `category`: `edit`, `performance`, `arrangement`, `derivative`, `release` or `other` (not `original`).
  `same_performance`: the type keeps the original performance and its credits (like nightcore). `keywords`: up to 20
  plain words or phrases (letters, digits, spaces and `' & + . -`, up to 60 characters), matched as whole words in a
  title's decorations ("Song (Phonk Remix)"); never patterns. Version types need `versions:write`; static modules
  can't have them.
- The types exist while the module is enabled and `versions:write` is granted. Switched off, the permission revoked, a
  type no longer in the manifest, or the module removed without its data: the type stays with its recordings but is
  inactive (not offered, browsed or detected; the module can't assign it). Removed with its data: its types are deleted
  (recordings lose the type and stay) and its suggestions on other types are withdrawn.
- A slug Sonara already has (built-in, an administrator's or another module's) isn't taken over: the module's type is
  skipped and the module log says so.

Suggesting version types for a track (the module's service key, scope `versions:write`):
- `PUT /api/v1/tracks/{track_id}/version-types/module` with
  `{ "types": [{ "slug": "phonk", "confidence": 0.7, "evidence": "classifier v2" }] }` (up to 10; any active type). It
  replaces what the module said about that track before. Each type is kept as the module's source on the track's
  assignment (origin `module`): confirmed from the server's `type_auto_confirm` setting (0.8 by default), a suggestion
  below it. A person's decision, or a rejection, is never changed.
- `DELETE` on the same path withdraws everything the module said about the track.

## Lifecycle (administrators)

All of these need `system.manage`:

1. `POST /api/v1/modules/validate { manifest | manifest_url }` checks the manifest: compatibility, warnings, permissions and capabilities.
2. `POST /api/v1/modules { manifest | manifest_url, secret? }` registers the module, which stays off. `secret` is the module's own `SONARA_MODULE_SECRET`, when it has one (see [Activation](#activation-and-the-modules-secret)).
3. `POST /api/v1/modules/{id}/permissions { grant, deny }` reviews every requested permission.
4. `POST /api/v1/modules/{id}/enable` creates the service account, pushes `activate` and checks health.
5. Other actions:
   - `PUT …/config` saves the settings;
   - `POST …/reload` pushes the connection details again, checks health and looks for a newer manifest at its address;
   - `POST …/health` checks health now;
   - `GET …/logs` and `GET …/deliveries` show the log and the hook deliveries;
   - `GET …/connection` shows the connection details;
   - `PUT …/secret { secret }` uses the secret the module was started with (and activates an enabled module again).
6. `POST …/update { manifest | manifest_url }` moves to another version. New permissions wait for review; existing grants stay.
7. `POST …/disable` stops using the module at once, with no restart.
8. `DELETE …/{id}?remove_data=true` removes the module, its account, role and key, settings, log and component files. With `remove_data`, what Sonara kept for it goes too: custom field values, analysis results, identifiers at its music service (`mod_…`) on library tracks and discovered recordings, its place in recommendations and in people's provider choices, and candidates only it suggested in open recognitions. People's own data is kept but unlinked: followed artists keep the artist, compilation sources keep their address, and playlist subscriptions that used it are paused.

See [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#modules-) for every endpoint.

## The Sonara registry

The Sonara registry is one index of modules, themes and templates: [Open-Sonara/Sonara-Registry](https://github.com/Open-Sonara/Sonara-Registry). Sonara reads it by default, together with the older official and community directories below (an empty `SONARA_REGISTRY_URL=` turns the registry off).

**On the website**, administrators set every directory in **Settings → Modules → Directory → Directory addresses**: the registry ("Fill in the Sonara registry" enters the project's address and keys), the older official and community directories, their signing keys and the official key. A directory set there replaces its environment variables right away, without a restart; **Use the server's setting** goes back to them. Addresses and keys are checked before they're saved, and every change is in the audit log.

**In the environment** (these are also the defaults, so you only set them for a directory of your own or to turn one off with an empty value):

```bash
SONARA_REGISTRY_URL=https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/registry.json
SONARA_REGISTRY_PUBLIC_KEY=On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=
SONARA_OFFICIAL_PUBLIC_KEY=On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=
```

**Format** (`registry_version: 2`): `{ "registry_version": 2, "name": "…", "entries": [Entry] }`. An entry has `type` (`module`, `theme` or `template`; templates also `kind`: `layout`, `smart_playlist`, `widget`, `organization`, `inbox_rules`, `workflow`, `collection`, `collection_profile`, `quality_profile`, `migration_plan`, `backup_policy`, `blend_artwork`, `insights_dashboard`, `insights_report`, `insights_card`, `visualizer_preset`, `visualizer_collection`, `visualizer_timeline` or `visualizer_overlay`; `collection` and `collection_profile` carry a collection or profile file, see [DEVELOPERS.md](DEVELOPERS.md#collection-files), and `quality_profile` a quality profile file, see [DEVELOPERS.md](DEVELOPERS.md#quality-profile-files); `blend_artwork` a Blend cover design, see [Sonara Blend extensions](#sonara-blend-extensions); the three `insights_…` kinds, see [Dashboards, reports and card designs](#dashboards-reports-and-card-designs); the four `visualizer_…` kinds carry the file of a Visualizer preset, collection, timeline or overlay as Sonara exports it and should say `minimum_sonara_version` `1.16.0`, since older servers don't know them, see [VISUALIZER.md](VISUALIZER.md#sharing-presets)), then the same fields as a module directory entry below (`id`, `name`, `description`, `author`, `license`, `repository`, `documentation`, `homepage`, `security_review`, `releases`). A release's manifest is the module manifest, the theme (see [THEMES.md](THEMES.md)) or the template.

**Official or community:**
- An entry is official only when it carries an `official_signature`: Ed25519 with the official key over the entry's canonical JSON — the entry without `official` and `official_signature`, keys sorted, no spaces between items, UTF-8. Official modules, themes and templates come from Sonara-Modules, Sonara-Themes and Sonara-Registry's own `templates/` (official workflow templates are maintained in [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates) and copied in), signed by the maintainers.
- Releases of official entries must carry a `manifest_signature` with the same key; Sonara refuses them otherwise.
- The index is signed into `registry.json.sig` (`SONARA_REGISTRY_PUBLIC_KEY`).
- Community entries are submitted to Sonara-Registry as one file each (`entries/<id>.json`) and are never official.

When the registry and an older directory list the same id, the registry's entry is used.

<a id="community-module-directory"></a>

## Module directories (older setup)

Before the Sonara registry, modules came from two directories (registry_version 1). Sonara still reads them, the project's by default; change or turn them off on the website (Directory addresses, as above) or in the environment. Each has its own address and signing key:

| Directory | Settings | The project's |
|-----------|----------|---------------|
| Official | `SONARA_OFFICIAL_MODULES_URL`, `SONARA_OFFICIAL_MODULES_PUBLIC_KEY` | [Open-Sonara/Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules): `https://raw.githubusercontent.com/Open-Sonara/Sonara-Modules/main/registry.json`, signed with `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=` |
| Community | `SONARA_COMMUNITY_MODULES_URL`, `SONARA_COMMUNITY_MODULES_PUBLIC_KEY` | [Open-Sonara/Sonara-Registry](https://github.com/Open-Sonara/Sonara-Registry): `https://raw.githubusercontent.com/Open-Sonara/Sonara-Registry/main/community.json`, signed with `On9oem6eztY1RJrXERwLe7Vvu5dPBvmMs+63A0OsP9g=` |

With all directories turned off, modules are registered by their manifest address as above. Sonara-Registry's README explains how to submit a community module and how reviews work.

**Official or community:**
- **The directory decides, never the entry.** A module counts as official only when it comes from the official directory and that directory's signature was verified.
- **The official directory wins.** When both directories list the same id, the module comes from the official directory, and the community entry is reported as skipped.

**What Sonara never does with a directory:**
- installs or updates a module by itself;
- treats a module as official because its entry says so.

An administrator picks a release. Sonara then:
1. downloads its manifest (public `https://` addresses only);
2. compares the manifest's SHA-256 checksum with the directory, and checks the manifest's signature when the directory signs it;
3. registers the module like any other: switched off, with its permissions waiting for review.

A scheduled check every six hours (`modules.registry`) marks installed modules that have a newer compatible release. That release is shown as an available update and installs only when an administrator chooses it.

### The index

```json
{
  "registry_version": 1,
  "name": "Sonara community modules",
  "updated_at": "2026-11-28T00:00:00Z",
  "modules": [
    {
      "id": "community.example.scanner",
      "name": "Listening Journal",
      "description": "A daily listening journal.",
      "author": "Zoey Hart",
      "license": "MIT",
      "categories": ["ui_extension", "external_service"],
      "repository": "https://github.com/Open-Sonara/Sonara-Modules",
      "documentation": "https://github.com/Open-Sonara/Sonara-Modules/tree/main/listening-journal",
      "homepage": null,
      "security_review": { "status": "reviewed", "reviewed_at": "2026-11-20T00:00:00Z", "reviewer": "…", "notes": "…", "report_url": "https://…" },
      "releases": [
        {
          "version": "1.0.0",
          "released_at": "2026-11-28T00:00:00Z",
          "manifest_url": "https://example.org/journal/1.0.0/manifest.json",
          "manifest_sha256": "<sha256 of the manifest file's bytes>",
          "manifest_signature": "<base64 Ed25519 signature of the manifest bytes, optional>",
          "sonara_api_version": "1",
          "minimum_sonara_version": "1.0.0",
          "maximum_sonara_version": null,
          "notes": "First release.",
          "changelog_url": "https://…",
          "image": "ghcr.io/example/journal:1.0.0",
          "image_digest": "sha256:<digest>",
          "runtime": "container"
        }
      ]
    }
  ]
}
```

**Rules for entries:**
- `categories` are capability names (see [Capabilities](#capabilities)). Unknown categories are dropped.
- An `official` field in an entry is ignored: the directory decides.
- Links must be `https://`.
- `security_review.status` is `reviewed`, `unreviewed` or `flagged`.
- An entry that doesn't follow the format is skipped and reported (`skipped`), so one broken entry never hides the rest of the directory.
- The release's supported versions decide whether it's offered. The downloaded manifest must match the release's id and version, and must be compatible too.
- `image` and `image_digest` tell administrators what to run. Sonara never pulls or starts containers.
- `runtime` (optional) repeats the manifest's runtime, so a directory can show "No service" for static modules before anyone opens the release.

### Signing

Generate a key, then publish the index with its signature next to it (`registry.json.sig`, the base64 Ed25519 signature of the exact index bytes):

```bash
pip install "sonara-sdk[registry] @ git+https://github.com/Open-Sonara/Sonara-SDK#subdirectory=python"
sonara-registry keygen registry-key.pem                 # prints the public key
sonara-registry release manifest.json https://example.org/journal/1.0.0/manifest.json --key registry-key.pem
sonara-registry sign registry.json --key registry-key.pem
```

Servers that set the directory's public key (`SONARA_OFFICIAL_MODULES_PUBLIC_KEY` or `SONARA_COMMUNITY_MODULES_PUBLIC_KEY`) refuse that directory when its signature is missing or wrong. They also refuse a release whose manifest signature doesn't match. Without a key, the directory is shown as unverified, and nothing in it counts as official.

### Endpoints

All need `system.manage`:
- `GET /api/v1/modules/registry` lists both directories (each cached for six hours).
- `POST /api/v1/modules/registry/refresh` downloads them again and flags updates.
- `GET /api/v1/modules/registry/{id}/preview?version=&directory=` shows what a release asks for (permissions, capabilities, events, warnings) after checking it like an install, without registering anything.
- `POST /api/v1/modules/registry/{id}/install { version?, directory? }` installs or updates the module. Without `version`, it uses the newest compatible release.

See [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#modules-) for the answers.

