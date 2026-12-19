# Sonara Migration

Sonara Migration brings what you built in another music app into Sonara: playlists, smart playlists, likes, ratings,
followed artists, listening history and play counts, and on a whole server also accounts, libraries and audio files,
monitored artists and quality preferences. It reads exports, streaming accounts, listening services, media servers,
folders, storage buckets and Sonara's own bundles, and it exports your data again in open formats.

**Nothing changes before you approve.** Connecting a source and choosing what to import writes nothing. Sonara reads
the source, shows a preview of every change, warning and destructive step, and imports only after a person approves
that exact preview. Flow can prepare a preview but can never approve one. Only synchronizations you set up to run on
their own (on a schedule, or from your own workflow) apply without you, and only when they replace or remove nothing.

**Sonara reads; it never writes back.** Migration is one way, from the source into Sonara: nothing is ever written to
the app or server you're leaving, and disconnecting a source never contacts it. The only files a migration ever deletes
are originals an administrator explicitly chose to move.

**Your files stay where they are.** On a server migration Sonara uses the audio files in place, read-only, by default.
Copying goes through [Sonara Storage](STORAGE.md) and verifies every copy; moving files needs an administrator's
explicit authorization and is never the default.

**Imported history is kept apart.** Plays from another service are marked as imported, never become live plays, never
set off milestones or scrobbles, and you decide whether they count in Statistics and Insights, Rewind and
recommendations.

**Automations hold back.** Imported likes, playlists and plays don't start workflows, notifications or downloads unless
you allow it, and what was held back can be offered for your approval afterwards.

- [Who can do what](#who-can-do-what)
- [Sources Sonara can read](#sources-sonara-can-read)
- [Connecting a source](#connecting-a-source)
- [The Migration center](#the-migration-center)
- [The wizard](#the-wizard)
- [What each category imports](#what-each-category-imports)
- [Matching and identity](#matching-and-identity)
- [Metadata and artwork](#metadata-and-artwork)
- [Automations while importing](#automations-while-importing)
- [Preview and approval](#preview-and-approval)
- [Jobs, progress and failures](#jobs-progress-and-failures)
- [The review queue](#the-review-queue)
- [Imported listening history](#imported-listening-history)
- [Server migrations](#server-migrations)
- [Synchronization and cutover](#synchronization-and-cutover)
- [Rollback](#rollback)
- [Reports and history](#reports-and-history)
- [Exports](#exports)
- [Sonara bundles](#sonara-bundles)
- [Credentials and privacy](#credentials-and-privacy)
- [Limits](#limits)
- [Automating it](#automating-it)
- [For administrators](#for-administrators)
- [What isn't available](#what-isnt-available)

## Who can do what

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `migration.use` | Standard users, library managers, administrators | The Migration center; connecting **personal** sources (exports, streaming accounts, listening services, playlist files, personal Sonara bundles) and importing into your own account: playlists, smart playlists, favorites, ratings, followed artists, play counts, listening history, wishlist, collections, monitoring (it arrives paused) and preferences; your review items; rolling back your own migrations; exporting your data |
| `migration.manage` | Administrators | Everything above, plus **server** sources (media servers, Lidarr, beets, folders, storage buckets, server bundles); user mappings (other people's data); the library-wide categories (accounts, audio files, storage, recordings, metadata, artwork, custom tags, quality preferences, automations, lyrics, music videos, settings); every way of handling files; choosing and approving destructive steps, such as replacing playlists; letting every automation react to imported data; everyone's jobs, review items, reports and rollbacks; server exports; the Migration settings |

Other permissions still apply on top:

- Adopting, copying or moving audio files also needs `library.manage`; steps that go through Sonara Storage need
  `storage.manage`.
- Deciding a metadata difference in the review queue needs `metadata.edit` or `migration.manage`.
- Analyzing imported audio needs `quality.use`; reconciling collections needs `collections.use`.

Restricted users and demo guests can't use Migration, and API keys never reach it (see
[DEVELOPERS.md](DEVELOPERS.md#sonara-migration)).

**Personal and server sources.** A personal source is used only by the person who connected it, administrators
included: only they can test it, read what it offers, plan it, preview it, approve it, start, resume or retry its jobs,
and use their uploads. An administrator who can see someone's personal source can still pause, cancel or roll back its
jobs, nothing more. Another person's upload is invisible to everyone else. A personal source always imports into its
owner's account, so another person's data reaches Sonara only through a server source that an administrator connected
and an explicit [user mapping](#accounts).

## Sources Sonara can read

Each source type says what it can import, category by category: **Supported**, **Partly supported** (with the reason),
**Not supported**, or, once Sonara has looked at the source, **Needs permission**, **Needs an export file**, **Needs
setup** or **Not checked yet**. The wizard shows this before you choose anything.

### Exports and files

| Source type | Where | Imports |
|-------------|-------|---------|
| **Playlist files** (personal or server) | Upload M3U/M3U8 (with `#EXTINF`, `#PLAYLIST`, `#EXTALB`, `#EXTART`, `#EXTGENRE`; UTF-8 or Windows-1252), PLS, XSPF, JSPF, CSV or TSV, Sonara's playlist JSON, Spotify's `Playlist1.json`, plain text lists, and Navidrome `.nsp` smart playlists | Playlists (what each format stores); smart playlists only from `.nsp` files |
| **iTunes or Music library (XML)** (personal or server) | Music for macOS or iTunes: File → Library → Export Library. MusicBee: its iTunes-formatted XML (set MusicBee's interface language to English first: the file's keys must be English) | Playlists in their folders, smart playlists as snapshots of their tracks, loved tracks and albums, ratings, play counts and last-played dates, and, as a server source, the library as references to files by path. No individual plays |
| **beets (JSON lines export)** (server) | `beet export -l -f jsonlines -i '*'` | The library with MusicBrainz ids, ISRCs, paths and tags; play counts the mpdstats plugin recorded |
| **Spotify data export** (personal) | The ZIP from Spotify's "Download your data" (account data, the extended streaming history, or both; the extended history can take up to 30 days to arrive), or its JSON files with their original names | Listening history (the extended history has every play; account data only the last year, to the minute), playlists, liked tracks, followed artists |
| **Apple Music data export** (personal) | The Apple Media Services ZIP from privacy.apple.com, or its Apple Music files with their original names | Listening history (`Play Activity.csv`), daily play counts, library tracks as favorites. The format is documented by the community, not Apple; the preview shows which columns were read |
| **YouTube Music (Google Takeout)** (personal) | A Google Takeout ZIP of "YouTube and YouTube Music" with the history in JSON (file names in English), or its files | Playlists, liked songs, watch history marked as YouTube Music (without how long you listened) |
| **Sonara listening history** (personal) | The listening history you saved as a file in [Insights](INSIGHTS.md#saving-as-a-file), as CSV, JSON or JSON Lines, or in a ZIP | Every play with its date, how long you listened where that is known, and the device's name. Only plays: playlists, favorites and ratings travel in a [Sonara bundle](#sonara-bundles) |

CSV files are read by their column names, with presets for Exportify, TuneMyMusic, Soundiiz, FreeYourMusic, MediaMonkey
reports and Sonara's own export; a `Playlist` column splits one file into several playlists. The wizard shows the
columns it found and lets you correct them (a title column is required). Spreadsheet formulas are never evaluated, and
Sonara never opens anything a playlist file points to. Archives aren't opened for playlist files: upload the files
themselves. A playlist over 10,000 entries is split into "Name", "Name (part 2)" and so on.

### Listening history services

| Source type | Connects with | Imports |
|-------------|---------------|---------|
| **ListenBrainz** (personal) | Your user name, optionally your token; or the export ZIP from your ListenBrainz settings (Export data) | Every listen (later syncs read only newer ones), loved recordings (hated ones are left out), playlists (private ones need the token). No skips, ratings or the playlists ListenBrainz generates |
| **Last.fm** (personal) | Your user name; Sonara uses the server's Last.fm API key | Every scrobble (later syncs read only newer ones) and loved tracks. "Now playing" isn't a play and is skipped |

Since 1 December 2026, Last.fm answers these requests only when the API key's owner has Last.fm Pro. Without it the
source reports **Needs permission**. You can import your Last.fm history into ListenBrainz first (ListenBrainz offers
that) and migrate from ListenBrainz. Sonara's tag lookups from Last.fm stop for the day when Last.fm refuses them, and
Settings → Integrations → API keys says why.

Neither service says how long you listened, so these plays add to your play counts but not to your listening time
(Statistics shows an estimate from the track's length, labelled as one).

Sonara can also [send your plays](INSIGHTS.md#scrobbling) to these two services. When a migration reads such an account
back, the plays Sonara sent there are recognized as the ones it already has.

### Media servers and Lidarr (server sources)

| Source type | Versions | Connects with | Imports |
|-------------|----------|---------------|---------|
| **Subsonic or OpenSubsonic server** | Subsonic API 1.13.0 to 1.16.1 and OpenSubsonic (Navidrome, gonic, Airsonic-Advanced) | Address and an API key (OpenSubsonic) or a user name and password | Accounts, library, playlists, starred tracks with their dates, song ratings, play counts (last played only on OpenSubsonic), audio files through path mappings. Smart playlists arrive as plain playlists |
| **Plex Media Server** | 1.41.9 and later | Address and Plex's own sign-in (or a Plex token) | Accounts (by Plex account id), library, playlists (no folders), smart playlists as snapshots with their rules shown as text, ratings and play counts of the signed-in account, listening history (later syncs read only newer plays), audio files through path mappings |
| **Jellyfin** | 10.9 and later | Address and an API key an administrator created (Dashboard → API Keys) | Accounts, library, playlists (shared and public ones go to every account that can see them), favorites (without dates), play counts and last played (later syncs read only changes), audio files through path mappings. No individual plays, no ratings |
| **Emby** | Emby Server 4.8, best effort (not tested against a live Emby) | Address and an API key (Dashboard → Advanced → Security) | As Jellyfin, without reading only changes |
| **Lidarr** | Lidarr API v1 | Address and its API key (Settings → General) | Monitored artists and albums (later syncs read only changes), quality profiles, monitoring defaults as a suggested monitoring profile. Never reads download clients or indexers |

A Subsonic account other than the one you connect with needs its own API key. On Navidrome, turn on **Report Real
Path** for the player "Sonara" (or set `Subsonic.DefaultReportRealPath`), otherwise Sonara can't see file paths and
audio files report **Needs setup**. A Jellyfin or Emby administrator's key reads every account.

Media servers give Sonara paths, not files: audio is used from a folder Sonara can reach (see [Path
mappings](#path-mappings)), never downloaded through the server's API.

### Streaming accounts

| Source type | Connects with | Imports |
|-------------|---------------|---------|
| **Spotify (connected)** (personal) | Your Spotify connection (the server needs an administrator's Spotify client ID) | Saved tracks and albums with their dates, followed artists, your playlists (tracks only of playlists you own or collaborate on; others come as a name and a link), your last 50 plays (later syncs add newer ones) |
| **TIDAL (connected)** (personal) | Your TIDAL connection (the server needs an administrator's TIDAL app credentials) | Your playlists in order (videos left out), favorites, followed artists with their dates. No listening history |

Sonara asks for library access only when you start a migration, not when you connect the account. Without it you can
**Continue with playlists only**. A Spotify app in development mode works for at most five people, and its owner needs
Spotify Premium.

### Folders and storage (server sources)

| Source type | Where | Imports |
|-------------|-------|---------|
| **Folder, NAS or mounted share** | A folder on this server under the library bases, or one of Sonara's library folders | Audio files; recordings come from their tags when the folder is scanned |
| **S3 bucket (Sonara Storage location)** | A Sonara Storage location that isn't a local folder | Audio files and storage references; its credentials stay in Storage |

Sonara never mounts network shares itself: mount the share on the server first. Looking at a folder counts at most
200,000 files for 15 seconds.

### Sonara bundles

A **Sonara migration bundle** (personal or server) is the file another Sonara server (1.10.0 or later) made for you.
See [Sonara bundles](#sonara-bundles).

### Module adapters

Modules can add source types of their own (`module:<module id>:<key>`), personal or server, with their own connection
fields. They appear in the wizard like the built-in types and are covered in [MODULES.md](MODULES.md#migration-adapters).
When the module is turned off or no longer offers the type, its sources say it isn't available on this server.

### Platforms Sonara can't read

The wizard lists these under **Not available** with the reason, never as an option.

| Platform | Why | Instead |
|----------|-----|---------|
| Qobuz | No public API for reading your library | |
| Deezer | Its API has been closed to new applications since October 2025 | |
| Deezer export | The format isn't documented, so Sonara can't read it reliably | |
| Apple Music (connected) | Apple's Music API needs a paid Apple Developer membership for every server | Your Apple data export |
| YouTube Music (connected) | No API for your library | Google Takeout |
| Navidrome (native API) | Not stable | Connect Navidrome as a Subsonic server |
| Plexamp | It uses your Plex server | Connect the Plex server |
| MusicBee database | Not documented | MusicBee's iTunes-style XML |
| MediaMonkey database | Not documented | MediaMonkey playlists or a CSV report |
| foobar2000 library and `.fpl` playlists | Not documented | Save the playlists as M3U8 |
| beets `library.db` | Not read directly | `beet export -l -f jsonlines` |
| Jellyfin Playback Reporting | The plugin's history has no documented API | Jellyfin's play counts and last played |
| SoundCloud | Reading a person's likes needs a sign-in flow that isn't built yet | |

## Connecting a source

The wizard's connection step shows the form a source type needs. Connecting imports nothing.

**Uploads.** Export files are streamed to the server, up to the server's largest upload (2 GB by default), and
recognized by their content, not their name. Archives are checked before anything is read: no absolute paths, `..`,
links, devices or encrypted members, at most 200,000 members, 4 GB per member, 16 GB in all and a compression ratio of
200. Uploads are deleted after 72 hours by default unless a job in progress still reads them, and you can delete one
yourself while nothing uses it.

**An account by its user name** (Last.fm, ListenBrainz). ListenBrainz also takes an optional token, or its export
instead.

**A server's address with a credential** (Subsonic, Jellyfin, Emby, Lidarr, Plex with a token):

- An API key, an access token, or a user name and password, as the type allows.
- **Keep the credential**: *As this server does by default*, *Keep it for later synchronizations*, or *Delete it when
  this migration finishes*. *As this server does by default* deletes a password when the migration finishes, unless
  the server keeps passwords (**Keep passwords for later synchronizations** in the Migration settings); keys and tokens
  are kept until you disconnect the source.
- **Your own certificate authority**: a CA certificate for a server with a private certificate.
- **Don't check the server's HTTPS certificate**: for a server you trust on your own network; the form warns you.

**Plex's sign-in.** Sonara shows a code and a link to plex.tv, checks every 2 seconds until you approve it there, and
offers **Start the sign-in again** when the code expires. The Plex token never reaches your browser.

**Spotify and TIDAL.** **Connect Spotify** (or TIDAL) signs you in and brings you back to the wizard. **Allow library
access** asks for the extra permission when you start.

**A folder on this server**, under the library bases, or **one of Sonara's library folders**.

**A Sonara Storage location** that isn't a local folder.

**A module's own fields.** Secret fields are kept encrypted with the source's credential.

**Who a source may reach.** Personal sources reach only public addresses. Server sources may reach your local network
(an administrator can turn that off) but not the Sonara machine itself unless allowed. Certificates are checked, a
redirect is checked again, and tokens and passwords are removed from logs.

Sonara tests the connection, then reads what the source offers: its version, each category's support with the reason,
libraries, accounts, whether it can be synchronized incrementally, and its export or rate limits. That report is kept
for 24 hours; refreshing it can only narrow what a source says it supports, never widen it.

## The Migration center

Open it from your account menu (**Migration center**). The setup wizard's last step also offers it under "Coming from
another music app?".

| Section | What it holds |
|---------|---------------|
| **Overview** | What's running (progress, speed and time left once measured), what waits for approval or for your decision, recent results, your sources and saved configurations. Administrators can switch to everyone's |
| **New migration** | The wizard |
| **Active jobs** | Migrations queued, running, waiting or paused |
| **Saved configurations** | Every plan, finished or draft, to continue or run again |
| **Connected sources** | Each source with its connection, credential (kind and the last characters of a key, never the key), plans and jobs |
| **Review queue** | Decisions waiting for you |
| **Incremental synchronization** | Synchronization and the cutover checklist for each finished configuration |
| **Migration history** | Finished migrations |
| **Reports** | The report of each migration |
| **Exports** | Your exports and bundles |
| **Rollback** | Undoing a migration, with a preview first |
| **Settings** | The server's Migration settings (`migration.manage`) |

Time left appears only once Sonara has measured the speed (enough progress over at least 30 seconds); until then it
says it's measuring, or that the total isn't known.

## The wizard

The wizard saves its draft on the server after every step, so you can leave and continue in any browser from **Saved
configurations**. Changing an earlier step sends the plan back to draft, and the preview is made again.

| Step | What you do | Shown |
|------|-------------|-------|
| **Source** | Choose where you're coming from, or a source you connected before. Types that need an administrator and types Sonara can't read are listed with why | Always |
| **Connection** | Fill in the connection form; Sonara tests it | Always |
| **What the source offers** | The capability report | Always |
| **What to import** | Tick categories, set their options, choose **Simple** or **Advanced**. A template can fill this in | Always |
| **Accounts** | Map the source's accounts to Sonara accounts | Administrators, for sources with accounts (Jellyfin, Emby, Plex, Subsonic, Sonara bundles) |
| **Libraries and storage** | What happens to the files, path mappings, libraries | Administrators, when files or the shared catalog are concerned (or in advanced mode) |
| **Matching and conflicts** | Matching scores and methods, metadata policy, same-named playlists, automations | Advanced mode |
| **Preview** | Every change Sonara would make | Always |
| **Warnings and unsupported data** | What can't be imported and why; tick "I've read the warnings and what can't be imported." | Always |
| **Confirm** | Choose what automations may do with the imported data, then **Approve and start** | Always |
| **Progress** | The running job; you can leave the page | Always |
| **Results** | What was imported, matched, skipped and failed | Always |
| **Outstanding matches** | Review items from this migration | Always |
| **Synchronization** | Keep importing changes, by hand or on a schedule | Sources that can be synchronized incrementally |

**Simple** uses the recommended matching and conflict choices. **Advanced** adds the matching step: how recordings
are matched, the metadata policy, what happens to playlists you already have and which automations may react.

**Templates.** Migration plan templates set up a typical migration: categories, how files are handled, matching,
playlist conflicts and the automation policy, never a source, address, credential or path. Apply one from the
templates page (a draft without a source; you connect one at the connection step) or with **Start from a template** on
a draft. Categories you may not import and file handling you may not choose (without `migration.manage`) are dropped,
and without `migration.manage` a template's **Replace** for same-named playlists becomes **Keep both**.
The official templates (Sonara 1.10.0 and later), all simple, with "Keep both" for same-named playlists and manual
synchronization:

| Template | For | Files | Imports | Automations |
|----------|-----|-------|---------|-------------|
| Zero-Copy NAS Migration | A folder or playlist files | Read-only | Library, metadata, artwork, audio files | Held back |
| Plex to Sonara | Plex | Zero-copy | Accounts, library, metadata, artwork, playlists, smart playlists, ratings, play counts, history, audio files | Held back |
| Navidrome to Sonara | Subsonic | Zero-copy | Accounts, library, metadata, playlists, favorites, ratings, play counts, audio files | Held back |
| Spotify History Import | Spotify data export | Reference only | History, playlists, favorites, follows | Held back |
| Last.fm Historical Merge | Last.fm or ListenBrainz | Reference only | History, favorites | Held back |
| Lidarr Collection Migration | Lidarr | Zero-copy | Library, metadata (fill in what's missing), monitoring, collections, quality preferences, audio files | Offered for approval afterwards |
| Hybrid Cloud Migration | Folder, playlist files, Plex, Subsonic, Jellyfin, Emby | Zero-copy | Storage, library, metadata, artwork, playlists, favorites, audio files; cloud replication is a follow-up you approve | Held back |
| Portable Sonara Export | Sonara bundle | Reference only | Playlists, smart playlists, favorites, ratings, follows, play counts, history, collections, monitoring, preferences | Held back |

A template is a `.sonara-migration-plan.json` file; Sonara refuses one that holds secrets, addresses, paths or ids, or
an automation policy other than holding back.

## What each category imports

Categories run in this order: accounts, audio files, storage references, recordings, metadata, artwork, custom tags,
playlists, smart playlists, favorites, ratings, followed artists, play counts, listening history, wishlist,
collections, monitoring, quality preferences, automations, lyrics, music videos, user preferences, application
settings. Automations, lyrics, user preferences and application settings come only from Sonara bundles.

| Category | What it brings | Who |
|----------|----------------|-----|
| Accounts | The source's accounts, through user mappings | Administrators |
| Audio files, storage references | Files used in place, copied or moved (see [What happens to the files](#what-happens-to-the-files)) | Administrators |
| Recordings, artists and albums | The source's catalog, matched to the library | Administrators |
| Metadata and genres, artwork | Under the [metadata policy](#metadata-and-artwork) | Administrators |
| Custom tags | Tags from server sources; a tag with the same name is reused | Administrators |
| Playlists, smart playlists | Into the account that owns them | Everyone |
| Favorites, ratings, followed artists | With their dates where the source has them | Everyone |
| Play counts, listening history | See [Imported listening history](#imported-listening-history) | Everyone |
| Wishlist | Recordings you want but don't have. No built-in source type offers it as a category yet: liked tracks you don't have and review decisions add to your wishlist | Everyone |
| Collections, monitoring | Created paused, acquisition off | Everyone |
| Quality preferences | Quality profiles, imported for review | Administrators |
| Automations, lyrics, music videos, user preferences, application settings | From Sonara bundles | Administrators (user preferences: everyone) |

Writing many rows at once doesn't run per-row hooks or notifications: each person's views are refreshed once.

### Playlists

- Order and duplicates the source has on purpose are kept.
- A track the library doesn't have keeps its place as an empty slot (title and artist), which fills in once the
  recording arrives. **List unmatched tracks for review** (on by default) adds a review item per track, with the
  playlists and positions it appears in.
- **Who sees the imported playlists**: *Private* (the default) or *As in the source* (public playlists become visible
  to everyone signed in; shared ones are shared).
- **Keep folders** (on): playlists stay in their folders; folders nested deeper than Sonara allows are joined.
- **Import playlist artwork** (on).
- A playlist an earlier run imported is updated in place, never duplicated or asked about again.

**When you already have a playlist with the same name:**

| Choice | What happens |
|--------|--------------|
| Keep both (default) | The imported playlist is created beside yours |
| Merge | Only the tracks yours doesn't have are added (count-aware, so intended duplicates stay) |
| Add to the end | The source's tracks are added after yours; a later run adds only what it didn't add before |
| Replace | Your playlist's tracks are replaced by the source's. It's a destructive step: the preview lists every playlist it changes, the approver confirms it, and the old tracks are kept for rollback. Approving it needs `migration.manage`, and only you can approve a migration from your own accounts, so Replace is offered only to people with `migration.manage`. Sonara refuses it from anyone else |
| Skip it | Yours stays as it is and the source's isn't imported |
| Ask me | The playlist waits in the review queue |

### Smart playlists

Rules are translated where the source exposes them: Navidrome `.nsp` files and Sonara bundles. From Navidrome, title,
artist, album, composer, record label, genre, year, duration, bitrate, bit depth, sample rate, BPM, rating, play count,
date added, last played, loved and audio format translate, with a note where Sonara's field works a little differently (a
genre includes its sub-genres, an artist condition matches any credited artist). Some can't be expressed in Sonara: album
artist, other playlists, when something was loved or rated, one release's own date or year, average rating, and
"starts with" or "ends with". **When a smart playlist has rules Sonara can't express**:

- **Ask me in the review queue** (default): nothing is created until you decide.
- **Create it without those rules**: the description says rules were left out; the originals are kept.
- **Import its current tracks instead**: where the source lists them, a regular playlist labelled as a snapshot.

The preview lists every smart playlist with what translates and lets you choose per playlist. A smart playlist none of
whose rules translate is never created as one that matches everything. Other sources (iTunes, Plex, Subsonic) give
only the current tracks: snapshots labelled "Smart rules not available from this source" (Plex also shows its rules
as text). Smart playlists are never merged into another playlist.

A playlist that [Insights](INSIGHTS.md#playlists-from-results) fills once a day travels in a Sonara bundle with the tracks
it has, not with the question it's filled by: that names things of the server it was made on.

### Favorites, ratings and follows

- **Favorites** keep the date you liked them. **Add liked tracks you don't have to your wishlist** is off by default;
  either way they're kept with the migration and become favorites once the tracks are in your library. A favorite
  whose source gives no date is marked as undated: [Time Machine](TIME-MACHINE.md) never shows the import day as
  the day you liked it.
- **Ratings** become 1 to 5 stars from the source's scale, halves rounded up (an iTunes 50 is 3 stars, a Plex 10 is 5);
  0 means unrated. A rating you already gave stays yours. Album and artist ratings aren't imported. **Also add
  favorites from ratings** (off unless you choose 5, 4 or 3 stars and up).
- **Followed artists** keep their dates. Following never turns on monitoring. Follows past your limit become review
  items.

### Collections, monitoring and quality preferences

Monitored artists, releases and labels (from Lidarr or a Sonara bundle) arrive **paused**, with automatic
acquisition off, and Sonara never duplicates monitoring you already have. An option also follows every artist the
source monitors. Lidarr's monitoring defaults become a **suggested** monitoring profile, reviewed under
Collections → Profiles. External playlist subscriptions are created turned off, without their first sync. Releases
Sonara's catalog doesn't know become review items, never made-up releases. To start monitoring, see [Imported
monitoring](#imported-monitoring). The [Watch](WATCH.md) and [Collections](COLLECTIONS.md) pages show it as soon as
it's imported.

Lidarr quality profiles (administrators, server sources) become [Sonara Quality](QUALITY.md) profiles marked for
review: formats at or above the cutoff are preferred, those below are temporary, others rejected, with bit-depth and
bitrate floors where Lidarr has them. What has no counterpart (VBR presets, Vorbis quality levels, "Unknown", custom
format scores) becomes an *unsupported quality rule* review item. Safe defaults apply: upgrade monitoring off,
improvements need approval, replacements keep a backup.

## Matching and identity

Sonara matches what the source names to the recordings in this library, in this order:

1. **An earlier decision.** Once you decided a source record in the review queue, later runs and syncs use that.
2. **Exact**: the file at the source's path (through [path mappings](#path-mappings)), the same SHA-256 checksum, or an
   audio fingerprint Sonara already has (none are computed for a migration).
3. **Verified**: a MusicBrainz recording id or ISRC on the same version. An identifier pointing at another version (a
   remix with its original's ISRC) never matches; it becomes a *possibly the wrong version* review item.
4. **Scored**: title, artists, album and duration, as imports score them. At or above **Automatic match at** (95 by
   default) it matches; between that and **Suggest for review at** (80) the candidates wait for you; two automatic
   candidates within two points of each other are asked about too. A match nothing confirms (no length to compare,
   and no album position) is asked about as well. Listening history isn't asked about per recording: a Spotify
   history names no lengths, so a play whose only close candidate is the same version (and no other recording is as
   close) is linked to that recording when the import finishes; other plays are kept as references.
5. **Not in the library**: the recording is kept as a reference (title, artists, identifiers, version) that matches by
   itself when the music arrives. Nothing is downloaded.

Advanced mode lets you choose **What may recognize a recording** (mapped file paths, checksums, identifiers, existing
fingerprints, title, artists and album), **Ask about close candidates** (on), **Ask about recordings with no candidate**
(off) and **Keep references for what isn't in the library** (on). References are filled after scans, on import and
every ten minutes; playlists' empty slots and favorites waiting for a track fill in with them.

Artists with the same name are never merged without an identifier (you're asked which one), and "Various Artists" is
never matched to an artist. A service's own id (Spotify, TIDAL, Deezer) is linked to a recording only on an exact or
verified match. You (for your sources) or an administrator can correct a match later; playlist slots, favorites,
ratings, imported plays and play counts move with it.

## Metadata and artwork

The **metadata policy** decides what a source's values do to recordings Sonara already has:

| Policy | What happens |
|--------|--------------|
| Keep Sonara's metadata (default) | Nothing changes; the source's values are remembered |
| Fill in what's missing | Only empty fields and placeholders such as "Unknown Artist" take the source's value |
| Use the source's metadata | The source's values replace Sonara's. Destructive: an administrator confirms it at approval; undoable |
| Use the source's when verified | Replaced only for recordings matched by MusicBrainz id or ISRC, never over a verified provider's value; otherwise fills empty fields |
| Merge compatible values | Fills empty fields and adds credited artists; never replaces |
| Prefer metadata providers | Fills empty fields and leaves the rest to Sonara's providers |
| Ask me about differences | Fills empty fields; every other difference waits in the review queue |

Each field (title, artists, album, track and disc number, year, ISRC, explicit, composer, genres, artwork) can have its
own policy, and **Change it even where someone edited it** lets a field override a person's edits. Changes are made as
one undoable change set per batch, and file tags are never written.

Artwork from a source replaces a cover only when it has more pixels (up to 20 MB), never one a person chose. Rollback
restores the old cover. Artwork from another host than the source is fetched over HTTPS without credentials.

## Automations while importing

Imported playlists, likes, follows and plays could start workflows, module hooks, webhooks, notifications and
downloads. The **automation policy** decides:

| Policy | What happens | Where you choose it |
|--------|--------------|---------------------|
| Hold them back: nothing reacts to imported data (`suppress`, default) | What the import causes (a playlist created, a track liked) reaches no workflow, module or webhook; the job counts what was held back | Matching step, approval, Settings |
| Hold them back and offer them for approval afterwards (`defer`) | As above, but events workflows would react to are kept (up to 50,000 per job, then only counted) for a follow-up review | Matching step, approval, Settings |
| Let only the workflows I choose react (`allow_selected`) | The workflows you tick, listed by name: up to 50 of your own (administrators: any). Modules and webhooks still don't react | Matching step, approval |
| Let every automation react: workflows, modules and webhooks (`allow_all`) | Workflows, modules and webhooks react. Only someone with `migration.manage` can choose it, and only when approving: a plan or a template can't | Approval, with `migration.manage` |

The wizard's matching step (advanced mode) and the approval both offer the choice; approving starts from the plan's
choice, and in simple mode the plan starts with the server's default (**Automations while importing** in the
settings). *Let only the workflows I choose react* is offered when you have workflows to choose and needs at least one
ticked. Letting every automation react reaches other people's and the server's workflows, modules and webhooks, so
Sonara refuses it from anyone without `migration.manage`.

Imported listening history never reaches automation under any policy. The migration's own events (*Migration
completed* and the others) always go out. Events a migration causes carry a migration marker, so modules and workflows
can tell.

**Follow-up automation.** Every approved import or sync has a **Follow-up automation** panel on its page: what was
held back and suppressed, and with *defer* the workflows that would have reacted, each with what it does (acquires,
replicates, monitors, notifies, destructive). Choose workflows and replay the held-back events to them (up to 5,000
per run), or mark it reviewed without running any. Administrators may approve any workflow; others only their own.

Until a migration's follow-up is reviewed, whatever its policy, the favorites and follows it imported don't enroll
anything in Collections, don't download "liked" music videos, and the discovery acquisition rules skip you. Imported
history never counts for enrollment.

### Imported monitoring

Imported monitoring stays paused until you start it from the job's **Imported monitoring** panel (**Review imported
monitoring**). Sonara shows what would start, the catalog requests it would cost per day and week, and your limits,
then starts what you choose (artists, releases, targets, subscriptions, collections) staggered: first checks are
spread over a window that stays within half of the daily catalog budget, up to 500 at a time. It's refused while
monitoring is off on the server. Automatic acquisition stays off.

## Preview and approval

The preview reads the source and works out every change without writing anything:

- per category: records found, matched, unmatched, conflicts, unsupported and destructive;
- files and bytes per library, storage growth, transfer volume, estimated requests and cost (or "no prices"), quotas,
  and files a move would delete;
- smart playlists and their rules, playlists you already have, metadata differences;
- warnings and what can't be imported.

A preview is kept for 24 hours and carries a fingerprint. Approving needs the same preview you saw: if it was made
again since, or what the source supports changed, Sonara asks you to look again. Approval also checks storage space,
quotas and that the source can still be reached.

**Destructive steps** (replacing a playlist's tracks, the source's metadata replacing Sonara's, deleting originals after
a move, replacing settings from a bundle) are listed in the preview and need an administrator and the tick "I
understand the operations listed above replace or remove something." They're offered only to people with
`migration.manage`, who can approve them.

**Who approves.** A personal source's migration: its owner. Everything else: an administrator. Approving also sets what
automations may do with the imported data (see [Automations while importing](#automations-while-importing)). Flow
never approves; a sync your own workflow requests for your own plan applies by itself like a scheduled one (see
[Synchronization and cutover](#synchronization-and-cutover)).

## Jobs, progress and failures

Each migration runs as a job, category by category, in batches (up to 1,000 records, each its own transaction and
checkpoint). Migration events and notifications are sent per job, never per record.

| State | Meaning |
|-------|---------|
| Queued, running | Waiting for a worker, or working |
| Pausing, paused | Stopping after the current batch, or stopped; **Resume** continues from the checkpoint |
| Waiting | For approval, storage, a transfer window, a budget, a quota, the source (rate limits), review, or resources (other migrations or scans) |
| Ready | The preview waits for approval |
| Completed | Everything selected was imported |
| Completed with errors | Finished with failures, skipped items or reviews; never shown as completed |
| Failed | Stopped with an error; what it imported stays |
| Cancelling, cancelled | Cancelling keeps what was imported; roll back to remove it |
| Rolling back, rolled back | See [Rollback](#rollback) |

At most two migrations run at once by default (others wait for resources), and a source runs one migration at a
time. **Retry what failed** runs the failed items again; mappings make sure nothing is imported twice. Through the API
a migration can be approved without starting; it then waits, paused, until it's started.

After a job finishes, **What to do next** lists open reviews, held-back automation and imported monitoring waiting
for you. The job's page also has its report, the audio files part, follow-up automation, imported monitoring, smart
playlist rules, **Compare with backups** and **Roll back**.

**Compare with backups** (people with `vault.use`, Sonara 1.12.0 and later) shows what the import changed, from
[Sonara Vault](BACKUPS.md)'s recovery points: the point Vault made for the import before anything was imported (or,
when none was made, the newest one before it started) and the newest point made since it finished. **Compare in the
Explorer** lists what was added, removed and changed between the two; **Browse the point from before** opens the
earlier one. While the migration runs, or until a backup makes a point after it, the part says so. Importing is a
[protected operation](BACKUPS.md#protected-operations): Vault makes that recovery point of the database first, best
effort (a failure is recorded and the import goes on).

**Notifications** (category Migration, sent at once, not in digests): preview ready, completed, partly completed,
failed, review needed, waiting for a limit, rolled back, and for exports "Your export is ready" or "Export failed".
They go to the person who owns the job.

## The review queue

Whatever Sonara won't decide by guessing waits in the review queue, which fills while a job is still running. Each
item says what it is about and offers only the actions that work for it. Every item can also be put off (**Decide
later**) or dismissed.

| Item | Actions |
|------|---------|
| Recording not found, Possibly the wrong version | **Use the suggestion** (only with exactly one suggestion), **Not this one**, **Choose a recording** (from the candidates or a search), **Correct**, **Keep separate**, **Skip**, **Add to wishlist** |
| Possible duplicate | **Keep both**, **Skip** |
| Which artist? | **Choose the artist** (same-named artists are shown with what tells them apart: recordings credited, MusicBrainz id), **Correct**, **Keep as a separate artist**, **Skip** |
| Conflicting edition | **Keep the suggested album** (the one most matched recordings are on), **Choose the album**, **Correct**, **Keep separate**, **Skip** |
| Metadata conflict | **Use the source's values**, **Choose per field**, **Keep Sonara's values**. Each choice becomes a person's edit and is locked against later runs. Needs `metadata.edit` or `migration.manage` |
| Smart playlist rule not supported | **Keep without these rules**, **Keep as a snapshot** (when the source lists its tracks), **Write new rules** (in the smart playlist rule editor), **Don't import it** |
| Account not mapped | **Map the account** (administrators), **Don't import it** |
| File path not found, Source file unavailable, Monitoring rule not supported | **Retry on the next run**, **Skip** |
| Over a limit | **Retry once there's room**, **Skip** |
| Unclear listening event | **Same play: merge** (with one of the candidate plays, shown with time, length and origin), **Keep both plays** |
| Quality rule not supported | **Acknowledge** (the profile keeps Sonara's safe defaults) |
| Playlist already exists | **Create it beside yours**, **Add to one of your playlists** (add what it lacks, or add every entry after its own; an administrator can also replace its entries once, after confirming), **Leave it out** |
| Changed since the migration | **Keep it as it is** |

A **File path not found** item links to the source's path mappings.

**Decisions stick.** A decision is remembered for that source record, so later runs and syncs never ask again (for
retries, only a skip settles it). Choices apply from the next run.

**Several at once.** Select up to 500 items and apply an action that needs no per-item choice. Using the source's
values for a metadata conflict and keeping a smart playlist without some rules are decided one at a time ("Decide this
one on its own.").

**Whose items.** Your personal items appear in nobody else's review queue, administrators included. Administrators
also see library-level items and the items of accounts their migrations made that nobody has claimed yet. Someone
mapped from a server source decides for their own data only.

## Imported listening history

Imported plays are stored with your plays in Sonara, marked as imported, with how precise their time is (to the second,
minute or day) and the player's name where the source has it. They're never treated as live plays: no milestones, no
scrobbles, no automations, no live counters.

- A play counts as played time only when the source says how long you listened; otherwise it counts as a play and
  Statistics shows a labelled estimate. Spotify's end times are turned into start times.
- Plays of recordings not in the library are kept with their names and linked when the recording arrives. **Ask about
  recordings that aren't in the library** adds a review item per recording.
- A play from before 1970 or more than a day in the future is an item failure.
- Importing the same play again never adds it twice. Listening history is skipped while you've turned your listening
  history off.
- Plays you deleted in Sonara don't come back when a source is synchronized. A new import you start yourself brings them
  in again.

**Duplicates.** A play from another source, or one you played in Sonara, of the same recording within the **Duplicate
tolerance** (60 seconds by default, up to an hour, widened for times known only to the minute or day) and of similar
length is the same play. Versions stay apart, matching is one to one, and two plays from the same source are never
merged. **Plays that might be duplicates** of more than one play are kept separate, or kept separate and asked about.
**This source already includes the history of** lets you say, for example, that a Last.fm account was copied into
ListenBrainz: plays inside the period those sources cover are linked, never added again.

**Play counts.** Counts without individual plays (iTunes, Plex, Jellyfin and others) stay counts: a track with 150
plays there has 150 plays here, and no dated plays are made up. Plays after the counts were taken add to them, and when
two sources count the same track the larger total is used, never both. They show in each track's play count, not in
the statistics of a period.

**Where imported plays count.** Settings → Privacy → **Imported listening history**: **Count in Statistics and
Insights**, **Count in Rewind**, **Count for recommendations** (Discovery, radio, Watch and Flow listening facts) and
**Show in Time Machine**
(all on by default), for every source or one by one. Plays in Sonara always count, and each track's play count always
includes imported plays. Your public recently played list, milestones and live counters use plays in Sonara only.
Statistics and Rewind reach back to 1970. After an import, statistics are rebuilt, a Rewind you already have for an
affected period offers **Update with imported history**, and smart playlists refresh. Your history lists imported plays
with their source.

**Settings → Privacy → Import listening history** now starts a ListenBrainz migration of only your listening history
(`migration.use`), which previews and approves itself, without the old 20,000-play limit; asking again imports only
newer listens. Its job, report, rollback and notifications are Migration's. Deleting all your listening history also
deletes imported play counts.

**Insights.** [Sonara Insights](INSIGHTS.md#imported-history) counts imported plays while **Count in Statistics and
Insights** is on, and its history says which plays were imported and from where. Plays known only to the day have no
hour there and belong to no listening session, and play counts without dates count for all time only. What others see
of your statistics has no imported history in it unless you include it.

**Time Machine.** Imported history is what lets [Time Machine](TIME-MACHINE.md) reach back before you used Sonara:
its coverage lists each source with its span, plays known only to the day keep their date, and play counts without
dates are shown as totals, never spread over periods. When an import or sync that changed your listening history
finishes, Time Machine counts your history again and sends one **Listening history imported** event for your
workflows. Nothing else is announced: imported plays never set off Time Machine notifications, milestones,
rediscovered favorites or new-era notices, and its daily run waits while one of your imports, syncs or rollbacks
runs. A first known listen or milestone that an older import moves earlier keeps its identity with the new date, and
a Historical Rewind you saved for those days is marked out of date. Migration's server bundles don't carry Time
Machine data; your personal export does.

## Server migrations

### Accounts

On a server source, an administrator maps each source account:

| Choice | What happens |
|--------|--------------|
| An existing account | The person's data goes into that Sonara account |
| A new account, claimed by invitation | An inactive account is made at approval, named after the source account (for example `Ångström Fan!` becomes `angstrom.fan`), without a password or email, with a claim invitation |
| A profile that holds the data (claimable later) | An inactive profile keeps the person's history and playlists until someone claims it |
| Don't import | The account and its data are left out |

Accounts are never matched by name on their own; Sonara only suggests. Missing, inactive and already-used mappings are
flagged, and a missing mapping blocks the migration. With the accounts category on, unmapped accounts go to the review
queue. Plex lists accounts by their Plex id.

### Claiming an account

Once the migration made the account, **Claim link** on its row of the account mappings makes a link to send the person
(valid 14 days by default, up to 30). It's shown once, and a new link revokes the old. With an email address the
administrator types, only that address can claim it and the email counts as verified. The register page says "You're
claiming the account "Bob" that an administrator set up with your imported music", suggests the user name and display
name, and **Claim account** activates that account, with its imported data, under the password the person chooses
instead of making another account. A rollback removes only accounts nobody claimed.

### Path mappings

A media server reports paths as it sees them (`D:\Music`, `/volume1/music`). Path mappings translate them to a Sonara
library: up to 50 per source, written as POSIX, Windows, UNC or S3 paths, optionally case-insensitive, with accented
names in either Unicode form; the longest prefix wins, and the destination must be inside an existing library.
Sonara suggests mappings from the source's folders, and **Check a sample of paths** tells you how many are mapped,
missing, unmapped, refused, ambiguous or already in the library. Paths no mapping covers become *file path not found*
review items (showing only the last three folders of the path).

### What happens to the files

| Choice | What happens |
|--------|--------------|
| Read-only (default) | The files are used where they are; Sonara never changes, renames or deletes one there |
| Zero-copy | Used where they are, but the library is writable (a duplicate merge or a quality upgrade can replace a file) |
| Copy | Copied to a storage location through a Storage migration job, each copy verified (checksum or size); the original stays |
| Cloud copy | Copied to a cloud location through Storage; the preview estimates the cost |
| Move | Copied, verified, then the original deleted once Sonara Vault has protected it (the Storage move's protection is required: an original that can't be protected is kept). Needs an administrator's authorization and confirmation; files in read-only folders are only copied. Never the default |
| Metadata only | What the source knows, without adopting any file; files already in a library are linked |
| Reference only | Recordings kept as references, never shown as owned or playable |

A folder inside an existing library reuses that library and scans the sub-folder; a folder that holds libraries is
refused. An S3 source becomes a read-only remote library. Copies, moves and cloud copies are [Storage migration
jobs](STORAGE.md#migrations-replication-and-tiering) with Storage's budgets, transfer windows and allowances; the
migration waits for them. Replication of adopted files waits for an administrator's **Approve replication** on the job
page after the job finished.

Migration scans aren't merged with other scans (they wait their turn), don't replicate or make streaming variants on
import, and send one migration notification instead of "Library scan finished". Duplicate detection, the wishlist and
Collections run once at the end. A file the source renamed or moved is recognized and counted as moved.

## Synchronization and cutover

A finished configuration can be run again: only what changed is imported. Categories the source can report changes for
read only those; others are reconciled in full, which never imports anything twice. Synchronization is one way, from
the source into Sonara.

**Removed at the source.** After a full, clean reconciliation, items the source no longer has are marked *removed at
the source*, counted and listed. Nothing is deleted from Sonara.

**Manual or scheduled.** In the wizard's Synchronization step or on the Incremental synchronization page, choose
manual or every 1 to 720 hours (24 by default). A scheduled sync approves itself when its preview holds nothing
destructive (with the plan's automation policy, never every automation); one with destructive steps waits for a person
("preview ready" notification). Sources made from uploads can't be scheduled; sync them by hand with new files.

**Syncs from Flow.** A sync your own workflow requests for your own plan (**Request a migration sync**, as in the
Parallel Migration template) is the same standing instruction as a schedule: it applies by itself when its preview
replaces or removes nothing, and otherwise waits for you. A sync a system workflow requests, or one requested for
someone else's plan, waits for a person's approval, as does a sync you start by hand. While a migration of that source
is waiting or running, the workflow's request starts nothing and returns that migration instead.

**A source without its credential** (a password deleted when the migration finished, for example) can't sync until you
**Replace the credential** on the source's page; scheduled runs are skipped meanwhile and the page says so. A
disconnected source shows **Connect it again**, one with a connection problem **Check the connection**.

**Cutover.** Each configuration has a checklist: media available, playlists resolved, history imported, accounts
mapped, storage reachable, open reviews, and changes since the first import. **Final sync** is an ordinary sync (approve
its preview to apply it). **Mark as cut over** records the date and who did it; it never touches the source, and a
scheduled sync keeps running until you set it to manual.

**Disconnecting a source** deletes its credential and keeps the source, its history, mappings and reports. It never
contacts the source, and it's refused while a job is active.

## Rollback

**Roll back** (on a job's page, or the Rollback page) undoes an import or a sync. It always shows a preview first, which
writes nothing.

- What the migration created is removed, unless someone changed it since or something else uses it; those are kept and
  listed.
- What it changed is put back, unless it changed again since.
- Recordings, albums, artists, files, folders, accounts and storage are never deleted; they're listed for review.
  Metadata changes are undone through the metadata editor's undo.
- Imported plays and play counts are removed and statistics rebuilt; a play merged with another source's stays with
  that source. On a server that [summarizes old plays](INSIGHTS.md#how-long-things-are-kept), plays from months that were
  summarized since then stay, because those months no longer say which import a play came from. The notes say so.
- Copies are put back through Storage; libraries the migration created are removed only when nothing refers to them.
  Since Sonara 1.12.0, rolling back a move brings the deleted originals back from Sonara Vault first: each is written
  to its source location under its old name, without overwriting anything, so Storage can put the files back. The
  rollback's notes say how many came back and how many couldn't (those stay listed as changed).
- Source files and the source itself are never touched.
- Conflicts become *changed since the migration* review items. A rollback can be resumed, and the job shows as rolled
  back only when nothing was kept.

You roll back your own personal migrations; administrators any migration.

## Reports and history

Every job keeps a report: what was found, imported, matched, skipped, failed and left for review, per category, with
warnings and duration. A job with failures, skips or reviews is never reported as completed. Download it as JSON, as
CSV (every failure, up to 10,000), or as diagnostics, with credentials, tokens, signed links, absolute paths and email
addresses removed. **Migration history** lists finished migrations; on Reports and Rollback administrators can pick
anyone's, labelled with whose it is.

## Exports

**Exports** writes your data in open formats as a background job (at most three at a time per person). Downloads stay
for 7 days; you can cancel or delete an export. Only the person who made a personal export can download it.

| Format | What you get |
|--------|--------------|
| JSON | One document (`"format": "sonara-export"`) |
| CSV | One file, or a ZIP with one file per category; cells that look like formulas are neutralized |
| M3U8 | One playlist file, or a ZIP with one per playlist. Paths relative (default), mapped to a prefix you give, or absolute (administrators only). Tracks without a file stay as `# Missing: <artist> - <title>` lines |
| XSPF | One playlist file, or a ZIP with one per playlist, with ISRCs and MusicBrainz links; a location only for tracks with a file |
| Sonara bundle | See [Sonara bundles](#sonara-bundles) |

Personal categories: playlists, smart playlists, favorites, ratings, follows, listening history (with where each play
came from), play counts, collections, monitoring, quality profiles, custom tags, lyrics, recording relationships and
preferences. Administrators can also export the library (relative paths and checksums), tags, lyrics, relationships,
music videos and the server's quality profiles. Lyrics are exported only when a person entered them or they came from
LRCLIB. Exports never hold credentials.

Settings → Privacy → **Download my data** (`GET /me/export`) still gives your data at once as one JSON file, and a
playlist's own M3U8 download now keeps tracks without a file as `# Missing:` lines too.

## Sonara bundles

A bundle (`*.sonara-migration.zip`) carries your data from one Sonara server to another. It has a manifest (format
version, Sonara version, the server's id, when and by whom it was made, categories, counts and a SHA-256 checksum per
file) and one file per category.

- **Personal bundles** hold your playlists, smart playlists, favorites, ratings, follows, history, imported play
  counts, collections, monitoring, preferences, quality profiles and workflows.
- **Server bundles** (administrators) add the library, tags, lyrics, music videos, settings (without secrets or paths),
  every chosen account's data (names and emails, never passwords), recording relationships and, unless you leave them
  out, the audio files with their checksums.

**Importing a bundle.** Upload it and connect a Sonara bundle source (a server bundle maps its accounts first). Sonara
checks it before reading anything: size and member limits, its format version (a newer one is refused), its members and
every checksum. Ids are never copied, and records that started on this server are skipped, so a bundle going A → B → A
doesn't duplicate anything. Workflows arrive turned off and unpublished, without secrets; monitoring arrives paused;
settings replace the server's only after an administrator confirms that destructive step. Importing quality profiles
and workflows needs an administrator and a server bundle source. Recording relationships are imported with the
library, between recordings the server has.

**Audio files aren't imported from a bundle.** Copy the bundle's `media/` folder into a library folder and scan it;
Sonara then matches the files by checksum, MusicBrainz id or ISRC. Bundles aren't encrypted: keep them somewhere safe.

Administrators see this server's id on the Exports page; restoring a backup keeps it.

## Credentials and privacy

- Credentials are encrypted, stored apart from the source, and never shown again, logged, exported or put in an event.
  A source's page shows only the kind, the last characters of a key and when it was deleted.
- By default a password is deleted when the migration that used it finishes; keys and tokens are kept for later
  synchronizations, until the source is disconnected. Change it per source with **Keep the credential**. **Keep
  passwords for later synchronizations** in the settings decides for credentials left at *As this server does by
  default*: off, their passwords are deleted when the migration finishes; keys and tokens are kept either way.
  **Replace the credential** sends a new one once, tests it and reconnects a disconnected source.
- Uploads and exports are deleted with their files; deleting your account deletes them too.
- Spotify exports lose IP addresses, user agents, countries and user names; Sonara keeps only what it imports.
- Your migrations, review items and personal reports are yours. Administrators see personal sources' jobs to pause,
  cancel or roll them back, never your review items.

When an account is deleted, its server sources, plans and jobs of server sources and their library-level review items
pass to an administrator with `migration.manage`; the person's own data goes with them.

## Limits

| What | Limit |
|------|-------|
| Upload | The server's largest upload (2 GB by default) |
| Archives | 200,000 members, 4 GB per member, 16 GB in all, compression ratio 200 |
| A source's settings, plan options and other free-form data | 64 KB each |
| Path mappings | 50 per source |
| Bulk review decisions | 500 at a time |
| Held-back events | 50,000 per job (more are counted) |
| Exports | 3 at a time per person; downloads kept 7 days |
| Previews | Kept 24 hours |

## Automating it

**Sonara Flow** has sixteen migration triggers (created, preview ready, approved, started, stage finished, records
imported, needs review, paused, resumed, quota reached, completed, partly completed, failed, rollback started, rolled
back, sync completed), condition fields over migrations, thirteen actions (generate a preview, start an approved
migration, pause, resume, retry failures, request a review, generate a report, request a sync, reconcile collections,
request quality analysis, suggest monitoring, request replication, notify) and two official templates, Post-Migration
Quality Audit and Parallel Migration. Flow can never approve a migration; a sync your own workflow requests for your
own plan applies by itself only when its preview replaces or removes nothing, like a scheduled one. See
[FLOW.md](FLOW.md#migration).

**Modules and event webhooks** receive the same sixteen events, and modules can add source types. See
[MODULES.md](MODULES.md#migration-adapters).

**Analyze the imported audio** on a job's page asks [Sonara Quality](QUALITY.md) to analyze the migration's files in
batches (`quality.use`, FFmpeg).

## For administrators

Migration → **Settings** (people with `migration.manage`) edits the `migration` settings group. Every key, its default
and range is in [CONFIGURATION.md](CONFIGURATION.md#sonara-migration-migration).

| Setting | Default |
|---------|---------|
| Server sources on the local network | On |
| This machine | Off |
| Largest upload | 2048 MB |
| Keep uploads for | 72 hours |
| Keep temporary files for | 24 hours |
| Migrations at once | 2 |
| Same play within | 60 seconds |
| Batch size | 1,000 |
| Automations while importing | Hold them back |
| Keep passwords for later synchronizations | Off |

The gateway lets uploads to Migration through up to `SONARA_MIGRATION_MAX_UPLOAD_SIZE` (2 GB by default); keep it at
least as large as the largest upload. Bandwidth, transfer windows and budgets are [Sonara Storage](STORAGE.md)'s.

| Schedule | Every | What it does |
|----------|-------|--------------|
| Cleanup (`migrate.cleanup`) | Hour | Deletes expired uploads, credentials past their time, temporary files, expired exports, files no upload or export names any more, and the previews of cancelled and failed jobs. Never touches audio |
| Synchronization (`migrate.sync`) | Per configuration, as scheduled | Runs scheduled syncs (the first within five minutes) |

Migration work runs on the worker's `migrate` queue. Stalled jobs are picked up again by the scheduler. Files live
under `<data>/migration/` (`uploads`, `exports`, `tmp`).

## What isn't available

- **Audio files from a bundle.** Copy its `media/` folder into a library folder and scan it.
- **Encrypted bundles.** Keep bundles somewhere safe.
- **Two-way sync, and synchronizing from Sonara to another app.** Migration only reads into Sonara.
- **Downloading audio through a media server's API.** Files come from folders Sonara can reach, or a storage location.
- **Jellyfin Playback Reporting history.** The plugin's history has no documented API.
- **Requesting a ListenBrainz export from Sonara.** Ask for it in your ListenBrainz settings and upload the ZIP.
- **Qobuz, Deezer, Apple Music and YouTube Music libraries through their APIs, SoundCloud likes, and the databases of
  Navidrome, MusicBee, MediaMonkey, foobar2000 and beets.** See [Platforms Sonara can't read](#platforms-sonara-cant-read).
- **Smart playlist rules from sources that don't expose them.** They arrive as snapshots.
- **Last.fm history without a Pro key owner.** Import into ListenBrainz first.
- **Dashboards, reports and cards of Sonara Insights.** They aren't in bundles. Save the setup of a dashboard or a report [as
  a file](INSIGHTS.md#dashboards) and import it on the other server.
- **Plays from summarized months.** A history file or a bundle has single plays only, and a server that [summarizes old
  plays](INSIGHTS.md#how-long-things-are-kept) has none left for those months. **Download my data** has the sums.
- **Album and artist ratings.** Sonara rates tracks.
