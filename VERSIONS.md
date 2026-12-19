# Versions, covers and originals

Sonara knows the difference between two copies of the same file and two versions of the same song. A cover, a remix,
a nightcore edit or a live recording is its own recording with its own artists and genres, connected to the song (the
composition) it performs and, for edits, to the recording it was made from. Nothing here ever deletes or replaces a
recording because it resembles another.

- [How music is connected](#how-music-is-connected)
- [Version types](#version-types)
- [Credits](#credits)
- [How recordings are linked](#how-recordings-are-linked)
- [Reviewing](#reviewing)
- [Missing originals](#missing-originals)
- [Finding other versions](#finding-other-versions)
- [Duplicates](#duplicates)
- [Listening, Rewind and folders](#listening-rewind-and-folders)
- [Automating it](#automating-it)

## How music is connected

- A **song** (composition) is the musical work. Several recordings can perform it.
- A **recording** is one performance or edit: the original, a cover, a remix, a nightcore edit. Each has its own
  artists, genres, moods, lyrics, statistics and files.
- A **release** is an album, single or compilation. When two copies of one recording on different albums are merged,
  the other album keeps it under "Also on this album".
- **Files** are the audio itself, on this server's disks or on [storage locations](STORAGE.md). Moving files between
  locations keeps every relationship.

## Version types

A recording can have several types at once ("Acoustic Cover" is both acoustic and cover). There are 33 built-in types:
original, cover, nightcore, daycore, sped up, slowed, slowed + reverb, remix, mashup, acoustic, instrumental, karaoke,
live, piano, orchestral, music box, chiptune, lo-fi, extended mix, radio edit, remastered, re-recorded, clean,
explicit, demo, fan edit, translation, medley, unreleased, 8D audio, vocal arrangement, other and unknown.

- Administrators add their own types in Settings → Versions, with keywords (plain words or phrases, never patterns) so
  detection can find them in titles and tags. Modules can add types too ([MODULES.md](MODULES.md#version-types)).
- Types are browsable (the Versions page, `/versions`) and usable in smart playlists ("Version type", "Original is missing", and
  "Song genre" for the composition's genres).
- A version doesn't inherit its original's genres. A confirmed nightcore or other edit of the same performance
  *suggests* its original's genres, and some types suggest genres of their own (orchestral or piano → Classical,
  lo-fi, chiptune); you accept or dismiss each suggestion.

## Credits

Each recording keeps separate credits: original artist, performer, cover artist, remixer, producer, editor, composer,
songwriter, arranger, featured artist and uploader. Each credit says where it came from (the title, the source title,
tags, MusicBrainz, the upload, or a person) and how sure Sonara is.

- **An uploader is never taken for the performer.** A YouTube download whose title and metadata name no artist is
  "Unknown Artist" (it goes to recognition) and its channel gets an uploader credit. Artists' own "- Topic" and VEVO
  channels and yt-dlp's artist field are the exceptions. Existing tracks aren't rewritten.
- A nightcore or slowed edit confirmed as made from another recording keeps that recording's performers; the artist the
  file names becomes the editor.
- Credits you set are locked: detection doesn't change them. "Detect again" uses local evidence and keeps credits that
  came from MusicBrainz.

## How recordings are linked

Detection reads titles, the source title (such as a video title, editable on the track page), the upload's description,
tags, MusicBrainz relationships, ISRCs, Last.fm tags, and the audio analysis. Each link and type keeps its evidence and
confidence, shown on the track's versions ("How these were found") and in the compare view ("What Sonara measured").

- **Text alone never confirms a link.** A title like "Song (X cover)" next to X's "Song" is a suggestion until there's
  independent evidence: a fingerprint match, a tempo or sound comparison, the same ISRC or MusicBrainz recording, or a
  person.
- **Comparing by sound:** for edits that change speed or pitch, Sonara undoes the change on a short window of each file
  (with FFmpeg) and compares the result. This finds a nightcore edit even when its title doesn't say so; the type it
  proposes is a suggestion. It runs in the background within a budget per pass (`audio_matches_per_run`).
- MusicBrainz "remix of", "edit of" and "mash-up of" links connect to recordings in the library; a mashup can have
  several parents.
- **Not included:** audio similarity embeddings (they need a machine-learning model, which Sonara doesn't ship).

## Reviewing

Suggestions wait in the version review queue (`/library/version-review`, people who edit metadata): links and types Sonara isn't sure of, best first, with their evidence.
Confirm or reject one by one or in bulk. A link someone confirmed or rejected is never changed by detection, even after
that person's account is deleted.

## Missing originals

The Missing originals page (`/library/missing-originals`) lists versions whose original isn't in the library: the version, its performer, the
original Sonara found (and its artist), the relationship, the match confidence, where it's available and whether it's
being acquired.

- Actions per row or in bulk: preview, acquire from an authorized source, add to the wishlist, search other sources,
  confirm or reject the relationship, ignore this missing original, always acquire originals of this type.
- Sonara identifies the original from MusicBrainz, the credited original or cover artist (a nightcore of a cover looks
  for the cover), and only then the title. A candidate must fit: its length must suit the kind of version, its year
  can't be after the version's, its artist must match, and ISRCs mustn't contradict it. Title-only matches are capped
  and never acted on automatically. Where known, the earliest, the best-known and the direct source recording are kept
  apart.
- **What happens automatically** follows your settings in Settings → Discovery: per version type, disabled, suggest
  only, ask, add to the wishlist, or acquire. The server's defaults apply until you choose ("Restore defaults" goes back
  to them). A minimum confidence, a daily and a weekly limit (capped by the administrator), the storage quota and your
  excluded version types always apply. Dismissing a candidate hides it for you; ignoring a missing original (people who
  edit metadata) hides it for everyone.
- When an acquired original arrives, it's linked to the version automatically. An original is never put into a
  playlist in place of a version.

## Finding other versions

- **Other Versions** on a track page groups the versions in the library by kind (originals, covers, remixes, speed
  edits, acoustic, live, instrumental, other), with where each can be played from. Compare two, play them or add them
  to a playlist.
- **Find versions on services** searches the music services now for covers, nightcore, remixes and other versions of
  that track (nothing is downloaded).
- **Reverse discovery** (Settings → Discovery) suggests versions of the originals you play most, in the kinds you
  choose, ranked by what you listen to and never in kinds you excluded. It can also request the best ones automatically,
  within your limits; versions acquired that way never start more searches, so one nightcore can't lead to hundreds.
- Your version preferences (prefer originals, prefer a kind, exclude kinds) apply to search, playlist imports, Discover,
  radio and mixes, smart playlists and automatic acquisition. Shuffle keeps versions of one song apart.

## Duplicates

The duplicates page (`/library/duplicates`) says what each group is: identical files, re-encoded copies, quality variants (lossless and lossy,
different bitrates or sample rates) or copies with similar details only. Related groups (different masterings, found
from the loudness analysis; modified versions; other performances) are never merged.

- Merging keeps everything Sonara knows about the merged recording: its version types, credits, links in both
  directions, similarity results, review history and the other album.
- Groups whose recordings someone confirmed as different versions, or as recordings of different songs, are flagged;
  automatic merging and "Keep suggested copies" skip them.
- The Inbox imports a file that sounds like a library track but is another version of it (a remaster, a clean or radio
  edit) instead of quarantining it as a duplicate, and its report says so.

## Listening, Rewind and folders

- [Insights](INSIGHTS.md#tracks-artists-albums-and-genres) and Statistics count each recording and also each song across
  its versions (confirmed links only). Artists are credited for the actual performance: a nightcore edit counts for the
  original performers, not the channel that edited it.
- In Insights → **Tracks**, **Songs in all their versions** adds up the recordings of one song, **Recording versions**
  says which kinds you play, and a track's own page shows how much you played each of the song's other recordings.
- Rewind can show your favorite cover, cover artist, remix, original, version type, the song you played most across
  versions, the song with the most versions you played or liked, and how much of your listening went to versions. Each
  of these can be turned off under Rewind → Your Rewind.
- Lyrics: each version has its own lyrics. A nightcore, sped-up or slowed edit linked to its original can use the
  original's lyrics retimed by the speed difference, applied automatically or offered as a suggestion (Settings →
  Lyrics). Covers never reuse the original's synced lyrics. See [LISTENING.md](LISTENING.md).
- Folder templates have `{original_artist}`, `{original_title}`, `{performing_artist}`, `{version_type}`,
  `{remix_artist}`, `{editor}` and `{composition_id}`, filled from credits and confirmed links, and each version type
  can have its own template (Settings → Server → Library). Files are only moved when you organize; a song in several
  genres or collections is never copied.

## Automating it

Sonara Flow has triggers for an alternative recording imported, an original missing, an original discovered, a new
alternative version discovered, a relationship established and a relationship that needs review; conditions on version
types, whether the original exists, how many versions a song has, the relationship's confidence and whether a related
recording is available; and actions to find the original, find versions on services, request acquisition, link
recordings, assign a version type, send links back for review, add a related recording to a playlist and notify
someone. See [FLOW.md](FLOW.md).
