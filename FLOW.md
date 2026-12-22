# Sonara Flow

Sonara Flow automates Sonara. A **workflow** waits for something to happen (a track is imported, you like a song, it's Monday morning, a webhook arrives), checks what you want checked, and then does things: adds tracks to playlists, asks for a download, sends a notification, scans the library, and so on.

You build workflows in the web app under **Flow**, on a canvas where you connect steps, or with a simpler rule builder ("when … if … then …"). Nothing needs code. Workflows run in the background, on their own worker queue, so music playback never waits for them and a failing workflow never interrupts it.

This guide explains how workflows behave. The full API is in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md) ("Sonara Flow").

## Who can use it

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `flow.use` ("Use automations") | Administrators, library managers, standard users | Personal workflows: create, edit, test and run them; share them |
| `flow.manage` ("Manage automations") | Administrators | System workflows, everyone's workflows and runs, and Settings → Flow |

Demo guests can't use Flow.

**Three kinds of workflow:**
- **Personal** workflows are yours. They act as you: they only see what you can see and only do what your permissions allow.
- **Shared** workflows are personal workflows you shared with people or roles, to view, run or edit. They still act as you, the owner, whoever runs them.
- **System** workflows belong to the server, for administrators: library maintenance, acquisition, storage. They act as the system. Only people with `flow.manage` see, create, edit or turn them on. Steps that work on someone's things (playlists, playback, the wishlist, recommendations) name that person in their **For whom** setting; the step then needs that person to hold the permission too, and their content restrictions apply. Personal and shared workflows always act for their owner, and leave that setting empty.

**Every step needs a permission.** Each kind of step says which Sonara permission it needs ("Add to playlist" needs `playlists.create`, for example). The workflow's owner must hold it when the step runs, or the step fails with `permission_missing`. Someone who runs a workflow they don't own (a person it's shared with, or an administrator) must also hold every permission its steps need.

## Building a workflow

A workflow is a graph: **nodes** (the steps) joined by **connections**. Every workflow starts with at least one trigger; the other nodes run when the nodes before them finish. Each node has a settings panel, and shows its last result on the canvas.

**Drafts and versions.** The editor saves your changes as a draft automatically. **Publish** checks the draft and stores it as a new, numbered version; that's the version that runs. A run always finishes on the version it started with, even if you publish again meanwhile. A workflow can only be turned on once it has a published version, and new workflows start switched off.

**Checks.** The editor shows problems as you work: missing settings, connections to outputs that don't exist, loops (a workflow can't loop back on itself; use For Each or Wait Until to repeat things), and nodes nothing leads to. Drafts are saved anyway; publishing needs them fixed. A workflow can have up to 300 nodes and 600 connections.

## Triggers: when it starts

| Trigger | Starts the workflow |
|---------|---------------------|
| **Events** | When something happens in Sonara. **Library:** track discovered by a scan, imported, removed, identification requested, identified or not identified, metadata updated, genre assigned, duplicate detected, analysis completed, missing file detected, original recording missing, alternative recording discovered, new album, new artist, library scan started or completed. **Acquisition:** download requested, started, completed or failed, approval requested, playlist synchronization completed, new external playlist entry, new authorized source for a wishlist entry. **Playback:** track started, completed, skipped or paused, queue finished, playback moved to another device, listening milestones (a track's 10th, 25th … 1000th play; 1, 10 … 10,000 hours of listening). **You:** track liked, track disliked ("Don't recommend"), album liked, artist liked (added to your favorites), playlist created or changed, track added to a playlist, artist followed, preferences changed (which ones, never their values), discovery mixes made, Rewind made, notification received, new account registered. **System:** Sonara started, scheduled maintenance completed, storage running low, backup completed, an integration unavailable, a module installed or updated, a background job failed. **Storage:** storage location full, storage provider unavailable or recovered, storage cache almost full, replication or migration finished, integrity check failed, bandwidth threshold reached, storage request threshold reached, estimated budget threshold reached, cache hit rate below threshold, billing period reset, abnormal usage detected, user quota exhausted, streaming variant made (see [Storage, bandwidth and costs](#storage-bandwidth-and-costs)). **Collections:** collection created, changed, completed, became incomplete, archived, threshold reached, limit reached, requirements discovered, requirement satisfied, requirement unavailable, needs review; artist monitoring started or stopped, artist discography updated, new release discovered, new edition discovered, album completed, album became incomplete (see [Collections](#collections)). **Quality:** audio analysis completed or failed, audio integrity check failed, suspected transcode found, recording below its quality profile, quality target reached, quality fallback accepted or available, quality upgrade available, needs approval, started, completed or failed, preferred asset changed, audio backup created or failed, audio backups expiring or expired, audio backup quota reached, previous asset restored (see [Quality](#quality)). **Watch:** release date changed, release delayed, release cancelled or withdrawn, release out, catalog changed, collaboration discovered, music video discovered, monitoring check failed, monitoring budget reached; your monitoring paused or resumed, release coming up, release day, discovery search match, external playlist changed (see [Watch](#watch)). **Migration:** migration created, preview ready, approved, started, stage finished, records imported, needs review, paused, resumed, quota reached, completed, partly completed, failed, rollback started, rolled back, sync completed (see [Migration](#migration)). **Vault:** backup started, completed, failed or overdue, backup verified or verification failed, restore test passed or failed, recovery point created or expiring, retention threshold reached, backup limit reached, recovery objective missed, restore completed or failed, operation blocked by protection (see [Vault](#vault)). **Time Machine:** memories available today, musical anniversary, forgotten favorite found, listening eras detected, life chapter created, listening milestone reached, historical soundtrack generated, historical recordings missing, listening history imported, forgotten favorite played again (see [Time Machine](#time-machine)). **Blends:** Blend created, someone joined a Blend, someone left a Blend, Blend refreshed, Blend refresh failed, track suggested in a Blend, track approved in a Blend, shared favorite found, musical compatibility reached, Blend discovery liked, Blend track unavailable, Blend track available, Blend milestone reached, Blend Rewind ready (see [Blend](#blend)). **Insights:** achievement reached, listening streak, favorite artist changed, new genre discovered, report ready, report failed, export ready, library completeness dropped (see [Insights](#insights)). **Visualizer:** Visualizer started, Visualizer stopped, preset changed, display connected, display disconnected, preset failed (see [Visualizer](#visualizer)). Modules and event webhooks can receive the same events ([MODULES.md](MODULES.md#hooks)). |
| **On a schedule** | Every few minutes, hourly, daily, weekly, monthly, quarterly (in the first, second or third month of each quarter), yearly (on a day you choose; 29 February runs on the 28th in other years), once at a date and time, or on a cron schedule, in a time zone you choose. Quarterly and yearly schedules are there since Sonara 1.15.0. If the server was down when a run was due, it runs once when it's back, not once for every missed time. |
| **Run manually** | When someone starts it: from the editor, or from the menu of a track, album, artist or playlist (the workflow then runs on that item). |
| **Webhook received** | When something posts JSON (up to 64 KB) to the workflow's secret address. The address is shown once, after publishing; you can generate a new one. With a signing secret, requests must be signed (HMAC-SHA256 over the timestamp and the body, like Sonara's own webhooks). |
| **API request** | `POST /api/v1/flow/workflows/{id}/run` with an API key that has the `flow:run` scope (Settings → Developer). |
| **Module events** | When a module fires one of its triggers (see [Module nodes](#module-nodes)). |

**Whose events.** Personal and shared workflows only receive events about their owner (your playback, your likes, your playlists) and library or system events their owner may see. Quality's events also need `quality.use`, and Watch's catalog events `collections.use`; Watch's personal events (your monitoring, reminders, discovery matches and external playlists) reach only the person they're about, and so do Migration's events (the person who owns the migration) and Time Machine's (the person whose history it is). Blend's events reach each participant's workflows; a system workflow gets one copy per participant (see [Blend](#blend)). Insights' events reach only the person they're about, apart from **Library completeness dropped**, which is about the server. System workflows receive everything else, with the person it's about, so give `flow.manage` only to people who may know what others play. Two things they never receive (since Sonara 1.15.0): what somebody plays in a private session, and Insights' events about listening (an achievement, a streak, a new favorite artist or genre). A shared workflow doesn't get them either, nor a personal one whose published version somebody else made.

**What the playback triggers say.** Track started, completed and skipped carry `track_id`, `event_id`, `started_at`, `duration_ms` and `played_ms`; Track completed also says whether the play `counted`, was `completed` (heard to the end) or `skipped`. Since Sonara 1.15.0 they also have, when it's known, `client` (`web`, `desktop` or `subsonic`), `source` (what started the track: a mix, the radio, autoplay, a search…) and `continues` (the play this one goes on with). Since Sonara 1.16.0 they also say which device plays, when the player says so: `device_id` and `device_type` (`browser`, `desktop`, `mobile`, `tablet`, `tv`, `speaker` or `other`). Songs played offline don't fire Track started when they're reported later, only Track completed. A song that goes on on another device, or after the page is reloaded, ends once, as a whole. When a play counts is a setting of Insights ([CONFIGURATION.md](CONFIGURATION.md#sonara-insights-insights)).

**Filters.** Event triggers have an optional "Only when" condition, checked before anything is recorded. Events that don't match never start a run and leave no trace, which keeps the history clean (for example, "Track imported, only when the genre contains Rock").

## Conditions: what to check

Conditions decide whether a workflow continues, and which branch it takes. They're used by **If**, **Filter**, **Switch** (with conditions) and **Wait Until**, and by trigger filters.

A condition compares a **field** with a value, and conditions can be combined with **all of** (and), **any of** (or) and **not**, nested up to 10 levels. Fields come in groups:

- **Music metadata:** title, artist, album, genre, genre or parent genre, subgenre, mood, activity, language, release year, explicit content, custom tags, recording version (cover, remix, nightcore…), record label (the album's).
- **Audio:** BPM, energy and danceability (0 to 1), loudness (LUFS; these three since Sonara 1.16.0), musical key, duration, codec, bitrate, sample rate, bit depth, file size, fingerprint and metadata confidence, audio quality (from hi-res lossless to low-quality lossy; once Sonara Quality has measured a file, its measured bit depth decides, so a 24-bit file padded from 16 bits counts as CD-quality lossless).
- **Library:** the recording exists locally, it's an alternative version, its original exists, a music video exists, a duplicate exists, the album is complete (see [Collections](#collections) for how that's counted), the track is in a playlist, the track is in a library folder, the track has missing metadata (which details).
- **Listening** (yours; server totals in system workflows): play count, skip count, last played, favorite, rating, listening time, frequently played artist; skip rate, completion rate (in %) and first played, counted as in Insights and empty in system workflows and where nothing is known.
- **Storage:** the storage locations holding the recording, cached locally, has a verified replica, has a copy on cloud storage, has a streaming-optimized variant, the least free space among storage locations, the remaining bandwidth this month, the remaining estimated budget, active remote streams, the person is within their transfer allowance, and in runs started by playback the connection (local or remote) and whether the player used its own cached copy (see [Storage, bandwidth and costs](#storage-bandwidth-and-costs)).
- **System:** free disk space (the lowest, the data folder's, or the track's library folder's), download queue size, workers online, a worker available, available music services, time of day, day of week, the owner's permissions.
- **Collections:** the trigger's collection (its name, kind, visibility, state, completeness, whether it's complete or monitored, its monitoring and acquisition modes, how many recordings it needs, misses or has to verify, its replication, its profile, whether its preferred edition is out, whether its limits permit acquisition and how many acquisitions they allow now), its requirement (missing, state, satisfied by, match confidence, meets the quality wanted, versions allowed), its missing recording (status, version wanted), the artist or album is monitored, the track belongs to a collection, and replication allowed now (see [Collections](#collections)).
- **Quality:** the recording's quality tier, tier kind, profile compliance, quality profile, whether it's a temporary fallback, accepted permanently, has an upgrade available, its monitoring, whether it's on the watchlist, integrity, lossless authenticity, verified lossless, measured effective bit depth, whether it has a verified backup; Quality searches left today and room left for audio backups; the trigger's upgrade candidate (an improvement, needs approval, claims lossless, source) (see [Quality](#quality)).
- **Watch:** the trigger's release (its type and types, lifecycle, date, date precision and confidence, days until it, whether it's confirmed, upcoming, out, in the library, followed or monitored, its genres and artist), whether the artist is followed, the trigger's monitoring target (kind, paused, priority) and a discovery's confidence (see [Watch](#watch)).
- **Vault:** a verified backup exists, the newest backup is older than a threshold, a backup destination is available, its limits permit a transfer, a recovery point is protected, a backup chain is valid, a restore test is overdue, a track's file has a backup off this server, a policy meets its recovery objectives, an operation requires a recovery point (see [Vault](#vault)).
- **Migration:** the trigger's migration (its source type, kind, state, step, plan mode, media mode and automation policy; whether it's approved, can be rolled back, has follow-up automation not reviewed yet, and whether storage space and quotas permit it; the records it found, imported, matched and that failed, the items waiting for review, and the share matched or imported without review) (see [Migration](#migration)).
- **Time Machine:** has listening history for a period, a recording or an artist played more than a number of times, a recording not played in a number of days, a historical recording is available or has a verified equivalent, a listening era or life chapter matches a date, a period is older than a number of years, coverage meets a threshold, and whether the person allows Time Machine notifications (see [Time Machine](#time-machine)).
- **Blend:** the trigger's Blend (its type, status and mode, your role in it, its participants, the tracks in its playlist, whether the playlist is out of date, its musical compatibility, the days until it ends) and its track (whether every participant likes it, how many like or don't like it, how many may vote, its voting result, whether it can be played and is in the playlist, a discovery's status, the track and its quality profile compliance) (see [Blend](#blend)).
- **Insights:** a number of a report that was made, as a condition step of its own, **A number of a report** (see [Insights](#insights)).
- **Visualizer:** the kind of device (the one the trigger is about, else the one that plays now), your theme, light or dark, the preset shown, how the Visualizer is shown and how the device draws (see [Visualizer](#visualizer)).

Fields whose values name something (a playlist, a library folder, a recording version) offer a picker for the value. Expressions reach the same values: `{{trigger.track.bpm}}`, `{{system.free_bytes}}`.

**Operators:** equals, does not equal, contains, does not contain, starts with, ends with, greater or less than (or equal), between, exists, does not exist, is empty, is not empty, **matches** a pattern, and within (or not within) the last period. Text comparisons ignore case. Patterns are simple wildcards, `*` for any text and `?` for one character (`*remix*`), never regular expressions, so they can't be made to run forever. Periods are written like `45m`, `12h`, `7d`, `2w` or `1d12h`.

A condition can also compare anything a workflow knows, with an expression: `expr:nodes.find.count` greater than `0`.

## Actions: what it does

Actions use Sonara's own features, with their usual rules: metadata locks are respected, downloads only ever come from your authorized sources, and nothing is deleted unless you turn on an explicit "permanently" option. The catalogue in the editor lists every action with its permission. They are grouped like this:

- **Library:** scan the library or a folder, identify a recording, fingerprint and analyze audio, refresh metadata, assign genres and moods, add or remove tags, update or lock metadata, organize files, move a recording to another library, flag it for review, move a file to quarantine.
- **Discovery:** find the original recording, covers, nightcore versions and remixes, music videos, related artists, similar tracks and missing album tracks; add a recording to the wishlist.
- **Acquisition:** queue an authorized download, request approval, retry or cancel a download, pause or resume the download queue, sync an external playlist, change a download's priority. Workflows never skip the authorized sources, even when an administrator owns them: every download a workflow asks for is marked automatic, so the authorized-source list is checked when it's requested and again when it downloads. **Approval follows the owner:** whether a workflow's download waits for approval depends on whom it's for, exactly as if that person asked: the owner of a personal or shared workflow, or the person a system workflow's step names (with nobody named, it waits whenever Settings → Acquisition requires approval). So an administrator's workflow downloads without approval when the administrator could; only the source list is forced. "Request acquisition approval" always waits for an approval. Queueing, requesting approval and retrying count toward the workflow's **downloads per day** (25 by default; over it the step fails with `limit_reached:daily_acquisitions`), on top of Sonara's own limits: acquisition on or off, the pause, durations, sizes, free space, duplicates and the discovery storage quota.
- **Playlists:** create, add or remove tracks, refresh a smart playlist, duplicate, export, create a folder, change the artwork.
- **Playback** (on your own devices only): start, pause, resume, add to the queue, play next, volume, shuffle, repeat, move playback to another device.
- **Notifications:** in-app notifications, a Discord or generic webhook (one you set up in Settings → Notifications, picked by name), an alert to administrators, a request for manual review.
- **System:** a library report, an integrity check, a backup (*Trigger backup*: a run of Essential Protection, or a one-off backup of the database and configuration to this server's folder), refreshing an integration, "less like this" feedback for recommendations, and running another workflow.
- **Storage** (system workflows only): move, copy or replicate media to a storage location, cache, pin or evict media, verify integrity, restore archived media, pause acquisitions, a storage report, finding what could save storage; for bandwidth and costs, generate an optimized audio variant, change someone's streaming quality, change a location's playback routing, switch storage provider, pause and resume background transfers, disable prefetching, suspend and resume cloud playback, and apply user bandwidth restrictions (see [Storage, bandwidth and costs](#storage-bandwidth-and-costs)).
- **Collections:** create, change, pause and resume a collection; add, remove, ignore and restore its requirements; scan it; refresh an artist's discography or a release; monitor an artist or a release, stop monitoring an artist, change a monitoring profile; find a collection's missing recordings, list its recordings, its recordings whose original is missing and those without a music video; request a missing recording or add it to the wishlist; preview and complete a collection; replicate it, prefer a storage location for it, make its streaming variants; and a collection report (see [Collections](#collections)).
- **Quality:** analyze audio quality, verify audio integrity, search for or request a quality upgrade, turn quality monitoring on or off, a quality report; in system workflows, set a quality profile, accept a fallback, approve or reject an upgrade candidate, set the preferred audio file, back up an audio file, verify a backup and restore a previous file (see [Quality](#quality)).
- **Watch:** follow an artist, monitor any release, monitor a song for new versions, create a discovery search, refresh monitoring, apply a monitoring profile, pause and resume monitoring, create a release reminder, add a discovery to the wishlist, and a monitoring report (see [Watch](#watch)).
- **Vault:** create a backup, create an operation recovery point, verify a backup, schedule an isolated restore test, pin a recovery point, a backup report, pause and resume a backup job, request a restoration preview and an authorized restoration, review expired backups, notify the administrators. No step overrides protection or restores without a person's approval (see [Vault](#vault)).
- **Migration:** generate a migration preview, start an approved migration, pause, resume, retry its failures, request a review, a migration report, request a sync, reconcile its collections, request quality analysis of migrated media, suggest monitoring, request replication of migrated media, and notify about a migration. No step approves a migration (see [Migration](#migration)).
- **Time Machine** (personal workflows): historical soundtracks, On This Day collections, random historical mixes, saving a soundtrack as a playlist, finding forgotten favorites, a retrospective Rewind, a historical comparison, a memory reminder, adding a historical recording to the wishlist, looking for a missing recording, and a Time Machine notification (see [Time Machine](#time-machine)).
- **Blend** (personal workflows): generate or refresh a Blend's playlist, add or remove a track, keep a copy of the playlist, add a Blend track to a collection, request a discovery that isn't in the library, notify the participants, make a Blend Rewind, change how the playlist is made, and archive a Blend (see [Blend](#blend)).
- **Insights:** make a report, keep a dashboard as it is now, make a file, make a playlist from a report, and make a statistics card (see [Insights](#insights)).
- **Visualizer** (on your own devices): open and close the Visualizer, choose a preset, a collection of presets or the next preset, set its colors, intensity and brightness, and its quality, change the displays that are connected, and switch lights on and off (see [Visualizer](#visualizer)).

Modules can add their own actions (see [Module nodes](#module-nodes)).

Every action has an optional **Failed** output. When it's connected, a failure continues there (with the error's code and message) instead of failing the run.

Actions that move files (organize, move to another library, quarantine) are marked as changes that can't be undone, and do nothing until their confirmation ("I understand this moves the file") is on. No action deletes audio. Metadata changes leave locked fields alone unless the step's "Change locked fields" option is on, and every change is in the metadata history. Actions that find several things (similar tracks, missing album tracks, versions…) give `items` and `count`, ready for For Each.

## Storage, bandwidth and costs

These steps work with [Sonara Storage](STORAGE.md). Every storage action needs `storage.manage`, runs only in system workflows, and is simulated in test runs. Storage location fields are pickers, left out of exported workflows: whoever imports one chooses the location again. A step that needs something the server doesn't have is shown as unavailable, with the reason.

**Triggers for bandwidth and costs** (each fires once per crossing unless noted):

| Trigger | When | Data |
|---------|------|------|
| Bandwidth threshold reached | Transfer passed a percentage of a transfer alert (for the installation, a provider, a location or a user; per day, week, month or billing period), or a location's daily download limit | `scope`, `scope_id`, `period`, `percent`, `used_bytes`, `limit_bytes` |
| Storage request threshold reached | Storage requests passed a percentage of a request alert | `scope`, `scope_id`, `period`, `percent`, `requests`, `limit` |
| Estimated budget threshold reached | The billing period's estimated cost for the installation or a provider passed a warning percentage of its allowance. An estimate, never the provider's bill. | `scope`, `scope_id`, `percent`, `estimated_cost`, `allowance`, `currency` |
| Cache hit rate below threshold | The server cache's hit rate fell below the floor set in the budget settings (at most once a day) | `rate`, `threshold`, `period_days` |
| Billing period reset | A new billing period started for the installation or a provider | `provider_id` (empty for the installation), `period_start`, `period_end` |
| Abnormal usage detected | Unusual-usage detection flagged someone and took the responses it's set to take | `user_id`, `indicators`, `score`, `actions` |
| User quota exhausted | Someone used up a transfer allowance | `user_id`, `scope`, `period`, `limit_bytes`, `actions` |
| Streaming variant made | A stored streaming variant was made for a track's file | `track_id`, `audio_file_id`, `profile`, `location_id` (empty when it's kept on the server) |

The other storage triggers are storage location full, storage provider unavailable and recovered, storage cache almost full, replication and migration finished, and integrity check failed.

**Where the listener is.** The playback triggers (track started, completed and skipped) carry `network` (`local` or `remote`, from the listener's address and the server's local networks) and `client_cached` (whether the player played its own cached copy), when they're known. The conditions *Connection* and *Client has cached media* read them; outside runs started by playback they're empty.

**Conditions** in the Storage group:
- *Has a copy on cloud storage* and *Has a streaming-optimized variant* (a current one);
- *Remaining bandwidth this month* (what's left of the tightest monthly transfer allowance), *Remaining estimated budget* (what's left of the installation's estimated cost allowance this billing period) and *Active remote streams* (streams from outside the home network now, counted only while allowances or usage protection are set up);
- *User within transfer allowance*: the owner, or in system workflows the event's person, has monthly transfer allowance left; someone without one counts as within it;
- *Connection* and *Client has cached media*, above;
- the storage locations holding the recording, cached locally, has a verified replica, and the least free space among storage locations.

A condition is empty when the server has nothing behind it (no allowance, no budget), so only "exists" and "does not exist" match then.

**Actions:**

| Action | What it does |
|--------|--------------|
| Move, Copy, Replicate media | A migration or replication job for a track, album, artist, playlist or library, the **entire library**, or everything on a storage location; audio, music videos or both; optionally only lossless files, only favorites, or storage rule conditions. Replicate can include the stored streaming variants. Move deletes the old copies only with its delete option, which is turned off when a workflow is imported. |
| Generate optimized audio variant | Queues a stored streaming variant of a profile for a track, or several. |
| Change preferred streaming quality | Sets a person's streaming quality (Original, High, Standard or Data saver), or one of their devices'. In runs started by playback, the person is whoever is playing. |
| Change playback routing policy | Sets a location's streaming mode: through Sonara, direct links, automatic, or the cloud gateway where it's set up. Audited as a change by the workflow's creator. |
| Switch storage provider | Makes the copies on a location the ones streamed first, for chosen tracks or for every file with a copy there, or stops preferring them. |
| Pause background transfers, Resume background transfers | Pauses kinds of background work (or all of them) until resumed, for a number of hours, or until the next billing period; resumes them. Playback is never paused. |
| Disable prefetching | Turns the server cache's prefetching off, or on again. |
| Suspend cloud playback | Suspends cloud playback **for everyone**, from one storage location or from every remote location. Music on the server and in its cache keeps playing, and nothing is marked missing. The suspension shows under Settings → Storage → Usage protection, where an administrator can lift it. *For (hours)*: 0 means 30 days, the longest a suspension lasts. |
| Resume cloud playback | Lifts the suspensions of one location, or of all of them, whoever made them. The budget's emergency suspension stays until the budget allows playback again. |
| Apply user bandwidth restrictions | Gives a person a transfer allowance for cloud playback, per day, week or month. Sonara keeps one such allowance per person, named "Set by a workflow", and later runs change it; a limit of 0 removes it. It never changes allowances made by hand. When it runs out, its allowance actions apply (by default: play a copy on this server, and turn off prefetching), which you can change on the Allowances page. |
| Generate storage report | Writes the storage report as JSON and CSV, and can tell the administrators. Since Sonara 1.15.0 the next steps also get its costs for the current billing period: `cost` (estimated so far), `projected`, `currency`, `budget` (the monthly allowance), `projected_percent`, `over_budget` and `left_out` (remote locations without a price, or priced in another currency). What isn't known is empty, never 0. |
| Find what could save storage | Looks for what [Quality → Storage optimization](QUALITY.md) and Insights → Storage suggest: outdated variants, duplicates, extra cloud copies, files nobody plays. Gives `count`, `savings_bytes` (estimated), `items`, `summary` (a line for each, for a message) and `url`. It only looks, so it also runs in test runs. |

**Storage location enforces strictly** is a check with two outputs: *Strict* when playback from the location can be held to a strict transfer limit (through Sonara, or through the cloud gateway), *Estimated* when it can only be estimated (direct links can't be revoked once they're handed out). It also gives the location's `enforcement` and `delivery`.

## Collections

These steps work with [Sonara Collections](COLLECTIONS.md) (Sonara 1.7.0 and later). They call the same Collections features as the app, with the same checks: the owner needs `collections.use`, and a workflow only sees and changes the collections its owner can see and change. Personal and shared workflows act for their owner. In system workflows, the steps marked *for a person* below need someone in **For whom**; the others run as the system there. Collection and profile fields are pickers (a collection field starts as the trigger's collection, `{{trigger.collection_id}}`), and exporting a workflow removes what was picked. Test runs simulate every step that changes something; the lists really run, since they only read.

**Triggers** (group Collections):

| Trigger | When | Data |
|---------|------|------|
| Collection created | By you, from a template or an import, by a workflow or by automatic monitoring (`origin`) | `collection_id`, `name`, `kind`, `scope`, `origin` |
| Collection changed | Its definition changed (`changed` lists what), or it was paused, resumed or restored | `collection_id`, `name`, `changed` |
| Collection completed | Every requirement it counts is satisfied by a verified recording. Fires when it becomes complete, never for a collection with nothing to check | `collection_id`, `name`, `kind`, `eligible`, `satisfied` |
| Collection became incomplete | A complete collection gained requirements it doesn't satisfy (a new release, a changed rule). An unavailable file or location never counts | the same, and `missing` |
| Collection archived | | `collection_id`, `name` |
| Collection threshold reached | A measure (`ownership`, `playable`, `quality`, `replication` or `videos`) passed a percentage; once per crossing | `collection_id`, `name`, `measure`, `value`, `threshold` |
| Collection limit reached | A limit held collection work back (`daily_acquisitions`, `storage_gb`…; at most once a day per limit) | `collection_id`, `limit`, `scope` (`server`, `user`, `collection`), `value`, `maximum` |
| Collection requirements discovered | A collection gained requirements (`source`: catalog, user, rule, import, module or flow); one event per collection and run | `collection_id`, `count`, `requirement_ids` (at most 100), `source` |
| Collection requirement satisfied | A verified recording satisfies a requirement (`job_id` when a download brought it). Many at once, after a scan, make one event with their `count` and no requirement or track id | `collection_id`, `requirement_id`, `track_id`, `job_id`, `missing_recording_id`, `count` |
| Collection requirement unavailable | Searches found no authorized source (`no_source`), or it isn't released yet (`not_released`). A provider outage never counts | `collection_id`, `requirement_id`, `missing_recording_id`, `title`, `artist`, `reason` |
| Collection needs review | Something waits for a decision: matches (`match`), sources (`candidate`), an import (`import`) or acquisitions (`acquisition`) | `collection_id`, `count`, `kind` |
| Artist monitoring started, Artist monitoring stopped | You started monitoring an artist or changed the mode; you stopped monitoring it (since Sonara Watch, unfollowing alone no longer stops monitoring) | `artist_id`, `name`, `followed_artist_id`, and `mode`, `profile_id`, or `previous_mode` |
| Artist discography updated | A monitored artist's catalog was refreshed (a failed refresh never fires it) | `artist_id`, `name`, `musicbrainz_artist_id`, `release_groups`, `new_release_groups`, `provider` |
| New release discovered | A release of a monitored artist Sonara didn't know (`upcoming` when it isn't out yet) | `release_group_id`, `title`, `artist_id`, `artist`, `release_type`, `release_date`, `upcoming`, `provider` |
| New edition discovered | Another edition (deluxe, regional, remastered…) of a known release | `release_group_id`, `edition_id`, `title`, `edition_label`, `country`, `release_date` |
| Album completed, Album became incomplete | Every track of an album's edition is in the library (checked against its tracklist, or its tags while no tracklist is known: `provisional`); a complete album lost a recording or its tracklist gained one | `album_id`, `title`, `artist_id`, `expected`, `owned`, `edition_id`, `provisional`, and `missing` |

Events about a collection and about monitoring are its owner's: personal workflows receive their owner's, and events about collections for everyone reach system workflows only. The discography, release, edition and album events are about the library. "Album liked" and "Artist liked" are under **You**.

**Conditions** (group Collections) read stored statistics, never a recount, and are empty for people with content restrictions:
- the trigger's collection: name, kind, visibility, state, completeness (%, empty when nothing is counted), complete, monitored, monitoring mode, acquisition mode, recordings it needs, missing and to verify, replication (%), profile, preferred edition available, limits permit acquisition, and acquisitions the limits allow now;
- the trigger's requirement: recording is missing, state, satisfied by, match confidence, meets the quality wanted, versions it allows;
- the trigger's missing recording: status and the version wanted;
- artist is monitored, album is monitored, track belongs to a collection (a collection picker);
- **Replication allowed now** (Storage): no budget allowance reached, no pause, inside the replication window.

Expressions reach `{{trigger.collection.*}}` (its fields and counts, as above), `{{trigger.requirement.*}}` and `{{trigger.missing_recording.*}}`, plus `trigger.album.monitored`, `trigger.album.complete_source`, `trigger.artist.monitored` and `trigger.track.collection_ids`.

**Actions** (27, group Collections; the fields and outputs of each are in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md), "Sonara Flow → Actions → Collections"):

| Action | What it does |
|--------|--------------|
| Create collection *(for a person)* | A collection of any kind, with monitoring and acquisition off unless you set them. By default an existing collection with the same name and kind is used instead. For everyone needs `collections.manage`. |
| Update collection, Pause monitoring, Resume monitoring *(for a person)* | Its name, description, monitoring, acquisition mode or profile; pausing or resuming it. |
| Add recording requirement, Remove recording requirement, Ignore requirement, Restore requirement *(for a person)* | Add by track, a recording from discovery, a MusicBrainz recording or an ISRC; remove what was added by hand or by a workflow; ignore or restore up to 500 at once. |
| Scan collection, Refresh artist discography, Refresh release metadata *(for a person)* | A collection's refresh, or fetching a catalog, within the catalog request budget. |
| Monitor artist, Stop monitoring artist, Monitor release, Change monitoring profile *(for a person)* | Monitoring needs to be on for the server. |
| Find missing recordings | The collection's missing recordings (nothing is downloaded). |
| List collection recordings, Find missing originals, Find missing music videos | Its owned recordings, those whose original isn't in the library, and those without a confirmed music video. Read-only. |
| Request authorized acquisition *(for a person)* | A missing recording from an authorized source when the person may request downloads (approval where the server asks), otherwise a wishlist entry. |
| Add requirement to wishlist *(for a person)* | Needs `library.stream`. |
| Preview collection completion *(for a person)* | The completion estimate, labelled as one. |
| Complete selected collection *(for a person)* | Asks for the missing recordings through the collection's acquisition mode; above the confirmation thresholds it needs a confirmed preview's id. |
| Request collection replication | `storage.manage`. A Sonara Storage replication of the collection's owned recordings. Unlike **Replicate…** on the collection's page, it starts by itself once estimated (now, or at the next billing period). |
| Prefer a storage location for a collection | `storage.manage`, system workflows. Streams its recordings from their copies on a location first (or stops), like *Switch storage provider*. |
| Generate streaming variants for a collection | `storage.manage`, system workflows. |
| Generate collection report | What happened over the last days: releases discovered, collections completed or incomplete, recordings acquired, requested and failed, replications, the nearly complete ones. It can notify you (always right away, whatever your digest says; never in test runs). |

- **Wait until it finishes.** Scans, refreshes, previews, completions and replications make a job. The step returns its `job_id`, `state` and `kind` at once, or with **Wait until it finishes** waits for the job, checked every minute without holding a worker, up to **Give up waiting after** (1 minute to 24 hours), and returns its result. A job that fails or is cancelled fails the step (`job_failed`); running out of time fails it with `timeout`.
- **Limits.** Requests and completions count toward the workflow's downloads per day, and never skip the authorized sources, approvals or the Collections limits. While the server's automatic acquisition is on, a workflow's automatic requests also count toward Collections' per-day and per-week limits, and are refused past them.
- A part of Collections that isn't available on the server fails the step with `not_supported`, naming it.
- Sonara Storage's move, copy, replicate and verify actions can also take a collection's owned recordings (`what: collection`).

**Album completeness.** *Album is complete* (the condition, `trigger.album.complete` and `trigger.track.album_complete`) and *Find missing album tracks* use Sonara Collections' count of the album against its edition's tracklist when Collections knows the edition (files that are temporarily unreachable still count as owned), and say where the answer came from: `complete_source` / `source` is `collections` or `tags`. Otherwise they compare track numbers with the album's tagged track count, as before. *Find missing album tracks* also lists `missing_positions` with disc numbers, positions and titles. Its Apple Music choice works now (it named a service that didn't exist); workflows saved with the old value keep working.

The official Collections templates are listed under [Templates](#templates).

## Quality

These steps work with [Sonara Quality](QUALITY.md) (Sonara 1.8.0 and later). They call the same Quality features as the app, with the same checks; nothing in Flow judges quality itself. A recording's files, its preferred file, profile assignments, fallback decisions, upgrade candidates and backups belong to everyone, so the actions that change them need `quality.manage` and run in **system** workflows only. Actions that only ask for something (an analysis, a check, an upgrade search or request, monitoring, a report) need `quality.use` and run anywhere. In system workflows, the steps marked *for a person* below need someone in **For whom**. Quality profile fields are pickers, removed when a workflow is exported. Test runs simulate every Quality action: nothing is queued, searched, approved or restored.

**Triggers** (group Quality). Quality job ids are `quality_job_id` (`job_id` stays a download's). Lists hold at most 100 ids, with the full `count`.

| Trigger | When | Data |
|---------|------|------|
| Audio analysis completed | Sonara measured a file. A scan sends one event with `count` and `track_ids` | `track_id`, `audio_file_id`, `quality_job_id`, `authenticity` (`no_indicators`, `possible_lossy_origin`, `likely_lossy_origin`, `confirmed_by_source`, `not_assessable`), `lossless`, `count`, `track_ids` |
| Audio analysis failed | A file couldn't be analysed (`undecodable`, `unsupported`). A storage outage never counts | `track_id`, `audio_file_id`, `quality_job_id`, `reason`, `count`, `track_ids` |
| Audio integrity check failed | A check found a damaged file. A scan sends one event with `count` and `track_ids` (`failure` only when every file failed the same way). A file whose storage didn't answer never counts | `track_id`, `audio_file_id`, `level`, `failure`, `trigger`, `quality_job_id`, `count`, `track_ids` |
| Suspected transcode found | The analysis suggests a lossless file came from a lossy source. A scan sends one event with `count` and `track_ids`. A heuristic: nothing is changed | `track_id`, `audio_file_id`, `verdict`, `confidence` (%), `codec`, `count`, `track_ids` |
| Recording below its quality profile | A recording's file fell below its profile's minimum (when it becomes so, not on every check). More than 20 at once make one event with `count` and no `track_id` | `track_id`, `profile_id`, `compliance`, `previous_compliance`, `tier_key`, `count`, `track_ids` |
| Quality target reached | A recording reached the quality its profile wants | `track_id`, `profile_id`, `tier_key`, `audio_file_id` |
| Quality fallback accepted | Someone accepted a lower-quality file permanently, or approved it as a temporary fallback | `track_id`, `audio_file_id`, `tier_key`, `permanent` |
| Quality fallback available | A search found only an acceptable or temporary alternative (from any source: a provider, the library, a duplicate, the Inbox), once per search for the recording's best. It comes instead of *Quality upgrade available* | `track_id`, `candidate_id`, `tier_key`, `tier_kind` |
| Quality upgrade available | A better file was found (`source`: `provider`, `inbox`, `library`, `duplicate` or `module`). One that's only acceptable or temporary sends *Quality fallback available* instead, unless something preferred is offered for the recording. A source's quality is only claimed until the file is downloaded and measured | `track_id`, `candidate_id`, `source`, `provider`, `tier_key`, `current_tier_key`, `requires_approval` |
| Quality upgrade needs approval | An upgrade waits for a person | `track_id`, `candidate_id`, `quality_job_id`, `reason` |
| Quality upgrade started | | `track_id`, `candidate_id`, `quality_job_id`, `strategy`, `automatic` |
| Quality upgrade completed | A verified file was added or swapped in: `promoted` says whether it's now the preferred one (false for keep both, never replace or another mastering). Upgrades never fire *Track imported* | `track_id`, `candidate_id`, `quality_job_id`, `audio_file_id`, `previous_audio_file_id`, `strategy`, `tier_key`, `previous_tier_key`, `verified`, `promoted` |
| Quality upgrade failed | An upgrade stopped; the current file and everything linked to it stay as they were | `track_id`, `candidate_id`, `quality_job_id`, `step`, `reason` |
| Preferred asset changed | The file a recording plays changed (`reason`: `upgrade`, `manual`, `rollback`) | `track_id`, `audio_file_id`, `previous_audio_file_id`, `reason` |
| Audio backup created | A replaced file was copied to backup storage and verified | `backup_id`, `track_id`, `audio_file_id`, `location_id`, `size_bytes` |
| Audio backup failed | A backup couldn't be made or verified; nothing that needed it was replaced. `reason` is a code: `checksum_mismatch`, `size_mismatch`, `missing`, `interrupted`, `location_unavailable`, or `no_backup_location` / `no_capacity` when none could be made (no `backup_id`, at most once a day per file); `message` says it in words | `backup_id`, `track_id`, `audio_file_id`, `reason`, `message` |
| Audio backups expiring | Backups reach the end of their retention within the notice period | `count`, `backup_ids`, `expires_before` |
| Audio backups expired or deleted | Backups reached the end of their retention or were deleted (`reason`: `expired`, `automatic_cleanup`, `cleanup` (a confirmed cleanup, which may include backups that hadn't expired) or `deleted`; `deleted` is false only for `expired`) | `count`, `backup_ids`, `deleted`, `reason` |
| Audio backup quota reached | Backup storage is full: replacements that need a backup wait. At most once a day per backup location | `location_id`, `used_bytes`, `quota_bytes` |
| Previous asset restored | A rollback brought a previous file back and made it preferred | `track_id`, `quality_job_id`, `audio_file_id`, `previous_audio_file_id`, `backup_id` |

Quality's events are about the shared library: personal and shared workflows receive them when their owner holds `library.view` and `quality.use`, and system workflows receive everything.

**Conditions** (group Quality) read what Quality stored; a new or changed recording is assessed first. They're empty when no shared profile applies, or when the owner lacks `quality.use` (*Quality searches left today* and *Room left for audio backups* too):
- the recording: *Quality tier*, *Quality tier kind*, *Quality profile compliance*, *Quality profile* (a picker), *Is a temporary quality fallback*, *Fallback accepted permanently*, *Quality upgrade available*, *Quality monitoring* (off, manual, automatic), *On the upgrade watchlist*, *Integrity*, *Lossless authenticity*, *Verified lossless*, *Effective bit depth (measured)*, *Has a verified backup of a replaced asset*;
- *Quality searches left today* and *Room left for audio backups*;
- the trigger's upgrade candidate: *Candidate is an improvement*, *Candidate needs approval*, *Candidate claims lossless*, *Candidate source*.

Expressions reach `{{trigger.quality_candidate.*}}`, `{{trigger.quality_backup.*}}` and `{{trigger.quality_job.*}}` (for owners with `quality.use`), and the recording's values under `trigger.track`.

**Actions** (13, group Quality; the fields and outputs of each are in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md), "Sonara Flow → Actions → Quality"):

| Action | Needs | What it does |
|--------|-------|--------------|
| Analyze audio quality | `quality.use` | Queues the analysis of a track's preferred file, or every file of it. |
| Verify audio integrity (Quality) | `quality.use` | Queues a check at the depth you choose: Container, Partial decode, Full decode (the default), Checksum or Comprehensive. |
| Search for a quality upgrade | `quality.use` | Searches the authorized sources, the Inbox and the library. Spends Quality's daily search budget (not the workflow's downloads); fails with `limit_reached:quality_searches` when none are left today, and gives `searches_left`. Nothing is downloaded by searching. |
| Request a quality upgrade | `quality.use` | Puts the track on the quality watchlist, optionally **Towards the profile** you pick (the picker lists shared profiles; a personal one can be given as an expression). Without `acquisition.request` (or towards a personal profile) it stays a request. Refused when the current file was accepted permanently. |
| Turn quality monitoring on or off *(for a person)* | `quality.use` | On means monitored to offer what's found, never automatic upgrades; turning it on for a recording set to automatic leaves it automatic. Turning it off needs `quality.manage` when someone else asked for it or a manager allowed automatic upgrades (the step fails with `forbidden`). |
| Generate quality report | `quality.use` | The last day, week or 30 days, counted over the recordings the person it acts for can see (acting as Sonara itself: the whole library). With **Send it**, the person it acts for (in system workflows without one, the quality managers) gets it as a notification, right away. |
| Set quality profile *(for a person)* | `quality.manage`, system | Assigns a shared profile to a track, an album, an artist, a library folder or the whole server. A personal profile is refused. |
| Accept quality fallback *(for a person)* | `quality.manage`, system | Accepts the current file permanently, or approves it as a temporary fallback. |
| Approve or reject an upgrade candidate *(for a person)* | `quality.manage`, system | Approving starts the upgrade (verified, compared and backed up first; approving a download also needs `acquisition.request`); rejecting can be for good (**Never offer it again**). The candidate starts as `{{trigger.candidate_id}}`. Approving a candidate that downloads counts toward the workflow's downloads per day, and the download is automatic: only from authorized sources, within the shared automatic acquisition limits. |
| Set preferred audio file *(for a person)* | `quality.manage`, system | Chooses which of a track's present files plays, or lets Sonara choose again. Never moves or deletes a file. |
| Back up audio file | `quality.manage`, system | Queues a protected, verified copy of the track's preferred file where Storage routes backups. Fails at once without a backup location; while the location is full, unreachable or paused, the backup waits. |
| Verify audio backup | `quality.manage`, system | Queues a checksum check of a backup. |
| Restore previous audio file | `quality.manage`, system | Starts a rollback from a backup (by default `{{trigger.backup_id}}`; empty: the track's most recent verified backup). The current file stays unless **Retire the current file** is on. With **Wait until it finishes**, a restore that fails fails the step. |

- **Wait until it finishes.** Analyze, Verify, Search, Back up and Restore return the quality job's `quality_job_id` at once, or with **Wait until it finishes** wait for it (checked every minute, up to **Give up waiting after**, 1 minute to 24 hours) and return its result. A job that fails or is cancelled fails the step (`job_failed`).
- **Downloads.** Approving an upgrade candidate that downloads counts toward the workflow's downloads per day (`limit_reached:daily_acquisitions` when none are left), and that download is automatic: authorized sources only, within the shared automatic acquisition limits (the server's automatic-upgrade switch doesn't apply to a person's approval). Other Quality actions don't count; downloads go through the acquisition engine with its permissions and approvals, and automatic upgrades through the shared limits.
- **Workflow origin.** Quality jobs, watchlist entries and searches a step starts keep the workflow's origin, so what they cause later (*Quality upgrade completed*, never *Track imported*) counts as caused by the workflow, and follows [Limits and loop protection](#limits-and-loop-protection). A workflow that reacts to completed upgrades sees the ones another workflow started only when it allows *Start from events caused by workflows*; Safe Quality Replacement and Hybrid Quality Streaming allow it.
- A part of Quality that isn't available on the server fails the step with `not_supported`, naming it.

The official Quality templates are listed under [Templates](#templates).

## Watch

These steps work with [Sonara Watch](WATCH.md) (Sonara 1.9.0 and later). They call the same Watch features as the app, with the same checks and the person's limits: following, reminders and the Discovery Inbox need `library.stream`; monitoring, targets, refreshes and reports need `collections.use`. Personal and shared workflows act for their owner, only on their owner's follows, targets, reminders and discoveries; in system workflows every Watch step acts *for a person*, chosen in **For whom**. Release, target and profile fields are pickers (a release field starts as the trigger's release, `{{trigger.release_group_id}}`), removed when a workflow is exported. Test runs simulate every Watch action. Nothing in Watch downloads: what's acquired goes through the existing actions (*Request authorized acquisition*, the acquisition queue) and their permissions, approvals and limits.

**Triggers** (group Watch). Catalog events fire once however many people follow or monitor the release. Dates keep their precision: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`, as known.

| Trigger | When | Data |
|---------|------|------|
| Release date changed | A catalog changed the expected date of a release to come (earlier, later or more precise). Both dates stay in the release's date history. A date given more precisely for a release that's already out is history only; another date for one that's out is a correction (*Catalog changed*) | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `old_date`, `new_date`, `old_precision`, `new_precision`, `confidence`, `provider` |
| Release delayed | A release's expected date moved later. *Release date changed* fires too | the same |
| Release cancelled or withdrawn | Its lifecycle became `cancelled` or `withdrawn`. Music already in the library stays | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `previous_lifecycle`, `lifecycle`, `provider` |
| Release out | A release became `released` (its day began) or `available` (a catalog lists its tracklist). A catalog listing isn't a download source: acquisition still searches authorized sources | `release_group_id`, `title`, `artist_id`, `musicbrainz_artist_id`, `lifecycle`, `release_date`, `date_precision`, `provider` |
| Catalog changed | Something changed in the catalog of what people monitor: an addition, update, removal or correction, an announcement from a feed (`confidence` `unconfirmed`), or an older release found late (`is_new_release` false) | `change_event_id`, `change_type`, `subject_kind`, `field`, `release_group_id`, `edition_id`, `artist_id`, `musicbrainz_artist_id`, `provider`, `confidence`, `is_new_release` |
| Collaboration discovered | An artist whose credits someone watches (a credit target) appears on another artist's release in one of the roles watched: featured, remixer, producer, composer, lyricist, writer, performer, vocalist, instrumentalist, arranger, conductor, mixer or engineer. Compilations aren't collaborations | `change_event_id`, `artist_id`, `musicbrainz_artist_id`, `collaborator_musicbrainz_artist_id`, `collaborator`, `role`, `release_group_id`, `title` |
| Music video discovered | A music video of a monitored artist or a watched channel was found. Videos have no reliable release dates: they're dated when found | `change_event_id`, `music_video_id`, `artist_id`, `track_id`, `kind`, `title`, `provider` |
| Monitoring check failed | A service kept failing for something monitored. Sonara keeps the last verified state and tries again later | `provider`, `reference_kind`, `reference_id`, `failures`, `error_code`, `next_attempt_at` |
| Monitoring budget reached | A daily monitoring budget ran out (`quota`: a service's own requests per day, `provider_requests_per_day`, or the catalog total, `catalog_requests_per_day`); the rest waits for the next run and nothing fails. At most once a day per budget | `quota`, `provider`, `limit`, `used`, `deferred`, `resets_at` |
| Your monitoring paused | You paused monitoring an artist or a target (`reason` `person`), or it was paused because you're over the server's limit (`cap`). Nothing was removed | `followed_artist_id`, `target_id`, `artist_id`, `musicbrainz_artist_id`, `name`, `reason` |
| Your monitoring resumed | Monitoring of an artist or target that was paused runs again | `followed_artist_id`, `target_id`, `artist_id`, `musicbrainz_artist_id`, `name` |
| Release coming up | One of your release reminders is due, `days_before` days ahead. Only releases with a known day get these | `release_group_id`, `reminder_id`, `title`, `artist_id`, `release_date`, `date_precision`, `days_before` |
| Release day | A release you're reminded of comes out today, in your time zone | `release_group_id`, `reminder_id`, `title`, `artist_id`, `release_date` |
| Discovery search match | One of your monitoring targets (a discovery search, a label, a song's versions, credits, a feed, a channel, a module's kind) found something new for you | `target_id`, `target_kind`, `item_key`, `release_group_id`, `external_recording_id`, `music_video_id`, `title`, `confidence` |
| External playlist changed | An external playlist you watch changed. Removals there never delete your music | `subscription_id`, `playlist_id`, `sync_run_id`, `added`, `removed`, `reordered`, `metadata_changed`, `replaced`, `newly_available` |

The first nine are about the shared catalog: personal and shared workflows receive them when their owner holds `library.view` and `collections.use`. The last six are personal and reach only the workflow of the person they're about. System workflows receive everything. The Collections triggers *New release discovered* (the announcement of a release to come), *New edition discovered*, *Artist discography updated*, *Album completed*, *Artist monitoring started* and *Artist monitoring stopped*, and **You**'s *Artist followed*, stay as they were.

**Conditions** (group Watch):
- the trigger's release: *Release type*, *Release types (primary and secondary)*, *Release lifecycle*, *Release date* (YYYY, YYYY-MM or YYYY-MM-DD as known), *Release date precision*, *Release date confidence*, *Days until the release* (day dates only, in the owner's time zone), *Release is confirmed*, *Release is upcoming*, *Release is out*, *Release is in the library*, *Release's artist is followed*, *Release is monitored*, *Release genres*, *Release's artist*. A release is there for owners with `collections.use` whose content restrictions let them see it. The choices leave out the values the API reserves but nothing sets: the precision `window`, the confidence `official` and the lifecycles `unavailable` and `archived`;
- *Artist is followed*;
- the trigger's monitoring target: *Monitoring target kind*, *Monitoring target is paused*, *Monitoring target priority* (only for its owner's workflows and system workflows);
- *Discovery confidence (0 to 1)*, for runs started by *Discovery search match*.

Expressions reach `{{trigger.release.*}}` (as above, with `title`, `artist`, `musicbrainz_release_group_id`, `announced_at` and `released_at`), `{{trigger.monitoring_target.*}}` and `trigger.artist.followed`. *Followed*, *monitored* and *in the library* are the workflow owner's.

**Actions** (11, group Watch; the fields and outputs of each are in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md), "Sonara Watch → Flow"):

| Action | Needs | What it does |
|--------|-------|--------------|
| Follow artist | `library.stream`; with **Also monitor**, `collections.use` | Follows an artist in the library, or one only on MusicBrainz (give its MusicBrainz id and a name), for news about their releases; optionally monitors it too, with a mode, a monitoring profile and what happens when something is missing. With **Follow** off it monitors without following. Following never acquires anything. Counts against the server's limits of followed and monitored artists. |
| Monitor any release | `collections.use` | Monitors a release from the catalog, in the library or not yet: it becomes a monitored release collection, refreshed, reminded of and completed as its acquisition mode, the server's switches and the person's permissions allow. Counts against the limit of monitored releases. |
| Monitor song for new versions | `collections.use` | A monitoring target for a song (a composition; by default the trigger's track's): new covers, remixes, nightcore and the other versions you pick, with a minimum confidence (0.5 to 1) and at most 1 to 50 versions. What's found goes to the Discovery Inbox. |
| Create discovery search | `collections.use` | A discovery search from filters written as JSON, as the API takes them: `genre`, `tag`, `primary_type`, `secondary_type`, `label`, `date_from`, `date_to`, `country`, `version_type`, `provider` (`musicbrainz` or `deezer`), with at least a genre, tag, label or version type, for example `{"genre": "synthwave", "primary_type": "album"}`. MusicBrainz's search can't filter by composer: monitor a composition instead (*Monitor song for new versions*). Checked at most once a day within the server's limits; matches go to the Discovery Inbox and start *Discovery search match*. |
| Refresh monitoring | `collections.use` | Checks a monitoring target, a monitored release or a followed artist again soon, within the catalog request budget. Something checked moments ago isn't asked again: the step returns `state` `recently_checked` and no job. |
| Apply monitoring profile | `collections.use` | Gives one of the person's monitoring targets a profile, or makes a profile their default monitoring profile (what isn't set on an artist, target or collection follows it). Empty: no profile. A profile waiting for review can't be applied. For a monitored artist or a collection, use *Change monitoring profile*. |
| Pause monitoring, Resume monitoring | `collections.use` | Pauses or resumes monitoring an artist, a target or a release: while paused nothing is checked or notified, and nothing is removed. Resuming something the server's limit paused works only when there's room. |
| Create release reminder | `library.stream` | Reminds the person before a release, up to five times, 0 to 365 **Days before** (0: on the day). Empty: the person's own reminder settings. Releases whose date is known only to the month or the year wait until the day is known. Reminders already set are kept. A release the person can't see fails with `not_found`. |
| Add discovery to wishlist | `library.stream` | Adds an item of the person's Discovery Inbox (a release, a version, a video…) to their wishlist, as the Inbox's Wishlist button does. The item starts as `{{trigger.item_key}}`. Nothing is downloaded. |
| Generate monitoring report | `collections.use` | The last 7, 30 or 365 days of the person's monitoring: upcoming releases of the artists they follow or monitor, what Watch discovered, reminders due and the most active artists, with a `text` ready for a notification. Releases the person's content restrictions hide are neither listed nor counted. |

- **Wait until it finishes.** *Refresh monitoring* and *Generate monitoring report* make a job and return its `job_id` at once, or with **Wait until it finishes** wait for it (checked every minute, up to **Give up waiting after**, 1 minute to 24 hours) and return its result. A job that fails or is cancelled fails the step (`job_failed`).
- **Limits.** Steps count against the person's limits like the app: followed and monitored artists, monitored releases, monitoring targets of each kind. Past a limit the step fails and says which. Monitoring an artist or a release needs monitoring turned on for the server (following and reminders don't, and targets made while it's off wait to be checked); refreshes spend the catalog request budget.
- **Workflow origin.** Targets and reminders a step makes are recorded with origin `flow`, and jobs keep the workflow's origin, so what they cause later counts as caused by the workflow and follows [Limits and loop protection](#limits-and-loop-protection).
- **Existing actions.** Monitoring an artist already in the library (*Monitor artist*), a collection's or monitored artist's profile (*Change monitoring profile*), adding to playlists, acquisition, quality and notifications use the actions that were already there.
- A part of Watch that isn't available on the server fails the step with `not_supported`, naming it.

The official Watch templates are listed under [Templates](#templates).

## Migration

These steps work with [Sonara Migration](MIGRATION.md) (Sonara 1.10.0 and later). They call the same services as the
Migration center, with the same checks: a person controls their own migrations, and `migration.manage` every
migration. Personal and shared workflows act for their owner; in system workflows every step acts *for a person*,
chosen in **For whom**. Migration and source fields are pickers (a migration field starts as the trigger's,
`{{trigger.migration_job_id}}`), removed when a workflow is exported. Test runs simulate every Migration action.

**A workflow can never approve a migration.** There's no approve action: a workflow can make a preview, but a person
reviews and approves it in the Migration center. The one standing approval is a sync your own workflow requests for
your own plan (**Request a migration sync**): like a scheduled synchronization, it applies by itself only when its
preview replaces or removes nothing. Jobs a step creates keep the step's origin, so the `migration.*` events they
cause later count as caused by the workflow and follow [Limits and loop protection](#limits-and-loop-protection).
Imported data itself starts workflows only as the migration's [automation
policy](MIGRATION.md#automations-while-importing) allows.

**Triggers** (group Migration). One event per job step, never one per record. Each carries `migration_job_id`,
`migration_source_id`, `adapter` (the source type, such as `subsonic`, `plex` or `spotify_export`) and `kind`
(`import`, `sync` or `rollback`; `export_bundle` for an export's); they're about the person who owns the migration and reach only that person's
workflows, and system workflows. They never carry credentials, addresses, paths, tokens or listening details.

| Trigger | When | Data |
|---------|------|------|
| Migration created | An import or sync job was created from a plan (a rollback sends Migration rollback started instead) | `plan_id` |
| Migration preview ready | The dry run finished and waits for approval; nothing was written | `records`, `matched`, `unmatched`, `conflicts`, `unsupported`, `destructive` (operations that replace or remove something), `expires_at` |
| Migration approved | A person approved the preview, or a scheduled sync or a sync the owner's own workflow requested was approved as its owner under that standing approval | `approved_by_id`, `automation_policy` (`suppress`, `defer`, `allow_selected`, `allow_all`) |
| Migration started | An approved migration began writing to Sonara | |
| Migration stage finished | One category finished a stage (fetch, match, apply, media or verify) | `category`, `stage`, `state` (`completed`, `completed_with_errors`, `failed`, `skipped`), `imported`, `matched`, `skipped`, `failed`, `review` |
| Migration records imported | A batch of records was handled (one event per batch of up to 1,000) | `category`, `stage`, `count`, `imported`, `matched`, `skipped`, `failed` |
| Migration needs review | A migration finished and left items for a person in the review queue | `review_items` (how many), `categories` (their categories, such as `playlists` or `history`), `kinds` (what they are, such as `unmatched_recording`, `ambiguous_listen` or `playlist_conflict`) |
| Migration paused | A person paused it, or it started waiting for something new; it resumes from its last checkpoint. Not sent again while it keeps waiting for the same reason | `reason`: `person` (someone paused it), `storage` (Sonara Storage is copying, or its job is paused), `window` (outside the transfer window), `source` (the source asked to wait, didn't answer, or another migration is reading it), `resources` (other migrations or a library scan are running) |
| Migration resumed | A paused or waiting migration runs again | |
| Migration quota reached | Its file copies wait at a limit instead (sent in place of Migration paused); the rest goes on by itself once the limit allows | `quota`: `quota` (the storage destination is full) or `budget` (Sonara Storage's budget or a restriction on background work holds the copies back) |
| Migration completed | Finished with nothing failed and nothing left to review | `imported`, `matched`, `skipped`, `duplicates_prevented` |
| Migration partly completed | Finished, but some records failed or wait for review | `imported`, `matched`, `skipped`, `failed`, `review` |
| Migration failed | Stopped with an error; what it imported stays | `step`, `error` |
| Migration rollback started | Rolling back a migration began | `rollback_of_id` |
| Migration rolled back | The rollback finished. Source files are never touched | `rollback_of_id`, `removed`, `restored`, `kept`, `review` |
| Migration sync completed | An incremental sync finished; what disappeared at the source stays in Sonara | `imported` (what's new), `updated` (what Sonara already had and took the source's changes), `removed_at_source` (what disappeared at the source) |

Exports aren't imports: they send none of these, except Migration paused when an export waits for other migrations or
someone pauses it, and Migration resumed when someone resumes it.

**Conditions** (group Migration), over the trigger's migration: *Migration source type*, *Migration kind*, *Migration
state*, *Migration step*, *Migration plan mode*, *Migration media mode*, *Migration automation policy*; *Migration is
approved*, *Migration can be rolled back*, *Follow-up automation not reviewed yet*, *Storage space and quotas permit
the migration*; *Records the migration found*, *Records imported*, *Records matched to Sonara's*, *Records that
failed*, *Items waiting for review (unresolved)* and *Records matched or imported without review (%)*.

**Actions** (13, group Migration). Each needs `migration.use`, and more where the table says:

| Action | Needs | What it does |
|--------|-------|--------------|
| Generate a migration preview | | Makes the dry run of a migration waiting for approval again, or a new one from the plan of the chosen migration or source. Nothing is imported: a person approves it in the Migration center |
| Start an approved migration | | Starts a migration a person approved to start later. One no person approved fails with `not_approved` |
| Pause a migration | | Pauses a queued, waiting or running migration (a running one stops after its current batch) |
| Resume a migration | | Queues a paused migration again, from its last checkpoint. One waiting for approval still needs a person |
| Retry a migration's failures | | Runs the parts of a finished migration that failed again; nothing is imported twice |
| Request a migration review | | Tells the migration's owner that items wait in the review queue (one notification per migration until read). Nothing is decided for them |
| Generate a migration report | | The report of a finished migration (what was imported, matched, skipped, failed and left for review), for the next steps; `not_finished` before it ends. Never paths or credentials |
| Request a migration sync | | An incremental sync of a plan (chosen through one of its migrations, or a source). In your own workflow, for your own plan, it runs like a scheduled synchronization: it starts by itself when its preview replaces or removes nothing, and otherwise waits for your approval. In a system workflow, or for someone else's plan, its preview always waits for a person's approval. While a migration of the source is waiting or running, it starts nothing and returns that migration with `already_running` (outputs `migration_job_id`, `state`, `kind`, `already_running`) |
| Reconcile a migration's collections | `collections.use` | Scans the collections a migration created, so completeness is counted against this library, never copied from the source. Monitoring and acquisition stay as they are |
| Request quality analysis of migrated media | `quality.use` | Queues Sonara Quality's analysis of the files the migration brought in, in batches of 1 to 1,000 (500 by default); asking again continues where it stopped. Output `requested`. Nothing is replaced because of it |
| Suggest monitoring from a migration | | Proposes artists the migration's data points to (followed, liked or most played at the source), up to 1 to 100 (25 by default), as Discovery Inbox items the person confirms one by one. Nothing is monitored or acquired |
| Request replication of migrated media | `storage.manage`; system workflows only | A Storage replication job for the library folders the migration adopted, to the chosen location, as a read replica, backup only or secondary copy. Storage's limits, allowances and approvals apply. `nothing_to_replicate` when it adopted none |
| Notify about a migration | | A notification (category Migration, opening the migration) to its owner, or to the owner and the migration managers |

A step whose source type this server can't use (a module's source type, once the module is off or no longer offers it)
fails with `not_supported` and says which.

The official Migration templates are listed under [Templates](#templates).

## Vault

These steps work with [Sonara Vault](BACKUPS.md) (Sonara 1.12.0 and later). They call the same services as the Vault
center. Every Vault step needs `vault.manage`, except the two restoration steps, which need `vault.restore`; the
permission is checked against the workflow's owner (or the person a system workflow's step names) when the step runs.
Test runs evaluate the conditions and simulate the actions.

**What a workflow can't do.**

- **Override protection.** Purging recordings, removing a library folder, replacing a file and the other [protected
  operations](BACKUPS.md#protected-operations) are protected inside Sonara whatever starts them. When the protection
  a step's operation requires can't be made, the step fails with `protection_blocked`; only a person can override it,
  in Vault.
- **Restore without a person.** *Request authorized restoration* runs only after *Request restoration preview* made a
  preview that is still valid, with **Confirm the restoration** on, and after an **Approval** step earlier in the
  workflow, whose *Approved* port leads to it, was approved in this run by someone who may restore (`vault.restore`).
  Otherwise it fails with `confirmation_required` or `approval_required`. Importing a workflow turns **Confirm the
  restoration** off.
- **Delete recovery points.** *Review expired backups* only reports what retention would remove.

**Pickers.** Policy, destination and recovery point fields are pickers (at most 200 choices; recovery points: complete
ones, newest first). Their values are removed when a workflow is exported and listed as settings to fill in, unless
they're expressions. Most default to the trigger's (`{{trigger.policy_id}}`, `{{trigger.point_id}}`).

**Triggers** (group Vault). About the server, so personal and shared workflows receive them only when their owner has
`system.manage`. Payloads hold ids, names, kinds, states, counts and sizes, never paths, addresses, object names or
keys.

| Trigger | When | Data |
|---------|------|------|
| Backup started | A backup job started writing a recovery point | `job_id`, `policy_id`, `policy_name`, `kind`, `categories`, `destination_ids`, `origin` |
| Backup completed | A backup finished, complete or partial | also `point_id`, `status`, `assets`, `bytes_total`, `bytes_new`, `duration_s` |
| Backup failed | A backup job failed; `will_retry` says whether it tries again | `job_id`, `policy_id`, `policy_name`, `kind`, `error`, `attempts`, `will_retry`, `origin` |
| Backup overdue | A policy has had no successful backup within its expected interval (once, when it becomes overdue) | `policy_id`, `policy_name`, `last_success_at`, `overdue_minutes`, `expected_every_minutes` |
| Backup verified | A recovery point passed a verification | `job_id`, `point_id`, `policy_id`, `policy_name`, `destination_id`, `level`, `checked` |
| Backup verification failed | Missing, damaged or undecryptable objects, or a broken chain | also `failed`, `error` |
| Restore test passed | A restore test's checks passed | `test_id`, `job_id`, `point_id`, `policy_id`, `policy_name`, `scope`, `duration_s`, `checks_passed`, `checks_failed`, `media_sampled`, `media_ok` |
| Restore test failed | A restore test failed or a check didn't pass | the same without the media counts, with `error` |
| Recovery point created | A point was written: scheduled, by hand, before an operation or before an update | `point_id`, `policy_id`, `policy_name`, `kind`, `status`, `categories`, `instance_complete`, `destination_ids`, `operation_id`, `created_at` |
| Recovery point expiring | Retention removes a verified point within 7 days (pin it to keep it) | `point_id`, `policy_id`, `policy_name`, `kind`, `expires_at`, `pinned` |
| Retention threshold reached | A policy reached 80 % of a limit (once a month) | `policy_id`, `policy_name`, `destination_id`, `points`, `removable`, `reason` |
| Backup limit reached | A storage, transfer or cost limit stopped a backup (once a month) | `policy_id`, `policy_name`, `destination_id`, `reason` (`quota_reached`, `transfer_limit`, `cost_limit`), `limit`, `used` |
| Recovery objective missed | A policy's recovery point or recovery time objective isn't met | `policy_id`, `policy_name`, `objective` (`rpo`, `rto`), `target_minutes`, `actual_minutes` |
| Restore completed | A restore finished, complete or partial; also when an administrator approves a whole-server restore | `restore_id`, `job_id`, `point_id`, `kind`, `source`, `status`, `restored`, `skipped`, `failed`, `duration_s`, `requested_by_id` |
| Restore failed | A restore stopped with an error | `restore_id`, `job_id`, `point_id`, `kind`, `source`, `error`, `requested_by_id` |
| Operation blocked by protection | An operation that requires protection didn't run because it couldn't be made | `operation_id`, `kind`, `requirement`, `reason`, `origin`, `actor_id`, `summary` |

**Conditions** (group Vault; ports *true* and *false*):

| Condition | True when |
|-----------|-----------|
| Verified backup exists | A complete recovery point that passed a verification exists (of the policy, holding the category you choose, no older than the age you choose). Gives `point_id` and `verified_at` |
| Backup age exceeds threshold | The newest complete point (of the policy) is older than the threshold, or there is none |
| Backup destination is available | The destination is turned on and reachable |
| Backup quota permits operation | Moving the given amount to (or from) the destination now stays within its storage, transfer and cost limits; otherwise it says why |
| Recovery point is protected | The point is pinned, or protected from removal until a later date |
| Recovery chain is valid | The point and every point it builds on are complete and undamaged |
| Restore test is overdue | The policy's last passing restore test is older than its interval, or there is none |
| Media asset has independent backup | The track's preferred file is stored on a destination that survives losing this server |
| Recovery objective is satisfied | The policy meets its recovery objectives now (`status`: `met`, `at_risk`, `missed`, `unknown`, with the reasons) |
| Operation requires protected recovery point | The kind of operation must be protected before it runs (with *Count best effort*, also when it's best effort) |

**Actions** (group Vault):

| Action | Needs | What it does |
|--------|-------|--------------|
| Create backup | `vault.manage` | Queues a backup of the policy, as **Back up now** does (its type, or full, incremental or differential). A policy that needs review fails with `needs_review` |
| Create operation recovery point | `vault.manage` | A recovery point of the database and configuration on the protected operations' destination, recorded as the workflow's own operation. Fails with `destination_unavailable` when it can't be made |
| Verify backup | `vault.manage` | Queues a verification of the point at the level you choose (*Checksums match* by default) |
| Schedule isolated restore test | `vault.manage` | Queues a restore test of the point into a temporary database (database and settings, a sample of media, or everything) |
| Pin recovery point | `vault.manage` | Keeps the point from retention: until someone unpins it, or for the time you choose |
| Generate backup report | `vault.manage` | Makes a backup summary, protection, restore test or usage report for the period, and optionally tells the administrators |
| Pause backup job, Resume backup job | `vault.manage` | Pauses or resumes a backup, verification or restore test (other jobs fail with `not_allowed`) |
| Request restoration preview | `vault.restore` | Works out what restoring a selection (JSON) from the point would change, with the conflict policy you choose ("Let me decide for each" isn't offered), for the owner or the person in **For whom**. Nothing is restored; the preview expires after an hour |
| Request authorized restoration | `vault.restore` | Starts a previewed restoration, only as described above. Outputs `restore_id`, `job_id` and `approved_by` |
| Review expired backups | `vault.manage` | Works out which points retention would remove now and why the others are kept, and tells the administrators when something would go. Removes nothing |
| Notify administrator | `vault.manage` | A Backups and recovery notification to everyone who manages Vault, with the severity you choose. Critical ones arrive at once, even for people who get Vault notifications as a digest |

- **Wait until it finishes.** *Create backup*, *Create operation recovery point*, *Verify backup* and *Schedule
  isolated restore test* return the Vault job at once, or with **Wait until it finishes** wait for it (checked every
  minute, up to **Give up waiting after**, 1 minute to 24 hours) and return its result, such as the backup's
  `point_id`. A job that fails or is cancelled fails the step (`job_failed`); running out of time fails it with
  `timeout`.
- **Trigger backup** (group System, `system.manage`) is still there. **Keep** chooses *Run Essential Protection*
  (its points are kept by its retention) or *One-off backup of the database and configuration* (to this server's
  folder; kept as long as operation points, 30 days by default, unless pinned). Without Essential Protection, or with
  it turned off, a one-off backup runs. A run already going is answered instead (`already_running`).

The official Vault templates are listed under [Templates](#templates).

## Time Machine

These steps work with [Sonara Time Machine](TIME-MACHINE.md) (Sonara 1.13.0 and later). They call the same services
as Time Machine's pages, with the same checks and limits.

**Personal workflows only.** Time Machine's conditions and actions can't be used in shared or system workflows:
publishing one with them is refused. Listening history is private, so these steps act only for the workflow's owner,
and because Flow's managers can open every workflow's runs, their outputs carry ids, day dates, codes and counts, never
titles, names or notes. The owner needs `library.stream` (and `playlists.create` to save a soundtrack as a playlist)
and Time Machine on, for the server and for them; otherwise the step fails with `timemachine_disabled`. A feature this
server doesn't have fails the step with `unavailable`. Test runs run the conditions and simulate every action.

**The owner's dates.** "Today", `last-month` and the like, and a notification's "once per day" are in the owner's time
zone, while schedules stay in UTC: a monthly schedule on the 2nd at 12:00 UTC runs on the 2nd everywhere.

**Periods.** Period fields take Time Machine's [periods](TIME-MACHINE.md#periods) written out: `day:2017-06-12`,
`week:2017-W24`, `month:2017-06`, `season:2017-summer`, `year:2017`, `decade:2010`, `range:2017-01-01..2017-03-31`,
`ago:10y`, `first-year`, `earliest`, `random`, `era:<id>` or `chapter:<id>`; also `last-week`, `last-month` and
`last-year` (the calendar week, month or year before the owner's today, worked out when the step runs). Written-out
periods and choices are checked when the workflow is published.

**Triggers** (group Time Machine). Each is about one person's history: it reaches that person's workflows (and system
workflows, which can start from it but can't use the steps below).

| Trigger | When | Data |
|---------|------|------|
| Memories available today | The daily run found plays with an exact date on today's date in earlier years (once a day, while **Do things on its own** is on) | `date`, `years`, `recordings` |
| Musical anniversary | A milestone happened on today's date in an earlier year: the very first known listen every year, other milestones every fifth year; at most three a day | `kind`, `subject_id`, `milestone_id`, `date`, `years` |
| Forgotten favorite found | A recording became a forgotten favorite (at most three per computation) | `forgotten_id`, `track_id`, `recording_key`, `plays`, `last_played_on` |
| Listening eras detected | An era analysis proposed new eras (once per analysis) | `analysis_id`, `era_ids`, `count` |
| Life chapter created | The person created a life chapter | `chapter_id`, `start_day`, `end_day` |
| Listening milestone reached | Plays of the last two days reached a milestone (at most three a run) | `milestone_id`, `kind`, `subject_id`, `date` |
| Historical soundtrack generated | A soundtrack snapshot was made (by the person, a workflow, a preset or On This Day) | `mix_id`, `snapshot_id`, `strategy`, `entries`, `references`, `origin` |
| Historical recordings missing | Recordings the person played can't play now (one event per computation) | `count`, `recording_keys` (at most 20), `track_ids` |
| Listening history imported | A Migration import or sync that changed the person's listening history finished (once per person and job) | `job_id`, `source_ids`, `events` (dated plays), `aggregates` (play-count totals), `first_day`, `last_day` |
| Forgotten favorite played again | The person played a forgotten favorite again in Sonara after Time Machine showed it | `forgotten_id`, `track_id`, `recording_key`, `date` |

The first computation of each list sends none of these, and neither does history an import brought, apart from
**Listening history imported**: imported listening is never treated as new.

**Conditions** (group Time Machine; ports *true* and *false*):

| Condition | Fields | True when |
|-----------|--------|-----------|
| Has listening history for a period | Period; At least (plays on most days, plays on some days, imported totals only) | The period's [coverage](TIME-MACHINE.md#where-the-history-comes-from) reaches that level. Gives `state`, `plays`, `start_day`, `end_day` |
| Recording played more than | Recording (a recording key or a track id); More than (plays); In the period (optional) | It was played more than that. Gives `plays` |
| Artist played more than | Artist (an artist's id); More than (plays); In the period (optional) | The artist's plays, credited like Statistics, are more than that (0 when your restrictions or exclusions hide the artist). Gives `plays` |
| Recording not played in N days | Recording; Days | It wasn't played in that many days. False when your history doesn't cover those days (`known` false). Gives `last_played_on` |
| Historical recording is available | Recording | It can play from the library now. Gives `track_id` |
| Has a verified equivalent | Recording; Accept (only the track that was played, any file of the same recording, also related versions I approved) | Something in the library plays for it under that rule (see [Playing recordings from back then](TIME-MACHINE.md#playing-recordings-from-back-then)). Gives `track_id`, `mode` |
| Listening era matches | Listening era (optional); Date (today when empty) | The date falls in that era, or in any of your eras (hidden ones don't count). Gives `era_id` |
| Life chapter matches | Life chapter (optional); Date | The date falls in that chapter, or in any of yours. Gives `chapter_id` |
| Period is older than | Period; Years | The whole period ended more than that many years before today. Gives `start_day`, `end_day` |
| Coverage meets threshold | Period; Days inside your history (%); Plays at least | Enough of the period's days lie inside your history's sources, with enough plays. Gives `percent`, `plays`, `state` |
| Person allows Time Machine notifications | | Time Machine, its notifications and the Time Machine notification category are on for the owner (false, not an error, while Time Machine is off) |

**Actions** (group Time Machine):

| Action | Fields | What it does |
|--------|--------|--------------|
| Generate historical soundtrack | Strategy (any but On This Day and Custom); Artist (for an artist journey); Periods (1 to 6, optional for an artist journey); Tracks (1 to 2,000); Save as a playlist, Playlist name; Wait until it finishes, Give up waiting after | Makes a [soundtrack](TIME-MACHINE.md#soundtracks). Gives `job_id`, `status`, `mix_id`, `snapshot_id`, `counts`, `playlist_id` |
| Generate On This Day collection | Date (today when empty); Tracks; Save as a playlist, Playlist name; Wait | Keeps On This Day as a soundtrack. Gives the same |
| Generate random historical mix | Strategy (not an artist journey); Seed (the same seed picks the same month); Tracks; Save as a playlist, Playlist name; Wait | A soundtrack of a random month with enough history. Gives the same |
| Save soundtrack as playlist | Generated soundtrack (a snapshot id); Playlist name | A new playlist from the snapshot (`playlists.create`). Gives `playlist_id`, `added`, `unmatched`, `skipped` |
| Find forgotten favorites | List up to (1 to 50); Wait | Computes your forgotten favorites. Gives `job_id`, `status`, `count` and, once done, `candidates` |
| Generate retrospective Rewind | Period; Name (the period's name when empty) | Saves a [Historical Rewind](TIME-MACHINE.md#historical-rewind). Never replaces a saved one. Gives `report_id`, `start_day`, `end_day` |
| Generate historical comparison | Periods (2 to 6); Compare (dimensions, optional) | A [taste comparison](TIME-MACHINE.md#taste-evolution). Gives `comparison_id`, `periods` |
| Create memory reminder | Title; Note; About the date; About the recording; Remind me on, or Or after (days) | Writes a [memory](TIME-MACHINE.md#memories) with a reminder, with the same checks as writing one yourself (it needs a title, a note or a recording). Gives `memory_id`, `remind_on` |
| Add historical recording to wishlist | Recording; Note | Adds it to your wishlist (an open entry for it is reused). Fails with `conflict` for a recording that plays from the library. Gives `item_id`, `status`, `created` |
| Look for a missing recording | Recording | The wishlist's **Find a source** for its entry. Gives `item_id`, `status`, `searching` |
| Send Time Machine notification | Title; Message; Send (once a day, a week, a month or a year, or every run); Key | A Time Machine notification (below). Gives `status` (`sent`, `held`, `duplicate`, `off`, `unavailable`, `importing`, `limited`), `notification_id`, `due_at` |

- **Notifications.** The only way a workflow sends a Time Machine notification is **Send Time Machine notification**.
  It follows the owner's choices: nothing unless they turned Time Machine notifications on, held during their quiet
  hours, nothing while one of their Migration imports runs, once per day, week, month or year in their time zone (per
  **Key**, to tell several notifications of one workflow apart), and at most ten a day from workflows. It never fails
  because notifications are off; its `status` says what happened. Put **Person allows Time Machine notifications**
  before work nobody would hear about. Flow's own in-app notification action doesn't follow Time Machine's choices.
- **Jobs and waiting.** A step that starts a Time Machine job (a large soundtrack, forgotten favorites) continues at
  once with `job_id`, or with **Wait until it finishes** waits for it without holding a worker, up to **Give up waiting
  after** (1 minute to 24 hours; then `timeout`). Saving a soundtrack as a playlist always waits. A job that fails or
  is cancelled fails the step (`job_failed`). Jobs a workflow starts count toward Flow's [recursion
  limits](#limits-and-loop-protection), like the events they cause.
- **Nothing is downloaded.** **Look for a missing recording** only searches the authorized sources through the
  wishlist; acquiring stays a separate step with its own approvals.

The official Time Machine templates are listed under [Templates](#templates).

## Blend

These steps work with [Sonara Blend](BLEND.md) (Sonara 1.14.0 and later). They call the same services as a Blend's
pages, under the Blend's lock, with the same checks and limits.

**Personal workflows only.** Blend's actions can't be used in shared or system workflows: a Blend exists only for the
people in it, and Flow's managers can open every workflow's runs. The actions run as the workflow's owner, who needs
`blend.use`, and their role in the Blend and the recordings they may see are checked when the step runs: a workflow can
never do what its owner couldn't do on the Blend's page. Someone who left, lost their role or may no longer use Blend
gets an error (`not_found`, `forbidden`, `permission_missing`), an archived Blend fails the step with `blend_archived`,
and while Blend is off it fails with `blends_disabled`. Outputs carry ids, codes and counts, never names, titles or who
likes or plays something. Test runs simulate every action. What a workflow changes in a Blend doesn't start the same
workflow again.

**Triggers** (group Blends). Every `blend.*` event reaches each participant's workflows once. A system workflow gets one
copy per participant, all with the same `occurrence_id`, so it should look for a distinct `occurrence_id` before it
acts.

| Trigger | When | Data |
|---------|------|------|
| Blend created | You created a Blend | `type` |
| Someone joined a Blend | Someone joined one of your Blends | `participants` |
| Someone left a Blend | Someone left one of your Blends or was removed | `participants` |
| Blend refreshed | A Blend you're in has a new playlist | `snapshot_id`, `trigger`, `tracks`, `new_tracks` |
| Blend refresh failed | A new playlist couldn't be made; the last one stays | `code` |
| Track suggested in a Blend | Someone suggested a track or another version | `recording_key`, `track_id`, `suggestion_id`, `kind` |
| Track approved in a Blend | A suggested track was approved | `recording_key`, `track_id`, `suggestion_id` |
| Shared favorite found | Everyone who takes part likes the same track (once per track) | `recording_key`, `track_id`, `participants` |
| Musical compatibility reached | The Blend's musical compatibility reached 50 or 75 for the first time | `threshold`, `score` |
| Blend discovery liked | Another participant likes a discovery | `recording_key`, `track_id`, `discovery_id`, `likes`, `participants`, `state` |
| Blend track unavailable | A track of the Blend can't be played anymore | `recording_key`, `track_id`, `state` |
| Blend track available | A track the Blend was waiting for is in the library now | `recording_key`, `track_id` |
| Blend milestone reached | A Blend reached a milestone, such as 100 plays or its first year | `kind`, `value`, `date` |
| Blend Rewind ready | The recap of a month, a year or all time is ready | `recap_id`, `kind`, `period_key` |

Every trigger also gives `blend_id` and `occurrence_id`. To wait until everyone likes a discovery, compare `likes` with
`participants`.

**Conditions** (group Blend). The trigger's Blend and its track give these fields; they have values in a personal
workflow whose owner is in the Blend and may see the recording, and are empty in system workflows and after the owner
left. Counts never say who.

| Field | Is |
|-------|----|
| Blend type, Blend status, Blend mode | As the Blend's settings say |
| Your role in the Blend | Owner, administrator, curator, participant or viewer |
| Participants of the Blend, Tracks in the Blend's playlist | Counts |
| Blend's playlist is out of date | Something changed since the playlist was made |
| Musical compatibility (0 to 100) | The Blend's score, only while you share your own |
| Days until the Blend ends | Empty for a Blend without an end date |
| Every participant likes the track, Participants who like the track, Participants who don't like the track, Participants who may vote | Votes on the trigger's track, in counts |
| Voting result of the track | Its state under the Blend's rule |
| Blend track can be played, Track is in the Blend's playlist | Whether it plays now, and whether it's in the current playlist |
| Status of the discovery | New, added, requested, available or rejected |
| Blend track | The track, for the other track fields |
| Blend track's quality profile compliance | As in [Quality](#quality) |

The trigger's Blend track also knows its missing recording in Collections
(`{{trigger.blend_track.missing_recording_id}}`), when you may see it, so **Request authorized acquisition** or **Add
requirement to wishlist** can take it. The field type `blend` picks one of your Blends; exporting a workflow removes it
and lists it in `needs_setup`.

**Actions** (group Blend). Each needs a right in the Blend, as its page does (see [BLEND.md](BLEND.md#roles)). The Blend
field defaults to `{{trigger.blend_id}}`.

| Action | Needs in the Blend | Fields | What it does |
|--------|--------------------|--------|--------------|
| Generate Blend | Make a new playlist | Blend; Wait until it finishes, Give up waiting after | Asks for a new playlist the way the page does. Gives `status`, `job_id` and, when it waited, `snapshot_id` |
| Refresh Blend playlist | Make a new playlist | The same | The same, only when the playlist is out of date (`up_to_date` otherwise) |
| Add track to Blend | Curate | Blend; Track (a recording key or a track id); Don't show that I added it | Adds it to the added tracks at once. Gives `status` (`added`, `already`); fails with `track_blocked` when a rule, a veto or somebody's exclusion keeps it out, without saying which |
| Remove track from Blend | Curate | Blend; Track | Takes it out of the current playlist; a later playlist may pick a generated one again. Gives `removed` |
| Create playlist snapshot | Curate | Blend; Title | Keeps a copy of the current playlist as it is now (at most 100 per Blend). An unchanged playlist isn't copied twice (`created` false). Gives `snapshot_id` |
| Add Blend track to collection | View | Blend; Track; Collection (a collection of the Blend, or another one); Collection of the Blend; Other collection | Adds the track; needs `collections.use` and the right to edit that collection. Gives `added`, `collection_id`, `requirement_ids` |
| Request authorized acquisition (Blend) | Suggest | Discovery | Requests a discovery that isn't in the library as the workflow's owner, with their permission, limits and approvals, and counts against the workflow's daily acquisitions. Gives `status` (`requested`, `already_requested`, `wishlist`, `in_library`), `request_id` |
| Notify participants | Suggest | Blend; Message; About the track; Key (`{{trigger.occurrence_id}}`); Send (once, once a day, a week or a month) | A **Messages from workflows** notification to everyone in the Blend; your name shows only if you let the Blend show it. With a track, only people who may see it get the message. At most 10 a day per Blend. Gives `status` (`sent`, `duplicate`, `limited`), `notified` |
| Generate Blend Rewind | View | Blend; Rewind of (a month, a year, everything); Month or year; Wait | Makes the recap. Gives `status`, `recap_id`, `job_id`, `kind`, `period_key` |
| Update Blend settings | Change settings | Blend; Mode; Weighting; Tracks in the playlist (10 to 500); Familiar music (%); Tracks per artist at most; Order; Refresh by itself; Automatic refreshes (pause or go on) | Changes only what you choose; never roles, privacy or who takes part. Gives `changed` |
| Archive Blend | Delete | Blend | Archives it, audited with the workflow's id. Gives `status` (`archived`, `already`) |

- **Asking too soon.** A new playlist asked for within the server's **Minutes between refreshes people ask for** waits
  for the moment it's allowed, up to an hour, without holding a worker; after that the step fails with
  `blend_refresh_too_soon`.
- **Jobs and waiting.** A step that starts a Blend job continues at once with `job_id`, or with **Wait until it
  finishes** waits for it, up to **Give up waiting after**. What a job causes (`blend.refreshed` …) stays within Flow's
  [recursion limits](#limits-and-loop-protection).
- **Nothing is downloaded by Blend.** **Request authorized acquisition (Blend)** goes through Collections' requests and
  the authorized sources, as the owner.

The official Blend templates are listed under [Templates](#templates).

## Insights

These steps work with [Sonara Insights](INSIGHTS.md) (Sonara 1.15.0 and later). A report that should only run every week
or month needs no workflow: reports have a schedule of their own. A workflow is for doing something with the result.

**Who may use them.** The steps act for the workflow's owner, or in system workflows for the person named in **For whom**.
That person needs `insights.use`, and every permission the numbers need, when the step runs. While Insights is off, for
the server or for them, a step fails with `insights_disabled`. The steps can't be used in shared workflows: whoever may
edit one could read its owner's numbers. For the same reason `report` is empty in a personal workflow while somebody else
tests it, or after somebody else published it, until the owner publishes it again.

**System workflows only use reports about the server.** A system workflow can make, keep and export reports and
dashboards that are wholly about the server (storage, traffic, costs, downloads, tasks). Anything about somebody's
listening, or from a module, is refused (`personal_data`).

**Triggers** (group Insights). All but the last are about one person and reach that person's workflows.

| Trigger | When | Data |
|---------|------|------|
| Achievement reached | You reached one of your achievements, with a play of today or yesterday and achievements turned on. Never because of an import | `key`, `value`, `achievement_id`, `date` |
| Listening streak | You listened on 7, 30, 100 or 365 days in a row (once for each streak) | `days`, `date` |
| Favorite artist changed | Another artist is your most played one of the last 90 days, with at least 10 plays | `artist_id`, `previous_artist_id`, `plays` |
| New genre discovered | You played music of a genre for the first time | `genre_id`, `track_id`, `date` |
| Report ready | One of your reports, or a dashboard you kept, is finished | `run_id`, `report_id` (empty for a dashboard), `scope` (`personal`, `administrative`), `warnings` (parts that couldn't be counted) |
| Report failed | One of them couldn't be made | `run_id`, `report_id`, `scope`, `code` |
| Export ready | A file you asked Insights for is ready | `export_id`, `kind`, `format` |
| Library completeness dropped | The library's completeness score (0 to 100) fell by the points set in Settings → Insights or more since the last day it was counted | `check`, `before`, `after` (scores), `missing` (incomplete tracks) |

Expressions can look these up: `{{genre.name}}` and `{{genre.family}}` (its parent genre) behind New genre discovered,
`{{artist.name}}` and `{{previous_artist.name}}` behind Favorite artist changed, and `{{report.title}}` behind Report
ready.

Some things are another group's triggers: a favorite you come back to is *Forgotten favorite played again* and round
numbers of plays are *Listening milestone reached* (Time Machine), storage, traffic and cost limits are Storage's, and
a better file for a recording is *Quality upgrade available*.

**Actions** (group Insights). Test runs simulate them; the steps behind them then get the numbers of the last run.

| Action | Workflows | Fields | What it does |
|--------|-----------|--------|--------------|
| Make a report | personal, system | Report; Send it to everybody who gets it; Send the notification; Wait until it's done, Give up waiting after | Makes one of your saved reports now. Gives `run_id`, `report_id`, `status`, `url`, `warnings`, `currency` and the report's numbers |
| Keep a dashboard as it is now | personal, system | Dashboard; Name; Keep it until I delete it (off: the newest 50 are kept); Send the notification; Wait | Keeps what the dashboard shows now, to read or export later. Gives the same, with `dashboard_id` |
| Make a file from Insights | personal, system | Of (a report that was made, a dashboard as it is now, or your listening history); Report, Dashboard or Time; Format (PDF, CSV, JSON, JSON Lines, PNG, SVG); Only this widget; Send the notification; Wait | Writes a file to the person's Exports page, where it stays a week unless the server says otherwise. Nothing is sent anywhere. A picture needs a widget; a listening history is CSV, JSON or JSON Lines, in personal workflows only. Gives `export_id`, `status`, `format`, `size_bytes`, `url` |
| Make a playlist from a report | personal | Report; Widget (empty: the first that lists tracks); Playlist to fill again (empty: a new one each time); Name of the new playlist; At most (1 to 500) | Puts the tracks a report listed into a private playlist, in the report's order. Tracks without a file here keep an open place in it. A playlist that is filled again loses its old tracks (its history keeps them). Also needs `playlists.create`. Gives `playlist_id`, `created`, `changed`, `added`, `without_file`, `url` |
| Make a statistics card | personal | Shows (a favorite, top tracks or artists, listening time, genres, days and hours, discoveries, taste profile, an achievement, a Blend); Achievement or Blend; Time; Design; Format (PNG or SVG); Send the notification | Draws a card and keeps it with your cards in Insights, without what you hide from others. It's shared with nobody: you do that yourself. The newest 100 that workflows made are kept. Gives `card_id`, `url`, `size_bytes` |

**A number of a report** is a step with three outputs. It compares a total of a report (**The number**), or how much it
changed since the period the report compares with (**How much it changed**, also **in %**), with an amount, and continues
on **True**, **False** or **Unknown**. Unknown means that the report doesn't have the number: a part that couldn't be
counted, or too little to compare with. It's never taken for 0.

**Numbers of a report.** Text settings and conditions can use a report's numbers behind the trigger **Report ready**
(`{{report…}}`) and behind a step that made one and waited for it (`{{nodes.<step>.report…}}`):

- `report.<widget>.<number>` is a total of a widget, for example `{{nodes.make.report.w1.plays}}`. The widget's id is in
  the list where you choose a widget. Write an id with a dash as `report["w-1"].plays`.
- `<number>_before`, `<number>_change` and `<number>_percent` are the earlier period's value and how much it changed (in
  points for rates and scores), when the report compares. `rows` says how many rows the widget lists, and `currency` what
  its amounts of money are in.
- In a condition, `expr:report.w2.cost_percent` greater than `20` is true when the cost rose by more than 20 %.
- `report.title`, `status`, `warnings`, `from`, `to`, `currency` and `url` are there, too.

What isn't known is empty, and a comparison with it is never true.

**Who sees the numbers.** They're read from the report when a step asks, with its owner's rights at that moment. They
aren't stored with the workflow's run, which people with `flow.manage` can open, unless a step writes them into something:
a message, a variable, a playlist's name. What the steps give holds ids, codes, counts and links.

- **Limits.** Each action counts toward the workflow's **From Insights per day** (25 by default); over it the step fails
  with `limit_reached:daily_insights`. A step that's tried again makes one report, never two.
- **No loops.** A report, file or kept dashboard that a workflow made keeps that origin: its **Report ready** or **Export
  ready** doesn't start the workflow that made it.
- **Waiting** doesn't hold a worker. After **Give up waiting after** (a minute to a day, an hour by default) the step fails
  with `timeout`; the report is made all the same.
- **Errors.** `not_ready` (the report isn't finished), `no_recordings` (nothing lists tracks), `nothing_left` (none you may
  see), `not_fillable` (a playlist that rules, an import or a Blend keep up to date) and `empty` (a card with nothing to
  show).

The official Insights templates are listed under [Templates](#templates).

## Visualizer

These steps work with [Sonara Visualizer](VISUALIZER.md) (Sonara 1.16.0 and later). They open, change and close the
Visualizer on your own devices, change the displays that follow them and switch lights.

**Who may use them.** The steps act for the workflow's owner, or in system workflows for the person named in **For
whom**, on that person's devices. That person needs `library.stream`, and `visualizer.use` for displays and lights.
While the Visualizer is off, for the server or for them, a step fails with `visualizer_disabled`. Steps whose part of
the Visualizer isn't there (lights the server turned off, for example) say so in the editor.

**Triggers** (group Visualizer). Each is about one of your devices and reaches your workflows.

| Trigger | When | Data |
|---------|------|------|
| Visualizer started | The Visualizer was opened on one of your devices | `device_id`, `device_type`, `preset_ref`, `mode` (`view`: in the full-screen player, `immersive`, `ambient`) |
| Visualizer stopped | It was closed | The same, and `seconds` |
| Preset changed | Somebody at one of your devices chose another preset. Changes made by a rule, a rotation or a workflow don't count, so a workflow can't start itself | `device_id`, `device_type`, `preset_ref`, `previous_preset_ref` |
| Display connected | A display or an overlay began to show what one of your devices plays | `session_id`, `device_id`, `role` |
| Display disconnected | A display or an overlay stopped showing it | `session_id`, `device_id`, `role` |
| Preset failed | A preset couldn't be drawn on one of your devices, and a simpler picture took its place | `device_id`, `device_type`, `preset_ref`, `code`, `backend` |

The data holds ids, preset references and codes, never a name. "The Visualizer went full screen" is **Visualizer
started**, only when **How the Visualizer is shown** is **Immersive**. The playback triggers say which device plays, so
"music started on the television" is **Track started**, only when **Kind of device** is **Television**.

**Conditions** (group Visualizer). They look at the device the trigger is about, else at the one that plays now, and at
the person's settings.

| Condition | Values |
|-----------|--------|
| Kind of device | Browser, Computer, Phone, Tablet, Television, Speaker, Something else |
| Theme | The name of the theme the person chose ("Sonara" is the one everybody starts with) |
| Light or dark | Dark, Light, As the device |
| Preset | The preset shown, from the trigger or from the player that is open now |
| How the Visualizer is shown | In the full-screen player, Immersive, Ambient |
| How the device draws | With the graphics card (WebGL 2), Simpler (Canvas), Lightweight, without a canvas |

When nothing is shown, or it can't be said, Preset and the two after it are empty. A song's **Energy**,
**Danceability** and **Loudness (LUFS)** are with the audio conditions.

**Actions** (group Visualizer). Test runs simulate them.

| Action | Fields | What it does |
|--------|--------|--------------|
| Open the Visualizer | Show it (in the full-screen player; immersive, over the whole window; ambient, a calm display); Preset (empty: what your settings and rules choose); Device | Opens the Visualizer on one of your devices, or changes how it is open there. Browsers go full screen only after a click: until then it fills the window and shows "Tap for full screen" |
| Close the Visualizer | Device | Closes it there. The music goes on |
| Choose a preset | Preset; Device | Shows a preset in the Visualizer that is open on one of your devices |
| Choose a collection of presets | Collection; Device | The collection's presets take turns there |
| Next preset | Change to (the next or the previous preset); Device | Changes to the next or the previous one |
| Set the Visualizer's colors | Colors (the preset's own, from the cover, from the theme, by genre, by time of day, made for each song, colors you choose); Chosen colors (one to six, like `#ff8800`); Over time (they stay, take turns, change with the beat); Device | Where the colors come from |
| Set intensity and brightness | Intensity (0 to 100 %), Brightness (10 to 100 %), Speed (10 to 200 %), at least one; Device | How strong, bright and fast the picture is. Your limits for flashing and motion still hold |
| Set the Visualizer's quality | Quality (Battery saver, Minimal, Low, Balanced, High, Ultra); Device | How much work the picture may be. The device's own setting stays as it is |
| Change displays | What (show a preset, show what the player shows again, set the brightness, disconnect them); Preset; Brightness; Displays that follow (empty: all your connected displays) | Changes the displays that are connected right now. Presets with strong flashing never start on displays by themselves |
| Lights on | Lights (empty: all lights you may use); With the music on (empty: the device that plays) | Lets the lights move with the music, in the colors of the picture |
| Lights off | The same | Ends the lights and puts them back as they were, where the light can do that |

Colors, intensity and quality hold while the Visualizer stays open on that device; none of your settings change.
**Device** is empty by default: the device that plays now. Displays and lights are ended or changed only for the
person the step acts for.

- **The device answers.** A step goes to the device over Sonara Connect, and only the tab that plays follows it. The
  step waits three seconds for the answer and succeeds when the device says that it does it. A browser that shows "Tap
  for full screen" counts as done (`result` is `needs_click`).
- **If the device can't do it**: **This step fails** (the default) or **Go on with the workflow**. Going on, the step
  gives `done: false` and the reason. The steps give `done`, `result` (`done`, `needs_click`, `off`, `not_open`,
  `unavailable`, `not_found`, `failed`), `device_id` and `device`; Change displays gives `done` and `displays` (how
  many were told), and the lights give `lights`, `light_ids` and `code` (`on`, `off` or `nothing_on`).
- **Presets with strong flashing** only start on devices where you allowed them, and never one of a kind you switched
  off in your Visualizer settings.
- **No circles.** What a workflow's step causes on the device (Visualizer started, stopped, preset changed, and for 30
  seconds also preset failed) counts as that workflow's doing: workflows don't start from it unless they allow events
  caused by workflows, and a workflow never starts itself.
- **Errors.** `device_offline` (the device isn't connected), `visualizer_no_answer` (it didn't answer: Sonara may be
  asleep there, or an older version), `visualizer_off` (switched off on that device), `visualizer_not_open`,
  `visualizer_unavailable` (what is open there has no Visualizer), `visualizer_not_found` (it couldn't load what it
  should show), `visualizer_failed`, `visualizer_disabled`, `visualizer_strong` (strong flashing isn't allowed on that
  device), `visualizer_kind_off` (a kind of preset the person switched off), `visualizer_no_display` (no display is
  connected), `lights_disabled` (lights are turned off on the server) and `not_available` (the server has no such
  part).

The official Visualizer templates are listed under [Templates](#templates).

## Logic

| Node | What it does | Outputs |
|------|--------------|---------|
| **If** | Checks a condition | `true`, `false` |
| **Switch** | Picks the first case whose value or condition matches | one per case, and `default` |
| **Filter** | Keeps the items of a list that match a condition | `out` (the kept items), `empty` |
| **For Each** | Runs the steps connected to `item` once per item (`item` and `index` are available there), a few at a time if you like | `item`, then `done` with every item's result |
| **Parallel** | Runs its branches at the same time, at most so many at once | `out` |
| **Merge** | Waits for every incoming branch (or continues on the first) | `out` |
| **Wait** | Pauses for a while | `out` |
| **Wait Until** | Checks a condition every so often (at least every minute) until it holds or a deadline passes | `met`, `timeout` |
| **Approval** | Asks people to approve or reject | `approved`, `rejected`, `expired` |
| **Stop** | Ends the run, as completed or failed | none |
| **Sub-workflow** | Runs another workflow with inputs and waits for it | `out`, `error` |

Branches that aren't taken are skipped, and a node whose every input was skipped is skipped too. Waits and approvals don't hold anything up: the run is parked and picked up again when it's time (checked about once a minute). For Each and Filter handle at most 500 items by default.

## Variables and expressions

Text settings can contain **expressions** in double braces: `Imported {{track.title}} by {{track.artist}} into {{library.name}}.` A setting that is exactly one expression keeps its type, so `{{nodes.find.items}}` is a list, not text.

**What you can refer to:**
- `trigger`: what started the run, for example `trigger.track.title` or `trigger.playlist.name` (things named by id, like `track_id`, are looked up as the owner sees them). Shortcuts: `{{track.title}}` means `{{trigger.track.title}}`, and the same goes for `library`, `playlist` and the other parts of the trigger.
- `vars`: the workflow's variables (set in the editor) and those set during the run by **Set variable**.
- `nodes.<node id>`: the output of an earlier step, such as `nodes.find.count`.
- `item` and `index`: inside For Each and Filter.
- `execution` (`id`, `started_at`, `workflow.name`, `test`), `user` (the owner's id, name and user name; empty for system workflows), `now`, and `system` (free disk space, download queue…).

**The language** is Sonara's own and deliberately small: paths (`a.b`, `a[0]`, `a["key"]`), text, numbers, `true`, `false`, `null`, lists, comparisons, `and`, `or`, `not`, arithmetic, and filters written `value | name(arguments)`: `lower`, `upper`, `trim`, `length`, `default(x)`, `join(", ")`, `first`, `last`, `round(n)`, `truncate(n)`, `date("%Y-%m-%d")`, `number`, `text`, `bool`, `unique`, `sort`, `split`, `replace`, `sum`, `abs`. It never runs Python, JavaScript or shell commands. Something missing is simply empty; it never fails a run. Expressions are limited in length and in how much work they can do, so a mistake can't hang the server.

**Transform nodes** reshape data: render text from a template, pick a value at a path, work on lists (first, last, count, join, sort, unique, slice), do arithmetic, and work with dates.

**Secrets** (a webhook's signing secret, a module's token) are stored encrypted, shown only as "set", never exported and removed from run logs.

## Approvals

An **Approval** node pauses the run and asks for a decision: people who hold a permission you choose (by default `flow.manage`), or people you pick by name. They get a notification and decide under **Flow → Approvals**, optionally with a note. The run continues on `approved` or `rejected`; if nobody decides before the deadline (three days by default), it continues on `expired`.

## Testing

**Test** runs the draft (or a version) without changing anything:
- actions that support it only describe what they would do ("Would add “Song” to “Gym”");
- read-only steps really run, so you see real data;
- waits don't wait, and approvals take the answer you choose (approved by default);
- you can give a sample: a track, album, artist or playlist, or a raw payload, used as what started the run.

Test runs never count toward limits, and anything they cause never starts other workflows.

## Runs and history

Every run is listed with its steps, their inputs and outputs (secrets removed), errors, retries and timings. A run is **pending** (queued), **running**, **waiting**, **awaiting approval**, **completed**, **partial** (finished, but a branch failed into a Failed output), **failed**, **cancelled**, **timed out**, or **skipped** (it didn't start: a rate limit, a cooldown, a duplicate event, or loop protection, with the reason).

You can cancel a run (waiting steps stop at once; a running step finishes first) or retry it with the same trigger on the current version. Finished runs are kept 30 days, failed ones 60.

**Failures and retries.** A step that fails can be retried automatically, with a growing pause between tries (30 seconds, then a minute, and so on, at most an hour); set this per node or for the whole workflow. Steps that only change Sonara's database are re-run safely after a restart; steps that reach the outside world (a webhook, a module, a player) fail as "interrupted" instead, and their retry policy decides.

## Limits and loop protection

Automations can trigger each other. Flow prevents runaway chains:

- **Events caused by a workflow don't start other workflows** unless those workflows allow it ("Start from events caused by workflows", off by default).
- When they do, a chain stops after a maximum depth (3 by default), and a workflow never starts again within its own chain. Those runs are recorded as skipped ("loop prevented", "too deep"), and the workflow shows a warning.
- The editor warns when enabled workflows could start each other in a loop, and explains how.
- The same event starts a workflow at most once.
- **What a workflow's jobs cause later counts too.** A download a workflow requests (or retries) keeps the workflow's origin, so the events of its finishing (download started, completed or failed, track imported, and what the import causes, collection events included) count as caused by the workflow and follow the rules above: a workflow that requests a download for every imported track no longer starts a loop. When someone asks for the same source outside a workflow, the download stops counting as the workflow's. Storage jobs, collection jobs and quality jobs (with the watchlist entries and searches a workflow starts) carry its origin the same way.

**Per workflow** (in its options, within the server's limits): runs per hour (60 by default), a cooldown between runs, how many of its runs may run at once (1 by default; more wait their turn), downloads per day (25 by default), reports, files, playlists and cards from Insights per day (25 by default), a time limit, a limit on actions per run, a default retry policy, and what happens after an action's last retry (stop the run, or let the other branches finish). A workflow that fails 5 times in a row, or hits its hourly limit 3 hours running, is **suspended** and its owner (for system workflows, the administrators) notified; resume it once it's fixed. Runs over a rate limit or cooldown are recorded as skipped (at most one row a minute per workflow, with a count). A run that goes over its actions or loop items fails with `limit_reached:<which>`, and one that goes over its minutes is timed out.

**Per server** (Settings → Flow, `flow.manage`):

| Setting | Default | Meaning |
|---------|---------|---------|
| Flow on | on | Off: no trigger fires and no run starts (waiting runs stay waiting) |
| Emergency stop | off | Like off, shown as an alert; running steps finish their current step, then stop |
| Runs at once | 4 | Across the server |
| Maximum depth | 3 | How many workflow-caused hops a chain may have |
| Actions per run | 200 | |
| Minutes per run | 60 | Running time, not counting waits and approvals |
| Runs per hour | 60 | The default for each workflow |
| Events from workflows start workflows | off | The default for new workflows |
| Items per loop | 500 | For Each and Filter |
| Acquisitions per day | 25 | Downloads; the default for each workflow |
| From Insights per day | 25 | Reports, files, playlists and cards made from Insights; the default for each workflow (`flow.daily_insights`, 0 to 1,000) |
| History | 30 days | Failures are kept twice as long |

**Fixed limits:** 300 nodes and 600 connections per workflow, 64 KB of settings per node and 1 MB per workflow; expressions up to 1,000 characters and 10,000 evaluation steps; conditions nested up to 10 levels; webhook bodies up to 64 KB; imported files up to 2 MB.

## Sharing

The owner (or someone with `flow.manage`) shares a personal workflow with people or roles:
- **view**: see it and its runs;
- **run**: also run it, if they hold the permissions its steps need;
- **edit**: also change and publish it. Their changes are recorded; the workflow still acts as its owner. So they can have
  it read what the owner listened to: play counts, when a track was last played, ratings, favorites and most played
  artists. Let only people edit it who may know that. People with `flow.manage` can do the same in everyone's workflows.

**System workflows** read the sums of everybody on the server. With two people, that tells one what the other played.

Sharing a workflow turns it into a shared one. System workflows aren't shared: everyone with `flow.manage` manages them. **Duplicate** makes your own copy (someone else's workflow becomes your personal one, without its secrets).

## Import and export

**Export** saves a workflow as a file (`<name>.sonara-flow.json`) you can keep, share or import on another server. The file never contains:
- secrets;
- things that only exist on your server, picked by id: webhooks, devices, playlists, playlist folders, people (including whom a system workflow's step acts for), library folders, subscriptions, Insights reports and dashboards, the Visualizer's collections and lights and presets of this server (those that come with Sonara stay in the file), other workflows (an expression that finds them, like `{{trigger.playlist.id}}`, is kept);
- anything about you: owner, shares, run history.

It lists what was removed (so whoever imports it is asked to choose again), the permissions its steps need and the modules it uses.

**Import** (Flow → Import) checks the file first: its format and version, its size (at most 2 MB), and its graph (unknown kinds of steps, broken connections or loops refuse it). Then it creates the workflow **switched off and unpublished**, owned by you. It's personal, unless the file is a system workflow and you have `flow.manage`. Before anything can run, you see a review:

- the permissions it uses, and which of them you lack (steps that need those would fail);
- what it can change for good, with its "permanently delete"-style options (and "change locked metadata too") already **turned off**: turn them back on in the editor only if you mean it;
- what it sends outside Sonara (webhooks, modules) and whether it can be started from outside (webhook triggers);
- modules it needs that aren't installed or enabled;
- the settings to fill in again.

**An imported workflow never runs before you've reviewed it, published it and turned it on.**

## Templates

Templates are ready-made workflows to start from (Flow → Templates, or when creating a workflow). They come from the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry) your server reads: the **official** ones, maintained in [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates) and signed with the Sonara project's key, and community ones. Each shows what it needs: permissions and modules.

Using a template downloads it (its checksum and signature are checked), then imports it exactly like a file: you get your own copy, switched off, with the same review and the settings to fill in (a playlist, a Discord webhook…).

**Official templates for storage, bandwidth and costs.** Eleven system workflows for hybrid setups, for Sonara 1.6.0 and later (see [STORAGE.md](STORAGE.md)). They never hold credentials or a storage location: those that need a location ask you to choose it when you use them.

| Template | What it does |
|----------|--------------|
| Hybrid Music Library | Keeps the music at home and a verified copy in the cloud. When a recording is imported, it checks the file is there, skips it when an identical verified copy is already in the cloud, checks the transfer allowance, makes a streaming variant (a step you turn on if you use variants), then uploads, verifies and registers the copy on your cloud location. With network-aware routing, remote listeners then stream the cloud copy and local ones the original. Files found by library scans follow the same path with an "on import" replication rule. |
| Cloud-hosted Favorites | When someone likes a track that has no cloud copy yet, copies it to your cloud location as a read replica, so favorites play from anywhere and survive a failure at home. |
| Cloud Bandwidth Saver | When the installation's cloud transfers reach 90 % of a monthly transfer alert, pauses replication, migration and cache warming until the next billing period, turns the cache's prefetching off and tells the administrators. Playback isn't paused. Needs a monthly transfer alert for the installation (Cloud Usage → Budget and alerts). |
| Remote Opus Streaming | When someone starts playing from outside the home network, switches their streaming quality to Standard, which the server encodes with its transcoding settings (Opus by default); back home it returns to Original. When the connection isn't known, nothing changes. |
| Local Lossless Playback | When someone plays a lossless recording on the home network, sets their streaming quality to Original, so they get the original file. Away from home, their quality stays as it is. |
| Overnight Cloud Replication | Every night at 01:00, copies everything in the library that isn't in the cloud yet (audio and music videos) to your cloud location. Files already there, or with the same content there, are skipped. Set a transfer window for replication (Settings → Storage → Background transfers) so a long first copy pauses in the morning and continues the next night. |
| Monthly Cloud Budget Protection | Warns the administrators as the estimated cloud cost approaches the installation's monthly budget; at 100 % it pauses every kind of background transfer until the next billing period. Playback isn't paused. The amounts are Sonara's estimates, not the provider's bill. |
| Automatic Provider Failover | When a storage provider stops answering, streams the copies on your backup location first and tells the administrators. Files stay in the library; nothing is marked missing. When the provider is back, run "Switch storage provider" with "Stop preferring them" (or a second workflow on "Storage provider recovered"). |
| Cache Frequently Played Music | When a remote track that has been played at least 10 times finishes playing, keeps it in the server cache, so it plays without another download and during an outage of its provider. |
| Remote Video Restrictions | When the day's cloud transfers reach 80 % of a daily transfer alert, suspends streaming from the location that holds your music videos for 24 hours; audio on other locations keeps playing and nothing is removed. Keep videos on their own location (a routing rule for music videos) for this to apply to them only. |
| Multi-user Bandwidth Management | When someone uses up their transfer allowance, switches them to Data saver so they keep listening with less bandwidth, and tells the administrators who it was and what the allowance did. |

**Official templates for Collections.** Nine workflows for [Sonara Collections](COLLECTIONS.md), for Sonara 1.7.0 and later. They never download on their own authority: requests go through the collection's acquisition mode, your permissions, the authorized sources, the Collections limits and the workflow's downloads per day. Collections, profiles and storage locations are chosen when you use them. Monitoring and automatic acquisition have to be turned on for the server. The existing *Find missing originals* template also covers missing originals; for a whole collection, use the action *Find missing originals*. Monitor Favorite Artists, New Release Day, Collection Budget Protection, Weekly Collection Report and Missing Music Video Collection have a version 1.1.0 for Sonara 1.9.0, listed with the Watch templates below under the names Watch gives them; this table describes their 1.0.0.

| Template | Kind | What it does |
|----------|------|--------------|
| Complete Nearly Finished Albums | personal | When an album you collect reaches 80 % and only a few recordings are missing, previews completing it, then requests the rest through the album's acquisition mode. |
| Monitor Favorite Artists | personal | An artist you add to your favorites is monitored, with the collection profile you choose. |
| Complete Favorite Albums | personal | An album you add to your favorites becomes a collection, and its missing tracks are requested with approval. |
| Automatic Discography Completion | personal | When a monitored artist's discography grows, requests the missing recordings within the Collections limits; otherwise tells you they wait. |
| New Release Day | personal | When a monitored release comes out, tells you, then applies its collection's acquisition mode. |
| Hybrid Cloud Collection | system | When a collection's recording arrives (verified), keeps the original, optionally makes a streaming variant (a step you turn on), and copies it to your cloud location for network-aware playback. |
| Collection Budget Protection | system | At 90 % of the estimated cloud budget, collection replication waits for the next billing period and the administrators are told. |
| Weekly Collection Report | personal | Every Monday: releases discovered, collections completed, recordings acquired and failed, what's missing and what's closest to complete. |
| Missing Music Video Collection | personal | Every Saturday, up to five recordings of a collection without a music video get their official video from an authorized source, within the workflow's own daily limit. |

**Official templates for Quality.** Ten workflows for [Sonara Quality](QUALITY.md), for Sonara 1.8.0 and later. Upgrades go through Quality's watchlist and the recording's profile, so searches spend Quality's budget and a file is replaced only as the profile allows (verified first, with a backup, or after approval). Restores keep the damaged file, and none of them deletes anything. Storage locations, and the person a system workflow acts for, are chosen when you use them.

| Template | Kind | What it does |
|----------|------|--------------|
| Automatic Quality Upgrades | personal | When a recording is imported, analyses it and, when it's a temporary fallback or below the minimum of its profile, asks Quality for a better version. |
| Flexible Lossless Collection | personal | When a collection's recording arrives, analyses it: a temporary fallback stays owned and its quality monitoring is turned on; one below the minimum goes on the upgrade watchlist. For collections whose profile asks for Flexible Audiophile. |
| Strict Lossless Collection | system | When Quality finds a candidate that doesn't claim lossless (an upgrade or a fallback), rejects it once. The recording keeps its file, its requirement stays unresolved and Quality keeps looking. For collections whose profile asks for Strict Audiophile. |
| Preserve Original Audio | system | When a recording is imported, a verified copy of the original goes to the backup location you choose and a streaming variant (the default Remote Opus 128 profile) is made for playback away from home. The original is never changed. |
| Safe Quality Replacement | system | After every upgrade, also one another workflow started, checks the new file again (Comprehensive); if it's damaged, the previous file comes back from its backup and the administrators are told, or told that it couldn't be restored. A backup that couldn't be made is reported too. |
| Automatic Corruption Recovery | system | When a file fails its integrity check, checks it again to confirm, then restores a verified backup when there is one, or (without one, or when the restore fails) asks Quality for a replacement; the administrators are told either way. |
| Hybrid Quality Streaming | system | When an upgrade completes, also one another workflow started, copies the recording with its variants to your cloud location; Sonara makes the new file's variants again after every upgrade. |
| Quality Budget Protection | system | At 90 % of the estimated cloud budget, pauses replication, audio backup and analysis transfers until the next billing period; at 90 % of a transfer alert, for 24 hours; the administrators are told. When the backup quota is full, they're told that replacements needing a backup wait. |
| Weekly Quality Report | personal | Every Monday at 08:00 UTC, the last week's quality report as a notification. |
| Backup Retention Manager | system | Before backups expire, checks each again and asks the administrators to review them; when backups expire and nothing deleted them, says what waits. Never deletes anything. |

**Official templates for Watch.** Eleven workflows for [Sonara Watch](WATCH.md), for Sonara 1.9.0 and later. Five are version 1.1.0 of Collections templates, under the names Watch gives them; three are Collections and Quality templates as they are; three are new. None downloads on its own authority: a release coming out is news, and what's requested goes through the collection's or the target's acquisition mode, your permissions and the server's limits. Dates keep their precision: reminders exist only for releases with a known day. Playlists are chosen when you use them.

| Template | In the template list | Kind | What it does |
|----------|----------------------|------|--------------|
| Automatic Release Day | New Release Day 1.1.0 | personal | When a release you follow or monitor comes out, tells you. When its recordings join a monitored collection from the catalog, tells you and applies the collection's acquisition mode (suggest, wishlist, ask for approval or download from authorized sources, within the limits). |
| Favorite Artist Monitor | Monitor Favorite Artists 1.1.0 | personal | An artist you add to your favorites is followed and monitored with the monitoring profile you choose, if the server's limits leave room. Their releases become a collection whose missing recordings follow the profile's acquisition mode. |
| Weekly Music Digest | Weekly Collection Report 1.1.0 | personal | Every Monday morning, your collections' week (releases discovered, collections completed, recordings acquired and failed, what's missing and closest to complete) and Watch's (upcoming releases of the artists you follow or monitor, recent discoveries, reminders, monitoring activity), as a notification. |
| Monitoring Budget Protection | Collection Budget Protection 1.1.0 | system | At 90 % of the estimated cloud budget, collection replication waits for the next billing period and the administrators are told. When a Watch monitoring budget runs out, the administrators are told how many checks wait for the next run (Watch makes them wait by itself and keeps the last verified state). A step that pauses all downloads is there, off. |
| Music Video Radar | Missing Music Video Collection 1.1.0 | personal | Every Saturday, up to five recordings of a collection without a music video get their official video from an authorized source, within the workflow's own daily limit. And you're told when Watch finds an official music video of an artist you monitor; your monitoring profile's video policy decides whether it's acquired. |
| Progressive Album Completion | Automatic Discography Completion | personal | As in the Collections table: when a monitored artist's discography grows, requests the missing recordings within the Collections limits. |
| Flexible Quality Release | Flexible Lossless Collection | personal | As in the Quality table: a recording that arrives as a temporary fallback stays owned and its quality monitoring is turned on; one below the minimum goes on the upgrade watchlist. |
| Hybrid Cloud Release | Hybrid Cloud Collection | system | As in the Collections table: a collection's verified recording keeps its original and is copied to your cloud location for network-aware playback. |
| Release Radar | Release Radar | personal | Recordings that arrive in the library for a collection you monitor (an artist's releases, a monitored release) are added to a playlist you choose, without duplicates. Watch's own Release Radar page and its weekly playlist are separate (see [WATCH.md](WATCH.md#release-radar)). |
| Upcoming Release Reminder | Upcoming Release Reminder | personal | When a release of an artist you follow is announced with a confirmed day, or its date becomes one, reminds you a week and a day before. Releases known only to the month or the year wait. |
| Discover New Covers | Discover New Covers | personal | When you like a song that's linked to a composition, watches it for new covers, acoustic and instrumental versions (confidence 0.9 and up, at most five). What's found goes to your Discovery Inbox. |

**Official templates for Migration.** Two personal workflows for [Sonara Migration](MIGRATION.md), for Sonara 1.10.0
and later. Cutover stays yours, and a sync that replaces or removes something always waits for your approval.
Migration also has eight plan templates (Plex to Sonara, Navidrome to Sonara and others), which set up a migration
rather than a workflow; they're described in [MIGRATION.md](MIGRATION.md#the-wizard).

| Template | Kind | What it does |
|----------|------|--------------|
| Post-Migration Quality Audit | personal | When a migration completes or partly completes, and it brought in audio (its media mode isn't metadata only or references only), asks Sonara Quality to analyze the imported files in batches of 500 and tells you how many were queued ("Quality audit started"). Format names from the old server never count as verified quality, and nothing is replaced. Needs `migration.use`, `quality.use` and FFmpeg. |
| Parallel Migration | personal | Every night at 03:00 UTC, requests a sync of the migration source you choose (for your own plan it applies by itself when its preview replaces or removes nothing, otherwise it waits for your approval in the Migration center; while a migration of that source is waiting or running, that night's request starts nothing and reports `already_running`); every Monday at 09:00 UTC, asks "Ready to cut over?". You mark the cutover yourself; switch the workflow off afterwards. Needs `migration.use`. |

**Official templates for Vault.** Sixteen system workflows for [Sonara Vault](BACKUPS.md), for Sonara 1.12.0 and
later. They never restore, delete or override anything: backups, verifications and restore tests run with the
policies and destinations you choose when you use them, restore tests restore into a temporary database and folder,
and the protection of destructive operations happens inside Sonara whatever starts it. Destinations, credentials,
keys, webhooks and policies are never part of a template.

| Template | What it does |
|----------|--------------|
| Daily Database Protection | Every night: backs up the database with the policy you choose and checks that it restores; in the morning, a critical notice when no verified database point is less than a day old. |
| Weekly Full Library Backup | Every Sunday: a full backup of the policy you choose, checked object by object, and the week's backup summary for the administrators. |
| Incremental NAS Backup | Every six hours: an incremental backup to your NAS when it's reachable; otherwise the administrators are told it was skipped. |
| Encrypted Off-site Backup | Every night: an encrypted backup to your off-site destination when it's reachable and within its limits, checked to decrypt; otherwise the administrators are told why it waits. |
| 3-2-1 Protection | Every night: a backup to an on-site and an off-site destination when both are reachable, checked, with a critical notice when the recovery objectives still aren't met. |
| Pre-update Recovery Point | Run it before an update: a full recovery point, checked that its database restores and kept for 30 days, then a notice that you can update. |
| Pre-migration Protection | When a migration is approved, a recovery point of the database first; when one fails, what to roll back or restore. |
| Safe Quality Upgrade | Before a quality upgrade is approved: makes sure the current file has a backup off this server (backs it up if not), then tells the library managers it can be approved safely. |
| Bulk Deletion Protection | Every morning: checks that purging tracks, deleting files and removing library folders still require a recovery point, and that the destination protecting them is reachable. |
| Monthly Disaster Recovery Drill | On the first of every month: a restore test of the newest verified point (database and a sample of media), then the restore test report. |
| Backup Integrity Monitoring | Every completed backup is verified against its checksums; a failed verification is reported, and a broken backup chain starts a full backup at once. |
| Backup Failure Notifications | Sends a webhook message when a backup fails for good, is overdue, or fails verification. |
| Recycle Bin Retention | Recovery points made before deletions are kept 30 days longer, once, so the recycle bin can still restore from them; every Monday, what retention will remove next. |
| Cloud Backup Budget Protection | Every night: a cloud backup only when the destination's storage, transfer and cost limits allow it; a usage report and a notice when a limit stops one. |
| Recovery Objective Monitoring | A missed recovery point objective starts a backup at once; a missed recovery time objective is explained; every morning, an early warning when a policy's objectives are at risk. |
| Restore Test Reporting | Every Monday: a restore test when the policy is due for one, then the week's restore test report. |

**Official templates for Time Machine.** Eleven personal workflows for [Sonara Time Machine](TIME-MACHINE.md), for
Sonara 1.13.0 and later. None needs setting up: use one and it arrives switched off, ready to turn on. Each needs
`library.stream` (Monthly Time Capsule also `playlists.create`), and their notifications go through **Send Time
Machine notification** after **Person allows Time Machine notifications**, so they follow your Time Machine
notification choices. Schedules are in UTC; the dates they work with are yours. Nothing is ever downloaded.

| Template | What it does |
|----------|--------------|
| Daily Memories | When Time Machine finds plays on today's date in earlier years (**Memories available today**, once a day with **Do things on its own** on), makes an On This Day collection of them. Years without data are left out. |
| Flashback Friday | Every Friday at 12:00 UTC, a representative soundtrack (40 tracks) of a random month with enough history, then a notification (once a week). |
| Forgotten Favorites | On the 2nd of every month, looks for forgotten favorites and, when there are some, tells you how many (once a month). |
| Ten Years Ago | On the 2nd of every month, when your history covers the 30 days around today's date ten years ago, a representative soundtrack of them (50 tracks), then a notification. |
| Musical Anniversary | Tells you when your recent plays reach a milestone, and on a milestone's anniversary (your very first known listen every year, other milestones every fifth year). |
| Artist Anniversary | On the anniversary of your first known listen to an artist you've played more than 50 times (an artist's first listen comes round every fifth year, see [Anniversaries](TIME-MACHINE.md#anniversaries)), a soundtrack of your journey with them (30 tracks), then a notification. |
| Monthly Time Capsule | On the 2nd of every month, when your history covers last month, saves a representative soundtrack of it (50 tracks) as a playlist and tells you. |
| Annual Musical Era | On 2 January, when your history covers last year, a representative soundtrack of it (100 tracks) and a notification. Turn on **Save as a playlist** in it to keep it as a playlist. |
| Restore My Memories | When recordings you played can't play in your library any more, tells you (once a day) so you can review them in Time Machine's missing recordings. A branch that adds each one to your wishlist comes switched off. |
| Then and Now | When Sonara Watch sees a release out by an artist you follow or monitor and have played more than 50 times, a soundtrack of your journey with them, then a notification. It starts from a Watch event, so it needs `collections.use` and a server where Watch checks catalogs. |
| Historical Rewind | When a Migration import of your listening history with dated plays finishes, waits 30 minutes for Time Machine to count it, then saves a Historical Rewind of the imported dates and tells you. |

**Official templates for Blend.** Five personal workflows for [Sonara Blend](BLEND.md), for Sonara 1.14.0 and later.
Each needs `blend.use`, and you choose the Blend where a template asks for one. Their messages go through **Notify
participants**, so everyone in the Blend sees them under **Messages from workflows**. Nothing is downloaded except
through **Request authorized acquisition (Blend)**, with your permission, limits and approvals.

| Template | What it does |
|----------|--------------|
| When Everyone Likes a Discovery | When everyone in a Blend likes a discovery: requests it from an authorized source if it isn't in the library, waits for it, looks at its quality, puts it into the Blend's shared favorites (or onto its watchlist when it didn't arrive or is below your quality profile) and tells the participants. Also needs `collections.use` and `quality.use`. |
| Refresh When Someone Joins | When somebody joins one of your Blends, waits a little (so several people joining together count once) and makes a new playlist with everyone's taste in it. |
| Weekly Blend Digest | Once a week, when a Blend has a new playlist, tells everyone in it what's new: how many tracks, how many of them are new and how well your music fits together. |
| Archive a Blend When It Ends | On the day you choose (after the party or the trip), keeps the last playlist, makes the Rewind of everything you listened to together, tells everyone and archives the Blend. You choose the date and the Blend. |
| Ask for Missing Tracks | When at least half of a Blend's participants like a discovery that isn't in the library, requests it from an authorized source. |

**Official templates for Insights.** Six workflows for [Sonara Insights](INSIGHTS.md), for Sonara 1.15.0 and later. None
of them downloads, deletes or shares anything. Schedules are in UTC; "last month" is in your time zone.

| Template | Kind | What it does |
|----------|------|--------------|
| Monthly Storage Report | system | On the 15th of every month, a storage report with the estimated and projected cost of the billing period. When the projected cost is over the monthly allowance, the administrators get what could save space and are asked whether background transfers should pause until the next billing period; without a yes nothing changes. Otherwise they get the numbers. Costs are Sonara's estimates, and need prices and a monthly allowance in Settings → Storage → Cloud Usage. |
| Library Completeness Watch | system | When the library's completeness falls, and at least 10 tracks are incomplete, scans the library folders and tells the library managers how far it fell. |
| A Dashboard, Every Month | personal | On the first of every month, keeps the dashboard you choose as it is at that moment, until you delete it, and tells you. |
| My Listening History as a File | personal | On the second of every month, last month's listening history as a JSON Lines file on your Exports page, and tells you. |
| A Playlist for Every New Genre | personal | The first time you play a genre, makes a playlist with that track and up to 20 similar ones from the library. Needs `playlists.create`. |
| A Playlist from Every Report | personal | When the report you name in the workflow's variables is ready and lists at least ten tracks, fills a playlist of yours with them; its old tracks are replaced. Needs `insights.use` and `playlists.create`. |

**Official templates for the Visualizer.** Six personal workflows for [Sonara Visualizer](VISUALIZER.md), for Sonara
1.16.0 and later. They change only what the Visualizer shows on your own devices, and your lights; none changes a
setting. Those that change an open Visualizer do nothing when it isn't open.

| Template | What it does |
|----------|--------------|
| Evening on the TV | When you start music on a television between 22:00 and midnight (your time zone), opens the Visualizer there as an ambient display with Aurora, at 30 % brightness, in the colors of the cover. At most once in six hours. |
| Metal Is Intense | When a metal song starts while the Visualizer is open, changes to Pulse at full intensity. |
| Particles for Nightcore | When a nightcore version starts while the Visualizer is open, changes to Stardust. |
| A Collection for a Playlist | When a song of the playlist you choose starts while the Visualizer is open, lets the presets of the collection you choose take turns. |
| Lights with the Music | When a song starts, the lights you may use move with the music on the device that plays; when your queue ends, they go back to how they were. Needs `visualizer.use` and lights an administrator added. |
| Tell Me About Failed Presets | A notification when a preset can't be drawn on one of your devices and a simpler picture took its place, also when a workflow chose it. At most once an hour. |

The registry also has templates for dashboards, reports and card designs, and for the Visualizer's presets,
collections, timelines and overlays, which aren't workflows (see [MODULES.md](MODULES.md#the-sonara-registry)).

## Module nodes

Modules can add their own **triggers** (the module starts workflows with its events) and **actions** (workflows call the module), shown in the editor under the module's name. An administrator grants these when installing the module (the permissions `automation:triggers` and `automation:actions`).

- Sonara only calls a module's action when the workflow's owner holds the permission the action declares, and sends the module the step's settings in a signed request.
- In test runs, a module action is either asked to describe what it would do (when the module supports it) or skipped.
- Events a module fires about a person only reach that person's workflows, and only if they share their activity with modules (Settings → Privacy).
- If the module is disabled or loses the permission, its nodes become unavailable: the editor says why, workflows that use them can't be published or turned on, and their steps fail. They come back when the module does.

For module developers, the protocol is in [MODULES.md](MODULES.md#automation-sonara-flow), and the SDKs implement it ([SDK.md](SDK.md)).
