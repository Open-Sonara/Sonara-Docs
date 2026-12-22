# Insights

Sonara Insights shows what you listen to, how, when and where: numbers, charts, rankings, sessions, your whole
history, your taste and what is new to you. It also says what is in the library, how complete and how good it is, and,
for administrators, what the server stores, sends, downloads and costs. You can put numbers on dashboards, have
reports made on a schedule, save them as files, turn them into playlists, and show others what you choose. It's new in
Sonara 1.15.0 and takes the place of the Statistics page.

**Your listening is yours.** No page of Sonara shows anybody else what you played, administrators and library managers
included. Others see only what you share, and then without the plays, artists and playlists you hide. Two things a
server can't hide: people who manage workflows (`flow.manage`, administrators) can have the server's workflows react to
what people play, apart from private sessions ([Whose events](FLOW.md#triggers-when-it-starts)), and whoever runs the machine can
read its database.

**It counts and doesn't guess.** Numbers come from what Sonara recorded or you imported. What was never recorded is
shown as "Not known", not as 0, and an estimate says that it is one.

**It leaves your music alone and stays at home.** Insights never deletes, moves or converts music, and it sends
nothing about your listening anywhere unless you connect a service, share something or turn on a module.

- [Who can do what](#who-can-do-what)
- [Where it is, and turning it off](#where-it-is-and-turning-it-off)
- [What is counted](#what-is-counted)
- [What isn't known](#what-isnt-known)
- [Days, periods and comparing](#days-periods-and-comparing)
- [Filters](#filters)
- [Overview](#overview)
- [Listening](#listening)
- [Sessions](#sessions)
- [History](#history)
- [Tracks, artists, albums and genres](#tracks-artists-albums-and-genres)
- [Taste](#taste)
- [Discovery and recommendations](#discovery-and-recommendations)
- [Achievements](#achievements)
- [Library](#library)
- [Quality](#quality)
- [Devices](#devices)
- [Data quality](#data-quality)
- [Charts and tables](#charts-and-tables)
- [Without a connection](#without-a-connection)
- [Dashboards](#dashboards)
- [Reports](#reports)
- [Saving as a file](#saving-as-a-file)
- [Playlists from results](#playlists-from-results)
- [Cards](#cards)
- [Sharing on this server](#sharing-on-this-server)
- [Links, your public page and other websites](#links-your-public-page-and-other-websites)
- [What others never see](#what-others-never-see)
- [Scrobbling](#scrobbling)
- [Privacy and deletion](#privacy-and-deletion)
- [Notifications and automation](#notifications-and-automation)
- [For administrators](#for-administrators)
- [What modules add](#what-modules-add)
- [API keys and apps](#api-keys-and-apps)
- [What Insights doesn't do](#what-insights-doesnt-do)

## Who can do what

Reading your own numbers needs no special permission. Making things with them, and sharing, has one of its own:
`insights.use`. Pages about the server use permissions Sonara already has.

| Permission | Who has it by default | What it allows in Insights |
|------------|-----------------------|----------------------------|
| `library.stream` | Everyone who can listen: restricted and standard users, library managers, administrators, demo guests | Every page about your own listening, the Library page, your preferences, deleting plays and analytics, making a card for yourself, opening what others share with you |
| `insights.use` | Standard users, library managers, administrators | Dashboards, reports, files, saved filters, keeping cards and designs, sharing, links, the public page, cards on websites, turning on modules' extensions |
| `playlists.create` | Standard users, library managers, administrators, demo guests | Playlists from results (a collection needs `collections.use`) |
| `quality.use` | Standard users, library managers, administrators | The Quality page |
| `library.manage` | Library managers, administrators | **Check again** on the Library page, and what the people on this server play together, as one sum without names |
| `storage.manage` | Administrators | Storage, Bandwidth and Costs |
| `acquisition.manage` | Administrators | Acquisition, about everybody's downloads together |
| `acquisition.request` | Library managers, administrators | Acquisition, about your own downloads |
| `flow.manage` | Administrators | Automation, about all workflows |
| `flow.use` | Standard users, library managers, administrators | Automation, about your own workflows and those shared with you |
| `system.view` | Library managers, administrators | Server |
| `system.manage` | Administrators | The server's settings for Insights |

No role gives anybody another person's listening. The Bandwidth page says how much data each person received, never
what they played.

Demo guests can look at everything about their own listening. They can't save filters, make dashboards, reports or
files, share, connect a scrobbling account, start their taste over or delete their analytics.

## Where it is, and turning it off

**Insights** is in the account menu and wherever Statistics was, the sidebar included. Old links and bookmarks to
`/stats` lead there and keep their period.

The pages are listed on the left, or in a row at the top on a phone:

- **Overview**, **Listening**, **Tracks**, **Artists**, **Albums**, **Genres**, **Taste**, **Discovery** and
  **History** are about what you play;
- **Library** and **Quality** are about the music that is there;
- **Dashboards** and **Reports** are what you make yourself;
- **Settings** has your preferences;
- the group **Server** (Storage, Bandwidth, Costs, Acquisition, Automation, Server) has the pages your permissions
  allow.

Every page has **How this is calculated** and **Cards and sharing** at the top. Other pages open from links: **Compare
periods** and **Achievements** from the Overview, **Devices** from Settings → Devices, **Saved files** from Reports.
Sonara's search finds your dashboards and reports by name.

### Turning it off

- **For yourself:** Insights → Settings → **Use Insights**. Its pages are hidden and the Statistics page takes their
  place. What you share from Insights opens nothing, and your reports, files and playlists that keep themselves up to
  date wait.
- **For the whole server:** Insights → Settings → **For administrators** → **Insights is on**. The same, for everyone.

Either way your plays are still recorded, and Statistics, Rewind, Time Machine, Blend and scrobbling go on. Nothing is
deleted: everything is there when it's on again. The settings stay open (Settings → **Insights**), so you can turn it
back on.

### Your preferences

Insights → **Settings**, also at Settings → **Insights**:

| Setting | Default | What it does |
|---------|---------|--------------|
| **Use Insights** | On | See above. |
| **Pages open with** | Last 30 days | The period pages start with: the last 7, 30, 90 or 365 days, this week, month or year, or all time. |
| **Weeks start on** | Monday | For weeks in charts and for **This week** and **Last week**. Time Machine uses the same setting. |
| The break that ends a session | 30 minutes | **Without music for this long**, a new [session](#sessions) starts (5 to 240 minutes). Time Machine uses the same setting. |
| **Show how varied my listening is** | Off | Shows the [diversity score](#taste). |
| **Remember what was recommended to me** | On | Keeps which recommendations you saw and played, for [Recommendations](#recommendations). |
| **Use this to improve recommendations** | Off | Lists you never choose from get less room, and a skip weighs less. See [Recommendations](#recommendations). |
| **Achievements** | On | Shows your [achievements](#achievements), to you only. |
| **Notify me about them** | Off | Each at once, or together once a day or once a week. |
| **Quiet hours** | Off | Your webhooks and modules get Insights' notifications only when they end. In Sonara they're there at once. |
| **Keep the name of the device** | On | Off: plays keep only what kind of device it was. |
| **Report playback problems** | On | How long playing took to start, stalls and errors, without your name or what was playing. |
| **Send plays to connected services while my history is off** | Off | See [Scrobbling](#scrobbling). |

**Change the time zone** leads to the setting all of Sonara uses. If you never chose one, Sonara takes your browser's
the first time you open it.

## What is counted

The same words mean the same numbers on every page. For the same days and the same sources, Statistics, Rewind, Time
Machine and Insights give the same ones.

| Word | What it means |
|------|---------------|
| **Starts** | Every time a track began, however short. |
| **Plays** | Starts you heard for at least 30 seconds, or at least half of the track if that is less. |
| **Completed plays** | Plays that reached at least 90 % of the track. What counts is how much of the track you heard: repeating one chorus doesn't finish a song. |
| **Partly heard** | Plays that ended before that. |
| **Skips** | Starts you left before they counted as a play. A song that went on on another device isn't a skip, and a skip doesn't mean that you dislike a song. |
| **Listening time** | How much music you heard, without pauses, loading or the parts you jumped over. A part you played twice counts twice. |
| **Completion rate** | Completed plays out of the plays whose end is known. |
| **Skip rate** | Skips out of the starts whose end is known. |
| **Different tracks** | The recordings you played, also those that aren't in the library. |
| **Active days** | Days with at least one play. |
| **Streak** | Days in a row with a play. Today doesn't break it before it's over. |
| **Session** | Plays with no longer break between them than you chose, on one device or from one source. |
| **Most active day** | The day with the most listening time. |
| **New** (tracks, artists, albums) | Played for the first time, as far as Sonara knows. Importing older history can move that earlier. |

Good to know:

- A song at 1.5 times its speed counts as the music you heard: two minutes on the clock are three minutes of music.
  For plays since 1.15.0 the time on the clock is kept as well.
- A play counts for every artist credited on the recording and for every genre it has. Shares of artists or genres can
  therefore add up to more than 100 %.
- A cover counts for the artist who performs it. A nightcore, sped-up or slowed version counts for the original
  artists, not for whoever edited it. See [VERSIONS.md](VERSIONS.md).
- When two entries of a list are equal, the other measure decides (listening time, or plays), then the name.

An administrator can change the 30 seconds, the half and the 90 % for new plays. Plays you already have keep what they
counted as, and **How this is calculated** says which rules applied before.

### How this is calculated

**How this is calculated**, at the top of every page, explains every number, with this server's rules and a search.
The question mark beside a number opens its own entry.

### How plays are measured

The player reports what you hear about every 15 seconds and when a song ends.

- With crossfade, the seconds in which two songs overlap belong to the next one.
- A song you hand over to another device, or that goes on after you reload the page, is one play.
- The same song playing on two of your devices at once is one play. Two different songs at once are two.
- What you play without a connection waits on the device, up to 2,000 plays and 30 days, and is sent when there is
  one. Signing out or deleting your listening history on that device drops what still waits.
- When a device's clock is wrong, its plays are put right by the server's clock.
- A play whose player never said that it ended is closed after six hours, with what was heard until then.

Plays from [Subsonic apps](SUBSONIC.md) count too. Apps say little about a play, so more of their details stay
unknown.

### Imported history

Listening you brought in from other services counts here while **Count in Statistics and Insights** is on (Settings →
Privacy → **Imported listening history**; see [MIGRATION.md](MIGRATION.md#imported-listening-history)). The history
says which plays were imported, and from where.

- Plays known only to the day count for that day. They have no hour and belong to no session.
- Plays whose length isn't known count as plays and add no listening time.
- Play counts without dates count for all time only, never for a day, a month or a year.

### Private sessions

What you play in a private session (Settings → Privacy → **Public profile** → **Start private session**, for 30
minutes to 24 hours) counts in your own Insights, for you alone. It's in nothing others see here: no share, link,
card, public page or report that goes to somebody else. It isn't scrobbled unless you allow that, and Sonara doesn't
keep what it recommended to you meanwhile. [Blends](BLEND.md#my-privacy) have a switch of their own for private
sessions, off by default.

## What isn't known

- **"Not enough data"** stands in place of a share, a rate or a change when there are fewer than 20 plays to work it
  out from. A few plays more or less would turn it around.
- **"Not known"** means that nothing was recorded to count from. It isn't 0.
- **"Known for 137 of 141 plays"** says how many plays a number rests on when the others don't say.
- **Estimated** marks what was worked out from something else, such as the energy of a song from its sound, or costs
  from your prices.
- Gaps and hatched stretches in charts are times for which nothing was recorded.

### Recorded since 1.15.0

Sonara began to record these with 1.15.0. Nothing was filled in for the time before, and charts about them say since
when they're known:

- the device or app of plays in the web player;
- what started a song (you, a mix, radio, the queue) and what it was played from (an album, a playlist, the search…);
- time on the clock, which parts of a song you heard, speed, shuffle, repeat and plays without a connection;
- details of the delivered quality and the network;
- when you liked, rated or hid something or changed a playlist (before, only what is liked or rated now);
- what Sonara recommended, and what became of it;
- how much data went to whom, conversions, requests and the server's background work in this detail;
- the sizes of everything stored, and each step of a download.

Plays from before 1.14.0 don't say whether they were in a private session.

### When numbers differ from earlier versions

Before 1.15.0, Statistics, Rewind and Time Machine each counted a few things in their own way. Now they count alike,
so some numbers changed. No play was added or removed.

- The most active day is the one with the most listening time, no longer the one with the most plays.
- Recordings that aren't in the library count among the different tracks.
- An artist's or album's time includes songs you started and skipped.
- Days follow the time zone in your settings everywhere.
- A period that isn't over is compared with the same part of the one before.

After the update Sonara counts everyone's history once more in the background, a few people an hour, and people who
open a page with these numbers at once. Meanwhile the numbers are right; they only take longer.

Rewinds you saved before keep their numbers and say that they were counted before 1.15. **Count it again** brings one
up to date.

## Days, periods and comparing

A day runs from midnight to midnight in your time zone. On the pages of the group **Server**, days are those of UTC.

**Period** offers today and yesterday; the last 7, 30, 90 or 365 days (today included); this week, month, quarter or
year; the last whole week, month, quarter or year; all time; the single years; **Choose a month…**; and **Choose
dates…** (both days are included).

**Compare with** sets another period beside it: **The period before** or **A year earlier**. A period that isn't over
is compared with the same part of the other one, so on 10 March you see the first ten days of both months. The page
says which days it compares. When the earlier number is 0 there is no percentage, and with fewer than 20 plays on
either side it says "Not enough data".

### Compare periods

**Compare periods**, linked from the Overview, puts two to four periods side by side. **Often compared** offers this
month with last month, the last 30 days with the 30 before, this year with last year, and summers. The page compares:

- the numbers, with the time a day when the periods aren't equally long;
- artists, with who is **New**, **Back** or **Not played any more**;
- tracks, albums, genres and versions;
- the sound, your sessions, and what was added to the library.

You can print a comparison or save it as a file.

## Filters

**Filter** narrows a page to what you want to count: one artist, lossless plays, weekends, songs from the nineties,
plays on your phone, and so on. Choose **Filter by something**, then what the condition is about, how it compares, and
a value. A sentence under the conditions says in words what counts.

- Conditions can be put together with **Add a group**: **All of these are true**, **At least one of these is true** or
  **None of these is true**. A filter holds up to 60 conditions, with groups up to five deep.
- The filter is in the page's address, so going back, a bookmark or a copied address keeps it.
- **Save this filter** keeps it under a name. You can have up to 100, and use, rename and delete them under **Saved
  filters**. Dashboards and reports keep their own copy: changing a saved filter doesn't change them.
- When something a filter names is gone from your library, the page says so, and nothing matches that condition.
  Sonara doesn't leave it out silently, because more would count than you asked for.

Some questions take long on a large history. After ten seconds the page says "This takes too long to count while you
wait" and offers **Count in the background** (three at a time), or you choose fewer days. A person can ask up to 60 new
questions a minute. The ten seconds and the 60 are the administrator's to change. An answer is kept for about ten minutes, so asking again is
quick.

## Overview

The Overview sums up a period: listening time as a chart, then three groups of numbers, **How you listened**, **What
you played** and **When you listened**. Below them are the artists, tracks, albums and genres you played most, the
songs you skipped most, artists that are new to you, songs you played in more than one recording, and what you played
last.

Every number opens what is behind it: the recordings, the same number by day, artist, device and so on (**Split by**),
and **See the plays** in your history. From there you can play them, [make a playlist](#playlists-from-results) or
[save a file](#saving-as-a-file).

With a filter, new artists and songs in several versions are left out, because they're about all your listening.

## Listening

- **Over time**: one measure by day, week, month, quarter or year, and completed, partly heard and skipped songs
  together.
- **When you listen**: heatmaps of hours and weekdays, of every day of a year and of months and years, and bars for
  hours of the day, weekdays, days of the month and months of the year. They can show listening time, plays, starts,
  completed plays, skips, the completion or skip rate, or how many different tracks or artists. Choose a cell to see
  what you played then, to play it or to make a playlist of it.
- **What stands out**: a few sentences about your hours and days, once there are 50 plays with a known time.
- **How songs ended**: completed, partly heard, skipped, not known.
- **Where and how you heard it**: by device or app, what started the song, what it was played from, the quality that
  was delivered, the network, and whether it was played in Sonara or imported.
- **Longest sessions**, with a link to all of them.

## Sessions

A session is a stretch of listening without a long break, on one device or from one imported source. Sonara works
sessions out from your plays. The list can start with the newest, the longest, the one with the most music or the most
plays.

A session's page goes through it song by song: the time, how each song ended, how energetic it is (estimated from its
sound) and what you played more than once. You can play it again, save it as a playlist, or go on to deleting its
plays. Two to four sessions can be compared: what was in all of them, and how they differ.

- **At least** and **About** mark sessions with plays that don't say how long they were, or whose minute only is
  known.
- **Only sums kept** marks a session whose single plays were [summarized](#how-long-things-are-kept). It can't be
  opened.
- When you delete or import plays, or change the break, Sonara works your sessions out anew. A link to an old one can
  then lead nowhere.

[Time Machine](TIME-MACHINE.md#sessions) shows the same sessions and can continue one from any song.

## History

**History** lists every play, the newest first. Search for up to six words in the title, artist or album, and choose
how songs ended or where they were played (in Sonara, or imported). Periods and filters work here too.

A play's details say when it started, how much you heard, how it ended, what started it and what it was played from,
the device or app, the delivered quality, the network, and whether Sonara recorded it or which service it was imported
from. **Not recorded** means that Sonara didn't keep that yet, or that the service doesn't say.

**Remove this play**, in its details, shows first what goes with it (such as Rewinds counted from it), what stays, and
where copies remain. It can't be undone. To delete more at once, **Delete part of your history** leads to [choosing
plays](#deleting-plays).

**Save as a file** writes the plays of the list to a file that [Sonara Migration](MIGRATION.md) can read again, here
or on another server.

## Tracks, artists, albums and genres

These four pages are rankings. Choose one under **List**:

| Page | Lists |
|------|-------|
| **Tracks** | Tracks, songs in all their versions, recording versions |
| **Artists** | Artists, featured artists, producers, remixers, composers, songwriters |
| **Albums** | Albums, record labels, playlists, collections |
| **Genres** | Genres, subgenres, decades, release years, languages, moods |

**Order by** plays, listening time, active days, completion rate, replay rate, plays lately, your rating, consistency
(in how many weeks you played it) or skips, as far as the list has it. With a comparison, entries say how many places
they went up or down. You can play a list, make a playlist or a card of it, or save it as a file.

**Songs in all their versions** adds up the recordings of one song that are linked as [versions](VERSIONS.md): the
original, covers, live recordings, remixes. The list of tracks counts each recording by itself.

Every entry has a page of its own. It starts with all time, and its part **Over all the years** ignores the period:

- **A track**: plays over time, how you play it lately compared with before, its story (first play, likes, ratings,
  playlists, long breaks) and the song's other recordings.
- **An artist**: the tracks and albums of theirs you played most, how much of what the library has of them you played
  and heard to the end, and similar artists you first played afterwards. That says what came after, not that one led
  to the other.
- **An album**: what you heard of it to the end, how often you played it in order, track by track, other editions, and
  tracks that are missing from the library, which you can put on your wishlist or request.

**Your listening** on a track, artist or album in the library leads to the same page.

Linked from these lists: **Favorites you haven't played lately** (tracks you like or rated 4 or 5), **Compare
artists** (two to five over the same days) and **Albums you haven't finished**.

## Taste

**Taste** describes the music you play. It says nothing about your mood, your character or your health. It needs 20
plays, and everything it says shows what it rests on.

- **Overview**: how varied your genres and artists are, how much is new to you, how evenly you listen, how old the
  music is, what you repeat, its energy and tempo, and how often you play versions other than originals. What comes
  from the sound of files is an estimate. Sonara measures no popularity and no acoustic character, and the page says
  so.
- **What changed**: what you play more and less than in the other period, what is new, and artists you came back to. A
  change counts as **Lasting** when it shows in at least two of the last three months, and otherwise as **May be
  temporary**.
- **Variety**: how your plays are spread over artists, genres and songs, and how much comes back. **Show the score**
  adds the diversity score, one number from 0 to 100 with what goes into it. A high one isn't better than a low one.
- **Sound**: tempo, energy, danceability, loudness, dynamic range, keys and moods of music whose files were analyzed.
  **Songs with a sound you choose** finds what you played by tempo, energy, key or mood.
- **Versions**: originals, covers, remixes, live and nightcore versions and others, covers you play more than the
  original, and originals the library doesn't have.

**Start over** makes these pages look only at plays from a day on, for example after somebody else used your account.
Nothing is deleted, and **Look at all plays again** undoes it.

**Make a soundtrack** makes one of [Time Machine's soundtracks](TIME-MACHINE.md#soundtracks) from the period.

## Discovery and recommendations

### New to you

**Discovery** shows the songs, artists and albums you played for the first time in a period, when that was, and where
in Sonara you first played them from. It tells new releases from older music that was new to you, and says what became
of the songs within 30 days: played again on another day, liked, added to a playlist. For imported plays, where they
were started isn't known.

### Recommendations

Since 1.15.0 Sonara keeps which recommendations it made you, in mixes, radio, autoplay, related music, Discover,
Release Radar, Blends and Time Machine. **Recommendations** shows how many recordings were recommended, how many were
on your screen, how many of those you chose, and what came of them: played to the end, played again, liked, added to a
playlist, skipped, hidden, or come into the library. See it by list, by place, or by the service that had the idea.

- Radio and autoplay start songs by themselves, so nothing of theirs counts as shown or chosen first.
- A share needs 20 recordings that were shown.
- Nothing is kept in private sessions, while your listening history is off, or while **Remember what was recommended
  to me** is off (Insights → Settings). An administrator can turn it off for everyone.
- Single recommendations are kept for 180 days, after that only sums per day.
- Only you see this.

**Use this to improve recommendations** is off until you turn it on. Then a list that was on your screen for two weeks
or more, with 100 recordings or more, and from which you chose nothing in 60 days, gets half the room. It stays
visible, and one choice gives it its room back. One skip weighs less, and it takes two to keep a song out of
recommendations for a while. Likes, ratings, what you hid and the artists you follow count as they always do. It
concerns only you, nobody else.

## Achievements

**Achievements**, linked from the Overview, are marks your listening reached, each on the day it happened: 10 to 1,000
hours, 100 to 10,000 plays, 100 artists, five decades, your first album heard in full, all albums of an artist, genres
that were new to you, favorites you came back to after half a year, and years of listening.

They're worked out from your whole history, imports included, and dated by the play that reached them. Nothing counts
down, and Sonara never reminds you to keep a streak. Notifications are off. If you turn them on, you hear only of what
you reached today or yesterday, at most three at once, and never because of an import. Time Machine's
[milestones](TIME-MACHINE.md#first-known-listens-and-milestones) are a list of their own with other rules.

Turn them off in Insights → Settings.

## Library

Sonara counts the library once a day. **Check again** does it at once, for people who manage the library. If your
account may not see everything, your numbers are about the part you may see.

- **Contents**: recordings, files, their size and length, what the library is made of by genre, decade, artist or
  folder, and how it grew. For the time before Sonara counted daily (before 1.15.0), growth is told from when the
  tracks that are still here were added. What was removed since isn't in it.
- **Completeness**: one score for how much of the metadata is there. Genre weighs 15, an ISRC or MusicBrainz ID 15,
  and artist, album, cover, release year, lyrics, fingerprint and audio analysis 10 each. What somebody settled on
  purpose (a locked field, a track marked as instrumental) counts as there, and what this server can't fill because a
  service is off costs nothing. Below the score are more checks, such as missing files, dates that can't be right and
  possible duplicates. Each opens its tracks and what can be done for them.
- **What you play**: how much of the library you played, large files you rarely play, downloads you asked for and how
  soon you played them, music you play that the library doesn't have, and forgotten favorites.

A page with artists and albums that may be in the library twice lets people who can edit metadata compare and merge
them.

People who manage the library also see **What anybody on this server plays**: how much of the library is played at
all. There is a number only when at least three people play something, it's rounded to steps of 5 %, and it names
nobody. Private sessions aren't in it, and neither are people who turned their listening history or Insights off.

Nothing on these pages deletes music.

## Quality

The page needs `quality.use`. It counts the files that play, or all files, by format, codec, bitrate, sample rate, bit
depth, channels and size; shows how your tracks stand against your [quality profiles](QUALITY.md#quality-profiles);
and says what an analysis found about where the sound came from. A lossless format doesn't prove that the sound is
lossless, and files nobody analyzed are counted apart, never as good. What you can do about a file is on the pages of
[Sonara Quality](QUALITY.md). Insights changes no file.

## Devices

**Devices**, linked from Settings → Devices, shows what you played on each of your devices and apps since 1.15.0, the
quality they got, what started the music, and how much data was sent to them. You can rename a device and put devices
in groups here; hiding and removing one is in Settings → Devices. Subsonic apps are listed by the name they give
themselves, and the data they got by the app password they use. Nobody else sees this page.

## Data quality

Insights → Settings → **Open data quality** answers two questions about your own numbers.

**Are the numbers right?** Sonara checks by itself once a week, or when you choose **Check now**: whether the sums it
keeps match your plays, days with more than 24 hours of listening, plays that can't be, the same play from two
sources, more plays than anybody can hear in an hour, and players with a wrong clock. Sums and play counts that are
wrong are put right at once. Plays that look wrong are shown to you and still count: nothing is ever taken out of your
history here.

**Recalculate** counts all your plays again and judges them by today's rules for what counts as a play. Numbers can
change if an administrator changed the rules since. Your history stays as it is.

**What is known about your plays** says for how many of them the device, the quality, the network and other details
are known, by month.

## Charts and tables

- **With a mouse or finger**: pointing at or tapping a chart shows its numbers. Clicking a bar or a cell opens what is
  behind it.
- **With the keyboard**: a chart is one stop for the Tab key. The arrow keys move through its values, Home and End go
  to the ends, Enter opens what is behind a value, and Escape closes its label. Rankings and tables are ordinary lists
  and tables.
- **Show as a table**, under every chart, gives the same numbers as a table.
- **Screen readers** get a summary of the chart, each value as you move to it, and the table. This follows the usual
  rules for accessible pages, but it wasn't tried out with people who use a screen reader every day. If something
  doesn't work for you, please [tell us](https://github.com/Open-Sonara/Sonara/issues).
- Nothing is told by color alone. Hatched or striped parts and gaps mark what wasn't recorded, dotted or hollow marks
  an estimate, and a dashed line or a gray bar the period it's compared with.
- **Other** adds up the entries that have no room of their own.

A chart's menu also has **Make a playlist**, **Save as a file** and what else fits. Where you choose a kind of chart,
those that don't fit the numbers can't be chosen and say why.

## Without a connection

Pages about your listening that you opened on a device show their last numbers there without a connection, and from
when they are. What you never opened on it needs a connection. Pages about the server are never kept.

The numbers are kept in this browser only, for you. They go when you sign out, delete listening or your analytics, or
turn Insights off.

## Dashboards

A dashboard is a page you put together yourself. **New dashboard** starts empty; **Start from a template** has
Personal overview, Music discovery, Artist exploration, Audio, Library health, Storage and bandwidth, and Server
administration (the last two need permission for those numbers). You can change everything afterwards.

**Edit** turns on changing it:

- **Add a widget**: a ready-made one, **A question** of your own (what to count, what to split it by, a filter, an
  order, how many), **Text** for notes, or something **From a module**. The preview shows your own numbers.
- Every widget has a period, a comparison and a filter of its own or follows the dashboard's. It's one to four columns
  wide and up to three rows high.
- Drag widgets, or move them with the arrow keys. Sections with names divide a long dashboard.
- **Undo** goes back a step, **Save** keeps the changes and **Discard** drops them. If you changed the dashboard
  somewhere else meanwhile, Sonara shows both and asks which one to keep.

While you only look at a dashboard, choosing another period or filter changes what you see now and not the dashboard.
**Back to how it's saved** undoes it.

The menu has more: opening this one first, a copy, full screen, **Keep what it shows now** (its numbers as they are,
listed under Reports), **Make a report of it**, **Save the numbers as a file**, and **Save its setup to share**. That
last file holds the widgets without any number, and nothing only your server knows: people, devices, playlists and
storage locations are left out of its filters. **Import** adds such a file. Where it names music the library doesn't
have, that part of the filter matches nothing until you choose something.

**The Visualizer's numbers.** With **Count which presets I use** switched on in the
[Visualizer's settings](VISUALIZER.md#counting-which-presets-you-use) (and allowed by the server), widgets can count from
the dataset **Visualizer**: **Time watched**, **Times shown** and **Different presets**, by day, week, month and preset.
The ready-made **Pictures you watched** and **Time with the Visualizer** use it. It holds no song, no device and no time
of day, and nothing from a private session. Without counting it isn't offered.

You can have 12 dashboards (an administrator can change that) with up to 40 widgets each.

## Reports

A report keeps the numbers of a period as they were, to read again, print or send on. It holds widgets, like a
dashboard.

1. Reports → **New report**: choose the widgets yourself, or take what a dashboard shows. Or **Start from a
   template**: the 20 nightcore tracks you listened to most away from home, genres discovered on weekends, lossless
   tracks that were never played, artists discovered through Blend, and others.
2. Under **When and for whom**, choose whether it's made by itself: every day, on weekdays you pick, every month,
   every three months, every year, or by a cron expression, at most once an hour. The times are in your time zone or
   one you choose. On a day a month doesn't have, it's made on the month's last day.
3. **Make it now** makes one at once, for you or also for the people who get it.

Each one that's made is kept as it is. Later plays don't change it. A report without a fixed period is about what had
just ended: one made on Monday is about last week. The latest 12 are kept (1 to 500); **Always keep this one** exempts
one.

- **How you get it**: with a notification that links to it, and if you like as files (PDF, CSV, JSON or JSON Lines).
  Sonara doesn't send mail.
- If the server was off at the time, the report is made once when it's back, not once for every time it missed. One
  that fails is tried three times and then says why. When only one part fails, the others are there.
- Copies and imported reports aren't made by themselves until you turn that on.

### Who else gets it

**Who else gets it** adds people on this server. They need the same permissions as you for what is in the report, and
they get a notification when one is made.

**They never read your own numbers as you see them.** Everything is counted again for them, as their account may see
it: without your private sessions and without the artists and playlists you hide. Parts that rest on more than what
you played, such as taste, ratings and your devices, are left out. **What others read** on each report says what that
means. They see how often the report comes but not at what time, read dates instead of the name you gave a life chapter
or the title of an era, and aren't told when a part couldn't be made. While your account or Insights is off, they can't
open your reports.

They can say no: **Don't get it any more** stops new ones, and **Get it again** takes that back. When you hide or
delete something that an older one still counts, nobody else can open that one any more.

## Saving as a file

**Save as a file** is in the menu of every chart, list and report. **Saved files** lists what you made.

| Kind of file | For |
|--------------|-----|
| Table (CSV) | A spreadsheet |
| JSON, JSON Lines | Programs |
| Picture (PNG, SVG) | A chart as you see it |
| Document (PDF) | Reading and printing, up to 10,000 rows |
| Formats from modules | What a module you turned on can write |

- What isn't known stays empty in a file. It doesn't become 0.
- Other people are **Person 1**, **Person 2** and so on, unless you turn on **Names of other people**. That matters
  for administrators' numbers. A module's format isn't offered for answers about other people.
- Text that a spreadsheet would run as a formula starts with an apostrophe.
- Your **Listening history** as CSV, JSON or JSON Lines has one entry for each play. Sonara Migration can read it
  again.
- Larger files are made in the background, and you get a notification. Each is kept for seven days (an administrator
  can choose 1 to 90), then it's deleted and you can make it again. What you saved on your own device stays there.
- Up to ten files an hour, three at a time.
- PDF files aren't tagged for screen readers. The table on the page is the better choice there.
- Names in scripts Sonara's font doesn't have, such as Japanese, are drawn as `[…]` in PNG and PDF files until an
  administrator adds a font. See [CONFIGURATION.md](CONFIGURATION.md#fonts-for-pictures-and-pdf-files).

## Playlists from results

**Make a playlist** takes the recordings behind a chart, a list, a number, a session or part of your history:

- a playlist of them as they are now;
- a playlist that keeps itself up to date: a smart playlist with rules you can change where that fits, otherwise one
  that Insights fills again every day;
- a [collection](COLLECTIONS.md);
- or a playlist of yours that already exists. What is in it is replaced.

Choose how many at most (up to 5,000) and whether to leave out what can't be played. Nothing is downloaded: recordings
without a file keep their place, without playing.

[Smart playlists](COLLECTIONS.md#smart-playlists) have new templates of this kind too, such as songs you haven't
played in six months.

## Cards

**Cards and sharing** → **Cards** makes a picture with one of your statistics: a favorite track or artist, top tracks
or artists, listening time, genres, days and hours, discoveries, your taste profile, an achievement, or a Blend you're
in. Nobody sees it before you share it.

- Choose the size (tall, square or wide) and a design: Ink, Daylight, Cover, Signal, Evening or Plain. You can change
  colors and layout, save that as a design of your own (at most 50) and give it to others as a file. Colors that can't
  be read are moved until they can.
- **Download** saves it as PNG or SVG. **Keep it** keeps it under **Cards you kept** with the numbers it has now (at
  most 200).
- **Leave out what you hide from others** is on. A card with it off counts everything, is only for you, and can't be
  shared.
- A Blend's card is only for you, too: the others in it didn't agree to being shown.

## Sharing on this server

**Share** on a report, a dashboard or a card gives people on this server a copy. They find it under **Cards and
sharing** → **Shared with me**. They aren't notified, so tell them.

1. Choose people (up to 20) or everyone with a role. A role includes people who get it later, as long as you share.
2. Choose what they get: the report, dashboard or card with your numbers as they are now, or **Only its setup**,
   without your numbers, to use with their own listening. It doesn't say what you call your devices, so a condition about
   one is chosen again there.
3. Choose until when, or **Until I stop it**.
4. Look at **What they'll see**. It's exactly what they get, counted the way others may see it (see [What others never
   see](#what-others-never-see)). If the numbers changed since, Sonara asks you to look again.

Names of music someone has no access to are left out for them. Numbers about the server can be shared only with people
who may see them anyway.

**What you share** lists everything, and **Stop sharing** ends it at once and deletes the copy. If you hide or delete
something that a copy still counts, the copy closes by itself. You can have 200 shares.

## Links, your public page and other websites

Three ways to show statistics to people without an account. An administrator has to allow them first (**Links anyone
can open**, off by default). When that's turned off again, all of them stop working at once.

The same rules apply to all three:

- The last day is left out, so nobody can follow what you're playing now. You can leave out up to 365 days, or none;
  then the numbers are counted again at most once an hour.
- It takes 20 plays before there's anything to show. Genres, days and hours, and the taste profile need a period of at
  least 28 days.
- Your name is there only if you turn **Show my name** on, and then it's your display name, never the name you sign in
  with.
- They open nothing while Insights or your listening history is off.

### Links

**With a link** in the share dialog makes an address that opens one thing: a card (as it is now, or kept up to date),
a report (a copy of its listening numbers), or your public page. Anybody who has the address can open it.

- **The address is shown once**, when you make it. Sonara keeps no copy it could show you again. Lost it? Make another
  link and end the old one.
- A link ends after 30 days unless you choose otherwise, at most after a year (the server's limit, which an
  administrator can change). There are no links without an end.
- **There's no password.** The address is the key: whoever gets it, gets in. Send it only to the people it's for.
- The secret part comes after the `#`. Browsers don't send that part when they open a page, so it isn't in the logs of
  servers on the way. The page has to be opened with the link again after reloading.
- A link that ended, was taken back or never existed says the same: "This link doesn't work".
- Under **What you share** you see how often a link was opened and on which day last, not by whom. You can have 50.

### Your public page

**Public profile** is a page with statistics you turn on one by one. All of them are off at first. **Who can see it**
is **Private**, **Only with a link**, or **Public**. Public also gives the statistics as data at your public address,
for websites and apps; for that you need a handle (Settings → Privacy → **Public profile**).

Choose the period (the last 90 days at first), how many days are left out, and whether your name and imported history
are on it. A statistic can have its own period and leave out its own number of days. **As others see it** shows the
result before you save. What isn't delayed by days takes in new plays once an hour.

### On other websites

**Put on a website** gives you lines to copy that show a card on a page of yours: a frame, a script line, a picture,
Markdown for a forum or a README, or the numbers as JSON. Its address opens that card and nothing else. **Only on
these sites** limits which websites may show the frame and read the numbers; a picture can't be limited. Everyone who
opens the page sees the card until you remove it. You can have 20.

## What others never see

Whatever you share, in any of these ways, is counted without:

- plays in private sessions;
- artists and playlists you hide from others (Settings → Privacy → **Public profile**), also where a hidden artist is
  only featured;
- tracks marked as explicit, unless you turned **Hide explicit tracks** off there;
- recordings that aren't in the library;
- imported history, unless you include it.

Numbers others see can therefore be smaller than yours. The share dialog tells you what is left out. Others aren't
told.

Some things sharing can't take back or hide:

- A picture, file or number somebody saved stays with them.
- A page that's kept up to date changes from day to day. Someone who looks every day can tell what a day added.
- A hidden artist's name can still be in the title of another artist's song.
- Plays from before 1.14.0 don't say that they were private.

## Scrobbling

Sonara can send what you play to your own accounts at other services. It's at Settings → Integrations →
**Scrobbling**, and nothing is sent before you connect an account. It works without Insights, too.

| Service | What you need |
|---------|---------------|
| **ListenBrainz** | Your user token from your ListenBrainz settings. What you listened to is public there. |
| **Your own server** | The address and token of a server that takes plays the way ListenBrainz does. For [Maloja](https://github.com/krateng/maloja) that's its address followed by `/apis/listenbrainz`, with an API key made there. |
| **Last.fm** | An API key and its shared secret on this server, which an administrator enters under Settings → Integrations → API keys. Then you sign in on Last.fm's own page. |

Since 1 December 2026, Last.fm makes new API keys only for accounts with Last.fm Pro, so the owner of the server's key
may need it. A key from before goes on sending plays without it.

**What is sent.** A play is sent when it ends, if it counts as a play in Sonara and you heard half of the track or
four minutes of it. Last.fm takes no tracks of 30 seconds or less. Sent are the title, artist, album, track number and
length, when you played it, and the recording's ISRC and MusicBrainz IDs where Sonara knows them. Only what you play
from connecting on is sent, never your older history.

Each account has its own switches:

| Switch | Default | What it does |
|--------|---------|--------------|
| **Pause** | Off | Nothing is sent, and what you play meanwhile isn't sent later. |
| **Show what's playing now** | On | Tells the service when a track starts. |
| **Include private sessions** | Off | **What you play in a private session isn't sent** unless you turn this on. |
| **Include plays from Subsonic apps** | Off | Most apps can send plays themselves. Turn it on only if yours doesn't, or every play arrives twice. |
| **Include explicit tracks** | On | Off: tracks marked as explicit aren't sent. |
| **Keep loved tracks in step** | Off | Tracks you like or no longer like here are loved or unloved there. ListenBrainz needs a MusicBrainz ID for that; Last.fm allows it only when the key's owner has Last.fm Pro. |

When Sonara keeps no history of yours (**Collect listening history** is off), nothing is sent either, unless you turn
on **Send plays to connected services while my history is off**.

**When it doesn't work.** If a service can't be reached, plays wait and are tried again, first after a minute, then
less and less often, for up to 14 days. **Not sent** lists what a service refused and why, for 30 days, with **Send
again**. If a service no longer accepts the sign-in, you get one notification and connect again; plays wait meanwhile.

**Disconnecting** forgets the sign-in and what still waited. What a service already has stays there, also when you
delete the plays in Sonara: delete it there. To bring listening in from these services, use [Migration](MIGRATION.md).
It recognizes plays Sonara sent there itself and doesn't count them twice.

You can connect up to ten accounts; each gets every play. After a server was restored from a backup, nothing that
waited is sent, so no play arrives twice. Demo guests can't connect accounts.

Administrators can turn off scrobbling, one of the services, or people's own servers, and allow servers on the local
network: see [CONFIGURATION.md](CONFIGURATION.md#scrobbling-scrobbling).

## Privacy and deletion

What is recorded is up to you:

- Settings → Privacy → **Collect listening history**: off, nothing you play is kept.
- Settings → Privacy → **Public profile** → **Start private session**: for a while, what you play is kept for you
  alone.
- Insights → Settings: the device's name, playback problems, what was recommended to you.
- Settings → Privacy → **Share my activity with modules**: off by default.
- Visualizer → Settings → Privacy → **Count which presets I use**: off by default. Off deletes the numbers.

### Deleting plays

Settings → **Privacy** has three ways. All of them work while Insights is off, too.

- **Delete plays from** the last hour, 24 hours, 7 days, 4 weeks, or all of it.
- **Choose plays to delete**: certain days or times, artists, albums, songs, devices, apps, where they came from, or
  listening sessions. What you choose narrows it: an artist and a device means that artist on that device. Two artists
  mean both.
- **Remove this play** in the [history](#history).

Before anything happens you see how many plays it is, how much time, what goes with them or is made again without them
(Rewinds, shares, reports, achievements and so on), what stays, and what can't be reached, such as backups and files
you downloaded. If there are more plays by the time you confirm, nothing is deleted and you're asked again.

Deleting can't be undone. Deleted plays don't come back from a device that was offline or from a scheduled import;
only an import you start yourself brings imported ones in again. When a backup from before is restored, the deletion
is applied again. Services you scrobble to keep what they have.

An administrator can have [Sonara Vault](BACKUPS.md#protected-operations) make a backup before deletions like these.
It then takes a few minutes longer, and if the backup can't be made, the deletion is refused with the reason and
nothing is deleted.

### Deleting your analytics

**Delete all my analytics** (Settings → Privacy) removes what Insights worked out, stored and published about you:
finished reports, files, shares, links, your public page, cards, achievements, what was recommended to you, and what
modules said. With **Also what I built** your dashboards, reports, saved filters and card designs go too. Insights'
settings start over, but what you turned off stays off. Your listening history stays, so achievements come back with
the next count unless they're off.

### Download my data

**Download my data** (Settings → Privacy) is one JSON file with everything Sonara keeps about you and an explanation
of each part, Insights included. It has no passwords, keys or addresses of links. You can have it ten times an hour.

### How long things are kept

Listening is kept for good unless your administrator sets a limit. **How long it's kept** (Settings → Privacy) shows
the limits of your server, and Insights says where a limit changes what you see.

One of them needs explaining. An administrator can have single plays **summarized** after some time, at the earliest
after 400 days. Then whole months are kept as sums per day, hour, device and recording.

- **What stays right**: listening time, plays, rankings, first plays, streaks, heatmaps, the length and size of
  sessions.
- **What no longer works for that time**: the list of single plays, which songs a session had, questions that join two
  things about one play (this song on my phone), plays per playlist, deleting by device, app or session, undoing an
  import, and judging those plays by new rules.

It can't be undone. Before a month is summarized, Sonara checks that its sums match the plays.

## Notifications and automation

Insights' notifications are a category of their own in Settings → Notifications. You get one when a report or file you
wait for is ready or couldn't be made, and for achievements if you turned those on. They contain no titles, artists or
numbers, because your webhooks may receive them too. Scrobbling has its own category, for accounts that need
connecting again.

In [Sonara Flow](FLOW.md#insights), Insights can start a workflow (an achievement, a listening streak, a new favorite
artist, a genre that's new to you, a report that's ready) and be used in one: make a report, keep a dashboard as it
is, make a file, a card, or a playlist from a report, or check a number of a report. A personal workflow works with
what its owner may see, and a workflow of the server only with numbers about the server.

## For administrators

The server's settings are in Insights → Settings → **For administrators** (with `system.manage`): what counts as a
play, how long a question may take, how many dashboards, reports and files a person may have, links for people without
an account, what is measured, and how long data is kept. Every setting and its default is in
[CONFIGURATION.md](CONFIGURATION.md#sonara-insights-insights).

None of these pages shows anybody's listening.

### Storage

How much space your library and everything around it takes: by kind of data, location, provider and type. These are
four views of the same bytes, so don't add them up. Sizes are measured once a day, from 1.15.0 on. **Space left** says
when a location will be full if it goes on as in the last weeks (an estimate, after 14 days of measuring). **What
could be saved** leads to [Storage optimization](QUALITY.md#storage-optimization); nothing is removed without a
preview and your confirmation.

### Bandwidth

How much data the server and its storage sent to players: the way it went, the network, the kind of file, the purpose,
the location and provider, and who received it on which device (how much, never what). **How well playing worked** has
waiting times, stalls and errors as players reported them, without who and what. With `system.view` there are also
requests, conversions and the cache.

What a storage provider sends straight to a player doesn't go through Sonara. Those numbers are estimated from the
links Sonara gave out, and a CDN in between can't be seen at all. **What these numbers can't show** on the page lists
the limits.

### Costs

**What your storage providers probably charge**, worked out from what Sonara stored, sent and asked for, and the
prices in [Cloud usage](STORAGE.md#cloud-usage). Costs are estimates, never a bill. Enter your own prices where they
differ, and what a bill said once it's there; the page then shows both.

- Amounts in different currencies are never added up.
- **So far** is this billing period until now, **At the end of the period** goes on at the same pace.
- Charges a module reports for a provider stand beside Sonara's, marked, and are added to nothing.
- Sonara doesn't read any provider's bill.

### Acquisition

How many downloads worked, why others didn't, where they came from, what arrived, whether files meant to replace
others were better, how often suggestions for imported lists were right, and downloads that were never played. With
`acquisition.manage` it's about everybody's downloads together, otherwise about your own. From before 1.15.0 only
finished downloads are known, so they aren't part of any rate.

### Automation

Whether [workflows](FLOW.md) do their work: runs, failures, the steps that fail and why, and what workflows set in
motion. How much time that saved isn't shown, because nobody measured it.

### Server

Whether the parts of the server are up, how many streams there are at once, conversions, background work by queue and
task, and caches. A part that can't be counted just now shows its last numbers with their time.

**Visualizer** counts the pictures of [Sonara Visualizer](VISUALIZER.md) as people's devices reported them: **Opened**,
**Couldn't be drawn**, **Too slow**, **Graphics lost** and **Drawn a simpler way**, with **Problems per 100**, and
**Where pictures fail**, by app and by the way they were drawn (**Drawn with**). It names nobody and no preset.

### How long data is kept

Insights → Settings → **How long data is kept** has a limit for each kind of data:

| Kind | Default |
|------|---------|
| **Single plays** (summarized after that, see [above](#how-long-things-are-kept)) | Kept for good |
| **Details of plays** (pauses, jumps, the device) | Kept for good |
| **Listening sessions** of summarized months | Kept for good |
| **Traffic per person** | Kept for good |
| **Finished reports** (the newest and those kept on purpose stay) | Kept for good |
| **Exported files** | 7 days |
| **Recommendations shown** (sums per day stay) | 180 days |
| **Server measurements** | 730 days |
| **Steps of downloads** | 730 days |

The page says what a limit would take before you save it, and asks before shorter ones are saved. Limits are applied
once a day, or with **Apply now**, also while Insights is off. What is gone doesn't come back when you raise a limit.

Summarizing single plays is for servers that shouldn't keep them, not for saving space: the sums take room too.

### What to know about the work behind it

- Reports, files, long questions and counting the library run on the worker's `insights` queue. A worker started with
  its own list of queues has to include it, or these wait.
- Days and months that changed are summed up every hour, the library and storage once a day.
- After the update to 1.15.0 everyone's history is counted again once, up to 20 people an hour.

## What modules add

Modules can add metrics, labels, widgets, report parts, provider charges and file formats. They're listed at Insights
→ Settings → **What modules add, and what they get**, always marked with the module's name. What is about you stays
off until you turn it on, and you tick which totals the module gets for it. It never gets single plays. Turning it off
deletes what it said here. How to write one is in [MODULES.md](MODULES.md#sonara-insights-extensions).

## API keys and apps

An [API key](DEVELOPERS.md) with the `statistics:read` scope can read your own listening as the pages show it, ask
questions of its own, and read your dashboards and reports. It can't read administrators' numbers (nor dashboards and
reports with them), files, shares, links or preferences, and it can't change or delete anything.

Subsonic apps have no Insights. Their plays count like any others.

The routes are in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md).

## What Insights doesn't do

- **Say why.** A skip, a change or a gap is counted, not explained, and nothing is said about moods or character.
- **Rank you against others**, on this server or elsewhere.
- **Fill in the past.** What wasn't recorded before 1.15.0 stays unknown.
- **Send mail.** Reports come as a notification with a link, and as files in Sonara.
- **Read provider bills, or a CDN's numbers.** Costs and direct transfers are estimated.
- **Measure popularity, or how acoustic or instrumental music is.** No source Sonara uses says so reliably.
- **Put a password on a link.** Links end by themselves and can be ended at any time.
- **Make cards of comparisons**, or share a Blend's card.
- **Say how often each single device had trouble playing.** Problems are added up for everyone, without who.
- **Count Blends.** A Blend's numbers are in the [Blend](BLEND.md#statistics-and-what-you-found-through-each-other)
  itself.
