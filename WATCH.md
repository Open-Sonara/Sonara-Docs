# Sonara Watch

Sonara Watch keeps track of the music you care about that isn't in your library yet: artists you follow or monitor,
releases that are announced or coming out, record labels, songs you want new versions of, an artist's credits on other
records, news feeds, YouTube channels, saved searches and external playlists. It turns what it finds into a list of
upcoming releases, a release calendar, reminders, notifications, Release Radar and the Discovery Inbox.

**Watch extends Sonara Collections; it isn't a second engine.** Monitored artists are the same follows, monitored
releases the same release collections, and the catalog is the one [Collections](COLLECTIONS.md) already keeps
(release groups and their editions), checked once for everyone. Monitoring profiles are collection profiles, the
quality of what arrives is [Sonara Quality](QUALITY.md)'s, Release Radar and the other playlists are smart playlists,
notifications go through Sonara's notifications, and automation is [Sonara Flow](FLOW.md). The Collections monitoring
routes and settings keep working.

**Nothing in Watch deletes or replaces music.** Unfollowing an artist, stopping monitoring, a cancelled release, a song
removed from an external playlist or deleting your Watch data never removes a recording. Getting music goes through
the acquisition engine with the usual permissions, authorized sources, approvals and limits; Watch never gets around
them.

**What acts on its own is off or careful by default.** Checking catalogs waits for an administrator to turn monitoring
on (see [For administrators](#for-administrators)). Automatic acquisition, automatic monitoring, Release Radar, the
other generated playlists and quiet hours are off, and the server's monitoring defaults only notify. A server where
nobody monitors anything makes no new requests to catalog services.

**Dates keep their precision.** A release known only to the month is never shown or reminded as a day, a date passing
isn't the same as the release being available, and a catalog listing never means Sonara may download it.

- [Who can do what](#who-can-do-what)
- [The Watch center](#the-watch-center)
- [Following and monitoring](#following-and-monitoring)
- [How checking works](#how-checking-works)
- [Releases](#releases)
- [Monitoring targets](#monitoring-targets)
- [Upcoming releases and the release calendar](#upcoming-releases-and-the-release-calendar)
- [Reminders](#reminders)
- [Notifications and the Watch digest](#notifications-and-the-watch-digest)
- [Calendar feeds](#calendar-feeds)
- [Monitoring profiles](#monitoring-profiles)
- [Release Radar](#release-radar)
- [Generated playlists](#generated-playlists)
- [The Discovery Inbox](#the-discovery-inbox)
- [Music videos and channels](#music-videos-and-channels)
- [External playlists](#external-playlists)
- [Activity](#activity)
- [Your data](#your-data)
- [Content restrictions](#content-restrictions)
- [Automating it](#automating-it)
- [Rewind](#rewind)
- [Servers that check no catalog](#servers-that-check-no-catalog)
- [Pages that moved from Collections](#pages-that-moved-from-collections)
- [For administrators](#for-administrators)
- [What isn't available](#what-isnt-available)

## Who can do what

Watch has no permissions of its own. It uses the ones its parts already need.

| Permission | Who has it by default | What it allows in Watch |
|------------|-----------------------|-------------------------|
| `library.stream` | Everyone who can listen: restricted and standard users, library managers, administrators, demo guests | The Watch center; following artists; your preferences; releases, their history and availability; upcoming releases and the release calendar; reminders; calendar feeds; Release Radar and generated playlists; the Discovery Inbox; music videos; activity; notifications; exporting and deleting your Watch data |
| `collections.use` | Standard users, library managers, administrators | Monitoring artists, releases, compositions, labels, credits, feeds, channels, searches and module targets; pausing, resuming and checking them now; monitoring profiles; Provider status; the automatic monitoring preview |
| `imports.create` | Standard users, library managers, administrators | External playlists (they're playlist subscriptions) |
| `acquisition.manage` | Administrators | The server's Watch settings and the provider usage history |

Other permissions still decide the rest:

- Downloading anything needs `acquisition.request`, as everywhere in Sonara. Without it, what you choose to get goes
  on your wishlist. Approving a download that waits for approval needs `acquisition.approve`.
- Confirming or removing the link between a music video and a recording needs `metadata.edit`.
- The server's Collections settings (monitoring itself, budgets, monitored artists and releases per person) need
  `acquisition.manage` too.

Demo guests can follow artists and use the calendar, reminders, Radar and the Inbox, but can't monitor (they don't
have `collections.use`), make calendar feeds or download anything.

Everything in Watch is personal: nobody sees your follows, targets, reminders, Inbox decisions, relevance reasons or
listening, administrators included. What's shared is the catalog: everyone sees the same releases, dates and history,
and one check of an artist, release, label or feed serves everyone who watches it.

## The Watch center

**Watch** in the account menu opens the center. Pin it to Your Library like any page. Sections are listed only once
they work on your server, and only those you may open.

| Section | What's there |
|---------|--------------|
| Overview | Twelve counters (below) and links to the pages; **Customize** chooses which counters show |
| Release Radar | Your Release Radar playlist, why each track is in it, new music beside it that isn't in your library, and its weekly copies |
| Upcoming releases | Releases on the way from artists you follow or monitor, soonest first, with how far ahead, whose releases and which dates to show |
| Release calendar | Releases by day, month or year, as a month, week, agenda or timeline |
| Discovery Inbox | What Watch found for you, to act on, snooze, dismiss or ignore |
| Monitored artists | The artists you follow or monitor (all, followed, monitored or paused), with their state, profile, the settings that apply and where each comes from, completion, latest and next release, and when they were and will be checked |
| Monitored releases | The releases you monitor, owned or not (`collections.use`) |
| Monitored compositions | Songs you watch for new versions (`collections.use`) |
| External playlists | Your playlist subscriptions as Watch sees them (`imports.create`) |
| Discovery searches | Your saved searches (`collections.use`) |
| Labels, credits and feeds | Your label, credit, feed and module targets (`collections.use`) |
| Music videos | Videos Watch found for you, and the YouTube channels you watch |
| Activity | Your monitoring history together with catalog changes about what you follow and monitor |
| Notifications | Your reminders, Watch notifications and calendar feeds |
| Monitoring profiles | Official profiles, profiles for everyone and your own (`collections.use`) |
| Provider status | Each catalog service: what it can and can't do for Watch, its health and today's requests (`collections.use`) |
| Settings | Your Watch settings, and the server's for people with `acquisition.manage` |

Pages update live while you have them open, through the `watch` real-time channel.

**The overview** counts monitored artists, upcoming releases, releases expected this week, newly discovered
recordings, pending approvals, acquisition opportunities (missing recordings with an authorized source), recently
completed releases, temporary quality fallbacks, active monitoring jobs, provider failures, deferred jobs and
monitoring request usage (today's catalog requests against the daily budget). A counter whose part isn't available on
the server is left out and named, never shown as zero.

**A release's page** (`/watch/releases/<id>`, from any list, notification or the **Release details** link on an album
page) shows the release with its type, date, precision and confidence, and these parts:

| Part | What it shows and does |
|------|------------------------|
| Release status | Its lifecycle and since when, the date with its precision and confidence, and conflicts between sources |
| Reminder | Your reminders for it; **Remind me** with the days you choose |
| Monitoring | Whether you monitor it (or an artist you monitor covers it), its acquisition mode, profile and preferred edition, the last and next check; **Monitor this release**, **Pause**, **Resume**, **Check now**, **Stop monitoring** |
| Completeness | How many of its tracks are in your library and how many are out so far, and your collection for it when you monitor it |
| Tracks, Acquisition, Sound quality, Replication | The preferred edition's tracks, each owned, out, still to come, requested or missing; requested, in progress and available sources for your missing tracks; Quality compliance and upgrades; owned and replicated copies |
| Availability by region | What the catalogs say about each region, your regions first |
| Editions, Date history, Sources, Release history | Every edition, each date a source gave and when, the catalog references it's known through (never links), and its changes |

The album page shows the Release status, Reminder and Monitoring parts before its own completeness panel.

**An artist's page** has a **Watch** panel in its overview tab, after the albums:

| Part | What it shows and does |
|------|------------------------|
| Following | Whether you follow and monitor the artist; **Follow**, **Unfollow**, **Check now**, **Stop monitoring** |
| Upcoming | Their releases on the way |
| Releases | Their releases in the catalog |
| Monitoring settings | The settings that apply, where each comes from and why one was lowered (`collections.use`) |
| Collaborations and credits | Their appearances on other artists' releases, compilations apart, and frequent collaborators, from stored data |
| Discoveries | What the Discovery Inbox holds about them |

A part with nothing to show says so, and parts the server doesn't have are left out.

## Following and monitoring

Following and monitoring are two separate choices about the same artist.

| | Following | Monitoring |
|-|-----------|------------|
| Needs | `library.stream` | `collections.use`, and monitoring turned on for the server |
| Costs | Nothing: no catalog requests | Catalog requests, shared with everyone who monitors the artist |
| Sonara checks catalogs for the artist | No | Yes, on a schedule (see [How checking works](#how-checking-works)) |
| You get | The artist in your followed artists and Discover; their known releases in upcoming releases, the calendar and Release Radar; automatic reminders; notifications when one of their releases gets a date, moves, is cancelled or comes out | All of that, plus new releases announced to you by your release types, mode and exclusion rules, an artist discography collection kept in step, and your acquisition mode applied |
| Limit per person | 500 followed artists | 50 monitored artists (paused ones count) |

**Unfollowing never stops monitoring, and stopping monitoring never unfollows.** You can monitor an artist without
following it (it isn't listed with the artists you follow), and follow one without monitoring it. An artist leaves
Watch when both are off. Following alone tells you about releases Sonara already knows, which for an artist nobody on
the server monitors may be few.

**Artists outside the library.** You can follow or monitor an artist by its MusicBrainz identity before any of its
music is in the library. Its catalog is checked and its releases announced like a library artist's, and once its music
arrives the follow joins the library artist.

**Monitoring an artist.** **Monitor** on the artist page opens the monitoring dialog and follows the artist too, as
before. Automatic monitoring monitors without following, and unfollowing an artist you monitor leaves it monitored
without following. The modes, parts and acquisition modes are the ones described in
[COLLECTIONS.md](COLLECTIONS.md#monitoring-artists-and-releases). On Watch → Monitored artists you can select several
artists to pause, resume, check now, change their profile or stop monitoring.

**Monitoring a release.** You can monitor any release in the catalog, owned or not, from its page: it becomes your
monitored release collection (with the edition you prefer), and counts against the limit of 200 monitored releases. A
release an artist you monitor already covers says so.

**Pausing.** **Pause** on an artist, release or target stops its checks, notifications and acquisitions without
removing anything; **Resume** starts them again. When an administrator lowers a limit below what you monitor, your
newest artists, releases or targets beyond it are paused and resume by themselves when there's room. A pause you chose
never ends by itself.

**Follows and monitoring from another app.** Followed artists imported with [Sonara Migration](MIGRATION.md) keep the
date you followed them and never turn monitoring on. Imported monitoring (from Lidarr or a Sonara bundle) arrives
paused, with the reason *imported*, until you start it from the migration's **Imported monitoring** panel, which
spreads the first checks within the catalog budget. Until a migration's follow-up automation is reviewed (on its page), the
favorites and follows it imported don't enroll anything in Collections or download music videos.

**Checking now.** **Check now** refreshes an artist, release or target within the catalog budget. Something checked
minutes ago isn't asked again.

**Automatic monitoring.** When an administrator allows it, automatic monitoring can monitor artists for you by rules.
Watch → Settings → **Automatic monitoring** has the switch (shared with Collections → Settings) and the rules Watch
adds: your N most played artists (1 to 500), artists you listened to for at least N minutes, artists you follow (also
outside the library), and artists you liked or asked more of in Discover's recommendations. Collections → Settings
keeps the others (artists in your favorites, played N times, in chosen playlists, with several albums in the library,
or in chosen genres) and the mode and profile they get. A daily pass monitors at most 20 artists per person, without
following them, within your limit and never an artist you stopped monitoring or unfollowed. When a run would start
more than 10 for you (the administrator can change that), it proposes them in the Discovery Inbox instead, with the
reason, for you to monitor or dismiss; a proposal isn't repeated for 30 days. The preview below the rules shows what a
run would do before you turn it on.

## How checking works

**One check for everyone.** Each artist, release, label, feed, channel, search and module target is one catalog
reference however many people watch it, and it's checked once. What you see from a check is filtered by your own
settings and content restrictions.

**The monitoring pass** runs every 10 minutes while monitoring is on. It takes up to 25 artists that are due (those
batched detection found something for first, then the longest due) and checks each on its own: one that fails never
stops the others, and work a stopped worker left is picked up again after 30 minutes. Within a pass, artists whose
monitoring profile has a higher **refresh priority** go first (the highest among the people monitoring the artist), so
when the request budget runs out they've been checked. One check stores at most 50 new release groups (the rest on the
next one). Monitoring targets are checked by their own pass, also every 10 minutes, ordered by their own priority.

**When an artist or release is due again** depends on what's happening:

| Situation | Checked every |
|-----------|---------------|
| Within 3 days of a release date (before or after) | 4 hours |
| A release announced within the next 30 days | 24 hours |
| An active artist: a release in the last 180 days, or something announced | Week |
| Everyone else | 2 weeks |

Each interval is spread by up to 15 % so checks don't all happen at once (MusicBrainz asks for that). A profile that
sets its own refresh interval replaces the steady interval (never shorter than the server's Collections refresh
interval, a week by default), and the release-date intervals still apply when they're shorter. **Manual** monitoring
is checked only when you ask.

**The first check of an artist is quiet.** It records the existing discography without announcing anything; later
checks announce what's new. A release found later that came out more than 30 days earlier is a *newly found older
release*: it shows in the Discovery Inbox and the activity, never as a "New release" notification.

**Batched detection.** Once a day, one ListenBrainz request for fresh releases (30 days back and ahead, public, no
token) finds the monitored artists that have a release Sonara doesn't know yet, and makes them due now with a higher
priority. So an artist's whole discography is read only when something changed. It runs only while someone monitors an
artist with a MusicBrainz identity in a mode other than Manual. Nothing is announced from ListenBrainz's answer itself:
the artist's own check does that.

**Budgets.** Every request counts against the server's catalog budget (60 per run, 2,000 a day by default, in
Collections' settings) and against the service's own daily limit (MusicBrainz 2,000, Deezer 2,000, ListenBrainz 24).
MusicBrainz allows one request a second for the whole server, and people's own lookups go first. When a budget runs
out, checks wait: what's due stays due and runs at the next pass or the next day, and nothing fails. The first time a
daily budget runs out each day, the people who manage acquisition get one notification, workflows get *Monitoring
budget reached*, and the people affected see that refreshes wait in their Discovery Inbox.

**When a service fails**, Sonara keeps everything it knew and removes nothing. It tries again after an hour, then
twice as long each time up to a week, and never before a service that answered "too many requests" said it may be
asked again (such a service is left alone for an hour, longer each time that day). After three failures in a row the
people relying on that check find a monitoring problem in their Discovery Inbox, and the people monitoring an artist
get one notification.

**Provider status** (Watch → Provider status) lists each catalog service with what it can do for Watch, what it can't
and why (for example: Spotify no longer lists new releases, labels or markets, and reads only playlists you own or
collaborate on; Deezer lists albums, not release groups; MusicBrainz has no push and no "changed since" query), its
health, today's requests against its limit, errors and throttling, and services Sonara can't use (Qobuz, Bandcamp).
People who manage acquisition also see each service's requests over the last 7 days.

## Releases

### Dates, precision and confidence

A release's date is as precise as its sources give it: a **day** (2026-05-15), a **month** (2026-05) or a **year**
(2026), or unknown. Sonara never makes up a day nobody gave: a month date is shown as "Sometime in May 2026", sorts
after the dated releases of that month, and gets reminders only once its day is known.

Each date also says how sure it is:

- **Catalog**: a catalog lists it. MusicBrainz's future dates are entered by its editors, so a catalog date isn't an
  official announcement.
- **Unconfirmed**: only a feed or a module announced it.
- **Conflicting**: sources give dates that can't both be true. Both stay in the date history.
- **Official** is reserved in the API for a date set by hand, which Sonara has no way to do yet. Flow's conditions
  don't offer it.

"Confirmed" in filters means a day date from a catalog. Release days start at midnight UTC unless a source states the
release's time zone; "today" and "this week" are in your own time zone (your preferences; UTC when unset).

### Lifecycle

Every release in the catalog has one lifecycle state, the same for everyone. Whether *you* own, requested or completed
it is worked out for you and never stored on the shared release.

| State | Meaning |
|-------|---------|
| Unconfirmed | Listed without a date |
| Announced | Dated to a month or a year, still to come |
| Scheduled | Dated to a day, still to come |
| Pre-release | Still to come, but a single from it is out |
| Partially released | One of its editions is out (in another region, say) |
| Delayed | Its date moved later; stays while it's still to come |
| Released | Its day began (a month or year date: the period ended) |
| Available | Out, and a catalog lists its whole tracklist (a month or year date counts as out once its period began) |
| Cancelled, Withdrawn | Every edition was cancelled or withdrawn |

The states *unavailable* and *archived* are reserved in the API for releases that leave the catalogs, but nothing sets
them yet, and Flow's conditions don't offer them. A more precise date inside the old period (May, then 15 May) is a refinement, not a delay. A date passing makes a
release *released*, which isn't the same as available to download: getting it still means searching the authorized
sources. Cancelled and withdrawn releases keep their history and never touch music you have.

### Release day and progressive completion

On release day, the recordings a collection left out because they weren't out yet come back as requirements, and your
acquisition mode applies. For the first days after a release, Sonara looks for its missing recordings again 1, 6, 24
and 72 hours after it came out (then the usual weekly search), within Collections' searches per run.

A release's completeness counts what's out, not only the album day: a song already out on a single counts as released
for you before the album (the album is then *pre-release*), so its page says, for example, "3 of 11 tracks in your
library · 4 released so far", and its tracklist marks each track owned, out, still to come, requested or missing.

### Regions

**Availability by region** on a release's page lists the regions catalogs gave release events for (ISO country codes,
plus worldwide and Europe), as available, pre-order, scheduled or unavailable, with the date and the editions. Your
regions come first: those of the monitoring profile that applies to the release (your monitor of it, else your follow
of its artist, else your default profile), then those in Watch → Settings → Your preferences, most important first. A
region no catalog mentioned isn't listed: unknown is never shown as unavailable. A catalog listing in a region never
makes something downloadable. Regions only order this list: they don't change which date a release shows.

### History and sources

A release's **Date history** keeps every date each source gave and when Sonara saw it, so a conflict shows both sides.
Its **Release history** lists the catalog changes: newly listed, an older release found late, a new edition, a
tracklist listed or changed, date, status, label, artwork or credit changes, corrections, listings that went away and
lifecycle changes. Changes carry values and titles, never links.

## Monitoring targets

Besides artists and releases, you can watch other things. Each is a **target** (`collections.use`); everyone watching
the same thing shares one check of it, and each person gets what their own filters keep.

| Kind | Where | What it watches | Checked |
|------|-------|-----------------|---------|
| Composition | Monitored compositions | New covers, remixes, nightcore, daycore, acoustic, instrumental, live, slowed, sped-up, alternate mix, remaster and re-recording versions of a song, on every recording service set up. Each result is checked like reverse discovery: the same song, says it's that version, names the original artist, and a length that fits a speed change. A version already in the library is never offered | Weekly |
| Label | Labels, credits and feeds | A record label's new releases on MusicBrainz, by release type and from a date (a new target looks 90 days back) | Daily |
| Credit role | Labels, credits and feeds | An artist's appearances on other artists' releases in the roles you choose (featured, remixer, producer, composer, lyricist, writer, performer, vocalist, instrumentalist, arranger, conductor, mixer, engineer: at least one, roles are opt-in). A profile with collaboration roles narrows which of them are proposed. Collaborators are proposed in the Inbox, never followed for you; compilations are kept apart. The first check offers only what's dated within 60 days | Weekly |
| Discovery search | Discovery searches | A saved search on MusicBrainz or Deezer by genre, tag, label or version type (with release type, dates and country on MusicBrainz). It offers at most 25 results it hasn't offered before (the first run only recent ones) and never the whole catalog. Searching by composer isn't possible: watch a composition instead | At most daily |
| Feed | Labels, credits and feeds | A label's or artist's RSS or Atom feed, optionally only posts with one of up to 10 words. Posts become unconfirmed announcements; the first fetch offers only the last 14 days | Every 6 hours |
| Channel | Music videos | A YouTube channel's new uploads (see [Music videos and channels](#music-videos-and-channels)) | Every 6 hours |
| Module | Labels, credits and feeds | What an installed module can watch, with the settings it asks for. What it finds is unconfirmed; the module never learns who watches | As the module allows, at least an hour apart |

Each target has a name, filters, a profile, an acquisition mode (Disabled by default; only compositions and channels
can download, and Automatic needs `acquisition.request`) and a priority (−100 to 100) that orders the checks. Matches go
to the Discovery Inbox, with one notification per check unless the target's profile says to ignore them.
**Matches** on a target lists everything it found. Deleting a target archives it; nothing it brought in is removed.

**Limits per person** (the administrator can change them): 100 targets in all, 50 compositions, 25 labels, 10 credit
targets, 10 searches, 25 feeds, 25 channels and 25 module targets.

**Feeds are handled carefully.** A feed's address goes through the server's outbound rules, and private, loopback and
reserved networks are always refused, also behind a redirect (at most three, each checked). Feeds are fetched only
when they changed, at most 50 items and 5 MB. Titles and summaries are kept as plain text with anything that looks like
an address removed, and nothing in a post is fetched, followed or run.

A target's matches leave out what your content restrictions hide, and what a check records as history rather than
news (a feed's back catalog, an artist's older credits, a version you already have) is never a match.

## Upcoming releases and the release calendar

**Upcoming releases** lists the releases still to come from artists you follow or monitor (by library or MusicBrainz
identity), releases you monitor and releases you have reminders for, soonest first. A month or year date counts while
its period isn't over and comes after the dated releases of that period. Cancelled, withdrawn and unavailable releases
are left out. They're announcements: nothing can be played or requested until they come out.

The **Release calendar** shows releases by their date, up to 400 days at a time, as a month, week, agenda or timeline.
Day dates sit on their day; month and year dates in "Sometime in May 2026" and "Sometime in 2026" bands. Filters:
followed, monitored, genre, label, release type, confirmed dates only, in your library, missing (out but not in your
library), an artist, and music videos on the day they were found (videos have no reliable release dates). Watch →
Settings → Notifications and reminders → **Release calendar** chooses how it opens, the first day of the week, whether
month and year dates show, whether videos show, and followed artists only.

## Reminders

**Remind me** on a release still to come sets reminders a number of days before (0 is release day). Up to five, 0 to
365 days before; your default days are yours (Watch → Settings → Notifications and reminders) or the server's (7, 1
and release day).

- **Automatic reminders** are made when you follow or monitor an artist with a release on the way, and when a release
  still to come is announced to you, unless you turned reminders off, turned the artist's notifications off, or the
  artist's profile turns reminders off or sets its own days. A reminder you cancelled never comes back by itself.
- **Reminders wait for the day.** A release known only to the month or year gets its reminders once its day is known.
- **They follow the date.** When a release moves, its reminders move with it (one already sent fires again for the new
  date; one whose day has passed is skipped), and you get one "new date" or "delayed" notification. A cancelled or
  withdrawn release cancels its reminders and tells you once.
- Reminders are sent on the right day in your time zone ("comes out tomorrow", "in 3 days", "Out today"), checked
  every 10 minutes. When several reminders of one release are due at once, only the closest to release day is sent.

Your reminders are listed under Watch → Notifications.

## Notifications and the Watch digest

Watch notifications have their own category, **Watch**: release announced, date changed, release delayed, release
cancelled, release day, release out, reminders, discoveries, collaborations, music videos, external playlist changes
and monitoring problems. Each links to the release's page or the Watch center, never to an outside address.

- **Once per piece of news.** A release announced by three catalogs, or by two workflows, notifies you once; a new
  date is news once per date. Unread notifications about the same release and kind merge, and announcements,
  discoveries, collaborations and videos merge per artist and day.
- **You choose.** Watch → Settings → Notifications and reminders → **What notifies you** turns each kind on or off.
  Each artist's notifications can be turned off on its page (a pause you chose silences it too), and a profile can
  turn notifications or kinds off for what it applies to. Muting the Watch category in Settings → Notifications turns
  them all off.
- **Summaries.** Get Watch news as it happens, as one summary a day or one a week, or the server's default (a daily
  summary unless your administrator changed it). A summary ("Watch today", "Watch this week") counts each release once
  per kind of news, comes from a durable record so nothing is lost when a worker restarts, and isn't sent for an empty
  period. Monitoring problems and administrator alerts always arrive at once. When the administrator turns summaries
  off, everyone gets Watch notifications as they happen. Your Collections choice was copied when Watch arrived.
- **Nobody hears about what they may not see.** Content restrictions are checked for each person told (announcements,
  date changes, reminders, videos).

Since Watch, the Collections digest no longer counts new and upcoming releases, artists monitored automatically,
paused monitoring or unavailable catalog services. Release announcements are Watch notifications; the Collections
notifications about the rest arrive at once ([COLLECTIONS.md](COLLECTIONS.md#notifications-and-digests)).

**Quiet hours** (off by default; 22:00 to 07:00 unless you change them, in your time zone): during them, Watch
notifications still appear in Sonara, but your webhooks and notification modules get them when the quiet hours end.
Administrator alerts never wait.

**Where notifications go.** Every Watch notification appears in Sonara and goes to the webhooks you set up in Settings
→ Notifications. Sonara doesn't send email or push notifications itself: a notification module can. Desktop
notifications come with an update of Sonara Desktop.

## Calendar feeds

A calendar feed puts your release calendar in another calendar app through a private address. Make one under Watch →
Notifications → **Calendar feeds**, with a name and optionally only followed or monitored artists, release types,
genres and labels.

- **The address is shown once**, when you make the feed. Sonara keeps only a hash of it, so it can't be shown again:
  make a new feed and revoke the old one. Anyone with the address sees the feed, so treat it like a password.
- **Revoke** stops it at once: calendar apps get "not found" from then on.
- **What's in it:** one all-day event per release with a known day, from 30 days ago to a year ahead, as you may see
  them now (your follows, monitoring, reminders, restrictions and the feed's filters). Events are titled
  "Artist – Title" and marked confirmed, tentative (date unconfirmed or conflicting) or cancelled (so subscribed
  calendars drop them); a changed date updates the event. Month and year dates aren't events. Feeds hold no artwork
  and no stream, download, storage or service links. Calendar apps are asked to refresh every 12 hours.
- Up to 5 feeds per person. A feed whose owner was deactivated or can no longer listen, and every feed while the
  administrator turned feeds off, answers "not found" too. Demo guests can't make feeds.

Without `SONARA_PUBLIC_URL` the address Sonara shows is relative: put your server's address in front.

## Monitoring profiles

A monitoring profile is a reusable set of choices for what Watch monitors and what happens to what it finds
(Watch → **Monitoring profiles**, `collections.use`). Monitoring profiles are [collection
profiles](COLLECTIONS.md#collection-profiles): the same list, the same files, the same limits (100 of your own).

**Which settings apply.** Each setting comes from the first level that sets it:

1. the artist's, release's or target's own settings;
2. its profile;
3. its collection's profile;
4. your default monitoring profile (Watch → Settings → **Profiles and your data**);
5. your library defaults (Collections → Settings, and your Watch reminders, reminder days and regions);
6. the server's defaults (Watch's only notify, never acquire automatically).

The administrator's limits apply last. Profiles that need review, and profiles you can't see, are skipped. The
**Monitoring settings** part on an artist's page shows where each value comes from and why one was lowered.

**What a profile can say**, besides the Collections settings:

- **What happens to each kind of discovery** (`actions`): for each release type (album, single, EP, live, compilation,
  remix…), each version type (cover, nightcore, acoustic…), older releases found late, announcements, collaborations,
  label releases and search matches, one of **Acquire automatically**, **Ask for approval**, **Add to wishlist**,
  **Notify only** or **Ignore**, plus a default. A kind the map doesn't name is ignored when its release type is excluded,
  notified when the profile doesn't monitor that release type or collect that version type, and otherwise follows the
  default or the acquisition mode. An action never asks for more than the acquisition mode allows: Disabled and
  Suggest only notify, without `acquisition.request` it becomes the wishlist, and while the server's automatic
  acquisition is off it asks first. The map applies to new releases of the artists it covers, to requirements of the
  collections it covers and to the matches of targets that use it; without a map anywhere, Collections' behaviour
  applies (notify, and the acquisition mode).
- **Reminders** on or off, and its own reminder days.
- **A music video policy** (notify only, link to the video only, add to wishlist, acquire from authorized sources,
  acquire and copy to the cloud) and the kinds of video it wants (see
  [Music videos and channels](#music-videos-and-channels)).
- **What to do with external playlists** you subscribe to (see [External playlists](#external-playlists)).
- **Which Watch notifications** to send for what it applies to.
- **Collaborations to propose:** credit targets that use the profile propose only these roles (in the Discovery Inbox,
  notifications and workflows); none chosen keeps every role the target watches. The target's **Matches** list still
  shows everything its own roles found.
- **Refresh priority** (−100 to 100): among the artists a monitoring pass takes, those whose profile ranks higher are
  checked first (see [How checking works](#how-checking-works)). Labels, searches and other targets use their own
  priority.
- **Regions:** listed first in a release's availability by region, before the regions in your preferences (see
  [Regions](#regions)).

Watch's names for existing settings are accepted too (`version_types` for versions, `version_confidence` for the
minimum confidence, `max_versions` for versions per song).

**Official profiles** are read-only; **Copy** one to make it yours (lowered to the server's limits, without someone
else's storage location or a quality profile you can't use).

| Profile | What it does |
|---------|--------------|
| Casual Listener | New releases of the artists you follow are notified, with reminders; missing music is only suggested |
| Release Day Collector | New albums, EPs and singles are requested on release day: automatically where the server allows it and you may download, otherwise for approval or through your wishlist; older releases found later are only shown; reminders the day before and on the day |
| Flexible Audiophile | Prefers verified lossless and close matches through Sonara Quality's Flexible Audiophile profile, accepting good lossy files as temporary fallbacks; only suggested |
| Discography Collector | New and newly found older albums, EPs and singles; acquisitions wait for your approval |
| Nightcore Enthusiast | Covers and nightcore versions of the songs you choose and their missing originals, at most two versions a song; only suggested |
| Music Video Collector | Official music videos of the artists you follow, acquired from authorized sources where the server and your permissions allow (otherwise wishlisted); the audio is only suggested |
| Independent Music Explorer | New releases of the artists you apply it to, shown to you, nothing acquired automatically. Credit targets that use it propose only featured and remixer appearances: add a credit target for an artist to watch the records they're featured on or remix |
| Minimal Storage Listener | Studio albums only, notified, never acquired automatically; within 5 GB, efficient formats (Sonara Quality's Storage Efficient), no extra editions, remasters or duplicate copies |
| Hybrid Cloud Listener | Eligible releases go to your wishlist; originals stay local and Sonara Storage's replication makes cloud copies and streaming variants (Sonara Quality's Hybrid Cloud) |
| Album Collector, Completionist | The two Collections profiles, unchanged |

Casual Listener now monitors future releases, Nightcore Enthusiast also collects covers, and Audiophile, Minimal
Storage and Cloud Streaming Collection were renamed. The nine Watch profiles are also published as `collection_profile`
templates in [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates). An imported profile whose video
policy acquires arrives as notify, and the review says so.

## Release Radar

Release Radar is a playlist of new music you have, kept for you once you turn it on (Watch → Settings → Release Radar
and discoveries; off by default). It holds recordings in your library released within the last 14 days (by the
release's own date; a month or year date only when the whole period is inside the window, a reissue by its original
date) from:

- artists you follow or monitor, songs you monitor, and artists you told Discover you like;
- with personalization on, also artists you liked or play most, artists related to them and your most played genres.

Each track says why it's there. A recording on several releases is listed once, at most 3 per artist, and recordings
you turned down (a "not interested" in Discover or an ignored Inbox item) never come back. You can leave out explicit
tracks or what you've played, change its size (10 to 500, 50 by default), window (1 to 90 days) and refresh period (1 to
168 hours, daily by default), and keep a copy of each week: once a week (by your week, in your time zone) the Radar is
copied into a playlist ("Release Radar, week of 2026-12-07") that can be shared to view, kept 8 weeks by default and
listed under **Past weeks**; empty weeks are skipped.

**New music beside it.** With **Show new music that isn't in your library** (on by default), releases dated to the
day in the window that you don't have, and Discover's new releases, are listed beside the playlist, never in it, each
with why it's there and why it can't play: Sonara doesn't play music from outside your library. A release opens its
page, where you can monitor it.

**Refresh** rebuilds it now (up to 6 times an hour). Its rules are Watch's: change the Radar's settings rather than
editing it as a smart playlist. Turned off, it stays as an ordinary smart playlist.

## Generated playlists

Watch can keep other smart playlists for you (Watch → Settings → Release Radar and discoveries → **Playlists Watch
keeps for you**; all off by default). They appear in your library like any smart playlist.

| Playlist | What's in it |
|----------|--------------|
| New Releases | Music in your library released in the last 90 days |
| New From Followed Artists, New From Monitored Artists | The same, by artists you follow or monitor |
| New This Week, New This Month | Released in the last 7 or 30 days |
| Recently Acquired Releases | Added to the library in the last 30 days, whatever brought it in |
| New Covers, New Remixes, New Nightcore, Newly Available Originals | Covers, remixes, nightcore versions or originals added in the last 30 days |
| Newly Completed Albums | Albums you now have completely, with a track added in the last 30 days |
| Recently Discovered Older Music | Added in the last 30 days, released more than a year ago |
| Unplayed New Music | Released in the last 90 days or added in the last 30, not played yet |

Each lists a recording once (by MusicBrainz id or ISRC) unless you choose every copy, and refreshes with the library's
smart playlist refresh or every 1 to 720 hours. Turning one off keeps it as an ordinary smart playlist unless you
choose to delete it. A playlist the server can't build says why. New music videos have no playlist: they're on the
Music videos page.

Smart playlists also gained rule fields for this: **Release date** (within or not within the last days, before, after,
empty), **Artist you follow**, **Artist you monitor** and **Composition you monitor**, and sorting by release date.

## The Discovery Inbox

The Discovery Inbox gathers what Watch found for you in one place: announcements, new releases, catalog additions,
older releases found late, upcoming releases, collaborations, artists to monitor, other versions of songs, search
matches, label releases, music videos, playlist changes, and from Collections what can be acquired and what waits for
approval, plus monitoring problems.

- **Every item says why** it's there, and offers only the actions that can work for you: acquire or add to the
  wishlist, approve, monitor the artist, release or song, remind me, add to a playlist (a recording you have, or one
  from outside your library as an external entry), play, open its source, change the profile, and dismiss, snooze,
  ignore or mark done. Actions use the same checks as anywhere else (permissions, limits, demo mode, acquisition
  restrictions). Acquiring a release from the Inbox monitors it with the acquisition mode you choose (ask for approval
  by default).
- **Decisions stick.** The same item from two sources is one item, and dismissing, snoozing (until tomorrow, for a
  week, a month, or a date up to a year ahead) or ignoring it survives the next scan. A snooze that ends opens the
  item again; **Ignore** means never again (for a recording from Discover it also tells Discover you're not
  interested).
- **Many at once:** select items and apply one action to up to 100; each is applied on its own and failures are listed.
- A source that fails or isn't available is named, and the rest still shows.

### Relevance

The Inbox is in date order unless you sort by relevance (Watch → Settings → Your preferences → **Sort discoveries
by**). Relevance always puts what you monitor explicitly (an artist, release, song, label or target) above anything
speculative, unless you weigh "What you monitor" at 0. Within each tier, you weigh (0 to 5) the artists you play, what
you play lately, artists and songs you liked, your most played genres, versions you prefer, how new it is, how sure
the match is, what your collections need, how reliable the source is, audio quality and free storage space.
Popularity isn't a factor.

**Personalization** (Watch → Settings → Your preferences; on by default) lets your listening count. Turned off, the
five listening factors weigh nothing, no reason mentions your listening, and Release Radar uses only what you follow,
monitor and choose. Reasons are yours alone.

## Music videos and channels

Videos reach you two ways: a YouTube channel you watch, or an artist you monitor with music videos turned on (the
existing video matching, one recording at a time, never a search for everything by an artist). Videos have no reliable
release dates, so they're dated by when Sonara found them.

**Watching a channel** (Watch → Music videos, `collections.use`): give the channel's address (`youtube.com/channel/…` or
`youtube.com/@name`). Sonara reads its public feed of recent uploads (about 15) through the server's outbound rules,
once however many people watch it, at most every 6 hours. Uploads from more than 14 days before you started watching
aren't shown. Filters: the kinds of video (official, lyric, acoustic, live, visualizer, alternate; none chosen: any,
unclassified included), what to leave out (shorts, interviews, promos, teasers and reactions by default), up to 20
words, and a minimum and maximum length. Up to 25 channels per person; the administrator can turn channel feeds off.

**What happens to a video** is its policy: the channel's, else your profile's video policy, else the channel's
acquisition mode, else notify.

| Policy | What it does |
|--------|--------------|
| Tell me | One notification for each new video |
| List it to watch on YouTube | Listed on the Music videos page and played on YouTube; nothing is downloaded |
| Save it for later | Kept on the Music videos page as saved for later; nothing is downloaded |
| Download a copy | An authorized local copy, automatically, within the video storage quota, Collections' video limit and the shared acquisition limits, at most 3 per check; what has to wait says why, is tried again at later checks, and you're told once a day |
| Download a copy and replicate it | The same, and the Storage rule that copies new music videos to another location applies; refused while there's no such rule (a *Keep a copy* rule for music videos that runs on import, see [STORAGE.md](STORAGE.md#routing-rules)) |

Downloading needs `acquisition.request` and YouTube authorized for downloads; without them, or while the server's
automatic acquisition is off, a profile's download policy becomes *Save it for later*. Only the kinds you chose are
copied (official videos when you chose none), never unclassified uploads, and for monitored artists only videos
confirmed as the recording's video.

The Music videos page lists what Watch found for you (newest first, by kind and state), with **Link** and **Unlink**
to a recording (`metadata.edit`), **Wishlist**, **Acquire** and **Dismiss**.

## External playlists

**External playlists** (Watch → External playlists, `imports.create`) shows your playlist subscriptions (YouTube
playlists and channels, the other download sources, Spotify, Deezer and TIDAL playlists, feeds) with what each service
allows, when it last synced and what changed. Public Deezer playlists and public TIDAL playlists (with the server's
TIDAL app credentials) can now be subscribed to on the Subscriptions page too; like Spotify they're metadata only, and
missing songs are looked for on YouTube. Spotify reads only playlists you own or collaborate on.

For each playlist you can turn on:

- **Notifications about changes**: one notification per sync that changed something ("2 added, 1 removed, 1
  replaced"), songs you don't have in the Discovery Inbox for 30 days, and the playlist going away or coming back.
  The Subscriptions page's "N new items" notification isn't sent as well.
- **Missing songs**: nothing, manual approval, your wishlist (songs you don't have go there, at most 50 per sync,
  never twice; nothing is downloaded and no download permission is needed) or automatic (through the shared
  acquisition limiter; what has to wait is tried at the next sync, and you're told once a day). Manual approval and
  automatic need `acquisition.request`; a metadata-only subscription takes nothing.
- **A playlist of new finds**: "<name>: new finds" with the songs you don't have yet; each sync adds new ones, and a
  song's place is filled in once it's in your library. Turned off, it stays as an ordinary playlist.
- **Sync into your own playlist**: one of your custom or imported playlists instead of a separate synchronized copy.
  Songs you have are added once (a song already there isn't added twice, and one you took out stays out), and only
  what the sync added leaves when the source drops it.

**Nothing is deleted.** Removals at the source never remove your music, and unsubscribing never deletes your own
playlist. A playlist's **changes** list each sync: added, removed, reordered, newly available (offered again after
being unavailable), metadata changed (titles, artists, album, or the playlist renamed) and replaced (a song left while
another came in at its place). A sync that fails because the source says the playlist is gone is recorded as such.

Up to 25 playlists per person can have notifications, a playlist of new finds or a missing-songs mode chosen here (the
administrator can change that); at the limit nothing new turns on, and a lower limit turns nothing off. Choosing a mode
on the Subscriptions page keeps working as before. A new subscription without a choice follows your monitoring
profile's playlist behaviour (downloads with `acquisition.request`, otherwise the wishlist; notifications; a playlist
of new finds), within the same limit.

## Activity

**Activity** (Watch → Activity) is your own history (following, monitoring, pausing, reminders, Inbox decisions,
Collections actions) together with catalog changes about what you follow and monitor, newest first. Filter it by kind,
artist, release and dates. It never shows anyone else's history, and leaves out what your content restrictions hide.

## Your data

Watch → Settings → **Profiles and your data**:

- **Export my data**: your Sonara data export includes what you follow and monitor, your targets, reminders,
  notifications you got, Discovery Inbox decisions, music videos found for you, calendar feeds (never their
  addresses), generated playlists, Radar copies, your monitoring history and your Watch preferences.
- **Delete monitoring history**: your monitoring history, sent and cancelled reminders, the record of notifications
  you got, Inbox decisions, music videos found for you and Radar copies.
- **Delete all Watch data**: also stops your monitoring (collections are archived, never their music), and deletes
  your follows, targets, all reminders, calendar feeds (their addresses stop working) and Watch preferences. Generated
  playlists stay as ordinary smart playlists.

Your music, playlists, likes, listening history and collections stay either way. Each asks for a confirmation and says
how much was deleted.

## Content restrictions

A person with content restrictions sees in Watch only what they may see in the library, everywhere: lists, the
calendar, releases, reminders, notifications, calendar feeds, Release Radar, the Inbox, activity and Flow. A release by
an artist in the library is visible when that artist is; a release by an artist the library doesn't have stays
visible (it isn't library content); with explicit music hidden, a release whose every edition is explicit isn't
listed, and nor are explicit recordings from outside the library. A release someone may not see answers "not found",
and nobody is told about one.

## Automating it

**Sonara Flow** has fifteen Watch triggers (release date changed, delayed, cancelled or out, catalog changed,
collaboration and music video discovered, monitoring check failed, monitoring budget reached; and for you: your
monitoring paused or resumed, release coming up, release day, discovery search match, external playlist changed),
condition fields over releases and targets, eleven Watch actions (follow an artist, monitor any release, monitor a song
for new versions, create a discovery search, refresh, apply a monitoring profile, pause, resume, create a reminder, add
a discovery to the wishlist, a monitoring report) and eleven official templates. See [FLOW.md](FLOW.md#watch).

**Modules and event webhooks** receive the same fifteen events, and modules can add their own kinds of monitoring
targets. See [MODULES.md](MODULES.md#sonara-watch).

## Rewind

Rewind has a **What Sonara Watch found for you** section, apart from your listening story and only for you: artists
followed, releases discovered, your most active artist, versions and music videos discovered, genres explored,
releases verified in your library on the day they came out, releases acquired entirely in your preferred quality, new
favorites from discovered releases, and the days from a release to your first play of it (releases with a known day
only). Each shows only with real data and can be turned off under Rewind → Your Rewind; share cards leave them out.
Collections history is now kept 400 days by default, so a January Rewind still reads the whole previous year.

## Servers that check no catalog

When monitoring is off, the daily catalog budget is 0 or no catalog service that lists an artist's releases is
available, Watch works from the library and the catalog data already stored. The overview and the monitoring pages say
so, nothing is requested, and the release calendar shows your library's albums by their tagged dates (your followed and
monitored artists' when you have some). Following, reminders, Release Radar, generated playlists and the Inbox keep
working with what's known.

## Pages that moved from Collections

Collections → **Artists**, **Monitored releases** and **Upcoming releases** are now Watch → **Monitored artists**,
**Monitored releases** and **Upcoming releases**. Their old addresses open the Watch pages, the Collections overview's
counters link there, and the Collections API routes keep working. A release on an artist's Discography tab that isn't
in the library opens its Watch release page.

## For administrators

Watch → **Settings** → **Server** and the server parts of the other sections (people with `acquisition.manage`) edit
two settings groups: `watch` for Watch's own settings and `collections` for monitoring itself, budgets and the monitored
artists and releases per person. Every key, its default and what it does is in
[CONFIGURATION.md](CONFIGURATION.md#sonara-watch-watch). There are no environment variables for Watch.

Background work runs on these schedules, each skipping cheaply while nothing uses it:

| Schedule | Every | Runs while |
|----------|-------|------------|
| Catalog refresh (`collections.catalog_refresh`) | 10 minutes | Monitoring is on |
| Batched detection (`watch.detect`) | Day | Monitoring and batched detection are on, and someone monitors an artist with a MusicBrainz identity |
| Monitoring targets (`watch.targets`) | 10 minutes | Monitoring is on (targets, channels, then videos of monitored artists) |
| Reminders (`watch.reminders`) | 10 minutes | Always (reminders, and deliveries held for quiet hours) |
| Digest (`watch.digest`) | Hour | Watch digests aren't off |
| Radar (`watch.radar`) | Hour | Someone has Release Radar or a generated playlist |
| Cleanup (`watch.cleanup`) | Day | Always (retention of catalog changes, the notification record, Inbox decisions and provider usage) |

To set Watch up:

1. Turn on **Monitoring** (Watch → Settings → Server → Catalog checks, or Collections → Settings). Check the catalog
   budget and the per-service limits.
2. Look at the limits per person: followed and monitored artists, monitored releases, targets, channels, external
   playlists and calendar feeds.
3. Decide on the Watch digest default, reminder days and Release Radar defaults.
4. Turn on automatic monitoring and automatic acquisition (Collections → Settings) only if you want them.

Turning off channel feeds or calendar feeds stops them at once. Lowering a limit deletes nothing: monitored artists,
releases and targets beyond it are paused (the newest first) and resume when there's room, and otherwise nothing new
can be added until there's room.

## What isn't available

- **Email, push and desktop notifications from Sonara itself.** Email and push need a notification module; desktop
  notifications come with an update of Sonara Desktop.
- **Spotify's new releases, labels, markets and other people's playlists.** Spotify removed them from its API in
  February 2026; Sonara reads only your own playlists there.
- **Bandcamp and Qobuz.** Bandcamp has no public API, and Qobuz gives API access only to partners it approves. Buy
  music there and add the files to your library or inbox.
- **Apple Music's catalog and storefronts, and YouTube Music.** Sonara uses the public iTunes Search API for searches
  only, per-storefront lookups aren't offered, Apple Music playlists need a paid developer token, and YouTube Music has
  no public API.
- **Push from catalog services.** None offers it in a way Sonara can use (YouTube's needs a public HTTPS address), so
  Sonara checks on a schedule within each service's rules.
- **Exact release times.** Without a time zone from a source, a release day starts at midnight UTC.
- **Guaranteed availability on release day.** A release being out doesn't mean an authorized source has it yet.
- **Regional availability beyond what catalogs state.** Only MusicBrainz release events give regions; unknown is
  shown as unknown.
- **Monitoring producers and songwriters at scale.** Credit targets work one artist at a time, at most 10 per person.
- **Release dates for music videos.** Videos are dated by when Sonara found them.
- **Popularity ranking.** Relevance never uses it.
- **Languages.** Nothing used them, so the field was removed from Watch → Settings → Your preferences; languages saved
  before stay readable through the API.
- **Dates set by hand.** The *official* confidence is reserved for them, but there's no way to set a release's date
  yet.
