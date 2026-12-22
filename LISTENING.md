# Listening

How to choose the quality you stream at, what the player's quality label means, keep music on your device and what the
player does when a stream is refused; then how to choose and fix a song's lyrics, shape the sound with the equalizer,
watch a song's music video without stopping the music, and what the Visualizer hears of it. Everything here happens in
the web player (and in Sonara Desktop once it has synced the web player's files). The last section covers splitting a
downloaded album or mix into its songs.

Listening history brought in from other services (Spotify, Apple Music, YouTube Music, Last.fm, ListenBrainz, Plex and
others) is kept apart from your plays in Sonara: see [Imported listening history](MIGRATION.md#imported-listening-history)
for what it counts toward and Settings → Privacy → **Imported listening history** for choosing. What you listened to, in
numbers, is in [Insights](INSIGHTS.md); to look back at a time, see [Time Machine](TIME-MACHINE.md).

- [Streaming quality](#streaming-quality)
- [Playback quality mode](#playback-quality-mode)
- [The player's quality label](#the-players-quality-label)
- [Playing another version](#playing-another-version)
- [Comparing versions](#comparing-versions)
- [Buffering the next track](#buffering-the-next-track)
- [The streaming cache on this device](#the-streaming-cache-on-this-device)
- [Offline listening](#offline-listening)
- [Browser storage limits](#browser-storage-limits)
- [When a stream is refused](#when-a-stream-is-refused)
- [Changing a song's lyrics](#changing-a-songs-lyrics)
- [Syncing lyrics yourself](#syncing-lyrics-yourself)
- [The equalizer](#the-equalizer)
- [A song's own EQ](#a-songs-own-eq)
- [Watching a song's video](#watching-a-songs-video)
- [The Visualizer](#the-visualizer)
- [Splitting a download into tracks](#splitting-a-download-into-tracks)
- [Your listening in Insights](#your-listening-in-insights)
- [Rewind and Time Machine](#rewind-and-time-machine)

## Streaming quality

Settings → Playback → **Streaming quality** is your default on every device you sign in on; a device can have its own
in Settings → Devices. Changes apply from the next track, and the player's quality badge shows what's streamed. Your
own streaming qualities apply while your [playback quality mode](#playback-quality-mode) is *Custom*, the default.

| Quality | What you get |
|---------|--------------|
| Original | The file as stored, when your browser can play it; otherwise the server transcodes it. |
| Lossless only | Lossless files stay lossless (sent as FLAC when your browser can't play their format). Lossy files play as they are: they're never converted to FLAC. |
| High, Standard, Data saver | Transcoded at the server's high, standard or lowest bitrate. |
| Custom | Your own bitrate, from 64 to 320 kbps, and codec: Opus, AAC, MP3, or the server's choice. The codec is used when your browser can play it; otherwise the server picks one it can. |

The server never labels lossy audio as lossless, and never raises a lossy file's bitrate: a lossy file your browser
can't play is transcoded at no more than its own bitrate. Where your administrator has the server keep ready-made
copies (stored streaming variants), a quality such as Standard can come from one of those instead of a fresh transcode;
the encoding is the same either way.

**On remote connections.** Below your default, **On remote connections** sets another quality for when you listen from
outside your server's local networks (on mobile data, say), or *Use the quality above everywhere*. A device can have
its own remote quality too (Settings → Devices → *On remote connections*). Your administrator decides which networks
count as local and can set a default for remote connections. On a remote connection the first of these that's set
wins: the device's remote quality, your remote quality, the device's quality, the server's remote default, then your
default. See [STORAGE.md](STORAGE.md#network-aware-routing).

## Playback quality mode

Settings → Playback → **Playback quality mode** decides how the server picks the quality of each track for you, on every
device you sign in on. A device's own quality in Settings → Devices still applies to that device.

| Mode | What you get |
|------|--------------|
| Original quality only | Lossless stays lossless on every connection (sent as FLAC when your player can't play the file's format); lossy files play as they are. Never reduced, and never another version of a track. |
| Highest compatible quality | The original file whenever your player can play it; otherwise the best transcode it can play. |
| Balanced | High quality on your local network, Standard on remote connections. |
| Data saver | The lowest bitrate everywhere. |
| Automatic | The original on your local network, Standard on remote connections, and Data saver when your device reports a metered connection (mobile data or Data Saver on). |
| Custom (the default) | The qualities you choose under [Streaming quality](#streaming-quality). |

Quality changes between tracks, never in the middle of one. Adaptive streaming that measures your connection's speed
while a track plays isn't built: modes go by the network the server sees and what your device reports. A stream the
server limits (an allowance running low, see [When a stream is refused](#when-a-stream-is-refused)) can still be lower.

## The player's quality label

The player's quality badge shows what's actually delivered, such as "FLAC 24/96", "MP3 320 kbps" or "Opus 160 kbps ·
transcoded", and says more in words:

- **lossless** or **Hi-Res lossless** (lossless above 16 bits or 48 kHz), or **lossy** / **lossy (transcoded for
  streaming)**. A lossy stream is never called lossless, even when the original file is;
- with [Sonara Quality](QUALITY.md), **source verified lossless** when the file was verified as genuinely lossless, or
  **the source may come from lossy audio** when its analysis found signs of a lossy origin (such a file is never called
  Hi-Res);
- **another version: the preferred one can't be reached right now**, **the previous version's stream while the new
  one's is prepared** (after a quality upgrade), or **another version of this recording**.

## Playing another version

When every copy of a track's preferred file can't be reached (a storage location is offline, say), Sonara can play
another file of the same recording that can be read, and carry on from the same position; the quality label says so.
Turn it off with **Play another version when the preferred one can't be reached** (Settings → Playback, on by default).
Your administrator can turn it off for everyone. It never happens in *Original quality only* mode, and never because a
stream was refused by a quota or an allowance. Backups Sonara Quality keeps of replaced files are never played.

## Comparing versions

With Sonara Quality, a track's **Quality** section has **Compare assets**: its files side by side, with each value
measured, claimed or estimated. Play them while you compare: switching continues at the same moment, **Match loudness**
turns every file down to the quietest one's loudness so the louder one doesn't simply sound better, and **Blind test**
plays two files as X and Y for you to choose before you see which is which. The main player pauses meanwhile. See
[QUALITY.md](QUALITY.md#comparing-versions).

## Buffering the next track

Settings → Playback → Transitions → **Buffer the next track**:

- **Automatically** (the default): the next track is buffered while the current one plays, except on a connection your
  browser reports as cellular or with Data Saver on. Browsers that don't report the connection (Safari, Firefox)
  always buffer it.
- **Always**: on every connection.
- **Never**: each track starts downloading when it begins, so there can be a short gap between tracks.

Gapless playback and crossfades into the next track need it buffered, so they don't happen with Never, or on mobile
data with Automatic. Choose Always to keep them there.

The player buffers at most the playing track and, in its last 30 seconds or so (longer with a long crossfade), the
next one; it never buffers a whole playlist. Skipping, changing the queue, a gapless switch, the end of a crossfade or
a music video taking over stops the download of the track it left, so the browser doesn't keep downloading tracks you
moved on from. Browsers decide how far ahead an audio element buffers, so Sonara has no buffer-size setting. Seeking
uses range requests, and the browser reuses what it has already downloaded. If an administrator's limits turn
prefetching off for you, the next track isn't buffered whatever this setting says.

## The streaming cache on this device

Settings → Playback → **Streaming cache** keeps music you play on this device, so playing it again doesn't download it
again, and it plays when the server can't be reached. Unlike offline listening, Sonara chooses what stays and removes
tracks when the cache is full. It's off by default: turn on **Keep music you play** (turning it off deletes what the
cache holds).

You choose:

- the **Maximum size**, **Remove tracks not played for** (protected tracks stay), and **Keep this much space free**:
  when less of the space the browser allows is left, nothing new is kept and the cache shrinks;
- **When the cache is full, remove first**: least recently played, least often played, or oldest kept (protected
  tracks are removed last);
- **What to keep**: every track you play, or only protected tracks. Protected tracks are your Liked Songs (a switch),
  the playlists you tick, and tracks you keep by hand with **Keep in streaming cache** in a track's menu;
- **Quality**: any quality, or compressed files only, which leaves out lossless files (FLAC, WAV, AIFF) because
  they're large;
- **Only on Wi-Fi** (Ethernet counts as Wi-Fi) and **Not on metered connections** (cellular, or Data Saver on). These
  work only where the browser reports the connection type: Chrome and Edge on Android do, Safari and Firefox don't,
  and the page says which applies.

How it behaves:

- A kept track plays from the device after the server confirms the file hasn't changed. That check downloads nothing;
  a changed file is downloaded again.
- Only music streamed through your Sonara server is kept. Tracks the server sends straight from a storage location
  (direct streaming or the cloud gateway) aren't, because the browser's service worker can't follow a redirect to
  another site for audio.
- It's kept per account, separately from offline downloads. Signing out deletes it and its settings on that device,
  and **Clear streaming cache** deletes it at any time; offline downloads, your library and your playlists aren't
  affected.

## Offline listening

Turn on **Available offline** on an album, a playlist or Liked Songs to keep it on this device. Settings → Playback →
**Offline listening** lists what's saved and how much space it uses, and sets the quality of new downloads (music
already saved keeps its quality). Administrators can turn offline listening off for the server.

Saved tracks play from the device when you're online too, after a quick check that the file hasn't changed, instead
of being downloaded again on every play. A track whose file changed on the server is downloaded again at the next
sync. Offline downloads tell the server what they are, so an administrator's limits can treat them separately from
playback.

## Browser storage limits

Offline downloads and the streaming cache live in the browser's storage for the Sonara site: the audio in Cache
Storage and small records in IndexedDB. Each browser sets its own quota per site; Chrome and Edge, for example, let one
site use a large share of the disk, and other browsers allow less. Settings → Playback shows how much the browser says
Sonara may use. When the space runs out, nothing new is downloaded for offline listening.

By default this storage is "best effort": when the device runs low on space, the browser may delete all of a site's
data at once, starting with the sites used least recently. A site can ask the browser to keep its data
(`navigator.storage.persist()`). Sonara asks when you turn on Available offline, and the streaming cache settings have
an **Ask this browser to keep it** button. The browser decides whether to agree; Settings → Playback says whether it
did.

Safari (macOS, iPhone and iPad) deletes all the data a site's scripts stored (Cache Storage, IndexedDB, local storage
and the service worker) after about seven days of Safari use without a visit to that site. Web apps added to the Home
Screen are exempt. If you keep music offline on an iPhone or iPad, add Sonara to the Home Screen: in a Safari tab,
offline music and the streaming cache can be gone after about a week away.

None of this touches your library on the server. If the browser deletes Sonara's data, tracks stream again the next
time you play them, the streaming cache fills up again as you listen, and you turn on Available offline again for
what you want saved.

## When a stream is refused

Administrators can limit streaming: how much each person may stream, how many devices at once, or whether music
stored in the cloud plays at all for a while (see
[STORAGE.md](STORAGE.md#allowances-and-usage-protection)). When the server refuses a track on purpose, the player
shows why with the server's own explanation, doesn't retry it, and skips to the next track when another one may still
play (music stored on the server itself, say), or stops.

| The player says | What happened |
|-----------------|---------------|
| Streaming allowance used up | Your allowance for the period ran out. The message says when it resets; if administrators were asked, they can grant more. |
| Streaming is paused for your account | An administrator, or an automatic protection, restricted streaming for a while. The message says until when. |
| Cloud playback is suspended | Music stored in the cloud can't play right now. Music on the server and in its cache still does. |
| Too many devices streaming | Your account already streams on as many devices as allowed. Stop playback on another device and try again. |
| Prefetching is off, Offline downloads are off, Music videos are off | An allowance turned these off for the rest of its period. |
| Playback limits can't be checked | The server can't check a strict limit at the moment. Try again shortly. |
| Too many requests | Too many stream requests in a short time. Try again in a minute. |

While an allowance is running low, the server can also lower the streaming quality (the quality badge shows what's
streamed).

## Changing a song's lyrics

People who can edit metadata can choose which lyrics a song uses. Open the lyrics (the side panel or the full view)
and choose **Change lyrics**, or use **Change lyrics…** in a track's menu.

The list shows every lyrics the song could use: what's stored now, the lyrics in the file's tags or `.lrc` file, and
what LRCLIB has (its exact match and the other records it finds for the title and artist). Each one says where it's
from, whether it's synced word by word, by line or plain text, whether its length matches the song (a different length
usually means another recording), and its first lines. Listing them changes nothing.

**Previewing.** Pick lyrics and they follow the song as it plays, marked "Preview". If the song isn't playing, Sonara
asks to play it (your queue carries on after it). Play, pause and seek as usual; clicking a line seeks there. Another
song starting ends the preview.

**Fixing the timing.** Move the lines earlier or later by 10 ms, 0.1 s or 1 s with the buttons, or with `[` and `]`
(Shift for 1 s, Alt for 10 ms); `0` resets. Or tap: the preview shows the next line; press **Tap** (or `T`) the moment
it starts, and the offset is set from the difference (the arrows pick another line to tap).

**Confirming.** **Use these lyrics** says what they replace and keeps them with your timing. Chosen lyrics are kept
over automatic lookups and rescans until you choose **Reset to file**. Lyrics from LRCLIB stay LRCLIB's, so they can't
be shared back to LRCLIB (and can still be reported there); if you retime them yourself in the sync editor, they become
your own edit and can be shared. **Sync it yourself** opens the sync editor with the lyrics' text and timings; saving
there makes them the song's lyrics in one step. Plain lyrics can be kept as plain text or synced in the editor.

## Syncing lyrics yourself

The sync editor times lyrics while the song plays: press (or hold) a key of your choice for each line or word.

- While you hold the key (or the big button), the word fills up and the timeline under the lines draws it at the
  playhead, so you can see the hold registering. The timeline shows the song's waveform around the playhead (a time
  ruler for songs that haven't been analyzed yet) and the words already marked; when tapping or syncing by line it
  shows where each starts.
- To fix a mark, select it on the timeline or in the list (or a line's time), then move it, its start or its end by
  10 or 100 ms, drag its edges, or use the arrow keys on it and on its edges (Shift for 100 ms). Marks never pass their
  neighbours, and a boundary two tapped words share moves for both.
- **Play this line** replays it from a second before and stops after it. Pause and drag the timeline to look around,
  click it to seek, and zoom with the magnifier buttons; **Follow the song** brings it back to the playhead.
- Undo (Backspace) covers every mark and every fix.

## The equalizer

Settings → Playback → Equalizer, or **Open the equalizer** in the player's sound menu. The equalizer runs in your
browser and starts once you press play in that tab.

- **Graphic** shows ten sliders from 32 Hz to 16 kHz. **Parametric** gives up to 16 bands of your own: peak, low
  shelf, high shelf, low pass, high pass or notch, each with a frequency, a gain (peaks and shelves) and a Q (shelves
  have a fixed slope in browsers). Drag a band on the curve, scroll over it to change its Q, use the arrow keys and
  Page Up/Page Down on a focused band, or type exact values.
- **EQ preamp** lowers or raises the level after the equalizer. When boosts could clip, the editor says by how much and
  offers to lower the preamp. **Auto gain** does it for you: it lowers the level by the curve's highest point, also for
  songs' own EQs.
- The **Equalizer** switch turns every EQ off (songs' own too), so you can compare.
- **Presets**: pick a built-in one or save your own (**Save as preset…**). The ⋯ menu imports a curve, downloads it as
  a file, copies it as Equalizer APO text, and renames or deletes the selected preset.
- **Importing from Equalizer APO or AutoEq**: paste the "Parametric" text (for example AutoEq's `ParametricEQ.txt`) or
  choose the file. Sonara reads `Preamp:` and `Filter` lines with PK, LSC, HSC, LP/LPQ, HP/HPQ and NO filters (Q or
  `BW Oct`, Hz or kHz). Lines it can't read (other commands, band-pass and all-pass filters, fixed-slope shelves,
  values out of range, more than 16 filters) are listed with the reason, and the rest is imported.

## A song's own EQ

A song can have its own EQ that plays whenever that song is heard, on every device you use: **on top of the default
EQ** (your default plays, then the song's) or **instead of the default EQ**. Give the playing song one from the sound
menu, or any song from its menu (**Equalizer for this song…**). You can change the choice later, and **Use the default
for this song** removes it. Settings → Playback → **Songs with their own EQ** lists them.

With crossfade on, each song keeps its own EQ while they overlap. If Sonara can't be reached, songs play with your
default EQ.

## Watching a song's video

When the song that's playing has a music video, press the video button in the player. The song keeps playing while
the video loads. The video starts silently at the same moment (or from the beginning when it's a different version,
such as a live one), and once it plays in time with the song, the sound crossfades from the song to the video. There's
no pause: the player keeps showing the song as playing, its time follows the video, and the player's play, pause, seek
and next buttons control the video.

Press **Back to audio** (or Esc) and the song comes back at the video's moment the same way; a different version goes
back to where the song was when the video started, and Next goes on with the queue instead. When the video ends, the
queue goes on, with a crossfade if you crossfade songs.

Your volume, mute, equalizer (the song's own EQ included), normalization and output device apply to the video's sound
too, so the level stays the same. Watching a video of the same recording counts as listening to the song.

- Videos stored in Sonara (your videos folder, uploads, downloaded copies) line up within a few hundredths of a second.
- YouTube videos line up as closely as YouTube allows (about a tenth of a second), and the output device setting
  doesn't apply to them.
- Vimeo and Dailymotion videos, and the video of a song that isn't the one playing, still pause the song while they
  play.
- If the video can't load or stalls before it takes over, the song simply carries on. If your browser doesn't allow
  sound yet (you haven't clicked anything on the page), the video plays silently beside the song until you unmute it.
- A video stored in a bucket that streams directly needs the bucket's CORS set (Settings → Storage → the location →
  Streaming → Bucket CORS); otherwise it plays through Sonara.

## The Visualizer

[Sonara Visualizer](VISUALIZER.md) (since 1.16.0) shows moving pictures that follow the music: press **Visualizer** in
the player, or V. What it means for listening:

- It never changes the sound. When a device can't keep up, the picture gets simpler and the music plays on.
- It hears the music after normalization, the equalizer (a song's own EQ included) and fades, and before the volume.
- On an iPhone or iPad it reacts live only with **Equalizer, crossfades and volume normalization** on (Settings →
  Playback → **On this iPhone or iPad**), which stops the music when the browser leaves the screen. Otherwise it
  follows the song's stored analysis, made by the server.
- Lyrics can show over the picture, word by word where a song has word timings (Visualizer → Settings → **Lyrics
  over the picture**; L switches them off for a picture).
- The **Cinema** preset shows the song's video in the picture while it plays from a file. YouTube, Vimeo and Dailymotion
  videos play in their own player beside the picture, whose sound can't be read: the picture follows the song's stored
  analysis meanwhile, when there is one. A rule can show a song's video whenever it has one.
- **Picture and sound** (Visualizer → Settings → This device) moves the picture to meet the sound from Bluetooth
  speakers.

## Downloading a video into a playlist

To put one video into one playlist without subscribing to anything, open the playlist and choose **Add from link**
(next to Share, and on an empty playlist). Paste a YouTube or YouTube Music video link: the playlist is already chosen,
and the song joins it once the download is in your library. The button is on your own playlists (not smart or synced
ones) when you may request downloads. It's the same dialog as Downloads → **Add a download**, so the video's source
has to be authorized unless you're an administrator, and a whole YouTube playlist goes through Imports instead. If
the video is a whole album or mix, split it as the next section describes.

## Splitting a download into tracks

When a video you download is a whole album or a DJ mix, Sonara can cut it into its songs. In Downloads → **Add a
download** (or a playlist's **Add from link**), switch on **It's a whole album or mix: split it into tracks**. Two
more switches appear:

- **The tracks take its place in the playlist** (on by default, shown when you picked a playlist under *Add to
  playlist*): the songs go into that playlist in order, where the recording would be, and no extra playlist is made.
  Off: the playlist keeps the whole recording and the songs get a playlist of their own.
- **Every song is by the same artist**: for an album by one artist, songs whose chapter names no artist get the
  album's artist. Leave it off for a mix; songs whose artist isn't named are identified later.

Once the download is in your library, Sonara reads its chapters: the video's chapters, chapters in the file, a CUE
sheet next to it, or timestamps in the video's description.

- **Clear chapters become tracks right away.** Chapters are clear when the video or the file itself gives them (or a
  CUE sheet does), there are at least two, they have real titles rather than only numbers ("Track 3"), no boundary had
  to be worked out, nothing looks wrong, and together they cover at least 90 % of the recording. The tracks are made
  the way Settings → Compilations says by default: *virtual* tracks that play their part of the original, or separate
  files. You get virtual tracks when you can't manage the library or the server has no FFmpeg. The original recording
  is kept.
- **Anything else waits for you.** Timestamps from a description (they may be start times or track lengths), numbered
  chapters, gaps or no chapters at all are never cut on a guess. Nothing is cut, and you get a notification, **Review
  the tracks to split**, that opens the import: check the chapters, fix them or paste a tracklist, then make the
  tracks.
- **Split before?** When the same recording was already split into tracks, those tracks are used again (and put in the
  playlist) instead of a second set.

The downloads list shows how far each split got (reading its chapters, making the tracks, waiting for review, done, or
why it stays one track), with a link to the import.

**Who can use it.** You need permission to import compilations (`imports.create`) and the compilation importer must be
on (Settings → Compilations); to add a download at all you need permission to request downloads. Only audio downloads
can be split, and not in the demo. Otherwise the download stays one track and says why.

### Putting the tracks in a playlist's place

When you split a track that is already in playlists (**Split into tracks…** in a track's menu, or reviewing a split
download), the process dialog lists those playlists under **Put the tracks in its place**. In the playlists you tick,
the tracks replace the recording in order, where it was.

- If the recording is in a playlist several times, the tracks go where it first is, and every entry of the recording
  goes. A track the playlist already has isn't added twice.
- The playlists change only once every chapter is made. A cancelled, failed or partly failed split leaves them as they
  were. The import's report says in which playlists the tracks took the recording's place.
- Some playlists are listed but can't be ticked, and are never changed: smart playlists (their rules choose the
  tracks), playlists kept in sync with a source, and shared playlists where you may only remove the tracks you added
  yourself. Other people's playlists you can only look at aren't listed at all.
- Whether the recording itself stays in your library is the import's own choice for the original.

When you later turn virtual tracks into files, a playlist that already holds the file a part became keeps one entry
for it, not two.

### Which playlists a download can go into

A download goes only into one of your own playlists that you add tracks to yourself: a custom or an imported
playlist. Smart playlists and playlists kept in sync with a source choose their own tracks, so **Add a download**
doesn't offer them, and neither does a weekly copy of [Release Radar](WATCH.md#release-radar), which keeps that week
as it was.

## Your listening in Insights

Since 1.15.0, [Insights](INSIGHTS.md) is where Statistics was: what you played, how and when, your sessions and your
whole history, your taste and what was new to you, with dashboards, reports and files you make yourself. Old links to
the Statistics page lead there. Who prefers the old page turns off **Use Insights** (Insights → Settings). Only you see
your numbers, unless you share some.

- **What counts as a play**: 30 seconds, or half of a shorter track, unless your administrator chose otherwise. See
  [What is counted](INSIGHTS.md#what-is-counted).
- **Sending plays to Last.fm or ListenBrainz**: Settings → Integrations → **Scrobbling**. See
  [Scrobbling](INSIGHTS.md#scrobbling).
- **Deleting plays**: one in Insights' history, or a choice of days, music and devices in Settings → Privacy. See
  [Deleting plays](INSIGHTS.md#deleting-plays).

## Rewind and Time Machine

Rewind covers a year, a quarter, a month, a week, all time, or dates you choose. Under **About** it can also be about
**One artist** or **One genre** instead of all your listening (since 1.15.0); such a Rewind has no playlists and no
quiz. It counts as Insights does. A Rewind saved before 1.15.0 keeps its numbers and says so, with a button to **Count it
again**. When you delete listening that a saved Rewind was counted from, it's made again without it.

[Sonara Time Machine](TIME-MACHINE.md) makes the same report for seasons, decades, years ago, listening eras and life
chapters too, and says how much of the period Sonara knows. Rewind's pages link to it with **Rewind any period in Time
Machine**. See [Historical Rewind](TIME-MACHINE.md#historical-rewind).

While Time Machine is on for you, Rewind's own reports also have a **Milestones** card: the milestones of your
listening history inside the period (your first known play, your 100th or 1,000th play, your busiest day, your longest
session and the like), with first known listens of artists and genres counted rather than listed. It appears once
Time Machine has found your milestones, and it's based only on the listening history Sonara knows about.

## Listening with others: Blends

[Sonara Blend](BLEND.md) makes a shared playlist from the music of several people on this server. Blends you're in
are in Your Library like playlists ("Blend · 4 participants"), with play and shuffle once there's a playlist, and
search lists them under **Blends**. **Create Blend** is in Your Library's + menu and **New Blend** beside **New
playlist**. Each person plays a Blend on their own player; there is no listening in sync.

A play counts for a Blend's statistics and Blend Rewind only when it was started from the Blend or from the copy it
keeps in your playlists, and only while you share your listening history and statistics with that Blend. Your own
Insights, Rewind and Time Machine count every play as usual. Plays from a
[private listening session](BLEND.md#who-sees-what) are left out of Blends unless you allow them, and a challenge's
clips pause your music, give it back afterwards and never count as a play.
