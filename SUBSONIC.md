# Subsonic apps

Sonara speaks the OpenSubsonic API, so apps made for Subsonic, Airsonic and Navidrome can play your Sonara library:
Symfonium and DSub on Android, Amperfy, play:Sub and Substreamer on iPhone and iPad, Feishin, Supersonic and Sublime
Music on computers, and many more. They see the same library, playlists, favorites and play queue as the website, and
what you play in them counts in your listening history.

**Your account password never goes into an app.** You sign in to Subsonic apps with an app password Sonara makes for
you, or with a Subsonic API key in newer apps. A third-party app never sees your Sonara password, and you can revoke one
app's access without touching the others.

**The same rules as the website.** Apps see only what you may see on the website: content restrictions, hidden explicit
songs and library folder limits apply to every list, search and count. Streams go through the same quality settings,
storage allowances and usage protection as the website.

- [Connecting an app](#connecting-an-app)
- [App passwords and API keys](#app-passwords-and-api-keys)
- [Browsing and searching](#browsing-and-searching)
- [Playing, quality and downloads](#playing-quality-and-downloads)
- [Lyrics](#lyrics)
- [Favorites, ratings and plays](#favorites-ratings-and-plays)
- [App plays in Sonara Insights](#app-plays-in-sonara-insights)
- [Now playing](#now-playing)
- [Playlists](#playlists)
- [The play queue](#the-play-queue)
- [Bookmarks](#bookmarks)
- [What apps can't do](#what-apps-cant-do)
- [For administrators](#for-administrators)
- [When an app can't connect](#when-an-app-cant-connect)
- [For app developers](#for-app-developers)

## Connecting an app

1. On the website, open **Settings → Subsonic apps**. If you don't see it, your account doesn't have the
   `subsonic.use` permission: ask an administrator.
2. Copy the **server address** and your **username** shown at the top of the page. The address is the one you open the
   website at (an administrator's `SONARA_PUBLIC_URL`), without `/rest` at the end.
3. Choose **New app password** (works in every Subsonic app) or **New API key** (only in newer apps that support
   OpenSubsonic API keys; you don't type a username with it). Give it a name, such as the app and the device.
4. Copy the secret Sonara shows. **It's shown only once**: if you lose it, revoke it and make another.
5. In the app, add a server of the Subsonic, OpenSubsonic, Airsonic or Navidrome type, and type the address, your
   username and the app password (or paste the API key).

Apps that offer a "plain password", "legacy authentication" or "send password as hex" option work with app passwords
either way. Older apps such as DSub work too: Sonara leaves out the newer OpenSubsonic fields that confuse them. If
Sonara sits behind a reverse proxy, the proxy must forward `/rest` as well as the website (forwarding everything to
Sonara's port does).

## App passwords and API keys

- **App passwords** look like `xxxx-xxxx-xxxx-xxxx-xxxx-xxxx` (24 letters and digits, dashes between groups). Sonara
  generates them; you can't choose one. They work in every Subsonic app, with your username.
- **Subsonic API keys** start with `sns_`. Only newer OpenSubsonic apps accept them, without a username.
- You can have **at most 20** that aren't revoked. The list shows each one's name, its last four characters, when it
  was made, and when and from which app it was last used.
- **Revoke** one when you stop using an app or lose a device: it stops working at once. Revoked ones can then be
  deleted from the list.
- **Changing your Sonara password doesn't revoke them.** Disabling your account or taking away `subsonic.use` stops all
  of them at once.
- Your account password never works in an app, and neither do Sonara API keys (`snr_…`, from Settings → Developer).
- Sonara keeps app passwords encrypted (older apps prove the password with a salted md5 token, which needs the password
  itself) and keeps only a fingerprint of API keys.
- Demo guests can't make them.

## Browsing and searching

- **Music folders** are Sonara's library folders, numbered in the order they were added. Most apps let you limit
  browsing to one.
- **Artists** lists show album artists, grouped by letter after a leading article ("The", "El", "La", "Los", "Las",
  "Le", "Les"), with accents folded. Guest artists (credited only on songs) appear in search and on their songs.
- **Folder views** follow artists and albums, not folders on disk: an artist's albums, then an album's songs.
- **Album lists** of every type apps ask for: random, newest, highest rated, most played, recently played, by name, by
  artist, starred, by year and by genre. Highest rated, most played, recently played and starred use your own ratings,
  plays and favorites. Lists by genre include sub-genres, as Sonara's genre pages do.
- **Search** uses Sonara's own search (typo-tolerant, best matches first). Apps that keep an offline copy of the
  library page through everything with an empty search.
- **Artist and album information** comes from what Sonara knows: biographies, MusicBrainz ids and artwork. Similar
  artists, similar songs and radio-style mixes come from Sonara's own discovery and fill in as the library is analysed;
  they can be empty on a new server. **Top songs** rank an artist's songs by plays from everyone on this server, then
  your own. Nothing is looked up on Last.fm or other outside services.
- Artist images are signed links that apps can load without signing in. Set `SONARA_PUBLIC_URL` when Sonara is behind
  a proxy, so the links point at the public address.
- **Starting a scan** from an app needs `library.scan`; it scans every enabled library folder for changes, like the
  website's scan button.

Personal lists (most played, recently played, highest rated, starred), starred items and similar songs need the
streaming permission as well as library access, as Sonara's own favorites and statistics do.

## Playing, quality and downloads

- An app that asks for nothing gets **your own streaming quality** from Sonara's playback settings. An app's maximum
  bit rate applies only when the original is above it; lossless files play losslessly in apps (there are no browser
  limits there). An app can also ask for MP3, Opus or AAC, or for the original file.
- **Seeking** in a song an app streams transcoded starts a new stream from that point (Sonara runs FFmpeg from there).
  These streams have their own pool (twice `SONARA_MAX_TRANSCODES`), so they never hold up the website's transcodes;
  when it's full the app is told to try again shortly. Each person has at most two at once (a newer one ends the
  oldest), and one whose app stopped reading for 15 minutes ends.
- Each app (one app password or API key and the app's name) counts as **one device** for storage limits on streams at
  once. Streaming alone never counts a play: the app reports plays separately.
- **Offline downloads** in apps send the original file. They're available when an administrator allows offline
  downloads (Settings → Server settings, `offline_downloads`), and they count as offline downloads for storage allowances.
- Music on a [storage location](STORAGE.md#streaming-modes) that streams **directly from the provider** or **through
  the cloud gateway** reaches apps by a redirect to the provider's link. Android apps refuse a redirect from `http://`
  to `https://`, so serve Sonara over HTTPS, or keep that location **through Sonara**.
- **Cover art** for songs, albums, artists and playlists, at the size the app asks for. Sonara has no profile
  pictures, so apps show their own placeholder.

## Lyrics

Apps that support OpenSubsonic song lyrics show synchronized lyrics, and word-by-word timing in apps that support
version 2. Older apps get the plain text. Apps see only lyrics Sonara has already stored (from files, your edits and
Sonara's own lookups): an app never makes Sonara look lyrics up. The timing correction you set in Sonara applies in
apps too.

## Favorites, ratings and plays

- **Starring** a song, album or artist in an app is the same as liking it on the website, and the other way round.
- **Ratings** are for songs (1 to 5 stars; 0 clears). Sonara doesn't rate albums or artists, so apps that try are told
  so.
- **Plays** reported by an app count by Sonara's rules, like plays on the website: a play counts after 30 seconds (half of a song
  shorter than a minute) unless your administrator [changed that](CONFIGURATION.md#sonara-insights-insights), and shorter
  listens are skips. Apps that report playback as it happens (OpenSubsonic playback reports)
  are measured with the server's own clock; apps that only scrobble at the end record a full play. An app that does
  both counts each play once, and a retried scrobble counts once.
- **Plays an app kept offline** and sends later are recorded with the date the app gives them, however long ago that is,
  and even if some of the songs have since gone. A date before 2000 isn't taken for one: the play then counts as just
  heard.
- The app's name is kept as the play's device. With listening history switched off in your privacy settings, apps
  record nothing.
- **ListenBrainz and Last.fm.** If Sonara [sends your plays there](INSIGHTS.md#scrobbling), plays from apps are left
  out unless you turn on **Include plays from Subsonic apps** (Settings → Integrations → Scrobbling). Many apps send
  plays to these services themselves, and every play would arrive twice.

## App plays in Sonara Insights

Plays from apps count in [Sonara Insights](INSIGHTS.md) like any others. The app's name stands where a device would be, and
you can filter by it. Apps themselves show nothing of Insights.

Apps tell less about a play than Sonara's own players, and Insights doesn't guess the rest:

- **Never known for an app's plays:** what started the music (a playlist, an album, a mix, the search), shuffle and
  repeat, and how often you paused or jumped. Numbers about these rest on your other plays and say how many that were.
  Waiting times, stalls and errors in apps aren't known either.
- **Apps that only scrobble** tell that a song was played, not how much of it. It counts as heard to the end, with the
  song's whole length as listening time, so these apps never have skips.
- **The quality** is known when Sonara sent the song to that app in the twelve hours before. For a song played from the
  app's own storage it usually isn't.

The **Devices** page of Insights (linked from Settings → Devices) shows your apps beside your devices: plays by the name
the app gives itself, and the data sent to it by the app password or API key it signed in with. With an app password of
its own for each device you can tell them apart there.

## Now playing

An app's "now playing" shows what you play in your Subsonic apps and on Sonara's own players, with position and state.
Other people appear only when their public profile shares what they're playing (Settings → Privacy → Public profile), with the
same filters as the public now playing (explicit songs while hidden, hidden artists, private listening sessions) and
without their device or app names.

## Playlists

Playlists in apps follow Sonara's sharing rules:

- Apps list your own playlists, those shared with you and public ones.
- Collaborators can add songs and remove the songs they added; only the owner renames, shares or deletes a playlist.
- Smart playlists, playlists kept in sync with a source and snapshots are read-only in apps.
- The playlist a [Blend](BLEND.md#your-copy-and-sharing) keeps for you (**Keep it in my playlists**) is read-only in apps
  too, and can't be made public. Deleting it from an app sends it to the recycle bin and stops keeping it.
- "Public" in an app means visible to everyone signed in to this Sonara. Making a playlist private from an app keeps it
  shared if you shared it with chosen people.
- Songs you can't see are never shown or changed: an app's changes leave them where they are.
- When an app replaces a playlist's songs (many apps save a whole playlist at once), Sonara keeps the earlier version
  as a revision first: open the playlist's **History** tab on the website to put it back (see [Revision
  history](BACKUPS.md#revision-history)).
- A playlist an app deletes goes to the [recycle bin](BACKUPS.md#the-recycle-bin), where you can restore it.
- Recordings someone moved to the recycle bin disappear from apps until they're restored.

## The play queue

Apps that save the play queue use **Sonara's own remembered queue**, the same one as the website and the desktop app:
start an album in an app on your phone and continue on the website, or the other way round. Shuffle and repeat stay as
Sonara's players set them, and the queue shows which app saved it last. Songs that are gone or that you can't see are
left out of a saved queue, and a queue longer than Sonara's 2,000 songs keeps the 2,000 around the current one.

An open Sonara player doesn't change its queue while it's playing: it picks up the queue an app saved when it starts,
or at its next save. Reload the page to continue right away.

## Bookmarks

Apps that bookmark a position in a song (handy for long mixes and audiobooks) keep one bookmark per song. Bookmarks are
for Subsonic apps only; Sonara's own players don't show them.

## What apps can't do

Sonara answers these clearly instead of failing, so apps hide or grey them out:

- Podcasts, internet radio, share links, chat and videos (empty lists, or "not allowed").
- Jukebox mode: use [Sonara Connect](LISTENING.md) to control playback on another device.
- Creating or changing accounts and passwords from an app: manage accounts on the website.
- Sonic similarity and the OpenSubsonic transcoding extension (apps choose a format and bit rate when they stream).
- [Blends](BLEND.md) themselves. Plays from apps don't say where they started, so they don't count in a Blend's
  statistics or Blend Rewind (they count everywhere else).

## For administrators

**Settings → Server settings → Subsonic apps** (`system.manage`):

- **Allow Subsonic apps** (on by default) turns `/rest` on or off for everyone. Off, every app is told "Subsonic apps
  are turned off on this server."; app passwords and API keys are kept for when it's turned back on.
- **Accept token sign-in** (on by default). Older apps can only sign in with a salted md5 token of the password. It's
  weaker than sending the password over HTTPS, but app passwords are random and can't be reused elsewhere. Off, those
  apps are told token sign-in is turned off and must use an app password sent as is, or an API key.
- With `users.manage`, the same tab lists everyone's app passwords and API keys (never the secrets) with their owner,
  last use, app and address, to revoke or delete.

The `subsonic.use` permission decides who can make app passwords and sign in from apps: the Administrator, Library
manager and User roles have it, the Restricted role doesn't (roles are given in Settings → Users). Failed sign-ins from apps use the website's limits
(`SONARA_LOGIN_RATE_LIMIT_PER_USER`, `SONARA_LOGIN_RATE_LIMIT_PER_IP`, `SONARA_LOGIN_RATE_LIMIT_WINDOW_S`) and are
recorded in the audit log as `subsonic.auth_failed` (never with the secret). Maintenance mode applies to apps as it does
to the website. See [CONFIGURATION.md](CONFIGURATION.md).

## When an app can't connect

| What the app says | What to do |
|---|---|
| Wrong username or password | Use an **app password** from Settings → Subsonic apps, not your Sonara password. Check that it wasn't revoked and that the username is yours. After a whole-server restore from a backup, app passwords and API keys are revoked (unless the administrator kept them): create new ones. |
| This API key isn't valid | The key was revoked or mistyped, or it's a Sonara API key (`snr_…`). Create a Subsonic API key in Settings → Subsonic apps. |
| Token sign-in is turned off on this server | Switch on the app's "plain password" or "legacy authentication" option, use an API key, or ask an administrator to accept token sign-in. |
| Subsonic apps are turned off on this server | An administrator turns them on in Settings → Server settings → Subsonic apps. |
| Your account isn't allowed to use Subsonic apps | Ask an administrator for the `subsonic.use` permission. |
| Too many failed sign-ins | Wait the time it says; another app on your network may be trying an old password. |
| Can't reach the server | Type the address you open the website at, with `https://` and without `/rest`; check that your proxy forwards `/rest`. |

## For app developers

- The API is at `/rest/<method>` and `/rest/<method>.view`, by GET or by POST form (OpenSubsonic `formPost`), in XML
  (default), JSON or JSONP (`f=xml|json|jsonp`, `callback`). It reports protocol version 1.16.1, `type: "sonara"`,
  `openSubsonic: true` and Sonara's version as `serverVersion`.
- Sign-in: `u` + `p` (plain or `enc:` hex), `u` + `t` + `s` (md5 of the app password and the salt; salts of at least
  6 characters), or `apiKey` on its own. Errors use the usual codes (10, 40, 41, 43, 44, 50, 70) with HTTP 200.
- Extensions: `apiKeyAuthentication`, `formPost`, `songLyrics` (1, 2), `transcodeOffset`, `indexBasedQueue`,
  `playbackReport` and `topSongsByArtistId`. `getOpenSubsonicExtensions` needs no sign-in.
- Ids are opaque strings: songs, albums, artists and playlists are Sonara's own UUIDs, and cover art ids carry a
  prefix (`al-`, `ar-`, `tr-`, `pl-`). Ids of things the person can't see answer "not found" like ids that don't exist.
- Any origin may call `/rest` from a browser; it never uses cookies.
- The full list of methods and Sonara's answers is in
  [docs/API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md#subsonic-apps-opensubsonic-api-rest).
