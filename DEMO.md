# Running a public demo

Demo mode turns a Sonara server into a demo that anyone can try without an account. Visitors press **Try the demo** on the sign-in page and get a temporary guest account of their own. They can explore almost all of Sonara, but they can't bring content in, take audio files out, change what other people see or make the server contact addresses they type.

## Setting it up

1. Install Sonara as usual ([INSTALLATION.md](INSTALLATION.md)) and complete the setup wizard. The administrator you create there is your own account; demo mode never restricts it.
2. Load **only music you may share publicly**, such as Creative Commons or public-domain recordings. Guests can stream everything in the library.
3. Prepare what visitors should find. Playlists you make visible to everyone (sharing: "Everyone") are visible to guests, and [the demo playlist](#the-demo-playlist) can fill the library for you. Set up themes, layouts and modules the way you want them shown.
4. Turn demo mode on and restart:

```env
SONARA_DEMO_MODE=true
# optional
SONARA_DEMO_GUEST_HOURS=3      # how long a guest lasts (1–72)
SONARA_DEMO_MAX_GUESTS=100     # guests at once
SONARA_DEMO_GUESTS_PER_IP=5    # new guests per address per hour
SONARA_DEMO_PLAYLIST=https://… # a playlist to download and show to guests (see below)
```

`true`/`1` and `false`/`0` both work.

## The demo playlist

Give the demo something to play, and show visitors how Sonara brings music in:

```env
SONARA_DEMO_PLAYLIST=https://archive.org/details/<an item or collection of audio>
SONARA_DEMO_PLAYLIST_MAX_TRACKS=50
```

The link can be a YouTube playlist or channel, a Jamendo, Internet Archive or SoundCloud playlist, or an RSS or podcast feed (not Spotify: Sonara can't download from it). Jamendo needs a client ID and SoundCloud playlists need your SoundCloud app, both in Settings → Integrations → API keys ([CONFIGURATION.md](CONFIGURATION.md)); the Internet Archive, YouTube and feeds need nothing more. Within ten minutes of starting, Sonara:
1. subscribes your administrator account to it, with automatic downloads and a daily sync;
2. authorizes downloads from **that playlist only** (you'll see it under Settings → Acquisition);
3. downloads up to `SONARA_DEMO_PLAYLIST_MAX_TRACKS` tracks into your library (acquisition must be on, with a writable library folder);
4. shows the playlist to everyone, named after its source. Guests find it from their banner ("Start with …").

If something stops it (no administrator yet, acquisition turned off, no writable folder, a link Sonara can't follow), administrators see why in a banner, and Sonara tries again every ten minutes. Pick a playlist of music you may share publicly: Creative Commons playlists on Jamendo or the Internet Archive are a good start.

## What guests can do

Each guest can use everything that belongs only to them:
- play and browse the library;
- create playlists, smart playlists and folders;
- like songs, rate them and see their history, Rewind, Time Machine and their own listening in [Insights](INSIGHTS.md);
- use the queue, devices and Sonara Connect;
- try layouts, themes and templates (layouts and smart playlists);
- import playlists from music services and files;
- try recommendations, radio, music videos, lyrics that are already there, and microphone recognition through recognition modules.

## What guests can't do

When a guest tries one of these, Sonara answers that it isn't available in the demo, and the web app labels the control.

| Area | Not available to guests |
|------|-------------------------|
| Uploads | Playlist covers and Time Machine memory images |
| Files | Offline downloads; playlist exports show stream addresses instead of where files are kept |
| Download sources | Finding or requesting music from download sources |
| Addresses | Subscriptions, feeds, YouTube imports and webhooks: anything that would make Sonara contact an address a visitor types |
| Sharing | Sharing playlists with people, playlists visible to everyone, widgets and public profiles; sharing Time Machine pages, or receiving them |
| Blends | Starting, joining or being invited to a [Blend](BLEND.md), and downloading a taste document |
| Insights | Saving filters, dashboards, reports and files, sharing (links and a public page included), connecting a scrobbling account, starting their taste over, deleting their analytics |
| Account | Passwords, email, two-step sign-in, linked accounts (Spotify, TIDAL, ListenBrainz, Last.fm, single sign-on) and API keys |
| Paid services | Paid recognition services (AudD, ACRCloud); recognition modules still work |
| Shared changes | Fetching lyrics, searching for original recordings, creating compilation tracks |
| Administration | All of it (guests have no administration permissions) |

Guests never see other people, and nobody sees guests. Matches a guest confirms in an import aren't remembered for the whole library.

## Cleaning up

A guest and everything it created are deleted when the guest signs out, or after `SONARA_DEMO_GUEST_HOURS` (the scheduler checks every ten minutes). When the guest's time is up, its session ends too. How much data was streamed to guests stays in the server's totals, without saying to whom. When demo mode is turned off, the remaining guests are removed within ten minutes. Public registration is closed while demo mode is on; invitations still work for the people you want to give real accounts.
