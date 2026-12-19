# Sonara Quality

Sonara Quality looks at the audio files you have: what they really are (measured, not only what their tags claim),
whether they're intact, whether a "lossless" file was made from lossy audio, and how each recording measures up to the
quality you want. When you allow it, it looks for better versions from authorized sources, replaces a file safely with a
verified backup of the old one, puts the old one back when you ask, and keeps streaming copies in step.

**Nothing in Quality changes audio by itself.** Analysis and verification only read files. A file is replaced only by an
upgrade, after the new file has been downloaded to a staging folder, decoded in full and compared, and (unless your
administrator allows otherwise) after a verified backup of the old file exists. Libraries Sonara may only read are never
written to. No audio is deleted by default.

**Everything that acts on its own is off by default.** Scheduled analysis, scheduled verification, monitoring for
upgrades, automatic upgrades, backup maintenance, automatic backup cleanup and digests all wait for an administrator to
turn them on (see [For administrators](#for-administrators)). Until then, Quality works when someone asks it to.

**Measurements are evidence, never proof.** Every value says whether it was measured, claimed or estimated, and
"suspected transcode" is a heuristic. Sonara never calls a file *verified lossless* when it comes from a lossy source.

- [Who can do what](#who-can-do-what)
- [The Quality center](#the-quality-center)
- [A recording's Quality section](#a-recordings-quality-section)
- [Measured, claimed and estimated](#measured-claimed-and-estimated)
- [Analysis](#analysis)
- [Integrity](#integrity)
- [Authenticity and suspected transcodes](#authenticity-and-suspected-transcodes)
- [Verified lossless](#verified-lossless)
- [Spectrograms](#spectrograms)
- [Quality profiles](#quality-profiles)
- [Compliance and temporary fallbacks](#compliance-and-temporary-fallbacks)
- [Finding upgrades](#finding-upgrades)
- [Monitoring and the quality watchlist](#monitoring-and-the-quality-watchlist)
- [Automatic upgrades](#automatic-upgrades)
- [Replacing a file safely](#replacing-a-file-safely)
- [Backups of replaced audio](#backups-of-replaced-audio)
- [Putting a previous version back](#putting-a-previous-version-back)
- [Playback](#playback)
- [Streaming variants after an upgrade](#streaming-variants-after-an-upgrade)
- [Storage optimization](#storage-optimization)
- [The overview](#the-overview)
- [Upgrade history and exports](#upgrade-history-and-exports)
- [Comparing versions](#comparing-versions)
- [Quality in Collections](#quality-in-collections)
- [Smart playlists](#smart-playlists)
- [Notifications, digests and reports](#notifications-digests-and-reports)
- [Rewind](#rewind)
- [Automating it](#automating-it)
- [For administrators](#for-administrators)
- [What isn't available](#what-isnt-available)

## Who can do what

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `quality.use` | Standard users, library managers, administrators | The Quality center and a recording's Quality section: technical details, analysing and verifying a recording, spectrograms, your own profiles and the profile your view uses, searching for an upgrade, asking for one, turning monitoring on for a recording (and off again for your own request), rejecting a candidate once, comparing versions, history and its export, reports |
| `quality.manage` | Library managers, administrators | Profiles for everyone and where they apply, approving upgrades and temporary fallbacks, accepting a fallback permanently, choosing a recording's preferred file, pinning a mastering, recording an authenticity verdict, verifying the whole library, backups (check, restore, delete, clean up), rollbacks, cancelling an upgrade, allowing automatic upgrades for a recording, turning off monitoring someone else asked for or a manager set to automatic, the monitoring budget |
| `system.manage` | Administrators | Quality settings (Quality → Settings) |

Other permissions still decide the rest:

- Downloading an upgrade needs `acquisition.request`, with the usual authorized sources and approvals. Without it,
  asking for an upgrade stays a request: Sonara searches and lists what it finds, and someone who may download decides.
  Approving a candidate from a download or a module needs `acquisition.request` too.
- Playing a file other than a recording's preferred one (in [Comparing versions](#comparing-versions)) needs
  `library.stream`; playing a replaced file or a backup copy needs `quality.manage`.
- Removing streaming variants in [Storage optimization](#storage-optimization) needs `quality.manage` and
  `storage.manage`. Choosing where backups go is a Sonara Storage rule, which needs `storage.manage`.

Recordings are shared: everyone who uses Quality sees the same analysis, the same compliance under the shared profiles,
the same upgrade candidates and the same watchlist. Your own profile changes only what you see. Content restrictions
still apply: a person with restrictions sees and counts only the recordings they can see (lists, counts, the digest and
reports). Which storage location holds a file or a backup is shown only to people who manage Quality or Storage.

## The Quality center

**Quality** in the account menu opens the center. Pin it to Your Library like any page.

| Section | What's there |
|---------|--------------|
| Overview | Eleven counters for the library and the work in progress (see [The overview](#the-overview)) |
| Audio health | How much of the library is analysed and verified, recent failures, files whose storage didn't answer (counted apart: that isn't damage), formats Sonara skipped, the scheduled scans' settings and, for managers, **Verify library** |
| Quality profiles | Official profiles, the ones everyone shares, your own, the profile your view uses, and where shared profiles apply |
| Available upgrades | Better files Sonara found, and the ones it set aside with why |
| Temporary fallbacks | Recordings kept below the quality their profile wants until something better arrives |
| Quality watchlist | Recordings Sonara looks for upgrades of, with why and when it searches next |
| Suspected transcodes | Lossless files that may have been made from lossy audio, with every signal; also upsampled and padded files |
| Corrupted recordings | Files whose last check found damage |
| Mastering comparison | Candidates that are the same performance mastered or mixed again, waiting for a person |
| Analysis queue | Files waiting for analysis and the jobs working on them; each can be analysed now |
| Backup manager | Backups of replaced files, their checks, retention and space (see [Backups of replaced audio](#backups-of-replaced-audio)) |
| Upgrade history | Everything Quality did, with filters and exports |
| Storage optimization | Estimated savings, and removing streaming variants nobody needs |
| Settings | The server's Quality settings (administrators) |

**Quality review** (`/quality/reviews`, linked from Available upgrades) lists the candidates waiting for a person's
decision, oldest first. **Compare** (`/quality/compare`) opens versions side by side.

Pages update live while you have them open, through the `quality` real-time channel.

[Insights → Quality](INSIGHTS.md#quality) has the numbers as charts: files by format, codec, bitrate, sample rate, bit
depth, channels and size, tracks against your profiles, and what the analysis found. The button **Insights** at the top
of the center opens it. It changes nothing; what you can do about a file is here.

## A recording's Quality section

A track page has a **Quality** section for people with `quality.use`, with **Compare assets** at the top and these
parts:

| Part | What it shows and does |
|------|------------------------|
| Technical quality | Each file of the recording (the primary file first): format, bitrate, sample rate, bit depth, channels, encoder, whether it's lossless and how Sonara knows, integrity, authenticity, loudness (integrated, range, true and sample peak), diagnostics and signals, and its spectrogram. **Analyze** and **Verify** (with **How deep**) start a job; managers can **set a verdict** |
| Quality profile | The profile that applies and where it comes from, the compliance, the current and desired tier, why (one line per dimension), and the actions a manager has: this recording's own profile, **Accept permanently**, approving a temporary fallback. Your own profile's view is shown beside the shared one |
| Upgrades | Whether the recording is monitored and why, its next search, the pinned mastering, its candidates. **Search for upgrade**, **Enable monitoring** or **Disable monitoring** (your own request; once automatic upgrades are allowed, or for someone else's request, only managers); managers also have **Allow automatic upgrades** and **Pin current mastering** |
| Assets and backups | Every file of the recording (preferred, other, replaced, or in the recycle bin), its copies and backups (where they're stored only for people who manage Quality or Storage; a backup Sonara Vault holds says *held by Sonara Vault*); managers can make a file preferred, check or restore a backup and roll back. People with `library.manage` and `vault.use` can **Move to recycle bin** a file: it leaves the recording until it's restored from the [recycle bin](BACKUPS.md#the-recycle-bin) |
| Storage and playback | Where the recording's copies and streaming variants are (location names for people who manage Quality or Storage) and which one plays where |
| History | What Quality did to this recording |

A part with nothing to show says so. Nothing in the section is a placeholder: parts of Quality this server doesn't have
are left out.

## Measured, claimed and estimated

Every technical value Quality shows carries where it came from:

- **Measured**: Sonara decoded the file (or read its bytes) and measured it.
- **Claimed**: the file's tags and headers say so, or a source says so before anything is downloaded.
- **Estimated**: worked out from other values (a bitrate from the size and the length, say).

Whether a file is lossless is shown the same way: *Yes, by its codec*, *Yes, by its header* or *Yes, confirmed by
decoding*. Decisions use measured values when they exist. A claim never becomes a measurement because nothing
contradicts it, and something unknown is never counted as passing.

## Analysis

The analysis decodes a file once, at its own sample rate, and measures:

- sample peak, true peak (4× oversampled) and the level of each channel;
- integrated loudness and loudness range (EBU R128, ITU-R BS.1770);
- clipping, DC offset and digital silence at the start, at the end and inside the recording;
- how alike the channels are (mono stored as stereo, phase cancellation);
- the effective bit depth (low bits a padded 24-bit file never uses) and the MD5 of the decoded audio;
- an averaged spectrum: energy in bands, energy above 16, 19, 20 and 22 kHz, and an estimate of where the content stops
  and how sharply.

From those it lists **diagnostics**, each a *Technical error*, a *Warning* or an *Observation*: clipping, long silence,
silence within the recording, channel imbalance, mono in stereo, phase cancellation, an abrupt ending, a length that
differs from the header's, unusual loudness, DC offset and encoding artifacts. Observations aren't defects: silence, mono
or a loud master can be intentional. Nothing is ever repaired, normalized or changed because of an analysis.

**When it runs.** Importing a file (a download, the Inbox, a compilation) reads its headers only (codec profile, bitrate
mode, encoder, a FLAC file's audio checksum, an extension that doesn't match the container), never a decode; turn that
off with `probe_on_import`. The full analysis runs when someone asks (**Analyze** on a recording, **Analyze now** in the
Analysis queue, a workflow), as part of every upgrade, and, once an administrator turns on scheduled analysis, in the
background: within the window and limits of [the settings](#for-administrators), primary files first, then the other
files of each recording, at low CPU priority. Files whose storage is remote are fetched once for each pass.

The Analysis queue lists files never analysed, changed since, analysed by an older version of the analysis, that
couldn't be read, or whose analysis failed. A storage that doesn't answer is never a failure: the file waits and is
tried again. A file Sonara can't decode is reported as *undecodable* or *unsupported*, never deleted. Without FFmpeg on
the server, analysis, decoding checks and spectrograms can't start, and the pages say so; header and checksum checks
still work.

## Integrity

Verification checks that a file is intact, at one of these levels (each includes the ones before it, except the
checksum, which is about bytes):

| Level | What it checks |
|-------|----------------|
| Headers | The headers can be read; an empty file fails |
| Container | FFprobe finds an audio stream it can decode; a header length that disagrees with the stream's is a warning |
| Partial decode | The first and last 15 seconds are decoded (short files whole); audio missing at the end that the header promises fails as truncated |
| Full decode | Every sample is decoded once; the decoded length is compared with the header's, and a FLAC file's audio checksum with the decoded audio's |
| Checksum | The bytes against the recorded SHA-256 (the first check records it) |
| Comprehensive | The full decode, the analysis and the checksum, from one copy |

A file is *Intact*, has *Warnings*, is *Damaged* or *Couldn't be read* (or isn't verified yet). Damage is classified: an
unreadable header, no audio stream, decoder errors, truncated, a length that doesn't match, a checksum or audio MD5
mismatch, an unsupported format, an empty file. A file whose storage didn't answer is *Couldn't be read*: never damaged,
never a reason to replace anything.

**When it runs.** Every download is checked before it's catalogued, at the *New downloads* level (Container by
default): a damaged download fails instead of entering the library. Every upgrade is checked at the *Upgrade candidates*
level (Full decode) before it can replace anything. People with `quality.use` verify one recording from its Quality
section; managers verify the whole library from Audio health. Once an administrator turns on scheduled verification, the
library is checked in the background at the *Library scans* level (Partial decode).

**Corrupted recordings** lists the files whose last check found damage. Sonara never repairs or deletes them: verify
again, restore a backup, or replace the file with an upgrade.

## Authenticity and suspected transcodes

A "lossless" file can be a lossy file converted to a lossless format: same sound as the MP3 it came from, several times
the size. The analysis looks for the signs and gives a verdict with a confidence (0 to 100):

| Verdict | Meaning |
|---------|---------|
| No suspicious indicators | Nothing suggests a lossy origin |
| Possibly transcoded | Some signs of a lossy origin |
| Strong transcoding indicators | Several strong signs |
| Confirmed genuine by source evidence | A manager vouched for the source |
| Inconclusive | The analysis couldn't tell |

The signals it lists: a lossy-style cutoff in the spectrum, a source that only offers lossy audio, a lossy encoder in the
tags, limited bandwidth, signs of re-encoding, upsampling (nothing above the original sample rate's range) and a padded
bit depth (low bits never used). A cutoff alone never proves a lossy origin: mastering filters and older recordings can
look the same.

**Suspected transcodes** lists the lossless files judged possibly or likely transcoded, with their confidence and
signals, so you can judge for yourself; switch it to list upsampled and padded files instead. Nothing on it is deleted,
downgraded or replaced automatically. A manager can **set a verdict** (for a file whose source they can vouch for, such as
their own rip or a purchase): it counts instead of the analysis's, is recorded in history as evidence, and can be removed
again; the analysis's own verdict is kept.

## Verified lossless

A file is **verified lossless** only when all of these hold:

- decoding confirmed it's lossless (not only its codec or header);
- a check at Partial decode or deeper found it intact;
- its authenticity is *No suspicious indicators* or *Confirmed genuine by source evidence*;
- it didn't come from YouTube, which never delivers lossless audio.

Converting lossy audio to a lossless format never makes it lossless, and never counts as an improvement.

## Spectrograms

**Show spectrogram** on a file draws its spectrogram in a background job and keeps it in a cache on the server (up to
`spectrogram_cache_mb`, the least recently used dropped first), so it isn't drawn again for the same file. Zoom into a
segment to draw that part in more detail. Each spectrogram has a summary in words beside it ("In words: …"), so the view
doesn't depend on colour.

## Quality profiles

A profile says what quality you want for a set of recordings: its **tiers**, how far below them you'll go, when to
look for something better and what to do with the old file.

### Tiers

A profile has one to twelve tiers, best first. Each has a name, a kind and up to eight rules; a file is in the first tier
one of whose rules it meets. A rule can ask for codecs (FLAC, ALAC, PCM, WavPack, Monkey's Audio, DSD, Opus, AAC,
Vorbis, MP3 and others), lossless or verified lossless, a minimum bitrate per codec (compared only within that codec), a
range of sample rates, bit depths and channels, and a maximum file size.

| Kind | Meaning |
|------|---------|
| Preferred | What you want. Reaching it is the goal |
| Acceptable | Good enough to keep for good |
| Temporary | Kept until something better arrives |
| Emergency | Better than nothing, still a temporary fallback |
| Rejected | Never counts, even as a fallback |

The **fallback mode** decides which kinds count:

| Fallback mode | What counts |
|---------------|-------------|
| Strict | Only preferred tiers. Anything else is below the minimum |
| Accept acceptable | Preferred and acceptable tiers; fallbacks don't |
| Temporary fallbacks (the default) | Temporary and emergency tiers count too, as fallbacks kept until something better arrives |
| Ask before a fallback | Like temporary fallbacks, but a quality manager approves each one |
| Best available | The best version that exists |
| Keep what's owned | Owned files stay; only a file at the desired tier is an improvement |

A **minimum tier** can set the floor by name instead: anything below it is below the minimum, whatever its kind.

A profile also sets the lowest **integrity** that counts (*Any (even a failed check)*, *Not known to be damaged* (the
default), *Checked at least once*, *Checked by decoding*) and the lowest **authenticity** (*Any*, *A likely transcode
doesn't count as lossless* (the default), *Analysed, with no sign of a lossy source*). Unknown is never a pass.

Its other settings are described where they act: [Look for upgrades and when to stop](#monitoring-and-the-quality-watchlist),
[what counts as an improvement and masterings](#finding-upgrades), and [the old file and its backups](#replacing-a-file-safely).

### Official profiles

Sonara comes with eight. They can't be changed; **Copy and edit** makes your own.

| Profile | Tiers | In short |
|---------|-------|----------|
| Strict Audiophile | Verified lossless (preferred) | Strict; looks for upgrades until the preferred tier; never another mastering; integrity checked by decoding, no sign of a lossy source; every upgrade needs approval; replaces with a backup |
| Flexible Audiophile | Verified lossless (preferred), Lossless (acceptable), High-quality lossy (temporary) | Temporary fallbacks; looks for upgrades until verified lossless; another mastering waits for a person; replaces with a backup |
| Balanced Listener | Lossless or high-quality lossy (preferred), Good lossy (acceptable), Low-bitrate lossy (temporary) | Best available; monitoring off (only significant improvements when on); a bitrate 50% higher within one format counts; any mastering |
| Storage Efficient | Efficient (Opus, AAC) (preferred), Other lossy (acceptable), Larger originals (acceptable) | Best available, files up to 20 MB; keeps both files, so originals you own stay |
| Original Preservation | Original (preferred) | Keep what's owned; never looks for upgrades; never replaces. Relies on Sonara Storage's streaming variants for playback-friendly copies |
| Archival | Verified lossless (preferred), Lossless (acceptable), Lossy original (acceptable) | Keep what's owned; prefers the original mastering; integrity checked at least once; keeps both; backups preserved for good and protected; every upgrade needs approval. Relies on a Storage rule for backups |
| Hybrid Cloud | Lossless (preferred), High-quality lossy (acceptable), Lossy (temporary) | Temporary fallbacks; replaces with a backup. Relies on streaming variants and a Storage rule that copies audio to a cloud location |
| Data Saver | Original (preferred) | Keep what's owned; never looks for upgrades; never replaces. Relies on streaming variants with a data saver variant and the remote streaming quality |

"High-quality lossy" means at least Opus 128, AAC 192, Vorbis 192 or MP3 224 kbps; "Good lossy" Opus 96, AAC 128,
Vorbis 128 or MP3 160; "Low-bitrate lossy" Opus 64, AAC 96, Vorbis 96 or MP3 128.

Automatic lossless upgrades are rare: the sources Sonara may download from automatically are mostly lossy, so genuine
lossless files usually arrive through the Inbox. A profile page lists the settings it relies on that are off on your
server (**Relies on settings that are off**).

### Where a profile applies

People with `quality.manage` assign shared profiles under **Quality profiles → Assign a profile**: to a recording (on its
page), an album, an artist, a genre, a library folder, or as the **server default**. The most specific wins: a recording,
its album, its primary artist, its genre, its library folder (the primary file's), then the server default. When a
recording has several genres with profiles, the one with the highest priority wins (then the name); the genres people
set count before automatic ones, and a genre's parents count too.

There's no server default until someone chooses one: recordings with no assignment have **No profile** and no
compliance. Changing an assignment reclassifies the recordings in the background.

### Your own profiles and your view

Anyone with `quality.use` can make profiles of their own (up to 100), from scratch, as a copy or by importing a file.
**Who it's for**: *Only me*, or *Everyone (can be assigned)*, which needs `quality.manage`.

**Judge compliance for me with** chooses the profile your own view uses. Only what you see changes: shared files,
upgrades and replacements follow the shared profiles. A personal profile never puts recordings on the shared watchlist,
and an upgrade made towards it keeps both files (the new one never replaces the shared preferred file).

### Previewing, importing and exporting

The profile editor's **preview** shows how the library's recordings (a sample of up to 2,000) would be classified with
the settings you're editing, by tier and compliance, with why some can't be assessed. Nothing is saved or changed.

**Export** downloads a profile as a `.sonara-quality.json` file; **Import** reads one (pasted or uploaded) as a profile
of your own. An imported profile arrives with upgrade searches off, waits for **Mark reviewed** before it's used, and
says what Sonara changed: settings this server doesn't know are ignored, and "replace without a backup" becomes "replace,
keeping a backup". The file format is in [DEVELOPERS.md](DEVELOPERS.md#quality-profile-files). Registries can offer
profiles as `quality_profile` templates, which arrive the same way.

## Compliance and temporary fallbacks

Each recording's **compliance** is worked out from its preferred file under the profile that applies:

| Compliance | Meaning |
|------------|---------|
| Preferred | At a preferred tier |
| Acceptable | At an acceptable tier, or a fallback someone accepted permanently |
| Temporary fallback | At a temporary or emergency tier the fallback mode allows |
| Below the minimum | Below every tier the profile permits |
| Not assessable | Not enough is known (not analysed or verified yet, say). Never counted as passing or failing |
| Unavailable | The file is missing, replaced or unreadable |
| No profile | No profile applies |

When a recording's files, analysis or profile change, it's reassessed by a housekeeping pass every ten minutes, or
straight away when someone opens its page or a workflow's condition reads it.

**Temporary fallbacks** lists recordings kept below the quality their profile wants. They stay on the watchlist until a
better file arrives, someone accepts the fallback, or monitoring is turned off. A manager can:

- **Accept permanently**: the file counts as acceptable for everyone and Sonara stops looking for upgrades of the
  recording. No file is changed, and it can be undone.
- **Approve** a temporary fallback (profiles set to *Ask before a fallback*): it stays temporary and watched for something
  better.

## Finding upgrades

An **upgrade candidate** is a better file for a recording. Candidates come from:

| Source | What it is |
|--------|------------|
| Download | A result from an authorized source (YouTube, Internet Archive, Jamendo, SoundCloud, feeds) |
| Inbox | A file the Inbox held as the same recording as one you own, in another quality |
| In your library | Another file of the same recording |
| Another track | A better copy that is a duplicate track in the library |
| Module | A module that offers files |

**Claims before downloading.** Before anything is downloaded, a candidate's quality is only what its source claims,
labelled as such: for YouTube, the format the download would pick (YouTube never delivers lossless); for the Internet
Archive, the file's format, size and whether it's an original; Jamendo's MP3; SoundCloud's original upload; a feed's
media type. Catalog availability is never a quality claim.

**Verification after downloading.** The downloaded file is measured, not trusted: the upgrade decodes it in full,
analyses it, checks it's the same recording (identity comes first: a cover, live version, remix or edit is never an
upgrade) and compares it with the current file under the profile. A file that turns out no better is set aside, and
nothing changes.

**What counts as an improvement.** The first of these that applies decides:

1. The candidate is at a better tier by at least the profile's **Tiers better, at least** (one by default).
2. Within the same tier, a verified intact or verified lossless file replaces a damaged or suspected one (*A verified
   intact file improves on a damaged one*).
3. A file that plays directly replaces one that needs converting (*A file that plays directly improves on one that needs
   converting*).
4. Within one format, a bitrate higher by at least **Within one format, a bitrate higher by** (empty: never counts).

A higher bitrate, sample rate or bit depth alone is never enough, and converting lossy audio to lossless never counts.
The candidate must be within the profile's minimum; under *Keep what's owned* only a file at the desired tier counts.
**Ask before every upgrade** makes every upgrade wait for approval.

**Masterings.** Another mastering is never an improvement by itself. A remaster has different loudness and sound; which
one is better is your call. A manager can **pin** a recording's mastering; otherwise upgrades must match the current
file's. The profile's **Mastering** settings decide what happens with another one:

- **Preference**:
  - *Keep the current mastering* (the default): upgrades must match the current (or pinned) mastering. Another mastering
    waits for a person.
  - *Prefer the original mastering*: a known remaster is set aside while the current file is known to be the original;
    anything else in doubt goes to a person.
  - *Prefer a remaster*: a known remaster is offered for a person to approve, with keeping both files offered; a known
    original is set aside while the current file is known to be a remaster.
  - *Any mastering*: no mastering is preferred. Another mastering still waits for a person's approval.
- **A candidate of another mastering**: *Ask a person* or *Never offer it*.

Sonara can tell an original from a remaster only by what it knows: titles (a "Remastered" marker), version types,
release editions and release years (a release from the recording's original year counts as the original). A candidate
without a marker may be either, so it's unknown, never assumed original. A file of the preferred mastering still goes to
a person (with keeping both offered) and is never swapped in automatically; a pinned mastering always wins over the
preference. Among results of the same tier, the preferred mastering is listed first.

**Available upgrades** lists what Sonara found for each recording, its source, claims and tier, and the candidates it
set aside with why (other recordings, files no better under the profile). **Mastering comparison** lists other masterings
waiting for a person; files already on the server open side by side in [Compare](#comparing-versions), and a download's
mastering is measured once it's downloaded.

**The review queue.** Candidates that need a person's decision wait in Quality review, oldest first, with their reason:
*Uncertain match*, *Unknown version*, *Another mastering*, *Mastering unknown*, *Profile asks for approval*, *Below
preferred quality* or *From the Inbox*. A manager can **approve** (the upgrade starts), **keep both** files, **reject
once** (it can come back if what it offers changes) or **reject for good** (that source is never offered again for the
recording, to anyone). People with `quality.use` can reject a candidate once, unless its downloaded file is waiting for
approval: then only a manager declines it (which cancels that upgrade).

## Monitoring and the quality watchlist

The **quality watchlist** holds the recordings Sonara looks for upgrades of, each with why it's there: *Requested*, *For
a collection*, *By a workflow*, *Mastering*, *Temporary fallback* or *Below its target*. Each entry is *Watching*,
*Paused*, *Target reached*, *Stopped* (with why) or *Gave up* (searched as often as allowed).

A recording joins it when:

- someone with `quality.use` chooses **Enable monitoring** or asks for an upgrade on its page (without
  `acquisition.request` it's a request: Sonara searches and lists what it finds, and someone who may download decides);
- a collection asks for better versions (see [Quality in Collections](#quality-in-collections)), or a workflow does;
- a collection's download is kept as a temporary fallback, or the recording's file is one (whether or not its profile
  looks for upgrades, unless the profile's **Stop looking** is *Never*);
- its shared profile looks for upgrades and it's below the desired tier (below).

**Search for upgrade** searches once now. A monitored recording is searched again after an empty search, waiting
`search_backoff_hours` at first and twice as long each time, up to `max_backoff_days`.

**Monitoring needs an administrator.** Nothing is searched in the background until **Monitor for upgrades**
(`monitoring_enabled`) is on in Quality settings. Then an hourly pass searches the recordings that are due, within the
search budget. That pass runs while something is on the watchlist or would join it: a recording a shared profile that
looks for upgrades applies to, or a temporary fallback.

### What a profile asks for

A shared profile's **Desired tier and upgrades** settings decide which of its recordings Sonara watches by itself:

- **Desired tier**: reaching it stops upgrade searches for a recording. By default, the first preferred tier.
- **Look for upgrades**: recordings the profile applies to that are below the desired tier join the quality watchlist:
  searched within the server's daily budget and offered, never downloaded unless automatic upgrades are allowed (see
  [Automatic upgrades](#automatic-upgrades)). Turning it off takes them off again; requests people made stay. Only
  profiles everyone shares do this: a personal profile shows how recordings measure up for you and never puts recordings
  on the shared watchlist. A profile that needs review doesn't either.
- **Stop looking**:
  - *Until the desired tier is reached* (the default): searches until a recording reaches the desired tier.
  - *Stop once acceptable*: stops once a recording reaches an acceptable or preferred tier.
  - *Until the preferred mastering is found*: at the desired tier, goes on while the current file is known to be another
    mastering than the pinned one or the profile's preference. When Sonara can't tell, it stops at the desired tier.
  - *Only for significant improvements*: offers only candidates at least as many tiers better as **Tiers better, at
    least** asks for, or that replace a damaged or suspected file, or a recording with no file Sonara can assess.
    Same-tier gains, such as a higher bitrate in the same format, are set aside as "Not a significant improvement".
  - *Never*: Sonara doesn't watch these recordings on its own, not even temporary fallbacks, and takes off the entries it
    added itself. A person can still ask for one recording.
- **Searches per recording**: how many times a recording is searched before Sonara gives up on it. Empty: the server's
  `max_search_attempts`.

Each hourly pass adds the recordings that need it (up to 200 at a time) and closes the entries that are done. Entries a
profile added are monitored to offer what's found, never to upgrade automatically. A recording someone took off the
watchlist (turning monitoring off, accepting its file) or that was searched as often as allowed isn't put back by itself;
asking for it again does.

Searching for upgrades also needs the acquisition permissions for anything to be downloaded.

### The search budget

Searches are counted per UTC day: at most `searches_per_day` (200), and `searches_per_run` (20) in each pass. Searches
people start count too; when the day's budget is spent, a search waits for the next day. A YouTube search that also asks
which format a result would download spends a little more for its top results. A source that answers "too many
requests" is left out for 15 minutes, twice as long each time it happens again, up to a day. Managers see what's left
today on the watchlist.

## Automatic upgrades

Automatic upgrades are off, and need three things:

1. An administrator turns on **Upgrade automatically** (`auto_upgrade_enabled`) in Quality settings.
2. A manager chooses **Allow automatic upgrades** on a recording (monitoring *may upgrade automatically*). Profiles,
   collections and workflows never make a recording automatic.
3. A candidate qualifies: found from a source, the Inbox, the library or a module; the same recording, the mastering not
   known to differ; an improvement under a shared profile that needs no approval. A request without
   `acquisition.request` never downloads automatically.

Every automatic upgrade download counts against the same automatic acquisition limits as Collections, Flow and Discover
(`collections.max_auto_acquisitions_per_day`, `…_per_week` and `max_concurrent_acquisitions`, see
[CONFIGURATION.md](CONFIGURATION.md#sonara-collections-collections)); with no room left it waits for the next monitoring
pass. It goes through the acquisition engine like any automatic download, with its authorized sources, and is then
verified and swapped in like any upgrade below, keeping a backup unless the profile says otherwise.

## Replacing a file safely

Approving a candidate (or an automatic upgrade) starts an **upgrade job**, one per recording at a time. Its progress
shows on the recording's page and in the overview's work in progress.

| Step | What happens |
|------|--------------|
| Validating | The candidate and the current file are checked again |
| Acquiring | A download through the acquisition engine (permissions, authorized sources and the shared limiter intact) into a staging folder. It never enters the library as a new track |
| Verifying | The staged file is decoded at the *Upgrade candidates* level (Full decode) |
| Analysing | The full analysis |
| Matching | It must be the same recording; its mastering is compared |
| Comparing | It must be an improvement under the profile, now on measured values |
| Awaiting approval | When the profile or the comparison asks for a person |
| Backing up | A verified backup of the current file (see below) |
| Registering | The new file is placed next to the current one (or in the acquisition destination when that library is read-only) and catalogued as another file of the recording |
| Switching | The new file becomes preferred; the old one is retired |
| Refreshing | Streaming variants are made again (see [Streaming variants after an upgrade](#streaming-variants-after-an-upgrade)) |
| Finishing | Retention is set, history records the replacement as verified |

A job can wait: for its download, for approval, for a backup location, for room in the backup quota, for storage that
doesn't answer or background transfers that may not run now (paused, or a cloud budget), or for the search budget.
Cancelling (managers) or a failure undoes what the job did; the current file and every link to it stay exactly as
before. A server restart resumes a job where it was, or undoes it; the ten-minute housekeeping pass cleans up after an
upgrade that stopped.

The recording keeps its identity through all of this: playlists, favorites, play counts, lyrics, ratings and history
stay with the track. Only the file changes.

### What happens to the old file

The profile's **The old file** setting (or the server's `replacement_default`):

| Strategy | What happens |
|----------|--------------|
| Replace, keeping a backup (the default) | A verified backup of the old file, then the new file is preferred and the old one is retired; its bytes leave the library only after the backup is verified |
| Replace after the retention period | The same, with a standard backup kept for a fixed period |
| Replace, clean up by hand | The same, with a standard backup kept until someone deletes it |
| Keep both | The new file becomes another file of the recording; it's made preferred only when it's the same recording and the same mastering, under a shared profile. The old file stays in the library |
| Never replace | The new file is added; the preferred file doesn't change |
| Replace without a backup | The old file is deleted. Only while an administrator allows it (`replace_without_backup_allowed`, off); otherwise a backup is kept and the profile says it's limited by the server |

Sonara never removes a file from a library it may only read (or one that's disabled): there, every replacing strategy
keeps both. An upgrade towards someone's personal profile keeps both too.

Without a backup location, a replacing upgrade waits (*waiting for a backup location*) and the person who started it is
told; approving it again with **Keep both** goes on without a backup.

Once the new file is preferred, nothing is undone automatically: [putting the previous version back](#putting-a-previous-version-back)
is the way back.

## Backups of replaced audio

A backup is a copy of a replaced file on a storage location, made with Sonara Storage and verified by checksum against
the original. Backups never appear in the library or search, and never play unless a manager plays one on purpose.

**Where they go.** Wherever Sonara Storage routes **Backups of replaced audio** (Settings → Storage → Rules, a *Place*
rule for that content; see [STORAGE.md](STORAGE.md#backups-of-replaced-audio)). It must be a general-purpose read-write
location, never a library. A local location on the same disk as the library works, and the Backup manager warns that it
won't help if that disk fails. Turn off **Playback may read from here** on a location to make it backup-only: streams,
playback fallbacks and streaming variants never read from it, so a cloud bucket used for backups isn't charged for
listening. When the backup location already holds a copy of the file (a replica), that copy becomes the backup once its
checksum matches. Copies to a backup location are background transfers: they take the backups bandwidth limit and wait
(never fail) outside the backups transfer window, while background backups are paused or someone streams from outside
the home network (when the backups kind is set to pause then), or while a cloud location's budget, cost restriction or
transfer allowance stops background work.

**Backups held by Sonara Vault.** When [Sonara Vault](BACKUPS.md) already holds the file, verified, on a destination
that survives losing this server (or on a destination on the same disk, where Quality itself would keep a backup on the
same disk), Quality doesn't copy it again. The backup is recorded as *held by Sonara Vault on* that destination, with
the same checksums, retention and quality information as a copied one:

- **Check now** reads the stored bytes and compares them with the checksum Vault recorded. A mismatch marks Vault's copy
  damaged and the backup failed.
- **Restore** and rolling back decrypt Vault's copy, check it against the original file's checksum and put it in place
  without overwriting anything. When Vault's copy is damaged or can't be reached, they refuse and the current file
  stays.
- It holds no bytes of its own, so it doesn't count against `backup_quota_gb`, and deleting it never deletes Vault's
  copy: Vault's retention decides that.
- Retiring a file still needs a verified backup, held by Vault or copied.

Replacing a file is also a [protected operation](BACKUPS.md#protected-operations) (*required* by default): the
replaced file must be protected before it goes, and Quality's verified backup counts. Originals Quality replaced that
are still on disk and not covered by a verified Quality backup can go into Vault's points (the category *Replaced
originals*).

**Quota.** `backup_quota_gb` (0: none) caps the space backups use. When it's full, upgrades that need a backup wait and
managers are told (once a day).

**Protection.** A protected backup can't be deleted until its retention ends, except by an administrator
(`system.manage`); Sonara Storage's copy deletion, migration and replication refuse or skip it until then. This is
enforced by Sonara, not by a provider's object lock: someone with access to the bucket itself can still delete it.
Standard backups can be deleted by managers at any time.

**Retention.** How long a backup is kept: the profile's **Keep backups** setting (shared profiles), else the server's
`backup_retention`:

| Retention | What it keeps |
|-----------|---------------|
| 7 days, 30 days, 90 days (the default), 1 year | For that long after the replacement |
| A number of days | For `backup_retention_days` |
| Indefinitely | Until someone deletes it |
| Keep the latest | The newest backup of each recording; older ones expire when a newer one exists |
| Keep versions | The newest `backup_keep_versions` of each recording |
| Preserve originals | A recording's first backup for good; later ones for `backup_retention_days` |

**Backup manager** lists backups with their recording, state, size, when they were checked and when they expire, and
the space used against the quota. **Check now** verifies one again; **Restore** puts it back (see below); **Delete** removes
one. Once an administrator turns on backup maintenance (`backup_maintenance_enabled`), a daily pass checks backups every
`backup_verify_interval_days`, tells managers about backups expiring within `backup_expiring_notice_days`, marks expired
ones and, with `automatic_cleanup`, deletes up to `cleanup_confirm_over` expired backups in a run without a preview
(managers are told about the rest, for a cleanup of their own).

**Clean up** (managers) shows what would be deleted first, then deletes what you confirm, checking each backup again. A
cleanup of more than `cleanup_confirm_over` backups (20) needs an administrator and an extra confirmation. A backup is
kept when its file is still in use, it's protected, the replacement isn't available or failed its integrity check, it's
the only copy, it's a preserved original or one of the versions to keep, or the recording is busy with another job.

## Putting a previous version back

On a recording's **Assets and backups**, a manager can roll back to an earlier file. **Preview** first says what would
happen. The rollback job checks the backup's checksum, copies it back into the library, checks the copy against the
original file's checksum, makes it preferred again and refreshes streaming variants. The replacement stays as another
file of the recording unless you choose to retire it (backed up like an upgrade retires a file). A file that's still in
the library (after keep both) is simply made preferred again.

A damaged backup fails the rollback and the current file stays. A backup whose storage doesn't answer waits. The
**Restore** action in the Backup manager does the same for one backup. Choosing a different preferred file of a recording
(managers, on Assets and backups) switches immediately, without copying anything.

## Playback

### Which file plays

A recording plays its **preferred file** (its primary file). Copies of it on storage locations are tried in Sonara
Storage's usual order. Replaced files and backup copies never play.

### Playing another version

When every copy of the preferred file can't be reached (a storage location is offline, say), Sonara plays another file
of the same recording that can be read, from the same position, and the player says so. This needs the server's
`alternate_asset_fallback` (on) and your own **Play another version when the preferred one can't be reached** (Settings →
Playback, on). It never happens in *Original quality only* mode, and never because a stream was refused by a quota or an
allowance. A backup copy is never played this way.

### Playback quality modes

**Settings → Playback → Playback quality mode** decides the quality of each track for you, on every device you sign in
on (a device's own quality in Devices settings still applies to that device):

| Mode | What you get |
|------|--------------|
| Original quality only | Lossless stays lossless on every connection (sent as FLAC when your player can't play the file's format); lossy files play as they are. Never reduced, and never another version of a track |
| Highest compatible quality | The original file whenever your player can play it; otherwise the best transcode it can play |
| Balanced | High quality on your local network, Standard on remote connections |
| Data saver | The lowest bitrate everywhere |
| Automatic | The original on your local network, Standard on remote connections, and Data saver when your device reports a metered connection (mobile data or Data Saver on) |
| Custom (the default) | The qualities you choose under Streaming quality |

Quality changes between tracks, never in the middle of one. Adaptive streaming that measures your connection's speed
while a track plays isn't built: modes go by the network the server sees and what your device reports. A stream the
server limits (an allowance running low) can still be lower. See [LISTENING.md](LISTENING.md#playback-quality-mode).

### The player's quality label

The player shows what's actually delivered: a badge such as "FLAC 24/96", "MP3 320 kbps" or "Opus 160 kbps ·
transcoded", and notes:

- *lossless* or *Hi-Res lossless* (lossless above 16 bits or 48 kHz), or *lossy* / *lossy (transcoded for streaming)*.
  A lossy delivery is never called lossless, even from a lossless original;
- *source verified lossless*, or *the source may come from lossy audio* (and then never Hi-Res);
- *another version: the preferred one can't be reached right now*, *the previous version's stream while the new one's is
  prepared*, or *another version of this recording*.

## Streaming variants after an upgrade

When an upgrade or a rollback changes a recording's preferred file, its stored streaming variants are made again from
the new file: the variant profiles the old file had (and every enabled one when variants are made on import). Until a new
variant is ready, the previous one keeps streaming, and the player says so. Old variants are deleted after a grace period
(at least an hour, longer when signed links last longer), and replication copies only the current variants. History
records each regenerated variant.

## Storage optimization

**Storage optimization** estimates what could be saved. Every figure is an estimate, never a promise, and original files
are never deleted here.

| Finding | What you can do |
|---------|-----------------|
| Obsolete variants (of files no longer preferred) | Remove them |
| Oversized variants (no smaller than the file they come from) | Remove them |
| Duplicated encodings | Review them in Duplicates |
| Suspected lossy sources | Review them in Suspected transcodes (never counted as savings) |
| Redundant copies | Their estimated monthly cost (shown to people with `storage.manage`); manage them in Storage |
| Files to archive | Unplayed for a long time, when a cold or archive location exists |
| Temporary files | The transcode cache |

Removing variants shows a preview first and needs `quality.manage` and `storage.manage`; each variant is checked again
before it's removed (one that streams again is kept), and Sonara makes a variant again when it's needed.

People with `storage.manage` see the same findings in [Insights → Storage](INSIGHTS.md#storage), beside what takes the
space, how it grew, and when a location will be full if it goes on like that.

## The overview

The overview counts: **Recordings analyzed**, **Awaiting analysis**, **Preferred quality**, **Acceptable quality**,
**Temporary fallbacks**, **Suspected transcodes** (a heuristic, never proof), **Integrity failures** (files that only
couldn't be read aren't counted), **Available upgrades**, **Active upgrade jobs**, **Backup storage** and **Estimated
savings** (an estimate, never a promise). Below them: recordings by format (choose one to filter by it) and the work in
progress.

Filter by library folder, artist, album, collection, format, quality tier and storage location (storage locations for
people who manage Quality or Storage).

For the numbers over more of the library's properties, see [Insights → Quality](INSIGHTS.md#quality); for missing tags,
covers and files, [Insights → Library](INSIGHTS.md#library).

## Upgrade history and exports

Everything Quality does is recorded: analyses and checks, verdicts, profile changes and assignments, requests,
candidates found and decided, upgrades with the file before and after, backups, rollbacks, preferred file changes,
regenerated variants. **Upgrade history** filters by kind (**Show**), outcome, dates, **Only verified** and **Only what I
did**; a recording's page shows its own.

**Export** downloads the filtered history as CSV or JSON (`sonara-quality-history-YYYYMMDD.csv`), with the codec,
bitrate, sample rate, bit depth, lossless and tier before and after. People who manage Quality see who did what; others
see "you", "someone" or "Sonara" (a workflow is just "a workflow") and not other people's profile changes, which are
private. See [DEVELOPERS.md](DEVELOPERS.md#quality-history-exports).

History is kept for good unless an administrator sets `history_days`.

## Comparing versions

**Compare assets** on a recording (or **Compare** from Mastering comparison) shows up to six files side by side, or the
files of two tracks (two masterings): identity, mastering, format, bitrate, sample rate, bit depth, channels, length,
size, provenance, integrity, loudness, spectrogram, tier and where it's stored. Each value says whether it's measured,
claimed or estimated. The mastering hint is only a hint. Measurements never decide which version sounds better.

Listen while you compare (the main player pauses): switch between files while the music plays and it continues at the
same moment (the number keys switch too). **Match loudness** turns every file down to the quietest one's integrated loudness,
so the louder one doesn't simply sound better. **Blind test** plays two files as X and Y in a random order: choose the
one you prefer (or "same") before you see which is which, round after round, with a tally.

## Quality in Collections

A collection's **Quality** measure ([COLLECTIONS.md](COLLECTIONS.md#requirements-and-completion)) is judged by:

1. a quality profile assigned to the collection;
2. its collection profile's quality profile (the official collection profiles name one: Flexible Audiophile uses
   Flexible Audiophile, Minimal Storage Listener Storage Efficient, Hybrid Cloud Listener Hybrid Cloud; before Sonara
   Watch they were called Audiophile, Minimal Storage and Cloud Streaming Collection);
3. its collection profile's own quality wishes (lossless, a minimum bitrate, sample rate, bit depth, formats, preferring
   verified lossless);
4. none: *Not applicable*.

A profile that needs review, or that belongs to someone other than the collection's owner, is skipped. Each owned
recording is *Preferred quality*, *Acceptable quality*, *Temporary fallback*, *Below the quality wanted*, *Not
assessable* (including files that can't be reached: an outage isn't a quality problem) or *Not applicable*. An owned
recording never becomes missing because of quality. The matrix shows ▽ for recordings below the quality wanted and ↑
when Sonara found a real upgrade.

The collection's **Quality** panel counts its owned recordings in each state and lists them. **Ask for better versions**
puts its temporary fallbacks and recordings below the quality wanted on the quality watchlist (the one watchlist, never
a separate queue); without `acquisition.request` they stay requests. When a collection
acquires a missing recording, its quality profile chooses the source from what each claims: strict and acceptable-only
profiles take nothing less and leave the requirement unresolved, *Ask before a fallback* waits for a person, and a
temporary fallback is acquired and watched for something better.

Quality profiles chosen in collection profiles judge compliance and drive upgrade requests; they never replace shared
files on their own.

A release's page in [Sonara Watch](WATCH.md#the-watch-center) shows the compliance and upgrades of its tracks
(**Sound quality**), and Watch's Rewind section counts the releases you acquired entirely in your preferred quality.

## Smart playlists

Smart playlist rules can use **Quality tier (kind)**, **Quality profile compliance** and **Temporary quality fallback**.

## Notifications, digests and reports

Quality notifications are in the **Quality** category:

- People who manage Quality hear about suspected transcodes found, damaged files found, backup storage that's full,
  backups that failed their check, backups that expire soon and backup cleanups that need approval.
- The person who started an upgrade hears when it finished, didn't finish, needs approval or waits for a backup location,
  and when a rollback they started restored the previous file.

A library scan sends one notification for the damaged files or suspected transcodes it found.

**Settings → Notifications → Quality** has **How often** (once an administrator makes digests available with
`digest_frequency`) and **Which ones**. A digest sums up upgrades found, completed and failed, reviews waiting, damaged
files, suspected transcodes, recordings below their profile, accepted fallbacks, restored versions and backups, counted
over the recordings you can see. Notifications below the severity you choose (information, warning or error) aren't
sent. While you get Quality as a digest, the notifications it sums up wait for it; the rest (full backup storage, an
upgrade waiting for a backup location, a restore that didn't finish, a cleanup waiting for approval) still arrive as
they happen.

A **quality report** sums up the last day, week or 30 days (the same counts) with the library's compliance now, over the
recordings you can see. Get one with `GET /api/v1/quality/report` or the Flow action **Generate quality report**, which
can send it as a notification (it counts what the person it acts for can see; acting as Sonara itself, the whole
library).

## Rewind

Rewind has quality cards about the library, for people with `quality.use`: **Quality upgrades** (verified upgrades in
the period, how many brought lossless where there was none or replaced a temporary fallback), **Upgrade formats**,
**Restored versions** and **Quality trend** (recordings whose compliance improved or worsened). A card shows only when
its count isn't zero. **Listening quality** is about your own plays: the share delivered lossless, Hi-Res or
transcoded, played remotely or from another version. Only plays from Sonara 1.8.0 on record what was delivered, so an
earlier period says so instead of showing numbers. Sharing a Rewind card can include your listening quality (**Add my
listening quality**, off by default).

## Automating it

Sonara Flow has twenty Quality triggers, conditions on a recording's quality, thirteen Quality actions and ten official
templates (automatic quality upgrades, a weekly quality report, safe replacement, corruption recovery and more). Steps
that search spend the same daily search budget; downloads still go through the acquisition engine, and a workflow's
approval of a download is an automatic download (authorized sources only, within the shared limits). See
[FLOW.md](FLOW.md#quality). Modules (`library:read`) and the event webhooks of people with `quality.use` receive the
twenty `quality.*` events ([MODULES.md](MODULES.md#hooks)).

## For administrators

Quality → **Settings** (needs `system.manage`) holds the server's settings, also at `PUT /api/v1/settings/quality`.
Every key, its default and what it does is in [CONFIGURATION.md](CONFIGURATION.md#sonara-quality-quality). There are no
environment variables for Quality. Turning on monitoring, automatic upgrades, replacing without a backup, backup
maintenance and automatic cleanup asks for a confirmation.

Background work runs on five schedules, each only while it has something to do:

| Schedule | Every | Runs while |
|----------|-------|------------|
| Analysis and verification scans | 15 minutes | Scheduled analysis or verification is on (work happens only inside the window) |
| Monitoring | Hour | Monitoring is on, and something is on the watchlist, a shared profile that looks for upgrades applies to a recording, or there is a temporary fallback |
| Backup maintenance | Day | Backup maintenance is on and backups exist |
| Digest | Hour | Digests are on and Quality is in use |
| Housekeeping | 10 minutes | Quality is in use (reassessing recordings, pruning assignments and history) |

The window (`window_start`, `window_end`, `timezone`) and the limits per run apply to the scheduled scans; monitoring
searches have their own budget.

To set Quality up:

1. Choose a server default profile, or assign profiles where you want them (Quality profiles → Assign a profile).
2. For replacing upgrades, add a Storage rule that places **Backups of replaced audio** on a general-purpose location
   (Settings → Storage → Rules).
3. Turn on scheduled analysis and verification if you want the whole library assessed.
4. Turn on monitoring for upgrades, and automatic upgrades only if you want files swapped in without asking.

## What isn't available

- Adaptive streaming that measures a connection's speed while a track plays. Modes go by the network and what the
  device reports.
- Waveforms, channel comparison charts and exporting analysis results. Spectrograms and the measurements above are
  there.
- A page for quality reports in the center: make one under [Insights → Reports](INSIGHTS.md#reports), or use the API or a
  workflow.
- Track lists judge whether a recording can play by its preferred file only, so a recording that would play another
  version can look unavailable there.
- DSD files converted for streaming are still labelled lossless in what the server reports about a stream.
- Budgets for checking backups: checking a backup (**Check now**, or the daily backup maintenance) reads a remote backup
  back even while a cloud budget or a pause of background backups holds new backup copies.
- Automatic repair of damaged files. Sonara never changes audio: restore a backup or replace the file with an upgrade.
- Lossless sources for automatic downloads: the authorized sources are mostly lossy, so genuine lossless files usually
  arrive through the Inbox.
