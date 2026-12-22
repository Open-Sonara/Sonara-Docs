# Time Machine

Sonara Time Machine looks back at your own listening: any day, month, season, year or decade and its numbers, a
timeline, what you played on today's date in earlier years, soundtracks of past periods, listening sessions, forgotten
favorites, first known listens, your history with an artist, recordings you played that can't play now, earlier
versions of your playlists and library, a Rewind of any period, listening eras, taste comparisons, life chapters and
memories.

**It reads your history and nothing else.** Time Machine works from your plays in Sonara and the listening history
you imported through [Sonara Migration](MIGRATION.md). Nothing is estimated or made up: a "first known listen" is the
first play Sonara knows of, and every page says how much of the period Sonara actually knows about.

**It's private.** Everything in it is yours: nobody else sees your periods, soundtracks, eras, chapters or memories,
administrators included. Something reaches another person only when you share a frozen copy of it with them, on this
server.

**It never downloads or deletes music.** A missing recording can go on your wishlist, and getting it goes through the
usual acquisition rules. Turning Time Machine off, or deleting its data, never touches your music or your listening
history.

- [Who can do what](#who-can-do-what)
- [Turning it on](#turning-it-on)
- [Where the history comes from](#where-the-history-comes-from)
- [Periods](#periods)
- [Overview](#overview)
- [On This Day](#on-this-day)
- [Timeline](#timeline)
- [Soundtracks](#soundtracks)
- [Sessions](#sessions)
- [Forgotten favorites](#forgotten-favorites)
- [First known listens and milestones](#first-known-listens-and-milestones)
- [Artists and their journeys](#artists-and-their-journeys)
- [Missing recordings](#missing-recordings)
- [Playing recordings from back then](#playing-recordings-from-back-then)
- [Historical playlists](#historical-playlists)
- [Historical library](#historical-library)
- [Historical Rewind](#historical-rewind)
- [Listening eras](#listening-eras)
- [Taste evolution](#taste-evolution)
- [Nostalgia suggestions](#nostalgia-suggestions)
- [Life chapters](#life-chapters)
- [Memories](#memories)
- [Sharing](#sharing)
- [Shared with me](#shared-with-me)
- [Automation and notifications](#automation-and-notifications)
- [Leaving things out](#leaving-things-out)
- [Exporting your Time Machine data](#exporting-your-time-machine-data)
- [Deleting Time Machine data](#deleting-time-machine-data)
- [Time Machine and Blends](#time-machine-and-blends)
- [API keys and apps](#api-keys-and-apps)
- [What Time Machine doesn't do yet](#what-time-machine-doesnt-do-yet)

## Who can do what

Time Machine has no permission of its own. It uses ones Sonara already has.

| Permission | Who has it by default | What it allows in Time Machine |
|------------|-----------------------|--------------------------------|
| `library.stream` | Everyone who can listen: restricted and standard users, library managers, administrators, demo guests | The whole Time Machine center and your Time Machine settings; exporting and deleting your Time Machine data |
| `playlists.create` | Standard users, library managers, administrators, demo guests | Saving soundtracks, On This Day, playlist versions and what a recovery point held as playlists; playlists Time Machine keeps up to date; choosing people to share with |
| `vault.use` | Standard users, library managers, administrators | Historical playlists; recovery points in the historical library; recovery points on the timeline |
| `system.manage` | Administrators | The server's Time Machine settings |

Some actions on [missing recordings](#missing-recordings) need the permission of the page they lead to (searching the
library, Vault's recycle bin, Migration, Collections, acquisition).

Demo guests can use Time Machine, but they can't upload memory images, share or receive shares, open historical
playlists or recovery points, or look for a source for a missing recording.

## Turning it on

Time Machine is on by default, for the server and for everyone. **Time Machine** in the account menu opens it, and
**Pin to sidebar** on its Overview puts it in the sidebar. The center's pages are grouped as **Explore** (Overview, On
This Day, Timeline, Sessions), **Listen again** (Soundtracks, Forgotten favorites, First known listens, Artists,
Missing recordings), **Back then** (Historical playlists, Historical library, Historical Rewind), **Your story**
(Listening eras, Taste evolution, Life chapters, Memories) and **More** (Shared with me, Settings).

Sonara counts everyone's listening history in the background, because Statistics, Rewind and [Insights](INSIGHTS.md)
read the same counts. Until yours is counted, pages work from the plays themselves; the numbers that need the count say
so.

### Your settings

Time Machine → **Settings**. Times are in your time zone (your preferences; UTC when unset).

| Setting | Default | What it does |
|---------|---------|--------------|
| **Use Time Machine** | On | Off hides the center and its sidebar destination and stops its work for you. Nothing is deleted; it picks up where it left off when you turn it on again. |
| **Do things on its own** | On | Today's On This Day, anniversaries, rediscovered favorites and keeping dynamic playlists up to date (see [Automation](#automation-and-notifications)), and analyzing your eras again after your history changed. Off: only what you open or make. |
| **Send Time Machine notifications** | Off | Memories of the day, anniversaries and the reminders you set. |
| **Daily memories at** | 9:00 | The hour the daily run starts (0 to 23). |
| **Quiet hours** (From, Until) | Off, 22:00 to 08:00 | Notifications due inside them wait until they end. Past midnight is fine; the same time for both means no quiet hours. |
| **Nearby days** | 3 | On This Day also shows plays this many days either side of the date, apart from the date itself (0 to 7). |
| **A new session starts after** | 30 minutes | The gap that ends a listening session (5 to 240 minutes). Insights uses the same setting. After a change, your sessions are worked out again in the background. |
| **Seasons follow** | The northern hemisphere | Which months are summer. |
| **Weeks start on** | Monday | Calendars here, and the weeks of Insights, which uses the same setting. Weeks in Time Machine's periods are always ISO weeks (Monday to Sunday). |
| **Listening eras are found in** | Quarters | The windows era analysis compares: quarters, half-years or years. |
| **Which file plays** | The same recording, any file | See [Playing recordings from back then](#playing-recordings-from-back-then). |
| **Recordings that can't be played now** | Show them in place, not playable | Or **Leave them out of lists**. |
| **Forgotten favorites** | 10 plays, not played for 365 days, no plays in the last 180 days, artist affinity 0 | See [Forgotten favorites](#forgotten-favorites). |

**Save settings** keeps the changes and **Undo changes** drops them.

**Counting and other work** lists Time Machine's background work for you (counting your history, era analyses, large
soundtracks, long Rewinds) with its progress and why something waits. **Stop** cancels a job, at once when it hasn't
started, otherwise at its next checkpoint. **Count again** (also on the Overview) counts your whole history again; pages
stay correct meanwhile. You rarely need it: Sonara counts again by itself, within the hour, after an import, a deleted
history, a change of time zone and at the end of each month. After an update that changes how something is counted, such
as 1.15.0, everyone's history is counted again once.

### For administrators

Settings → **Time Machine** (or Time Machine → Settings → **This server**), with `system.manage`. The settings are
listed in [CONFIGURATION.md](CONFIGURATION.md#sonara-time-machine-timemachine).

- **Time Machine on this server** (on by default). Off hides Time Machine for everyone and stops its background work
  (its jobs end as cancelled instead of running). Only counting listening histories goes on, because Statistics, Rewind
  and Insights need it. Time Machine's pages say "Time Machine is turned off on this server", and nobody's data is
  deleted. People can still change their Time Machine settings, delete their Time Machine data, and
  see and stop their shares.
- **Sharing** (on by default): whether people may share Time Machine copies with people or roles on this server. There
  are never public links. See [Sharing](#sharing).
- **Time Machine jobs at once** (1 by default, 1 to 4): how many counting jobs, analyses and large soundtracks run at
  the same time across the server. The others wait for a free slot.

Time Machine's jobs run on the worker's `timemachine` queue (a worker consumes every queue unless you limit it). An
hourly schedule, `timemachine.tick`, counts histories that changed, queues each person's daily run and delivers
notifications held during quiet hours. While Time Machine is off, it only counts. Time Machine adds no environment
variables.

## Where the history comes from

Time Machine reads your listening events in your time zone. For the same days and the same sources its numbers are those
of Statistics, Rewind and Insights, which say in [What is counted](INSIGHTS.md#what-is-counted) what a play, a skip and
listening time are.

- **Plays in Sonara**, from the web player, Sonara Desktop, Subsonic apps and anything else that reports plays.
- **Imported listening history** from other services
  ([Imported listening history](MIGRATION.md#imported-listening-history)).
  It's kept apart from your plays in Sonara. Settings → Privacy → **Imported listening history** → **Show in Time
  Machine** (on by default) decides whether it counts here, and a source you leave out there is left out of Time
  Machine too. That section appears once you've imported history.

**Coverage.** Every answer about a period says how much of it Sonara knows. A period is covered when it has at least 5
plays and every day of it lies inside a source's span; otherwise it's partly covered, known only from imported totals,
not covered at all, or left out by your choices. The Overview's **What Sonara knows** lists your sources with their
first and last day, and the months without any plays between your first and last known listen (gaps). A gap may be
time you didn't listen, or history no source kept.

Warnings say what to keep in mind about a number:

- the period starts before your first known listen, or reaches past your last one;
- it has gaps;
- some plays don't say how long they lasted (listening time is then a lower bound);
- some plays are known only to the day;
- some imported history is play-count totals without dates;
- imported history is left out by your settings;
- history collection was paused;
- recent history may be missing (nothing recorded lately);
- a number is an estimate (moods and audio features);
- some recordings are hidden by your library restrictions (your own totals still count them).

**Paused history.** Settings → Privacy → **Collect listening history** turns recording your plays off and on. Since
1.13.0 Sonara remembers when it was off, and Time Machine shows those stretches as paused rather than silent. Earlier
pauses aren't known.

**Day-precision plays.** Some services export history known only to the day. Those plays keep their calendar date in
every time zone, have no hour, and are never part of a session. The timeline's hour view lists them apart.

**Imported totals without dates** (play counts some services give per song) are shown as totals and never spread over
periods.

**Counted and raw months.** For months that are over, Sonara keeps daily and monthly totals of your listening and
reads those. The current month and the one before it, months whose history changed and wait to be counted again, and
everything before the first count are read from the plays themselves. The answers are the same either way; reading the
plays is only slower, which is why soundtracks of long recent stretches may build in the background.

**Summarized months.** An administrator can have single plays older than a limit summarized for good (see [How long
things are kept](INSIGHTS.md#how-long-things-are-kept)). Totals, rankings and first known listens of that time stay what
they were. What needs the single plays doesn't work for it any more: opening a session, the order in which you played,
and what you played at a certain hour.

**Recordings.** A play counts for its recording. A recording that was never matched to your library is still counted
(by title and artist) but never credited to a library artist or album. Recordings your library restrictions hide are
left out of lists and counted as hidden.

## Periods

Wherever Time Machine asks for a period, you can pick a year, a month, a season, a week (Monday to Sunday), a day, a
decade (2010 to 2019) or **Dates** (any days, up to 40 years), from 1970 to 2100. Also:

- **Years ago**: the 30 days around today's date that many years ago (1 to 100);
- **Your first year**: the 365 days from your first known listen;
- **Your earliest month**: the month of your first known listen;
- **A random month**: one with enough history (the same seed picks the same month);
- **Listening era** or **Life chapter**: one of yours.

Seasons are meteorological and follow your hemisphere. A season starts in its year, so winter 2017 in the north is
December 2017 to February 2018. A period that reaches past today or starts before your first known listen is marked
partial. Lists take up to six periods.

## Overview

The Overview shows only panels that have something to say:

- **What Sonara knows**: your first and last known listen, sources, counts, gaps and warnings, and **Count again**.
  "Nothing to look back on yet" means there's no listening history at all.
- **Years with listening**: plays per year; choosing a year opens it in the Timeline.
- **On This Day**: the earlier years with plays on today's date and up to five of the most played recordings then.
- **Soundtracks to make**: up to four ready-made ideas (a year ago, five and ten years ago, your first year, your
  busiest year) for periods Sonara covers well, each saying why. Nothing is made until you choose one.
- **Forgotten favorites**: one to rediscover today, and the ones you played again lately.
- **Listening eras** and **Memories and life chapters** once you have them, with your next reminder and memories dated
  today in earlier years.
- **In progress**: Time Machine's jobs that are running or waiting.

## On This Day

What you played on a date in every earlier year since your first known listen, newest year first. Choose the date (today
by default, never later) and the **Nearby days** (0 to 7, or your setting).

Each year shows:

- the recordings played on the date, most played first;
- nearby plays, kept apart from the date's;
- albums and artists you first listened to that day;
- the sessions that started that day;
- your own playlists created that day, or changed by you that day;
- the tracks, albums and artists you added to your favorites that day. Favorites whose date isn't known (imported ones,
  or ones from before Sonara kept the date) never appear.

Years with nothing are listed under **Years not shown**, with the reason. On 29 February, years without one use 28
February.

Each year, and all years together, can be played, shuffled, queued or saved as a playlist. **Keep as a soundtrack**
keeps the day as a [soundtrack](#soundtracks) with its date fixed (generating it again later gives the same date),
optionally as a playlist too.

## Timeline

The Timeline draws your listening over time: a year as months (with a heatmap of its days), a month as days, a day as
hours (with the plays known only to the day listed apart). A custom range of up to two years shows days; longer ranges
show months. Each bar says whether there was listening, a source covered the time and recorded nothing (silent), no
source covered it, history collection was paused, you left it out, or only imported totals touch it.

**Markers** can be turned on one source at a time: milestones, memories, listening eras, life chapters, playlists you
created, saved revisions of your playlists, and recovery points (with `vault.use`).

**With the keyboard**, the grid is one tab stop. The arrow keys move, Home and End go to the ends of a row, Ctrl+Home
and Ctrl+End to the ends of the grid. Enter or Space selects; Enter again zooms in (a double-click zooms too). **Show
as a table** gives the same numbers as a table.

Selecting a bar shows its numbers: plays, listening time, active days, top recordings, artists, albums and genres,
first known listens and the busiest day. From there you can make a soundtrack of it, open On This Day for that
date, see that day's sessions, or open the period in Listening eras or Historical Rewind.

## Soundtracks

A soundtrack is a playlist idea made from your history: a strategy, up to six periods and some rules. Making it gives
a numbered **snapshot**: a frozen list of what it chose, with the coverage of its periods. Making it again gives a new
snapshot; earlier snapshots and playlists saved from them never change. Sonara keeps a soundtrack's 30 newest
snapshots, plus every snapshot saved as a playlist.

| Strategy | What it picks |
|----------|---------------|
| **Most played** | The recordings you played most often in the periods |
| **Most listened** | The recordings you listened to longest; plays without a known length don't count toward it |
| **Favorites then** | Favorites you had added by the end of the period (when the date is known), then tracks you rate 4 or 5 today that you played then |
| **First known listens** | Recordings whose first known listen falls in the periods, in that order |
| **Forgotten favorites** | Your [forgotten favorites](#forgotten-favorites) |
| **Representative** | A varied sample of what you played, weighted by plays |
| **In the order played** | Your plays replayed in the order they happened (repeats kept, unless you turn them off) |
| **Deep cuts** | Less played recordings of artists you played a lot then |
| **Most played artists** | What you played most by the 20 artists you played most then, the artists taking turns |
| **Forgotten albums** | What you played of albums you played a lot then and nothing of for a long time, album by album in the albums' order. An album needs three different recordings you played; the thresholds are those of your [forgotten favorites](#forgotten-favorites), for the album as a whole |
| **Genres you used to play** | What you played of genres that were at least 5 % of your plays then (and 20 plays), and less than a quarter of that share in the last 12 months |
| **Artist journey** | One artist's place in your history (see [Artists](#artists-and-their-journeys)) |
| **Custom** | Every recording you played in the periods, sorted by plays, listening time, first or last play, or at random |
| **On This Day** | What you played on one date over the years, oldest year first, then the nearby days |

The optional rules: a minimum of plays or listening minutes per recording; how many entries per artist or album; a
genre spread; leaving out what you played in the last days; mixing in first known listens or forgotten favorites;
mixing in [suggestions](#nostalgia-suggestions), labelled as such; keeping the order played; only recordings in your
library now; only recordings that meet your quality profile ([Sonara Quality](QUALITY.md)); clean only; shuffled, or
with no artist twice in a row; a length in minutes instead of a number of tracks; which file plays and what to do with
recordings that can't play.

**Seeds.** The same settings, seed and history give the same list; another seed gives another order or sample. **Make
it again** makes a new snapshot with today's data and a new seed (unless you set one); **Again with the same seed**
keeps the snapshot's seed.

Each entry says why it's there (played then, in your library then, a suggestion, or a recording that can't play now)
with its counts and dates.

**Saving as a playlist** (`playlists.create`) makes a new playlist from a snapshot, keeping its order and repeats. A
recording that can't play gets an empty slot when Sonara knows the outside recording it waits for; the rest are listed
as skipped. The playlist never changes when the soundtrack is made again.

**Dynamic soundtracks.** Turn on **Keep a playlist up to date** (`playlists.create`) and Time Machine links a
playlist and makes the soundtrack again daily, weekly or monthly (daily for On This Day, weekly otherwise) while **Do
things on its own** is on; the playlist follows. Each refresh saves the playlist's old entries as a [Vault
revision](BACKUPS.md#revision-history) first, and the playlist's activity reads "Time Machine updated it". Nothing
changes when the list is the same. Turning it off keeps the playlist as it is; deleting the playlist ends the
refreshes.

**Presets** are ten ready-made soundtracks, made only when you choose one. They come as a dynamic playlist, or as a
soundtrack only.

| Preset | What it is | Refreshed |
|--------|------------|-----------|
| On This Day | Today's date over the years | Daily |
| Forgotten Favorites | Your forgotten favorites | Weekly |
| Five Years Ago, Ten Years Ago | Your most played of the 30 days around today's date, five or ten years ago | Daily |
| My First Discoveries | First known listens of your first year | Monthly |
| My Previous Favorite Artists | Two to five years ago, from artists you no longer play as much, three per artist | Weekly |
| Songs I Used to Love | Forgotten favorites with a lower bar (half your minimum plays, at least 3) | Weekly |
| Historical Deep Cuts | Deep cuts over all your history | Weekly |
| Random Musical Era | A sample of one of your kept listening eras, picked each week (needs a kept era) | Weekly |
| Rediscovered Memories | Forgotten favorites you played again in the last 90 days | Weekly |

Soundtracks that read more than six months of uncounted plays, or replay more than 92 days in order without repeats,
are made in the background; the page follows the job and shows the snapshot when it's ready. Deleting a soundtrack
deletes its snapshots; playlists made from it stay.

## Sessions

No service keeps listening sessions, so Time Machine rebuilds them from your plays. Plays from the same source and, where
it's known, the same device belong to one session while each starts at most **A new session starts after** minutes after
the previous one ended. Plays in the web player name their device since 1.15.0. You can try another gap on the page
without changing your setting. Insights has the [same sessions](INSIGHTS.md#sessions), with their numbers and a
comparison of up to four.

- A play ends at its recorded end, else at its start plus the time played. A play without a known length ends where it
  starts and makes the session approximate, and so do times known only to the minute.
- Plays known only to the day are never in a session.
- A session belongs to the day it started, even when it runs past midnight. It shows at most 48 hours of plays.

The list covers the last 30 days by default, and up to 92 days at once. A session's page lists its plays in order, with
repeats: **Replay** plays it from the start, and **Continue the session from here** from any recording. Playing them
makes ordinary new plays: nothing is backdated. With `quality.use` you can play exactly the file that was played (for
plays in Sonara from 1.8.0 on); otherwise the recording's current file plays.

## Forgotten favorites

Recordings you played a lot and haven't played for a long time. A recording qualifies when, by your settings, it has
at least **Played at least** plays (only inside **Only from these periods** when you chose some), its last play was at
least **Not played for at least** days ago, it has at most **Recent plays allowed** plays in the last **"Recent" means
the last** days, and its artist affinity is at least **Artist affinity at least**.

They're ranked by the plays of their busiest 12 months, how much of each play you heard, how much you play their
artist compared with your most played one (0.5 to 1), and a decay that halves the score of a peak ten years old. A
favorite whose date is known, your rating today (4 or 5 stars) and your own playlists raise it a little. Imported
totals without dates are never used. Each favorite shows this evidence: the busiest 12 months, the last known play,
recent plays and what raised it.

**Not certain** means your recent listening may be missing (history collection was off or paused lately, or nothing
was recorded in that time), so it might not be forgotten at all. Those are shown as such and never announced; **Leave
out ones Sonara isn't sure about** hides them. **Only favorites from a period** shows those whose best months fall in
a period.

- **Dismiss** takes a favorite off the **Suggested** list (**Undo** in the message). The **Dismissed** tab lists them,
  and **Bring back** returns one.
- **Leave out of Time Machine** keeps the recording out of every Time Machine page (an
  [exclusion](#leaving-things-out)); undo it from the message or from the exclusions.
- A favorite you play again in Sonara after it was shown moves to **Played again**, checked by the daily run.

The list is computed in the background and stored: again each week from the daily run, after your history is counted
again, and on request. For histories of up to 20,000 plays the first look computes it at once.

## First known listens and milestones

**First known listens** lists what you played in a period and never before it, in the order you first heard it, as
recordings, albums or artists. "First known" means the first play Sonara knows of: importing older history can move
it earlier.

**Milestones** are moments of your history Sonara stores: your first known play; your 100th, 1,000th, 10,000th and
100,000th play; your oldest favorite with a known date; the first playlist you made; the first known listen of each
artist and each top-level genre; your busiest day (by listening time); your longest session. When an import moves a
milestone earlier, it keeps its identity and only its date changes. Milestones whose subject you left out or can't access
aren't shown. Insights' [achievements](INSIGHTS.md#achievements) are another list, with rules of their own.

Milestones appear on the timeline (first listens of artists and genres grouped per day), in [Historical
Rewind](#historical-rewind) and Rewind's own reports as a **Milestones** card, and as
[anniversaries](#anniversaries).

## Artists and their journeys

**Artists** lists your most played artists in a period (or in all your history), credited like in Insights and Statistics
(a duet counts for both performers). Plays of recordings not in your library are counted apart, never under a name.

An artist's **journey** shows your history with them: plays and listening time, your first and last known listen, a
month-by-month timeline, top recordings and albums, your busiest three months with them, more or less each year,
version types, their recordings you've forgotten, their releases after your last listen (from [Sonara
Watch](WATCH.md)), and their releases next to the order you discovered them. Quiet stretches of three months or more
are marked; they may be time you didn't play them, or history Sonara doesn't have.

A journey makes soundtracks in five modes: **My history with this artist**, **The songs that introduced me**, **My
favorite era of this artist**, **Forgotten recordings**, and **Then and now** (what you played then, with their later
recordings next to it as suggestions; without periods you choose, "then" is your first year with the artist and "now"
the last 90 days). They're kept under Soundtracks. A journey can be [shared](#sharing).

An artist's page in the library shows **Your history** with that artist when you have known plays of them, with a link
to the journey.

## Missing recordings

Recordings you played that can't play now, most played first, for all your history or a period. Each says why:

| Reason (filter) | What it means |
|-----------------|---------------|
| Deleted | The track is in the recycle bin, or gone for good (its plays keep the title and artist) |
| File missing | The track is there but its file isn't |
| Storage unavailable | Its file is on a storage location Sonara can't read right now |
| Another version is here | This recording can't play, but another version of the song is in your library |
| Not matched | Known from a reference recording that was never matched to your library |
| Not in your library | Known only by title and artist from your history |

Each recording lists the actions you may take. Each one leads to the page that does it; nothing is acquired here.

| Action | What it does | Needs |
|--------|--------------|-------|
| **Search the library** | Looks for it in your library | `library.view` |
| **See where its files are** | Shows where its files are stored, for storage Sonara can't read now | `quality.use` |
| **Match it in Migration** | Opens Migration's review of unmatched recordings | `migration.use`, and an open review |
| **Restore from the recycle bin** | Opens Vault's recycle bin | `vault.use` and `vault.restore`, while the track can be restored |
| **Play another version instead…** | Approves a version that plays in its place (see [below](#playing-recordings-from-back-then)) | Another version in your library |
| **Add to wishlist** | Adds it to your wishlist, by its outside recording when Sonara knows one | |
| **Find a source** | Your wishlist's search for an authorized source | On your wishlist; not for demo guests |
| **Request it from your wishlist** | Opens the wishlist to request it | `acquisition.request`, acquisition on |
| **Add to a collection…** | Adds it as a requirement of a [collection](COLLECTIONS.md#requirements-and-completion) | `collections.use`, Collections on; offered for a library track that still exists (in the recycle bin or without its file too) and for a recording Sonara knows from outside your library |
| **Ignore** | Takes it off this list only; its plays still count everywhere | |

The whole-history list is computed in the background, daily and after your history is counted again; a period is read
live.

## Playing recordings from back then

A recording you played may now be another file, or not in your library at all. **Which file plays** decides what plays
for it in soundtracks, On This Day, sessions and the other lists:

- **Exactly the recording played**: the same recording, from its current file.
- **The same recording, any file** (the default): the same recording from whichever of its files can play.
- **Or a version I approved**: like the above, and a recording that can't play is replaced by a version you approved
  for it ("A version you approved to play instead").

Version preferences and version collapse never apply here: a nightcore play stays the nightcore recording. Recordings
your restrictions hide are never replaced. **Recordings that can't be played now** either stay in lists, shown but not
playable, or are left out.

## Historical playlists

Earlier versions of your own playlists, from [Sonara Vault's revisions](BACKUPS.md#revision-history). Needs
`vault.use`; not for demo guests. A playlist's page links to them with **Earlier versions**.

- Sonara keeps playlist versions from 1.12.0 on, within Vault's revision retention. Changes made within Vault's
  revision window (10 minutes by default) are one version.
- A version holds the playlist as it was until the next change. When the oldest version kept began isn't known; the
  page says so.
- Choose a date to see the playlist as that day ended, step through versions, or list what was removed over time.
- Deleted playlists stay listed while they're in the recycle bin.
- A smart playlist's versions hold its rules, not its tracks.

**Save as a playlist** (`playlists.create`) makes a new private playlist holding exactly that version, in order and
with duplicates. Tracks deleted since become empty slots with their names. The original is never touched, and a smart
playlist's version can't be saved this way. To bring the playlist itself back, restore the revision or the recycle bin
entry in Vault.

## Historical library

What your library held at a moment.

**Around a date** is an approximation from when tracks were added to Sonara and moved to the recycle bin: "Tracks
removed for good before 1.12 aren't known." It needs no Vault access, and lists the tracks then, newest added first.

**Recovery points** (`vault.use`) show what a [Vault backup](BACKUPS.md) held: tracks, albums, artists and your own
playlists. A point opens only when you ask. Opening one builds a local index and may download the point's catalog from
its destination, so it can take a while the first time; Vault's transfer budgets and windows apply. Tracks that still
exist play; tracks gone since are listed by name. Your current library restrictions apply, and only your own
playlists are shown.

From a point you can make a new private playlist (`playlists.create`) of chosen tracks, an album, an artist or one of
your playlists as it was; tracks gone since become empty slots. Nothing is restored: restoring goes through Vault's
[Explorer](BACKUPS.md#the-explorer).

## Historical Rewind

A [Rewind](LISTENING.md#rewind-and-time-machine) for any period of up to 3,660 days: a year, a season, a decade, years
ago, an era, a chapter or a range. It has the same cards as Rewind, reads your history the way Time Machine does (with
your Time Machine choice of imported sources), and adds the period's coverage and sources. Below 5 plays there's no
report. Periods longer than 400 days or with more than 100,000 plays are built in the background.

- **Save this Rewind** keeps a report under a name. Saved reports are kept as generated, separate from Rewind's own
  archive, and never made again on their own. When imported history changes their days they're marked out of date.
- **Generate again** on a saved report builds the same period from your history now and compares the two; you can
  save the new one as a new report, and it replaces the old one only after you confirm. Reports of relative periods
  (years ago, an era, a chapter, a random month) are made again for the same dates.
- A report saved before 1.15.0 says that it was counted before: some things are counted differently since (see [When
  numbers differ](INSIGHTS.md#when-numbers-differ-from-earlier-versions)). Generate it again to see the difference.
- When you delete listening a saved report was counted from, it's deleted if nothing of its period is left. Otherwise it
  keeps its name and is counted again from what is left when you open it.
- A year, month or week report has **Compare with Rewind's own report**.
- The **Milestones** card lists your milestones in the period (first listens of artists and genres are counted rather
  than listed), while Time Machine is on and milestones were computed.

Rewind's own pages link here with **Rewind any period in Time Machine**.

## Listening eras

Listening eras are stretches of your own listening with a recognizable character, found by analyzing your history.
They aren't the release-decade eras of Discover.

**Find my eras** starts the analysis (later **Analyze again**). It waits for your history's first count, then reads your
history in windows (quarters by default; **Listening eras are found in** in Settings) from your first known listen to
your last:

- A window counts when Sonara covers all of it and it has at least 30 plays. One that doesn't ends the era before it,
  so no era spans a gap.
- Each window is described by shares of artists, genres, release decades, version types, release types and languages,
  how much you repeated, how much was new to you, how much you listened and how varied the artists were; moods and
  audio features are estimates and labelled so.
- A window that differs enough from the era being built starts a new one. An era needs at least two windows.
- Titles come only from what was measured: a genre, an artist, a version type or a release decade that dominated
  ("Synthwave era", "1980s music era"), else "Varied listening, 2016–2019". Never from moods, never about your life.

**What the analysis read** shows every window: its plays, whether it counted and why not, and where a change began.

New eras arrive as proposals. **Keep** accepts one; **Edit** changes its title, description or dates; **Split** and
**Merge** divide or join eras; **Hide** keeps it away (it isn't proposed again, and **Show again** brings it back);
**Delete** removes it (a later analysis may propose it again, so hide it instead to keep it away). **Name an era**
adds one of your own; its numbers are measured over its days. Analyzing again replaces only proposals you never
touched: kept, hidden, edited and your own eras stay.

An era's page has its statistics and what its name rests on, a soundtrack in five strategies (made only when you ask,
and savable as a playlist), [nostalgia suggestions](#nostalgia-suggestions) and **Write a memory**. Eras work as periods
everywhere in Time Machine. With **Do things on its own** on, eras are analyzed again after your history changes, if
you analyzed them before.

**Visualizer for this era…** in an era's menu chooses what [Sonara Visualizer](VISUALIZER.md#a-look-for-a-playlist-collection-blend-era-or-chapter)
shows while you play from it (Sonara 1.16.0 and later), for you only.

## Taste evolution

Compares two to four periods side by side (any period, or **Now**: the last 12 months) across thirteen dimensions:
artists, genres, albums, release decades, version types, languages, moods, quality delivered, recordings, how often
you listened, artist diversity, how much was new to you, and audio features. The page's address keeps your choice, so a
comparison can be bookmarked; **Show as a table** gives each chart as a table.

- Rates are per covered day (days a source of your history covers), so a period reaching past your history isn't
  diluted.
- **Unequal coverage** is flagged: a period Sonara knows less about is compared on less evidence.
- Each difference is labelled **measured**, **estimated** (moods and audio features) or **inferred** (trends across
  three or more periods).
- Languages count only where known; quality only for plays from 1.8.0 on, which recorded it.

Results are kept for an hour, or a week for periods that are fully counted; any change to your history makes them
fresh.

## Nostalgia suggestions

An era's page, and soundtracks that mix them in, offer five modes. Only **Authentic memories** are memories; every
other mode is labelled **Suggestions, not memories**, and a new release is never presented as something you listened
to.

| Mode | What it lists |
|------|---------------|
| **Authentic memories** | Only what you played in the period |
| **Your library then** | What was in your library then (approximate, from when files were added): what you played then first, then what you owned and didn't play |
| **Era discovery** | Library tracks released by the period's end, in its genres or by its artists, that you hadn't played by then; then a few outside recordings with a known release date |
| **Then and now** | What the period's top artists released after it, in your library or announced in Watch |
| **Extended memories** | Other versions, covers and related artists of what you played, each version its own entry |

Suggestions skip what you asked not to be recommended, your Time Machine exclusions and what your restrictions hide.
Acting on one that isn't in your library means adding it to your wishlist; nothing is downloaded from here.

## Life chapters

Life chapters are stretches of your life you name yourself ("University", "Living in Lisbon"). Time Machine never
infers them from your listening.

- Dates can be a year, a month or a day, and a chapter can be **Still going on**.
- A chapter has a title, a description, private notes, up to 20 tags, an image and references (below).
- Its colour comes from your theme's chart colours and can't be chosen.
- A chapter works as a period for statistics, soundtracks, Rewind and comparisons, and shows on the timeline.
- Chapters aren't shared on their own; a shared memory or soundtrack can mention one (see [Sharing](#sharing)).
- The **Visualizer** button on a chapter's page chooses what [Sonara Visualizer](VISUALIZER.md#a-look-for-a-playlist-collection-blend-era-or-chapter)
  shows while you play from the chapter (Sonara 1.16.0 and later), for you only.

At most 500 chapters. Deleting a chapter leaves memories that referred to it with "This life chapter was deleted".

## Memories

Memories are notes you write about your music and your life: a title, a note, an image, a date and references, any of
them (at least one).

- **Dates** are a day, a month, a year or a range, or none.
- **References** point to tracks, albums, artists, playlists, a listening session, a listening era, a life chapter, a
  recording from your history or a range of dates (up to 50). Each keeps the name it had, so a reference to something
  deleted still reads, with why ("No longer in your library", "No longer in your history"). One your restrictions hide
  now reads "Something you can't access now".
- **Reminders**: a memory can remind you on a day (today or later). The reminder is a Time Machine notification, so it
  arrives only when notifications are on.
- **Filters**: by tag, date, what it refers to, text, and upcoming reminders.
- **Write a memory** on eras and chapters starts one about them. Session references can't be picked in the forms yet.
- **Export** gives a memory as JSON (without image files).

**Images** are your own: JPEG, PNG, WebP or GIF of up to 20 MB and 40 megapixels. Sonara turns them upright, scales
them to at most 2048 pixels and keeps them as WebP **without their metadata** (camera, location). They're served only
to you, never shared and never used as library artwork. The same image uploaded twice is kept once; an image never
attached to a memory or chapter goes after a day; at most 1000. Demo guests can't upload images.

At most 10,000 memories.

## Sharing

You can share a frozen copy of something from Time Machine with people on this server, or with everyone who has a role
here. There are no public links.

**What can be shared:** a memory, a soundtrack snapshot, On This Day, an artist journey, a listening era, a taste
comparison and a saved Historical Rewind. Life chapters and images aren't shared.

1. Choose **Share** on it.
2. Pick people (active people who can listen, not yourself) or a role (not demo guests), up to 20 at once. Searching
   for people needs `playlists.create`.
3. Look at the preview. **It's exactly what will be stored**: recipients see this copy, never your live data, and
   later changes aren't shared.
4. Choose the **Title they see** and what to leave out, then **Share**.

**Leave out** switches are all on unless you turn one off. The dialog shows only those that change something for what
you share; the others stay on.

| Switch | When on |
|--------|---------|
| **Exact dates and times** | They see the month instead of the day and time |
| **Your notes, descriptions and tags** | What you wrote yourself stays with you |
| **Life chapter names** | Chapters read "A life chapter" |
| **Names of imported sources** | They see that plays were imported, not where from |
| **Device names** | Which device played what stays with you |
| **Listening times and track lengths** | Play counts stay; minutes and lengths go |

File paths and stream links are never shared, and neither are likes or ratings. Sharing the same thing with the same
person again replaces the earlier copy. At most 200 active shares.

**Image cards.** A share can also be drawn as an image on your device (**Download PNG**, **Copy image**, or your
system's **Share**). It says no more than the preview, and nothing is uploaded.

**Stop sharing** ends a share at once and deletes the stored copy. Deleting a memory ends its shares. After a restore of
the server every share has ended (since Sonara 1.15.0), because you may have stopped it since the backup: share again.

**Recipients' own restrictions apply.** A recipient sees only what their library restrictions allow: a track, album or
artist they can't access reads "A recording you can't access" (or album, artist) without its name, era titles
included. A shared soundtrack or playlist idea never gives anyone access to audio they can't already play.

**When sharing is off.** While the server's **Sharing** setting is off, the Share buttons disappear for everyone,
nobody can share, and recipients see nothing. You can still list your shares and stop them. Demo guests can't share or
receive shares.

## Shared with me

Time Machine → **Shared with me** lists what people on this server shared with you or with one of your roles. Each
copy is read-only and says "Shared with you by … on …", with what they left out ("Left out by …"). When someone stops
sharing, or sharing is turned off, the copy disappears and opening it reads "This share isn't available".

## Automation and notifications

### The daily run

Once a day for each person, at or after **Daily memories at** in your time zone and outside your quiet hours (an hour
inside the quiet hours runs when they end), Time Machine:

1. sends the reminders of your memories due today or in the last seven days (at most ten a day), when notifications
   are on, even with **Do things on its own** off;
2. with **Do things on its own** on: finds what you played on today's date in earlier years (only plays with an exact
   date) and tells your workflows (**Memories available today**), with one "Memories from earlier years today"
   notification when notifications are on;
3. checks [anniversaries](#anniversaries);
4. notes forgotten favorites you played again;
5. refreshes dynamic soundtracks that are due (at most 20 a run).

It also queues the stored lists that are due (milestones and missing recordings daily, forgotten favorites weekly). It
runs for people with Time Machine on who have **Do things on its own** on and a counted history, or notifications on.
While one of your Migration imports, syncs or rollbacks is running, it waits for a later hour. A step that fails
doesn't stop the others.

### Notifications

Time Machine notifications are **off until you turn them on** (**Send Time Machine notifications**). You get:

- memories from earlier years today;
- one digest of today's anniversaries;
- the reminders you set on memories;
- what your own [workflows](FLOW.md#time-machine) send with **Send Time Machine notification** (at most ten a day).

Each is sent once and never again. One due during your **quiet hours** waits until they end; it's dropped instead when
it's no longer about today (memories and anniversaries), more than 48 hours late, or you turned notifications off
meanwhile. Nothing is sent while one of your Migration imports is running.

The texts name no recordings, artists, people or notes, because your own notification webhooks receive them too. They
never reach modules. Muting the **Time Machine** category in Settings → Notifications stops them all; a link in each
opens Time Machine.

### Anniversaries

On the date of a milestone in an earlier year:

- your very first known listen has an anniversary every year;
- every other milestone (play counts, first listens of artists and genres, your first favorite and playlist, your
  busiest day, your longest session) every fifth year.

A milestone on 29 February counts on 28 February in other years. At most three anniversaries a day, each once a year;
milestones you left out or can't access are skipped. They need **Do things on its own**; they come in one
notification when notifications are on, and each sends an event your workflows can use (**Musical anniversary**).

### After an import

When a Migration import or sync that changed your listening history finishes, Time Machine counts your history again
and sends one event your workflows can use ("Listening history imported"). Imported history is never treated as new
listening: no milestones, rediscoveries or era notices are announced for it, and the first computation of each list is
quiet too.

### Automating it

Time Machine's triggers, conditions and actions, and eleven official templates (Daily Memories, Flashback Friday, Ten
Years Ago and others), are in [Sonara Flow](FLOW.md#time-machine). They work in personal workflows only.

## Leaving things out

An exclusion keeps something out of every Time Machine page: a recording, a track, an album, an artist or a range of
dates. Its plays leave the numbers, lists, soundtracks and comparisons until you bring it back. Your listening history
itself isn't changed, and Statistics, Rewind and Insights still count it.
[Blends](BLEND.md#where-taste-comes-from) you're in leave it out of your taste too.

- **Leave out of Time Machine** on a forgotten favorite excludes that recording.
- **Ignore** on a missing recording takes it off the missing list only.
- Settings → Privacy → **Time Machine data** → **Leave out these dates** (From, To) leaves out a year, a month, a day
  or a range.
- Tracks, albums and artists can be left out through the API (`POST /api/v1/timemachine/exclusions`).

Settings → Privacy → **Time Machine data** → **Kept out of Time Machine** lists them all, with the name saved when you
made each one (kept even when the target is gone), and **Bring back** removes one. At most 1000. While Time Machine is
off they're kept but can't be changed.

## Exporting your Time Machine data

Settings → Privacy → **Download my data** includes a Time Machine section: your memories and life chapters with their
references, the eras you made, kept or edited, exclusions, your Time Machine settings, images by id (the export is JSON,
without the image files), your shares without their copies, your soundtracks, approved versions and dismissed
forgotten favorites.

## Deleting Time Machine data

Settings → Privacy → **Time Machine data** → **Delete Time Machine data** deletes, in the background:

- memories, life chapters, their references and images;
- listening eras and their analyses;
- soundtracks and their snapshots;
- milestones, forgotten favorites and the missing-recordings list;
- comparisons, the shares you made, exclusions and approved versions;
- Time Machine's notification records and its finished jobs (other jobs are stopped).

Your listening history, the counts of it, your Time Machine settings and playlists saved from soundtracks stay. (The
counts are also what Statistics, Rewind and Insights read. Before 1.15.0 they were deleted here too.) It can't be undone,
and it works while Time Machine is off.

**Backups.** [Sonara Vault's](BACKUPS.md) recovery points made before the deletion still hold the data until they
expire (Vault's privacy page shows what they still hold). The deletion is recorded, so restoring an older point deletes
what it brings back from before the deletion again. See
[Deletion records](BACKUPS.md#deletion-records-and-your-data-in-backups).

**Deleting listening history**, all of it, a stretch of time or [plays you choose](INSIGHTS.md#deleting-plays) (Settings
→ Privacy), also deletes what Time Machine made from it: milestones (all, or those since the first play that goes),
forgotten favorites (dismissed ones stay dismissed), comparisons, era analyses and proposed eras (eras you made, kept or
edited stay; deleting all history clears their numbers), the missing-recordings list, the counts, and what you shared
from Time Machine since then, except memories. What can be worked out again is. Memories and chapters stay; a reference
to a session that's gone reads "No longer in your history". Deleting your account deletes everything, image files included.

## Time Machine and Blends

[Sonara Blend](BLEND.md) reads your listening through Time Machine. Once Time Machine has counted your history, a Blend
you're in reads as much of it as your switches in that Blend allow (**Earlier years** for more than the last 12
months); while Time Machine is off or still counting, only the last 12 months, and the Blend says so. Your Time
Machine exclusions apply, and plays from private sessions count only where you allow them.

A Blend's **History** → **Time Machine** shows what its playlist looked like on a day, and **Reconstruct a time** makes
a playlist of what its participants played in a period, each from their own Time Machine. Periods are written as here
(`month:2019-07`, `season:2025-summer`, `year:2019`, a range, `ago:5y`); listening eras, life chapters, "first year",
`earliest` and `random` belong to one person and can't be used. Only people who share their listening history, earlier
years and favorite tracks with that Blend are read. A reconstruction says how much of the period their histories cover
(in counts, never whose), fills in nothing for time they don't cover, and always says that it was never the Blend's
playlist. Nothing else about your Time Machine (memories, chapters, eras, soundtracks) reaches a Blend.

## API keys and apps

An [API key](DEVELOPERS.md) with the `statistics:read` scope can **read** Time Machine (`GET /api/v1/timemachine…`),
nothing more. Keys never reach images, shares, Shared with me, historical playlists or the historical library's
recovery points (403); the approximate library around a date and Historical Rewind stay readable. Reading forgotten
favorites with a key doesn't mark them as shown, and missing recordings list only the actions that read.

Modules receive Time Machine's events only with `statistics:read`, and only for people who share their activity with
modules; the events carry ids, dates and counts, never titles, notes or names ([MODULES.md](MODULES.md#hooks)). The
`timemachine` real-time channel is only for your own signed-in sessions.

Subsonic apps have no Time Machine. Their plays count in your history like any other.

The routes are in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#time-machine--librarystream).

## What Time Machine doesn't do yet

- **Plays known only to the month or year.** No source provides them; plays are known to the second, the minute or
  the day.
- **Rating history.** Time Machine knows only today's rating ("Your rating today"), so ratings are never shown as they
  were. Sonara keeps when a rating changed since 1.15.0; a track's page in Insights shows it.
- **Dates for undated imports.** Favorites without a date and play-count totals without dates never appear on a date.
- **Playlist versions and recovery points before 1.12.0.** Vault starts there.
- **Favorites, ratings and recording versions inside recovery points.** The point's catalog doesn't hold them.
- **"Compatible mastering" as a way to play another file.** Sonara keeps no mastering identity.
- **Sessions as a source saw them.** No source keeps session ids, so sessions are rebuilt from the gaps between plays.
- **Dated outside discoveries for eras** beyond Discover's candidates with a release date: Last.fm decade tags have no
  dates, and no configured source offers historical charts.
- **Public share links and widgets.** Shares are for people on this server; image cards are drawn on your device.
  [Links of Insights](INSIGHTS.md#links-your-public-page-and-other-websites) show statistics, not Time Machine's pages.
- **Sharing life chapters or images.**
- **Time Machine data in Migration's server bundles.** Your personal export holds it.
- **Apple Music's day-by-day play history from imports made before 1.13.0.** Those imports kept it as totals.
- **Choosing a chapter's colour**, picking a session in the memory forms, and leaving out tracks, albums or artists
  from the website (the API can).
