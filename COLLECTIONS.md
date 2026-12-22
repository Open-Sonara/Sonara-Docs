# Sonara Collections

A collection is a list of what you want complete: an artist's discography, an album, a set of covers, a list you keep
by hand. Sonara compares it with your library and shows what you own, what can play now and what's missing. It can
watch artists and releases for new music and, when you and your administrator allow it, ask for what's missing from
authorized sources. Since Sonara 1.9.0, following, monitoring and release news have their own center,
[Sonara Watch](WATCH.md); Collections keeps the collections that monitoring fills.

**Nothing in Collections moves, copies or deletes music.** Deleting a collection removes its definition only: your
recordings, playlists, favorites and listening history stay. Stopping monitoring, unfollowing an artist or deleting a
profile keeps every recording. The one exception is **Clean up music** on a collection's page, which moves the files
you pick to the backup folder after a preview and your confirmation, can be undone, and needs `library.manage` (see
[Cleaning up music](#cleaning-up-music)).

**Everything that acts on its own is off by default.** Monitoring (checking catalogs for new releases), automatic
acquisition and automatic monitoring do nothing until an administrator turns them on (see
[For administrators](#for-administrators)). Collections never let anyone download more than they already could:
requests go through the wishlist and the acquisition engine, with the usual permissions, authorized sources and
approvals.

- [Kinds of collection](#kinds-of-collection)
- [Who can do what](#who-can-do-what)
- [The Collections center](#the-collections-center)
- [A collection's page](#a-collections-page)
- [Requirements and completion](#requirements-and-completion)
- [Album completeness and editions](#album-completeness-and-editions)
- [The Discography tab](#the-discography-tab)
- [Recording matches](#recording-matches)
- [Monitoring artists and releases](#monitoring-artists-and-releases)
- [Exclusion rules](#exclusion-rules)
- [Collection profiles](#collection-profiles)
- [Automatic monitoring](#automatic-monitoring)
- [Missing recordings](#missing-recordings)
- [Getting what's missing](#getting-whats-missing)
- [Listening to a collection](#listening-to-a-collection)
- [The matrix](#the-matrix)
- [Sharing](#sharing)
- [History and milestones](#history-and-milestones)
- [Import and export](#import-and-export)
- [Missing videos](#missing-videos)
- [Cleaning up music](#cleaning-up-music)
- [Collections and Sonara Storage](#collections-and-sonara-storage)
- [Rewind: what you collected](#rewind-what-you-collected)
- [Smart playlists](#smart-playlists)
- [Notifications and digests](#notifications-and-digests)
- [Automating it](#automating-it)
- [For administrators](#for-administrators)
- [What isn't available](#what-isnt-available)

## Kinds of collection

| Kind | What it wants | How you make one |
|------|---------------|------------------|
| Artist discography | Every recording on the artist's releases of the types you chose, each once (a song on a single and on the album is one recording). Each release stands for the edition you own, else its standard official one. | Monitor the artist (artist page → **Monitor**). |
| Album | Every position on the album's edition. | **New collection** → Album. |
| Monitored release | Every position on the edition you prefer, and on other editions you follow on their own. | Album page → **Monitor release**, or **Monitor this release** on any release's page in Watch, in the library or not. |
| Recording set | Recordings you add: by track, ISRC, MusicBrainz recording, tracklist position or song. Imports and workflows add to it too. | **New collection** → Recording set, or importing a playlist. |
| Custom | The same, with your own notes. | **New collection** → Custom. |
| Versions | Recordings in the library of up to eight version types (covers, nightcore, remixes…), for an artist, a song or the whole library, optionally with their missing originals. | The API, a workflow or a collection file. |
| Music videos | A music video of the kinds you choose for each recording you own (of an artist, an album or the whole library). | The API, a workflow or a collection file. |
| Rule-based | The recordings you own that match a set of smart playlist rules, kept up to date. | The API, a workflow or a collection file. |

A collection is **private** (only you see it, administrators included), **shared** with people or roles you choose (see
[Sharing](#sharing)), or **for everyone** (a system collection: everyone who uses Collections sees it, and people with
`collections.manage` create and change it). You can have up to 200 collections; your administrator can change that.

A collection is **active**, **paused** (nothing is monitored or acquired for it until you resume it) or **archived**
(nothing is monitored or acquired, and it can't be changed until you restore it). Archiving or deleting a collection
cancels its running work and its downloads that are still queued or waiting for approval, unless something else wants
them (a wishlist entry, another collection, a playlist they're headed for).

## Who can do what

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `collections.use` | Standard users, library managers, administrators | The Collections center: your own collections, monitoring within your limits, profiles, previews, sharing |
| `collections.manage` | Library managers, administrators | Collections and profiles for everyone, and managing shared ones |

Other permissions still decide the rest:

- Requesting downloads needs `acquisition.request`. Without it, whatever you ask for goes on your wishlist (which
  needs `library.stream`). Approving downloads needs `acquisition.approve`.
- Confirming or rejecting recording matches for everyone needs `metadata.edit` (see
  [Recording matches](#recording-matches)).
- Collections → Albums, the Discography tab and album completeness need `library.view`.
- Importing a collection from a link needs `imports.create`.
- Cleaning up music needs `library.manage`; replicating a collection to other storage needs `storage.manage`.
- The server's Collections settings need `acquisition.manage` (or `system.manage`).

People with content restrictions see counts of only the music they may see; the overview hides its album numbers for
them.

On a collection, the owner (and people with `collections.manage`) can do everything. People it's shared with to
**edit** can change its definition and requirements; people it's shared with to **view** can look at it and play it.
Monitoring, the acquisition mode, the profile, pausing, sharing, previews, archiving and deleting stay with the owner
and managers.

## The Collections center

**Collections** in the sidebar opens the center. Pin it, or any one collection (its **Pin** button), to Your Library.

| Section | What's there |
|---------|--------------|
| Overview | Counters, recent completions and releases, work in progress and your milestones (below), and **Import** |
| My collections | Yours, those shared with you and those for everyone; active and paused, or archived; **New collection** |
| Albums | Your albums by completeness: incomplete, complete, tracklist unknown, closest to complete first; **Check all albums** evaluates the ones not checked yet (no catalog requests). People who review metadata also see the recording matches waiting for a decision |
| Missing recordings | Everything your collections want and the library doesn't have (see [Missing recordings](#missing-recordings)) |
| Missing originals | Versions whose original isn't in the library ([VERSIONS.md](VERSIONS.md#missing-originals)) |
| Missing videos | See [Missing videos](#missing-videos) |
| Review queue, Acquisition history, Ignored items | See [Getting what's missing](#getting-whats-missing) |
| Collection profiles | See [Collection profiles](#collection-profiles) |
| Settings | Your notifications, library defaults, default profile and automatic monitoring rules; the server's limits, which people who manage acquisition change there |

The monitored artists, monitored releases and upcoming releases that used to be here are in Watch now: Watch →
**Monitored artists**, **Monitored releases** and **Upcoming releases** ([WATCH.md](WATCH.md#the-watch-center)). The old
addresses open those pages.

**The overview** counts your collections, the artists and releases you monitor, complete and incomplete albums and
missing originals (these two are the whole library's, and say so), missing recordings and videos, pending acquisitions,
what waits for review and what can't play right now; the monitored artists and releases counters open their Watch
pages. Below that: collections completed and releases discovered in the last 30 days, work in progress, and your
milestones. **Customize** chooses which parts it shows and in which order. Every number comes from stored statistics,
so the page doesn't recount your library.

## A collection's page

The page shows the collection's artwork, owner, kind, profile, completion, owned, playable and missing recordings,
quality, cloud replication, estimated storage, last refresh and running work. From there:

- **Play**, shuffle, or add its playable recordings to a playlist (see [Listening](#listening-to-a-collection)).
- **Refresh** checks it again: Sonara fetches what the catalog is missing (within the server's catalog request budget),
  rebuilds the requirements, matches recordings, applies your exclusion rules and recounts. Creating a collection or
  changing its definition does this by itself.
- **Missing recordings**, **Review missing requirements**, **Preview completion** (see
  [Getting what's missing](#getting-whats-missing)).
- **Edit**, change its profile, **Pause** or **Resume**, **Share**, **Export**, **Pin**, **Archive** or **Restore**,
  **Delete**, and **Clean up music**.
- **Cloud replication**, its copies on other storage (see [Collections and Sonara Storage](#collections-and-sonara-storage)).
- Tabs: **Recordings** (the [matrix](#the-matrix)), **Activity** (its [history](#history-and-milestones)) and **Jobs**
  (scans, previews, completions and other work, which you can cancel).

## Requirements and completion

Each thing a collection wants is a **requirement**. Its completion is how many of its eligible requirements a recording
in the library satisfies: "13 of 15 recordings · 86.67 %".

- **Not applicable.** A collection with nothing to check shows "Not applicable", never 100 %.
- **Provisional.** When Sonara couldn't see the whole catalog (the request budget ran out, a service didn't answer), it
  keeps what it knew, never removes catalog requirements on that basis, and labels the collection provisional.
- **Excluded and ignored** requirements leave the count. Exclude or ignore one or a selection, and restore them later;
  Sonara keeps your decision through every refresh, and exclusion rules never overrule it.
- **Adding and removing.** In recording sets and custom collections you add requirements yourself. You can remove the
  ones added by hand, by an import, a module or a workflow; requirements from the catalog or from rules can only be
  excluded or ignored, so a refresh doesn't bring them back. A collection holds up to 5,000 requirements.
- **From your listening history.** Time Machine → **Missing recordings** → **Add to a collection…** adds a recording
  you played that can't play now as a requirement of a collection you can edit (not a dynamic or archived one;
  `collections.use`), so getting it back follows the collection's own settings. It's offered for a library track
  that still exists (in the recycle bin or without its file too) and for a recording Sonara knows from outside your
  library. See
  [Missing recordings](TIME-MACHINE.md#missing-recordings).

Sonara counts seven measures separately, each with its own percentage (or "Not applicable"):

| Measure | What it counts |
|---------|----------------|
| Ownership | Requirements a recording in the library satisfies, each recording once however many files, copies or collections it has |
| Playable | Owned recordings that can play now. A recording on a disk or storage location that's unreachable stays **owned**: only playable drops, and nothing is acquired again for it |
| Quality | Owned recordings that meet the quality wanted: judged by a [quality profile](QUALITY.md#quality-in-collections) (assigned to the collection, or chosen in its collection profile), else by the collection profile's own quality wishes (lossless, a minimum bitrate, sample rate, bit depth or format). Quality is a preference: a recording below it stays owned, is shown as below the quality wanted and can be upgraded, never counted as missing |
| Originals | The originals the collection wants (a versions collection's missing originals, say) |
| Alternatives | The other versions it wants |
| Videos | The music videos it wants: a measure of its own, except in a Music videos collection |
| Replication | Owned recordings with a verified copy on another storage location |

With a quality profile, a collection's **Quality** panel counts its owned recordings as preferred, acceptable, temporary
fallback, below the quality wanted or not assessable, and **Ask for better versions** puts the temporary fallbacks and
the ones below the quality wanted on Sonara Quality's watchlist. A collection with a quality profile also chooses which source to acquire from by the quality each
claims. See [QUALITY.md](QUALITY.md#quality-in-collections).

## Album completeness and editions

An album's page compares the album with the tracklist of **the edition it is**: "13 of 15 tracks · 2 missing ·
86.67 %". It lists exactly which tracks are missing, and also missing discs and bonus tracks, duplicate entries, track
or disc numbers that differ from the tracklist, another version where the original belongs, tracks that aren't on that
edition, owned tracks that can't play right now, recordings below the quality wanted and matches waiting for review.
Another edition's extra tracks never make your album incomplete.

- **Without a catalog tracklist**, the expectation comes from your files' tags and is labelled **provisional**. For an
  album with several discs whose tags may count tracks per disc, it says **tracklist unknown** instead of guessing.
- **Check the tracklist** fetches the edition's tracklist from the catalog. It appears when a catalog knows the edition:
  usually because the album has a MusicBrainz release id (from enrichment or its tags). Run enrichment or tag the album
  first if the button isn't there. It needs Collections turned on for the server.
- **Compare editions** puts a release's editions side by side (up to six at a time): the recordings they share, the
  ones only one edition has, bonus tracks, other masterings, extra discs, a different order, and what you own.

Collections → Albums lists every album by completeness, and **Check all albums** evaluates the ones not evaluated yet.

## The Discography tab

An artist's page has a **Discography** tab: the artist's releases from the catalog next to the albums you have, grouped
as studio albums, singles, EPs, live albums, compilations, soundtracks, collaborations, featured appearances,
re-recordings, remixes and other releases. Each release shows its date, type, edition, expected, owned and missing
tracks, completeness, monitoring, availability and quality. Releases you don't have are outlined, and open their Watch
release page. Filter by type, ownership, completeness, year and monitoring; long discographies load page by page.

The tab shows what Sonara has stored; it never asks a catalog while you look. The catalog is fetched when the artist is
monitored, when a collection that needs it is refreshed, or with **Refresh discography** in the artist's monitoring
dialog (that works with monitoring off, when Sonara knows a catalog id for the artist: a MusicBrainz id or a music
service's id). MusicBrainz and Deezer can list whole discographies; modules can too
([MODULES.md](MODULES.md#catalogs-for-collections)). What a catalog says never means Sonara may download anything.

## Recording matches

To know whether you own a recording, Sonara matches the library's tracks with what a collection wants and keeps each
match with its evidence.

- **Identifiers first:** the same MusicBrainz recording or release-track id, ISRC or music service track id makes a
  match **verified**. Then title, artists, length and the position on the album: a strong match corroborated by its
  length or its disc and position is **high confidence**. Both count as owned.
- **Needs review**, **possible** and **conflicting** (one track that would fill two positions of an edition) matches
  don't count yet: the recording shows as unverified until someone decides.
- **Title similarity alone never counts as owned**, and covers, remixes, live recordings and other versions never stand
  in for an original.
- People who edit metadata (`metadata.edit`) confirm or reject matches for everyone, in the review queue. A rejected
  pair is never proposed again, and confirmed and rejected matches survive every refresh.
- Anyone can choose a track for a requirement of a collection they can edit. That counts for that collection, and the
  match waits for a reviewer to confirm it for everyone.

## Monitoring artists and releases

Monitoring needs an administrator to turn it on for the server. Until then, the monitoring dialogs say so, and
**Refresh discography** still works.

**Monitoring an artist.** On an artist's page, **Monitor** opens the artist's monitoring settings. Monitoring an artist
follows it too if needed and keeps an **artist discography** collection in step with your settings. Since Sonara Watch,
following and monitoring are separate choices: following brings news about the releases Sonara knows without any
catalog requests, and monitoring checks catalogs for the artist. You can monitor an artist without following it
(automatic monitoring does that) and follow one without monitoring it. A plain follow (and every follow from before
Collections) has monitoring off. See [WATCH.md](WATCH.md#following-and-monitoring).

| Mode | What it monitors |
|------|------------------|
| Manual | Gaps are listed, but the catalog is only refreshed when you ask, and nothing is requested: acquisition goes no further than suggesting |
| Selected releases | Only the releases you monitor one by one (no artist collection) |
| Studio albums | Album releases without secondary types (no live albums, compilations, soundtracks…) |
| Existing discography | Releases dated on or before the day you started monitoring |
| Future releases | Releases dated after that day |
| Full discography | Both |
| Completionist | Both, plus the bonus tracks of every edition and alternative recordings |
| Custom | Your own choice of the parts below |

Each part has its own control: existing discography, future releases, release types, alternative recordings, music
videos, the acquisition mode, the profile and notifications. A mode presets the first parts; change one and the mode
becomes Custom.

**Where each setting comes from.** Each setting comes from the first level that sets it: the artist (or release)
itself, its profile, your library defaults (Collections → Settings: defaults and a default profile), then the server's
defaults. The dialog shows where each value comes from and why one was lowered:

- without permission to request downloads, Request approval and Automatic become your wishlist;
- while the server's automatic acquisition is off, Automatic falls back to Ask for approval;
- Manual monitoring never goes beyond suggesting.

**Stopping.** Stopping monitoring keeps your music, archives the artist's collection and leaves following as it was.
Monitoring again brings the collection back. Unfollowing an artist you monitor no longer stops monitoring it: stop
monitoring it too, in its monitoring dialog or Watch → Monitored artists.

**Monitoring a release.** On an album's page, **Monitor release** watches the album's release group, with the edition you
prefer (the one you have, by default), for new editions and tracklists. Without a known release group it monitors the
album itself. A release that isn't in the library can be monitored from its page in Watch (**Monitor this release**).
Watch → Monitored releases lists them; monitoring the same release again updates that collection.

**Limits.** Each person can monitor up to 50 artists and 200 releases by default. When an administrator lowers a limit
below what you monitor, the newest ones beyond it are paused, and they resume when there's room.

### New and upcoming releases

- **One refresh for everyone.** While monitoring is on, a catalog pass runs every 10 minutes and refreshes the artists
  that are due, each once however many people monitor it, within the server's catalog request budget. Since Sonara
  Watch, when an artist is due again depends on what's happening: every 4 hours around a release date, daily while a
  release is announced within 30 days, weekly for an active artist and every two weeks otherwise, and a daily
  ListenBrainz check makes an artist with something new due at once (see
  [WATCH.md](WATCH.md#how-checking-works)). A profile that sets a refresh interval replaces the steady part of that
  schedule, never more often than the server's refresh interval (a week by default).
- **The first refresh is quiet.** It records the artist's existing discography without announcing anything. Later
  refreshes announce what's new. A release found later that came out more than 30 days earlier is a newly found older
  release: it shows in Watch's Discovery Inbox and activity, never as a new release.
- **A new release** is checked against each person's release types, mode and exclusion rules (and, when a profile has
  one, its map of what to do with each kind of release). Sonara fetches its tracklist, updates the collection's
  requirements, notifies you (a Watch notification), and applies your acquisition mode: Wishlist and Request approval
  ask for the new missing recordings straight away; Automatic leaves them to the automatic acquisition pass and its
  limits.
- **Upcoming releases.** Releases dated in the future are listed under Watch → Upcoming releases and in the release
  calendar. They're placeholders, never available recordings, and their requirements come back on release day.
- **When a catalog service fails**, Sonara keeps everything it knew and nothing is removed. It tries again later, waiting
  an hour, then twice as long each time, up to 7 days. After three failures in a row, the people monitoring the artist
  are told.
- Discover's "New Releases From Artists You Follow" reads these stored releases for artists whose catalog is kept fresh,
  and still asks Deezer about the others.
- **Monitoring from another app.** Monitored artists and releases, collections and monitoring defaults brought in with
  [Sonara Migration](MIGRATION.md#collections-monitoring-and-quality-preferences) (from Lidarr or a Sonara bundle, for
  example) arrive paused with acquisition off, and start only when you choose them under the migration's **Imported
  monitoring**, spread out within the catalog budget. Lidarr's defaults become a suggested profile to review under
  Profiles.

## Exclusion rules

A collection or a profile can leave things out:

- **Presets:** live recordings, live albums, karaoke, instrumental, clean or explicit versions, radio edits, remasters,
  re-recordings, commentary, interviews, regional duplicates, unofficial releases, bootlegs, compilation appearances,
  music videos and alternative-language recordings.
- **Particular** artists, releases and editions, genres and custom tags.
- **Conditions** on release year, country, language, status and type, secondary types, edition kinds, duration,
  version, title, artist, bonus tracks, kind of media, genre and tag, combined with all, any and not, as in Sonara Flow.

Rules apply to what comes from the catalog; recordings you, an import or a workflow added stay until you exclude them.
The monitoring mode adds its own rules (the existing or future discography by date, studio albums only, bonus tracks
outside your preferred edition unless you're a completionist, alternative recordings and videos only when turned on).
Each excluded requirement says why it was excluded.

## Collection profiles

A profile is a reusable set of collecting preferences: Collections → **Collection profiles**. Since Sonara Watch the
same profiles are Watch's monitoring profiles (Watch → Monitoring profiles): one list, one file format.

- **Official examples**, read-only: Casual Listener, Release Day Collector, Flexible Audiophile, Discography Collector,
  Nightcore Enthusiast, Music Video Collector, Independent Music Explorer, Minimal Storage Listener, Hybrid Cloud
  Listener, Album Collector and Completionist. Flexible Audiophile, Minimal Storage Listener and Hybrid Cloud Listener
  were called Audiophile, Minimal Storage and Cloud Streaming Collection. Each says what it does
  ([WATCH.md](WATCH.md#monitoring-profiles)); **Duplicate** one to make your own.
- **Profiles for everyone**, made by people with `collections.manage`, and **your own**.
- **Apply** a profile to artists, albums, collections you manage, or your whole library (it becomes your default).
  Deleting a profile leaves whatever used it monitored, with inherited settings.

A profile holds the monitoring mode, release types, existing and future releases, alternative recordings and videos,
versions and missing originals, the preferred edition and language, bonus tracks and deluxe editions, quality wishes,
the acquisition mode, storage preferences, budgets, the refresh interval, notifications and exclusion rules. Its values
can't go beyond the server's limits. Today Sonara acts on its monitoring settings (mode, release types, the four
toggles, acquisition mode, notifications, refresh interval), its quality wishes (for the quality measure), its
bonus-track and language choices and exclusion rules, its storage budget and its automatic acquisitions per week. Its
event choices apply to Watch's notifications only (see [Notifications and digests](#notifications-and-digests)). Its
other settings (preferred edition, deluxe editions, excluded release types, versions and missing originals, versions
per song, minimum match confidence and storage preferences) are kept with the profile and travel in its file, but
don't change what Sonara does yet. Its **Quality profile** chooses a [Sonara Quality](QUALITY.md) profile that judges
the quality measure and drives upgrade requests, and **Prefer verified lossless recordings** counts only files Sonara
Quality verified as lossless; the official collection profiles name a quality profile (Flexible Audiophile: Flexible
Audiophile, Minimal Storage Listener: Storage Efficient, Hybrid Cloud Listener: Hybrid Cloud).

A profile can also hold Watch's settings: what to do with each kind of discovery (acquire automatically, ask for
approval, add to the wishlist, notify only or ignore), reminders and their days, a music video policy and the kinds of
video wanted, what to do with external playlists, which Watch notifications to send, the collaborations its credit
targets propose, a refresh priority and regions. They're described in [WATCH.md](WATCH.md#monitoring-profiles).

**Export and import.** **Export** saves a profile as a file with none of your server's ids (storage locations, artists,
releases) and never any credentials. Importing a file, or using a `collection_profile` template from the registry,
makes a personal profile marked for review: automatic acquisition at most "suggest", replication off, this server's ids
removed, values beyond the server's limits lowered and settings this server doesn't know ignored. The review lists
each of these. A profile can't be used until you've reviewed it.

## Automatic monitoring

Automatic monitoring is off by default. When an administrator allows it (and monitoring is on), Collections → Settings
→ **Automatic monitoring** lets Sonara monitor artists for you, by rules you choose:

- artists you added to your favorites;
- artists you've played at least a number of times;
- artists in up to 20 of your own playlists;
- artists with at least a number of albums in the library (2 to 100);
- artists with at least three tracks in one of up to 20 genres.

Watch → Settings adds four more, with the same switch: your most played artists (the top 1 to 500), artists you've
listened to for at least a number of minutes, artists you follow (also those outside the library), and artists you
liked or asked for more of in Discover's recommendations. The mode and profile for these artists stay here.

A daily pass monitors at most 20 artists per person each time, within your limit, with the mode and profile you chose
(or your defaults). Since Sonara Watch it monitors them without following them. It never monitors an artist you
stopped monitoring or unfollowed, and it tells you which artists it added. When a run would start more than 10 for you
(the administrator can change that), it proposes them in Watch's Discovery Inbox instead, for you to monitor or
dismiss; a proposal isn't repeated for 30 days. The preview in Watch → Settings shows what a run would do. Liking an artist
doesn't monitor it at once: the next daily pass picks it up. (A workflow can monitor an artist the moment you like it:
see the Favorite Artist Monitor template in [FLOW.md](FLOW.md#templates).)

## Missing recordings

Collections → **Missing recordings** lists every recording a collection wants and the library doesn't have, **once**,
however many collections and people want it, so it's never requested twice. A collection's own list is under its
**Missing recordings** button. Each row shows its state, the best source found and how close it is, its priority and
why, the collections that want it and the acquisition mode that applies (and which layer decided it).

States: missing, searching, source found, needs review, awaiting approval, on a wishlist, queued, downloading,
importing, verifying, in your library, no source (three searches found no usable authorized source), can't search
right now (a service couldn't be searched), download failed (tried again later), ignored and excluded (every
collection that wanted it excluded it).

**Actions**, on one recording or a selection: search the authorized sources now (at most once every ten minutes and 30
times an hour per recording), request it, approve, reject, ignore, restore, add to your wishlist, and set a priority
override. Ignoring, restoring, and accepting or rejecting a download decide for everyone who wants the recording, so
they need you to manage collections or acquisition, or to be able to edit every collection that wants it while nobody
else has it on a wishlist. The same goes for a priority override; otherwise yours only orders your own collections'
requests. Approving a download that waits for approval needs `acquisition.approve`.

### When a recording counts as found

A recording counts as found only when the track that arrives **is** that recording:

- it has the same MusicBrainz recording id or ISRC, or
- it has a verified recording match, or
- it's a close match by artist, title and length that isn't another version.

**The version veto:** a cover, remix, nightcore or other version never stands in for an original, and when a
collection wants a particular version, only that version counts.

A download Sonara can't verify waits in the review queue as **needs review**. Approving it accepts it as the recording
wanted. Rejecting it keeps the file in your library (it just doesn't count), that source is never requested for it
again, and automatic passes leave the recording alone for a week. A failed or cancelled download never counts.

Missing recordings resolve on their own when matching music arrives by any route: right after a download or an Inbox
import, and within ten minutes when a scan, a metadata change, enrichment or recognition changes a track's title,
artists, ISRC or MusicBrainz id. Every collection that wanted it is updated at once.

## Getting what's missing

### Acquisition modes, and who decides

Each collection has an acquisition mode:

| Mode | What happens to its missing recordings |
|------|----------------------------------------|
| Off | Nothing |
| Suggest only | Sources are found and shown; nothing is requested |
| Wishlist | They go on your wishlist |
| Request approval | Downloads are requested and wait for approval |
| Automatic | Downloads are requested by the automatic acquisition pass, within its limits |

The mode that applies is the collection's, made stricter, never looser, by: its profile's acquisition mode; for other
versions (covers, nightcore…), your own Discover settings for that version type, with their daily and weekly limits;
the server's switch (while automatic acquisition is off, Automatic waits for approval instead); and your permissions
(without `acquisition.request`, everything becomes your wishlist). A recording's details say which of these decided.
Request approval and Automatic need permission to request downloads when you set them, and Automatic also needs the
server's switch. Collections whose monitoring is off or manual never acquire on their own.

Requests always go through the wishlist and the acquisition engine, never a downloader of its own, with authorized
sources only. A source must be close enough (90 % by default) and the right version before it's requested; otherwise a
person checks it first.

### Previewing and completing a collection

**Preview completion** (on a collection's page, for its owner and managers) estimates what completing it would mean:
the expected artists, releases and recordings, what's already there, what's missing, excluded or unverified, the
duplicate downloads avoided, the estimated local and cloud storage, download and replication bandwidth and cost, the
limits that apply, and the recordings with no source. Sizes come from the average bitrate of what Sonara acquired
before (or of your library, or 160 kbps), and costs from the prices entered for storage locations: they're
**estimates**, never a provider's bill, and a download's quality isn't known until it's there.

Then **complete** it: Sonara asks for each missing recording, highest priority first, as you and through the
collection's mode (wishlist entries, downloads that wait for approval, or downloads as your permission allows).
Completing more than 50 recordings or an estimated 5 GB (the server's thresholds) needs a confirmed preview. A preview
is good for a day and once; if the collection's rules, profile, modes or exclusions changed since, preview again.

### Automatic acquisition and the shared limiter

Automatic acquisition is off until an administrator turns it on. Then, every 15 minutes, Sonara requests missing
recordings of active, monitored collections set to Automatic (and not monitored manually), highest priority first,
with at most 10 provider searches a run and each recording searched at most once a week.

One limiter is shared with Sonara Flow and Discover:

- automatic acquisitions per server and per person, per day and per week (Collections', Flow's and Discover's counted
  together), and per collection, per week, when its profile sets a number;
- downloads at the same time, Collections' storage (audio it acquired that's still there; copies and variants don't
  count) and a profile's storage budget, the free space to keep where downloads go and in the cloud, Sonara Storage's
  budget, and Discover's storage quota;
- for other versions, your Discover limits, and the most versions of one song the library may have (3 by default).

A limit that's reached holds requests back until it allows more, without retrying in between, and tells you once a day.
While automatic acquisition is on, a workflow or a Discover rule can't go past the per-day and per-week counts either.
Automatic downloads can be capped in bandwidth (Collections' download speed setting, for yt-dlp sources).

### Priority

A missing recording's priority adds up weights: an explicit request, a favorite artist, an album that's almost
complete, a wishlist entry, a missing original, artists and releases you play often, a recent release, the collection's
importance, a confident source, a source being available; large downloads, low storage and low bandwidth count
against it. Every day a recording waits adds a point, so nothing waits forever, and the three longest-waiting
recordings go first in every automatic run. Administrators can change the weights (`priority_weights`, through the API).

### Review queue, Acquisition history and Ignored items

- **Review queue:** possible or conflicting recording matches (deciding needs `metadata.edit`), sources and downloads to
  check, downloads for collections that wait for approval (deciding needs `acquisition.approve`), and imported
  collections and profiles. Downloads, version review and Flow approvals keep their own pages.
- **Acquisition history:** what was requested, acquired and verified, failed, and not requested twice because a download
  was already on its way. It's kept in the collections' history, so it outlives a cleared downloads list.
- **Ignored items:** everything ignored or excluded, to restore.

## Listening to a collection

**Play** a collection in one of these modes:

| Mode | What it plays |
|------|---------------|
| In order | The collection's recordings in its own order |
| Album marathon | Complete albums, one after another, in release order |
| Discography journey | Everything you own of it, oldest release first |
| Evolution | Up to three recordings from each release (your most played first), earliest to latest |
| Original and cover | Each original followed by covers from your library |
| Version explorer | The versions of each song side by side, the original first |
| Newly completed | What joined the collection in the last 30 days (the whole collection if it was completed then) |
| Rediscover | What you've rarely or never played |

Only recordings you own that can play now are queued; the page says how many were left out and why. Streaming quality,
routing and allowances are the same as anywhere else in the player.

The **Visualizer** button on a collection's page chooses what [Sonara Visualizer](VISUALIZER.md#a-look-for-a-playlist-collection-blend-era-or-chapter)
shows while you play from the collection (Sonara 1.16.0 and later): a preset or a collection of presets, colors,
strength and the music video. Only you see it. The Visualizer's collections of presets are a different thing from these
collections, and so are music videos of the kind "visualizer" (see [Missing videos](#missing-videos)).

## The matrix

A collection's **Recordings** tab shows it as a matrix: releases as rows (in release order), their recordings as cells.
Each cell has a symbol and words for its state, never colour alone:

| Symbol | State |
|--------|-------|
| ✓ | Owned and available |
| ✕ | Missing |
| ↓ | Awaiting acquisition (searched, wishlisted, queued, downloading or awaiting approval) |
| ? | Requires review |
| – | Excluded (or ignored) |
| ! | Temporarily unavailable (owned, can't play now) |
| ▽ | Below the quality wanted (owned) |
| ↑ | Upgrade available (owned, and Sonara Quality found a better file) |
| · | Not available to you (owned, but hidden by your content restrictions) |

Filter by release type and by complete or incomplete releases. Click a cell, or press Enter on it, for its details; move
between cells with the arrow keys. A list view and a table view are there too (the list is the default on phones).
Large collections load page by page.

## Sharing

**Share** a collection with people or roles: **view only**, or **edit** together (definition and requirements). The
people you name get a notification. A private collection you share becomes shared; removing every share makes it
private again. Someone without `collections.use` can't open it until they get the permission.

Sharing passes the collection's definition and what the library holds of it. It never copies music, and never shows
your listening history, your priorities or your decisions. Collections for everyone and archived collections can't be
shared, and demo guests can't share.

## History and milestones

A collection's **Activity** tab lists everything that happened to it, newest first: created, changed, paused,
requirements discovered and matched, releases discovered, recordings acquired, completions, replications, sharing,
imports and exports, cleanups. A burst of the same thing is one line with a count. History is kept for 400 days by
default, and it outlives a deleted collection.

**Milestones** (on the overview) come from verified events only: your first completed album, first completed
discography, first completed soundtrack, ten completed albums, a hundred missing recordings acquired, your largest
completed collection, your first fully replicated collection, and your longest monitored artist. Reaching one sends a
notification. They're about collecting, never about listening.

## Import and export

**Export** on a collection's page saves:

- **a collection file to share** (`<name> <date>.sonara-collection.json`): the definition and recordings with public
  catalog ids (MusicBrainz ids, ISRCs, barcodes, service ids). It leaves out this server's ids, the owner, shares,
  history and decisions;
- **a backup for this server** (owner and managers): the same, keeping this server's ids;
- **the recordings as CSV**.

No export ever contains file paths, storage keys, signed addresses or credentials. The formats are in
[DEVELOPERS.md](DEVELOPERS.md#collection-files).

**Import** (on the overview) takes a collection file, a Sonara `collection` template, CSV (Exportify, generic, or
Sonara's own), M3U, a text list with one "Artist - Title" per line, a Spotify or Sonara playlist export, or a link to a
service's playlist or album (that needs `imports.create`). A playlist becomes a recording set.

- **Imports arrive paused**, with monitoring and acquisition off and marked for review. Check them, then resume them.
  Nothing is downloaded.
- An artist, album or release this server doesn't know never turns into a wider collection: Sonara finds it by its
  MusicBrainz id, and otherwise the import becomes a recording set of the file's recordings and says so.
- Recordings are matched by MusicBrainz id or ISRC, else kept as the service's id or the exact title and artist; a
  library track is never chosen by its title alone, the matching described above decides.
- A file for everyone becomes your own unless you have `collections.manage`. Large lists (over 300 recordings) are added
  in the background.

## Missing videos

Collections → **Missing videos** lists recordings you own without a music video of the kinds you choose (official,
lyric, live, acoustic, visualizer, user, alternate), suggestions waiting in music video review, and confirmed YouTube
videos without a local copy. Look at the whole library, an artist, or a collection. Video completeness is its own
number: it never changes a collection's audio completeness unless the collection is a Music videos collection.

Downloading a local copy needs `acquisition.request`, uses authorized sources only, and stays within the video quota
and Collections' own cap for downloaded videos (10 GB by default).

## Cleaning up music

On a collection's page, **Clean up music** (owner and managers) previews which of its recordings nothing else uses.
A recording is protected, and stays, when another collection wants it, it's in a playlist, someone liked it, a storage
routing rule matches it, it has a verified copy or a backup on another location, all its files are in read-only
libraries, or it has no file. The preview changes nothing and is good for 24 hours.

Pick from the recordings it lists and confirm (this needs `library.manage`). Sonara checks each one again, moves its
files to the duplicates backup folder (Duplicate review → Backed-up files, where you can put them back), and the library
removes those recordings after its usual grace period. It never deletes, never touches read-only libraries and never
runs on its own; stopping monitoring never removes anything. More than 200 recordings are moved in the background.
Every cleanup is in the audit log.

## Collections and Sonara Storage

A collection's page shows its **cloud replication** apart from what it owns: "800 of 1,000 owned recordings have a
verified copy elsewhere", per location, with the replications asked for it. A copy never makes a recording owned, and a
copy that's unreachable never makes one missing.

People who manage storage (`storage.manage`) can **Replicate…** a collection from its page: Sonara estimates the copy
first, and you review and start it under Settings → Storage → Replications (it can wait for the next billing period).
Storage rules can also match a collection, a complete album or a monitored artist. See
[STORAGE.md](STORAGE.md#collections).

## Rewind: what you collected

Rewind adds **What you collected**, apart from your listening story: albums you completed collecting, artists you
started monitoring, recordings acquired, your largest completed collection, your most collected artist and genre, your
favorite kind of version, duplicate downloads avoided, how the collection grew month by month, and collected
recordings you then liked. Each appears only with real data from your own collections in that period. Turn each off
under Rewind → Your Rewind. Share cards leave them out unless you tick **Add what I collected**.

## Smart playlists

Smart playlists have rule fields over Collections:

| Field | Matches |
|-------|---------|
| In collection | Recordings you own that one of a collection's requirements needs; or, with "is not empty" / "is empty", in any or none of the collections you can see (someone else's private collection never counts) |
| Album completeness | The album's completeness, 0–100 % |
| Album complete | The album is complete |
| Album type | Album, single, EP, compilation, live, soundtrack, remix or other |
| Has a verified cloud copy | A verified copy on a remote storage location |
| Artist you liked | An artist you added to your favorites (your own; liking or unliking refreshes your smart playlists) |

New templates use them: Recently Completed Albums, Almost Complete Albums, Recently Acquired Missing Songs, Original
Recordings, Favorite Artists' Discographies, Newly Released Music, Alternative Versions Collection, Complete
Soundtracks and Available Cloud Collection.

Since 1.15.0 there are also rule fields about your listening. They're counted like
[Sonara Insights](INSIGHTS.md#what-is-counted) counts, imported plays included as far as you let Statistics and Insights
use them, and they work while Insights is off:

| Field | Matches |
|-------|---------|
| Plays in a period, Listening time in a period | How often or how many minutes you played it in the last days, this or last week, month or year, or between two dates |
| Skip rate, Completion rate | In percent, of all time or of a period. "Is unknown" matches what you never started, or only played in imports that don't say how a play ended |
| First played | The day you first played it |
| Share of the artist's tracks you have played | How much of what the library has by its artist you played |
| Discovered through a Blend | A [Blend](BLEND.md) you're in showed it as new to everybody in it |
| Original of a cover you liked | The original recording of a song of which you liked a cover |
| Record label | The album's label |

Templates for them: My top 100 songs this year, Songs I have not played in six months, My least explored artists, Tracks
I frequently skip, Favorite tracks discovered through Blend, Original versions of my favorite covers, Lossless favorites,
and the songs of last summer, whose dates you can change.

A playlist that Insights fills (see [Playlists from results](INSIGHTS.md#playlists-from-results)) is listed with your
smart playlists, but has no rules to edit. It's counted again once a day.

## Notifications and digests

Collections notifications have their own category. In Collections → Settings → **Notifications**, choose:

- **Frequency:** as they happen, a daily digest or a weekly digest, or the server's default (a daily digest unless your
  administrator changed it). A digest counts what happened in your collections since the last one (missing recordings
  found, recordings acquired, acquisitions that failed, albums and collections completed, cloud replications), opens
  the Collections center, and isn't sent when nothing happened. Only the notifications a digest counts wait for it;
  every other Collections notification arrives right away.
- **What to be told about:** new editions of releases you monitor, missing recordings found, acquisitions waiting for
  approval, recordings acquired, acquisitions that failed, albums completed, collections completed, collections that
  need your review, storage or acquisition limits reached, cloud replication completed, artists monitored
  automatically, monitoring paused, and catalog services unavailable. A line below them links to Watch's notification
  settings for news about new and upcoming releases.

**Release news is in Watch.** Since Sonara Watch, a new or announced release of an artist you monitor is a Watch
notification, in Watch's own category, with Watch's choices and Watch's digest ("Watch today", "Watch this week"); see
[WATCH.md](WATCH.md#notifications-and-the-watch-digest). The Collections digest no longer counts new and upcoming
releases, artists monitored automatically, paused monitoring or unavailable catalog services: the Collections
notifications about the last three arrive right away. "Upcoming releases announced" left your own choices here (a
choice saved before is kept and ignored). A collection profile keeps all fourteen choices, including "New releases of
artists you monitor" and "Upcoming releases announced": turning either off there still silences Watch's release
announcements for what the profile applies to. When Watch arrived, your Collections frequency was copied to Watch, a
muted Collections category muted Watch too, and notification webhooks that passed on Collections notifications pass on
Watch's too.

Some notifications always arrive right away, whatever the frequency: a collection shared with you, a milestone, an
automatic acquisition limit reached, and a workflow's collection report. When the administrator turns digests off for
the server, everyone gets every notification as it happens.

## Automating it

Sonara Flow has a Collections trigger group, condition fields over collections, requirements and missing recordings, 27
Collections actions, and nine official templates (Complete Nearly Finished Albums, Monitor Favorite Artists, New Release
Day, Weekly Collection Report…). Workflows act with the same access checks and limits as you. See
[FLOW.md](FLOW.md#collections). Five of the templates have a newer version for Sonara Watch (Favorite Artist Monitor,
Automatic Release Day, Weekly Music Digest, Monitoring Budget Protection and Music Video Radar), and Watch has its own
triggers and actions for releases, following and monitoring targets ([FLOW.md](FLOW.md#watch)).

## For administrators

The server's Collections settings are in Collections → **Settings** → Server settings, for people with
`acquisition.manage` (or `system.manage`), and in the API as the settings group `collections`. The full list, with
defaults, is in [CONFIGURATION.md](CONFIGURATION.md#sonara-collections-collections). In short:

- **Collections** is on by default. Turning it off stops new collections and every Collections background task;
  existing collections stay readable.
- **Monitoring**, **Automatic acquisition** and **Automatic monitoring** are **off** by default. Turning one on starts
  its scheduled pass.
- Catalog requests are budgeted per run (60) and per day (2,000); MusicBrainz allows one request a second for the whole
  server, and catalog requests give way to people's own lookups.
- Limits are set per server and per person (collections, monitored artists and releases, automatic acquisitions); a
  person's automatic acquisitions can't be set above the server's. They come on top of the acquisition engine's and
  Sonara Storage's own limits, never instead of them.
- **Monitoring defaults** are what people get when neither they nor their profiles chose.
- **Digests by default:** daily, weekly or off (off: everyone gets notifications as they happen).

Watch → Settings → Server edits the monitoring switch, the catalog budget, the refresh interval and the monitoring
limits too, with Watch's own settings: the adaptive refresh schedule, each catalog service's daily limit, batched
detection and the limits on what people follow and watch ([WATCH.md](WATCH.md#for-administrators),
[CONFIGURATION.md](CONFIGURATION.md#sonara-watch-watch)). Collections history is now kept 400 days by default (a
stored 365, the old default, became 400) so a January Rewind reads the whole previous year.

There are no environment variables for Collections.

## What isn't available

- Collection kinds from modules.
- Monitoring an artist the moment you like it (the daily automatic monitoring pass does it, or a workflow).
- Monitoring and release news beyond what's described here: see what Watch doesn't do in
  [WATCH.md](WATCH.md#what-isnt-available).
- An activity feed on the overview: each collection's Activity tab has its history.
- "Newly Completed Collections" and "Available Offline" smart playlist templates: there are no rule fields for them,
  and offline copies live on each device, not on the server.
- A Rewind card for missing originals discovered.
- Splitting a download into tracks from Flow's download action: the download dialog can do it
  ([LISTENING.md](LISTENING.md#splitting-a-download-into-tracks)).
