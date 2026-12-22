# Troubleshooting

Start with `docker compose ps` and `docker compose logs -f api worker scheduler gateway`. Every API error includes a `request_id`; search the api logs for it.

## The stack does not start

| Symptom | Cause / fix |
|---------|-------------|
| `Set SONARA_DB_PASSWORD in .env` | Create `.env` from `.env.example` and set the password. |
| `api` stays `starting` / unhealthy | Check `docker compose logs api`. Common causes: database not reachable (wrong password after changing it — the bundled Postgres keeps the password from first start; change it inside Postgres or recreate the `postgres-data` volume), or a failed migration (the log shows the Alembic error). |
| `worker` / `scheduler` log "waiting for migrations" | They wait for the api to migrate the schema. Make sure the api is healthy. If you set `SONARA_AUTO_MIGRATE=false`, run `docker compose run --rm api migrate`. |
| `Sonara didn't start: the backup before updating couldn't be written: …` (after an update) | Before it updates the database, Sonara writes a recovery point to the backup folder, and it doesn't update without one ([BACKUPS.md](BACKUPS.md#the-pre-upgrade-backup)). The message says why: usually no free space, or the `PUID`/`PGID` user can't write to `SONARA_BACKUP_DIR` (`/data/backups` with the provided Compose file). Fix that and start again. "This server's backup folder is encrypted but its key can't be read" means the secret key changed (`SONARA_SECRET_KEY` or `/data/config/secret.key`): put the old one back. To update without the backup anyway, set `SONARA_VAULT_PREUPGRADE_BACKUP=off`, start, and set it back to `on` afterwards. |
| `Refusing to run Sonara as root` | `PUID`/`PGID` is `0`. Use an unprivileged user. |
| Port already in use | Change `SONARA_PORT`. |

## Setup wizard

| Symptom | Fix |
|---------|-----|
| "An administrator has already been created" | Someone (possibly you, in another tab) finished step 1. Sign in with that account to continue. If you lost the password: `docker compose exec api sonara reset-password <username>`. |
| "The setup token is incorrect" | Use the value of `SONARA_SETUP_TOKEN` from your `.env`. |
| "Path is outside the allowed library locations" | Library folders must be inside `/data/music` (or another `SONARA_LIBRARY_BASES` entry). Mount your music there in `docker-compose.yml`. |
| "Overlaps an existing library" (a downloads folder inside `/data/music`) | Libraries can't be inside one another. Mount the downloads folder next to your music, for example `/path/on/host:/data/obtained` on the api, worker and scheduler services, set `SONARA_LIBRARY_BASES=/data/music,/data/obtained`, recreate the stack, and choose `/data/obtained` as the managed library. Keep the host folder outside your music folder, or the music library scans the downloads too. |
| "directory is not readable by the Sonara process" | The `PUID`/`PGID` user cannot read the folder. Fix permissions on the host or adjust `PUID`/`PGID`. |
| "a managed library must be writable" | Managed libraries need write access for `PUID`/`PGID`, and the mount must not be `:ro`. |

## Sign-in problems

| Symptom | Fix |
|---------|-----|
| "Too many attempts" | Login is rate-limited per username and IP. Wait for the time shown. |
| Logged out immediately / cookies not kept | Behind HTTPS, make sure your proxy sends `X-Forwarded-Proto` and is within `SONARA_TRUSTED_PROXIES`/`SONARA_GATEWAY_TRUSTED_PROXIES`. On plain HTTP with `SONARA_COOKIE_SECURE=true`, browsers drop the cookie — use `auto`. |
| "Missing or invalid CSRF token" | Reload the page. If it persists, clear cookies for the site. |
| All users' IP addresses show the proxy's IP | Add your proxy to `SONARA_GATEWAY_TRUSTED_PROXIES`. |
| A Subsonic app says "Wrong username or password" | Subsonic apps sign in with an app password from Settings → Subsonic apps, never your Sonara password. More in [SUBSONIC.md](SUBSONIC.md#when-an-app-cant-connect). |

## System status shows a service as down

*Settings → System status* reports database, Redis, worker and scheduler health.

- **Worker/scheduler down:** check their containers; they publish a heartbeat to Redis every ~20 s.
- **Redis down:** background jobs pause; browsing and streaming continue.

## Library and metadata

- **The first scan after upgrading takes longer.** Sonara now records each file's tags (and genres) separately so it can resolve metadata by precedence. Files scanned before that are re-read once, even by an incremental scan.
- **A genre I deleted came back / a tag is ignored.** Deleting a genre that files are tagged with adds that spelling to the ignored list (shown in `GET /genres` as `ignored`). Remove it with `DELETE /api/v1/genres/aliases/{spelling}` or add it as an alias of another genre.
- **An edit didn't stick after a rescan.** Edited fields are locked and kept; check the field's lock in the editor. Album and artist renames keep the old name as an alias, so files tagged with the old name stay on the renamed album/artist.
- **MusicBrainz enrichment is slow or shows "MusicBrainz is busy".** MusicBrainz allows about one request per second, so a first pass over a large library takes hours; when it answers 503 the worker backs off and retries later. Progress: `GET /api/v1/metadata/enrichment`.
- **A track got the wrong MusicBrainz match.** Pick the right recording in the editor's MusicBrainz tab, or reject the match (it won't be looked up automatically again). Edited fields are locked and never changed by enrichment.
- **Last.fm shows as not configured.** Add the key in Settings → Integrations → API keys (or set `SONARA_LASTFM_API_KEY` for the api and worker) and add `lastfm` to the library enrichment providers. "API key is invalid" in the worker log stops Last.fm lookups until the key is fixed.
- **I don't want Sonara to contact MusicBrainz.** Remove `musicbrainz` and `coverartarchive` from the library enrichment providers (or turn enrichment off).
- **A track plays as the original although a lower quality is selected.** The stream response carries `X-Sonara-Transcode-Unavailable: true` when FFmpeg is missing or the transcode failed (see the API log). Lossy files already at or below the selected bitrate are never transcoded; `GET /api/v1/tracks/{id}/stream-info` explains the decision.
- **Other devices never appear in the Connect picker.** A reverse proxy in front of Sonara must pass WebSocket upgrades for `/ws/*`. If the proxy changes the `Host` header, set `SONARA_PUBLIC_URL` to the address in the browser, or the socket is refused as cross-site (the browser console shows a failed `/ws/connect`).
- **Lyrics don't appear.** `GET /api/v1/tracks/{id}/lyrics` shows the state. `lookup: "later"` means LRCLIB found nothing or failed recently (retried after 30 days or a day; editors can force a lookup). `lookup: "disabled"` means `lyrics.lrclib_enabled` is off. LRCLIB matches on title, artist and duration, so fix wrong tags first. A nightcore, sped up or slowed version LRCLIB has no lyrics for gets its original's lyrics retimed to it (source `lrclib_original`); if they drift, nudge the timing or open **Sync word by word**.
- **Lyrics only light up line by line.** Word-by-word needs word timings: LRCLIB has them for some songs (Sonara checks again every 30 days), enhanced LRC files have them, or sync them yourself with **Sync word by word** in the lyrics panel. Settings → Playback → Lyrics can also estimate words for lyrics timed by line (labelled as a guess).
- **Audio analysis says FFmpeg is missing.** The Docker image includes FFmpeg; a manual install needs `ffmpeg` on the worker's PATH. Status: `GET /api/v1/metadata/analysis`.
- **A track was put in the wrong mood or activity.** Dismiss it (review dashboard or the editor), or set the list yourself in the editor, which locks it. Analysis-based moods are estimates; turn them off with `background.auto_categorize`.
- **Duplicates found by sound don't appear.** Fingerprints need `fpcalc` (Chromaprint; included in the Docker image) and audio analysis turned on; identifier-based duplicates (ISRC, MusicBrainz) are found without it. Status: `GET /api/v1/metadata/analysis`.
- **I merged duplicates and want a removed file back.** Files moved on request are in `{SONARA_DATA_DIR}/trash/<date>/<library>/` with their library path; move it back into the library and rescan.
- **Two albums or artists should be one.** Use merge (album or artist page → Merge). Merges can't be undone, so check the selection first.
- **Someone lost their authenticator app.** A recovery code works in place of a code. Without one, an administrator turns two-factor sign-in off for them (Settings → Users, or `DELETE /api/v1/users/{id}/2fa`); they can set it up again afterwards.
- **Single sign-on returns to the sign-in page with an error.** The message names the problem. `provider_misconfigured`: the issuer in Settings → Single sign-on must match the provider's discovery document exactly. `token_rejected`: check the client id, the client secret (Settings → Single sign-on, or `SONARA_OIDC_CLIENT_SECRET`) and that the provider has `<SONARA_PUBLIC_URL>/api/v1/auth/oidc/callback` as a redirect URI (without `SONARA_PUBLIC_URL`, the address the browser used). `no_account`: link the account from Settings → Account first, or allow automatic registration. `expired`: the sign-in took over 10 minutes or was finished in another browser.
- **A webhook stopped sending.** After five failed deliveries in a row it turns itself off and you get an account notification; the last error is shown next to it. Fix the address and turn it back on. Webhooks to a local service need `notifications.allow_private_networks`; this server's own address (localhost) is always refused.
- **A restricted user can't find some music.** Check their content restrictions (Settings → Users → Edit): hidden explicit tracks and library-folder limits apply everywhere for that user, by design.

## Backups and recovery (Sonara Vault)

See [BACKUPS.md](BACKUPS.md). Vault → Active jobs says what each job waits for, and Vault → Protection health lists the
open alerts.

| Symptom | Cause / fix |
|---------|-------------|
| A backup is *Partial*: "some files were skipped to stay within a budget", or the alert "quota reached" | A destination's quota, or the policy's *Most storage to use*, *Most data to send each month* or *Most to spend each month*, was reached: the files not yet stored were skipped. Raise the limit (the policy's Budgets, or the destination's quota), keep fewer points (the policy's retention), or add a destination. When the database itself didn't fit, that destination's copy failed. Costs are estimates from Storage's prices. |
| A job says "Waiting for the transfer window", "Waiting: a storage or transfer limit was reached" or "Waiting for another Vault job to finish" | Storage's background transfer settings (Settings → Storage → Background transfers: the backups window, a pause, *Jobs at once*), a location's budget or allowance, or *Vault jobs at once* hold it back. It continues by itself when allowed. |
| "Sonara is protecting this first; it continues when that's done." (`protection_pending`) | The operation (a purge, a file deletion, a replacement…) needs more than can be protected at once (over 50 files or 2 GiB, or a new database point), so Vault protects it in a job. The website tries again by itself for about three minutes; otherwise send the same request again after the job in Vault → Active jobs finishes. |
| An operation is blocked by its protection (`protection_blocked`) | Nothing was deleted. Vault → Protected operations shows why: the destination where operations keep files is missing, turned off, unreachable or paused (Storage → Background transfers), a file is missing or unreadable, or storing failed. Fix that (Vault → Destinations → **Test connection**) and try again. With the reason `policy_failing`, a policy that blocks protected operations while its backups fail names itself: once its next backup succeeds, they run again (**Run now** on the policy in Vault → Policies). Otherwise an administrator can change the operation's requirement (Vault → Settings → Protection for risky operations) or **Override** the blocked operation with a reason, then send it again within 30 minutes. |
| A restore test says **Couldn't run here** | Sonara's database role may not create databases, which restore tests (and restoring recordings, playlists and other database items from a point) need. Allow it in PostgreSQL: `ALTER ROLE <role> CREATEDB;` with the role in `SONARA_DATABASE_URL`. The PostgreSQL in the provided Compose file runs as its superuser and doesn't need this. |
| "Save a copy of the key first (recovery kit, recovery passphrase or offline key)…" when adding or encrypting a destination | An encrypted destination off this server needs a key with a recovery copy, or its backups couldn't be read after losing this server. In Vault → Settings → Encryption keys, download the key's recovery kit, set a recovery passphrase or add an offline key, then try again. A key rotation waits for the same ("Waiting for the new key's recovery kit, passphrase or offline key"). |
| Garbage collection waits ("Waiting for a backup to finish", "Waiting for another change to finish", "Waiting: the server is in recovery mode") | It never deletes while a backup or protection job runs, while another job holds the destination, or in recovery mode. It continues by itself. Space comes back only for objects no point has needed for 24 hours. |
| Garbage collection fails with the alert about a broken backup chain | A manifest at the destination can't be read, so nothing was deleted. **Verify now** the destination's points to find the damaged one. |
| A backup waits with "Garbage collection is running on this destination" | It continues a few minutes later, when garbage collection is done. |
| `sonara vault restore` or `sonara restore` refuses: a worker, the scheduler or other connections are running | Stop Sonara first, keeping the database and Redis: `docker compose stop gateway web api worker scheduler`. |
| After a whole-server restore, nothing runs on its own and a banner says Sonara is in recovery mode | That's on purpose: review Vault → Recovery mode and approve production activation. Apps need new API keys and Subsonic app passwords unless the restore kept them (`--keep-credentials`). |

## Time Machine

See [TIME-MACHINE.md](TIME-MACHINE.md). Time Machine → Settings → **Counting and other work** lists its jobs and why
one waits.

| Symptom | Cause / fix |
|---------|-------------|
| "Time Machine is turned off on this server", or apps get 409 `timemachine_disabled` | An administrator turned it off (Settings → Time Machine → **Time Machine on this server**; `details.reason` is `server`). Nothing was deleted; turning it on brings everything back. |
| "You turned Time Machine off" (409 with `details.reason` `person`) | **Turn Time Machine on**, or Time Machine → Settings → **Use Time Machine**. |
| Time Machine isn't in the account menu | It needs `library.stream`. |
| "Time Machine is counting your listening history" and some numbers are missing | The first count after you open Time Machine, after **Count again** or after a large import runs in the background; pages work meanwhile and the numbers appear when it's done. A job that says it waits for a free slot waits for others' Time Machine jobs (**Time Machine jobs at once**, 1 by default). An era analysis started meanwhile waits for the count. |
| A large soundtrack or a long Historical Rewind takes a while | Soundtracks reading more than six months of uncounted plays, and Rewinds of more than 400 days or 100,000 plays, are built in the background; the page shows the progress. |
| A period says it's only partly covered, or warns about gaps, paused history, plays known only to the day or unknown durations | The numbers are what Sonara knows. Import the missing history through [Migration](MIGRATION.md#imported-listening-history), check Settings → Privacy → **Imported listening history** → **Show in Time Machine**, and see [Where the history comes from](TIME-MACHINE.md#where-the-history-comes-from) for what each warning means. Pauses are known only from 1.13.0 on. |
| Imported history doesn't show in Time Machine | **Show in Time Machine** is off, or that source is left out (Settings → Privacy → Imported listening history). Play counts without dates never appear in a period. |
| No Time Machine notifications | They're off until you turn on **Send Time Machine notifications** (Time Machine → Settings). Then check: your **Quiet hours** (they wait until those end), the **Time Machine** category in Settings → Notifications, and **Do things on its own** (memories of the day and anniversaries need it; reminders don't). Nothing is sent while one of your Migration imports runs, a notice more than 48 hours late is dropped, and each one is sent only once. |
| A memory's reminder never came | Reminders are Time Machine notifications, so notifications must be on; one due in your quiet hours arrives when they end. A reminder whose day passed more than a week ago is no longer sent. |
| An anniversary never came | Only your very first known listen has an anniversary every year; every other milestone, first listens of artists included, every fifth year. At most three a day; milestones you left out or can't access are skipped; **Do things on its own** must be on. An import that moved the milestone's date moves its anniversary too. |
| A forgotten favorite says "Not certain" and is never announced | Your recent listening may be missing: history collection was off or paused lately, or nothing was recorded in that time. |
| Share buttons are missing | The server's **Sharing** setting is off (Settings → Time Machine), you're a demo guest, or that page can't be shared (life chapters aren't). |
| A share reads "A recording you can't access" (or album, artist) | The recipient's own library restrictions hide it; the share never gets around them. |
| "This share isn't available" | The owner stopped sharing it, deleted it (a memory), or sharing was turned off on the server. |
| Historical playlists or recovery points say Vault access is needed | They need `vault.use`, which restricted users and demo guests don't have. **Around a date** in the historical library needs no Vault access. |
| A recovery point takes long to open in the historical library | Opening it builds an index and may download its catalog, within Vault's transfer windows and budgets. Vault → Active jobs shows the job. |
| Memory images are missing after a restore | The policy's points don't include kept originals (Essential Protection and Minimal Storage don't). See [BACKUPS.md](BACKUPS.md#official-profiles). |

## Blend

See [BLEND.md](BLEND.md). A Blend's Overview says what a new playlist waits for and why the last one failed.

| Symptom | Cause / fix |
|---------|-------------|
| "Blend is turned off on this server", or apps get 409 `blends_disabled` | An administrator turned it off (Settings → Blend → **Blend is on for this server**). Nothing was deleted; turning it on brings everything back. |
| Blends isn't in the account menu, or **New Blend** says you can't start Blends | Opening Blends needs `library.stream`, starting one `blend.use` (restricted users and demo guests don't have it). Demo guests can't join Blends at all. |
| "Not enough data yet" instead of a score or a number | Too few people, not compared yet, or too little listening: a score needs about 50 plays or 10 likes on both sides, and people who turned **Musical compatibility** off aren't compared. Missing information is never counted as different taste. Listen more, or wait for the next comparison. |
| The playlist doesn't refresh | It's **Paused**, refreshes **Only when asked**, or is waiting for its time (at most one automatic refresh an hour by default, in the Blend's time zone). Blend jobs wait for a free slot (**Blend jobs at once**, 1 by default), and a worker started with its own queue list must include `blend` ([CONFIGURATION.md](CONFIGURATION.md#sonara-blend-blend)). **New playlist now** works again a few minutes after the last one (409 `blend_refresh_too_soon` says when). |
| A new playlist failed and the old one is still there | That's on purpose: the last good playlist stays. The Blend says why and what to do; see [When it can't be made](BLEND.md#when-it-cant-be-made). After a failure you can always try again. |
| The playlist is shorter than asked, or leans on each person's own favorites | Not enough tracks fit the rules (loosen them), or the tastes have little in common. The playlist says which. |
| An invitation link says it doesn't work | It ran out, was used up or taken back, the Blend was archived, its maker left or may no longer invite, links were turned off on the server, or it's for another server's address. Every such link gives the same answer; ask for a new one. |
| A guest link says "This link doesn't work" | Its time is over, it was used up or taken back, or whoever made it left or may not make guest links right now. Make a new one. A guest who closed the tab without **Remember me on this device** can't get back to what they entered; with uses left, the link makes them a new guest. |
| A guest page says "This Blend can't be opened now" | The server's **Guests** or the Blend's **Allow guests** is off ("Guests are turned off on this server."), the Blend ended, Blend is off, or the server is in maintenance. For a guest who joined, also: their time is over or they were removed. |
| No compatibility score, while there are enough people | Someone shares less since the last comparison (the score waits for the next one), or the Blend is archived and nothing was found before. |
| A challenge can't be made | The page says what's missing, for example "It takes at least three votes by people who show their name and numbers." People in questions must show their name and share statistics; viewers can't start challenges; **Guess the song** needs FFmpeg; a Blend has at most 20 open challenges. |
| `module_failed:<key>` on a playlist, a cover or statistics | A module's extension didn't answer in time, failed, was turned off or answered something that doesn't fit. Sonara used its own way. Check the module's page (Settings → Modules) and its deliveries; the next playlist asks it again. |
| A reconstruction finds nothing | Nobody shares listening history, earlier years and favorite tracks, too few people played anything then, or the history doesn't cover that time. Pick another time; the reconstruction says how much of it is covered. |
| A kept Blend playlist can't be edited or shared | It follows the Blend. Use **Share as a playlist** on the Blend's playlist, or turn keeping off and keep it as an ordinary playlist. |

## Insights

See [INSIGHTS.md](INSIGHTS.md). **How this is calculated** on every page explains each number, and Insights → Settings → **Open data quality** checks yours.

| Symptom | Cause / fix |
|---------|-------------|
| Statistics is gone | [Insights](INSIGHTS.md#where-it-is-and-turning-it-off) took its place, and old links lead there. To have the Statistics page back, turn off Insights → Settings → **Use Insights**. |
| Numbers differ from those before 1.15.0 | Statistics, Rewind and Time Machine count alike since 1.15.0, so a few numbers changed: the most active day goes by listening time, an artist's time includes songs you skipped, and recordings outside the library count among the different tracks. No play was added or removed. See [the list](INSIGHTS.md#when-numbers-differ-from-earlier-versions). A Rewind saved before says so; **Count it again** brings it up to date. |
| Numbers differ from Last.fm, ListenBrainz or another service | They count by other rules and know other plays. Imported plays count here only while **Count in Statistics and Insights** is on (Settings → Privacy → **Imported listening history**). |
| "Not enough data" | There are fewer than 20 plays to work a share, a rate or a change out from. Choose a longer period. |
| "Not known", or a chart begins in the middle | It wasn't recorded at that time. Devices, what started a song, delivered quality and more are [recorded since 1.15.0](INSIGHTS.md#recorded-since-1150), and imports often don't say. It isn't filled in later. |
| A day has more than 24 hours, or plays seem to be there twice | Usually an import brought plays Sonara already had. **Data quality** shows them. Leave that source out (Settings → Privacy → **Imported listening history**), or undo the import in [Migration](MIGRATION.md). |
| Pages are slow after the update to 1.15.0 | Everyone's history is counted again once in the background, up to 20 people an hour. The numbers are right meanwhile. If it doesn't end, check that the worker is running (Settings → System status) and that a worker with its own queue list includes `timemachine` and `insights`. |
| "This takes too long to count while you wait" | **Count in the background**, choose fewer days, or a simpler filter. An administrator can raise **Longest wait for a number**. |
| Too many questions (429 `rate_limited`) | A person may ask 60 new questions a minute by default. Wait a moment, or have an administrator raise the limit. |
| A report or file waits | Jobs wait for a free slot (**Background jobs at once**, 1 by default). A worker started with its own queue list must include `insights` ([CONFIGURATION.md](CONFIGURATION.md#sonara-insights-insights)). While Insights is off, for the server or for you, they wait until it's on again. |
| A report or file couldn't be made | It says why. Often it counts too much: choose a shorter period or fewer widgets, then **Make it again**. If only one part of a report failed, the rest is there. |
| A scheduled report doesn't come | Check that **Make it by itself** is on (copies and imported reports start with it off), and the time zone beside it. Times the server missed while it was off are made up for once, not each. |
| A file is "Not kept any more" | Files are deleted after seven days by default. Make it again. |
| Names are drawn as `[…]` in a picture or a PDF | No font on the server has those letters. An administrator can [add one](CONFIGURATION.md#fonts-for-pictures-and-pdf-files). |
| "This link doesn't work" | It ended, was taken back, or wasn't copied whole: the part after `#` is needed. Or links are turned off on the server (**Links anyone can open**), Insights or the listening history of whoever shared it is off, or they may no longer share. The page doesn't say which. Ask for a new link. |
| A shared page says "Open the link again" | The page was reloaded. Open the link you were given once more. |
| Something shared says it isn't shared any more | Whoever shared it stopped, its time is over, or they hid or deleted something it still counted. |
| Something you share says **Closed** | Nobody sees it now. You hide something that you didn't hide when you shared it, so share it again; or this server, your settings or your account don't allow it at the moment. |
| Sharing with a link isn't offered, or is refused | An administrator has to allow **Links anyone can open**, you need `insights.use`, and your listening history and Insights must be on. With fewer than 20 plays there's nothing to show. |
| Plays don't arrive at Last.fm or ListenBrainz | Settings → Integrations → **Scrobbling** says what's wrong. Plays are sent when they end, and only if you heard half of the track or four minutes. Private sessions, plays from Subsonic apps and plays while **Collect listening history** is off aren't sent unless you turn that on. **Not sent** lists what the service refused. |
| Last.fm can't be connected | The server needs an API key and its shared secret (Settings → Integrations → API keys). Last.fm makes new keys only for accounts with Last.fm Pro. |
| Every play arrives twice at Last.fm or ListenBrainz | Your Subsonic app sends them too. Turn off **Include plays from Subsonic apps**, or scrobbling in the app. |
| Deleting plays is refused | Either there are more plays now than you were shown (look again, then confirm), or Sonara Vault can't make the backup it has to make first. The message says which, and nothing was deleted. See [Protected operations](BACKUPS.md#protected-operations). |
| "Insights needs a connection" | Without a connection, only pages you opened on this device before show their last numbers. Signing out deletes them. |
| A server page shows numbers from some time ago | That part couldn't be counted just now, so its last numbers are shown with their time. Storage and library numbers are measured once a day. |
| Costs don't match the bill | They're estimates from what Sonara saw and the prices in Cloud usage. Enter the provider's current prices, and the bill's amount once it's there. See [STORAGE.md](STORAGE.md#cloud-usage). |

## Visualizer

See [VISUALIZER.md](VISUALIZER.md#troubleshooting). **About this picture** in the picture says what it follows and
how the device draws it.

| Symptom | Cause / fix |
|---------|-------------|
| There is no Visualizer button | You (Visualizer → Settings → **Show the visualizer**) or the server (Settings → Server → **Visualizer**) turned it off, or your account can't play music. See [Turning it off](VISUALIZER.md#turning-it-off). |
| The picture doesn't react on an iPhone or iPad | There Sonara plays without Web Audio, to keep music going in the background. Switch on **Equalizer, crossfades and volume normalization** (Settings → Playback → **On this iPhone or iPad**), or let the picture follow the [stored analysis](VISUALIZER.md#stored-analysis). |
| The picture doesn't follow the stored analysis | It has to be on for the server (**Prepare songs when asked**). The server reads a song first; if that never ends, check that the worker runs (Settings → System status) and that a worker with its own queue list includes `analysis` ([CONFIGURATION.md](CONFIGURATION.md#sonara-visualizer-visualizer)). A song on a storage location that can't be reached waits for it. |
| "Only silence comes from it" with music from a bucket | The browser may read the sound only with the bucket's CORS: Settings → Storage → the location → Streaming → **Bucket CORS** ([STORAGE.md](STORAGE.md#streaming-modes)). |
| The picture is black, or a lighter picture runs instead | The preset was too much for the device. Choose a lower **Quality**, **Test this device**, or set **Drawing** to **Canvas** ([When a device can't keep up](VISUALIZER.md#when-a-device-cant-keep-up)). |
| A preset doesn't start by itself any more | It stopped three times on that device. Visualizer → Settings → This device → **Stopped too often here** → **Let it start again**. |
| A preset asks before it starts, or a workflow fails with `visualizer_strong` | It flashes strongly. **Allow and show it** on that device, or choose another ([Flashing and motion](VISUALIZER.md#flashing-and-motion)). |
| An imported preset looks different | Not every part of a MilkDrop, Shadertoy or ISF file can be drawn here. The import says what was left out ([Importing presets](VISUALIZER.md#importing-presets)). |
| OBS shows nothing | Check the whole address (the part after `#` is needed, and a new address stops the old one), that **Overlays** are on for the server and for you, and that nothing private plays ([Adding it to OBS](VISUALIZER.md#adding-it-to-obs)). After a restore of the whole server, make a **New address**. |
| A display says "Displays are switched off" | **Other screens may follow my player** (Visualizer → Settings → **Privacy**) or the server's **Displays** is off. |
| Lights don't react | **Use lights** has to be on for the server, the light **Switched on** and open to you. **Check** it, and look at "Last switched off". After a restore lights are off until an administrator switches them on ([Lights](VISUALIZER.md#lights)). |
| A workflow's Visualizer step fails with `visualizer_no_answer` or `visualizer_not_open` | The device didn't answer (Sonara may be asleep there, or an older version), or the Visualizer isn't open there. Let the step **Go on with the workflow** ([FLOW.md](FLOW.md#visualizer)). |

## Resetting

- Reset a password: `docker compose exec api sonara reset-password <username>`.
- Start completely fresh (**deletes all Sonara data, not your music**): `docker compose down -v` and remove `SONARA_DATA_PATH`.

## Getting help

Open an issue with: Sonara version (`/api/v1/system/info`), platform, relevant log lines (secrets are redacted automatically, but double-check), and the `request_id` of failing requests.
