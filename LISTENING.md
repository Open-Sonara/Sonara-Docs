# Lyrics, sound and videos

How to choose and fix a song's lyrics, shape the sound with the equalizer, and watch a song's music video without
stopping the music. Everything here happens in the web player (and in Sonara Desktop once it has synced the web
player's files).

- [Changing a song's lyrics](#changing-a-songs-lyrics)
- [Syncing lyrics yourself](#syncing-lyrics-yourself)
- [The equalizer](#the-equalizer)
- [A song's own EQ](#a-songs-own-eq)
- [Watching a song's video](#watching-a-songs-video)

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
