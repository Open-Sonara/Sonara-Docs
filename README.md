# Sonara documentation

Guides for [Sonara](https://github.com/Open-Sonara/Sonara), the self-hosted music platform.

## Running Sonara

| Guide | Contents |
|-------|----------|
| [INSTALLATION.md](INSTALLATION.md) | Docker, NAS platforms, reverse proxies, updates |
| [CONFIGURATION.md](CONFIGURATION.md) | Environment variables and server settings (Collections, Watch, Quality, Migration, Vault, Time Machine, Blend, Insights and scrobbling included) |
| [BACKUPS.md](BACKUPS.md) | Backups and recovery (Sonara Vault): what's protected, upgrading from 1.11, destinations, encryption keys, policies, retention, verification and restore tests, the Explorer and selective restores, the recycle bin, revision history, protected operations, recovering a whole server |
| [STORAGE.md](STORAGE.md) | Sonara Storage: local disks, SMB and NFS shares, S3-compatible services (AWS, R2, B2, Wasabi, MinIO, Garage, Google Cloud Storage) and module adapters; credentials, streaming modes, network-aware routing, stored streaming variants, remote libraries, caching, routing, migrations, replication, tiering, background transfers, integrity, Cloud Usage (prices, billing periods, budgets and alerts), allowances and usage protection, the cloud gateway, outages, and backups of replaced audio (backup-only locations, protected copies) |
| [DEMO.md](DEMO.md) | Running a public demo: temporary guest accounts and what they can't do |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common problems and fixes |

## Using Sonara

| Guide | Contents |
|-------|----------|
| [VERSIONS.md](VERSIONS.md) | Versions, covers and originals: version types, credits, how recordings are linked, the review queue, missing originals, finding other versions, duplicates and what merges keep |
| [LISTENING.md](LISTENING.md) | Listening: streaming quality (lossless only, remote connections), playback quality modes, the player's quality label, playing another version, comparing versions, buffering the next track, the streaming cache and offline listening in the browser and the browser's storage limits, refused streams; choosing and previewing a song's lyrics, the sync editor, the equalizer (parametric bands, presets, Equalizer APO import), a song's own EQ, music videos that take over from the song, splitting a downloaded album or mix into tracks (and putting them in a playlist's place), and Rewind |
| [INSIGHTS.md](INSIGHTS.md) | Sonara Insights: your listening in numbers (it took the place of Statistics); what counts as a play, a skip and listening time, what isn't known and why numbers differ from earlier versions; periods, comparing and filters; the overview, heatmaps, sessions, the whole history, rankings of tracks, artists, albums and genres, taste, discovery and recommendations, achievements; what is in the library, how complete and how good it is; devices, data quality; charts with the keyboard and screen readers; dashboards, reports on a schedule, files, playlists from results; cards, sharing on this server, links, the public page and cards on websites, and what others never see; scrobbling to ListenBrainz, Last.fm and your own server; deleting plays and analytics and how long things are kept; for administrators storage, bandwidth, costs, acquisition, automation, the server and limits; what it doesn't do |
| [COLLECTIONS.md](COLLECTIONS.md) | Sonara Collections: kinds of collection, album completeness and editions, the Discography tab, requirements and the seven measures, monitoring artists and releases (and what moved to Watch), exclusion rules and profiles, missing recordings and getting what's missing (acquisition modes, previews, automatic acquisition, priority), listening modes, the matrix, sharing, history, import and export, missing videos, cleanup, Storage replication, Rewind, smart playlists, notifications and digests, and the administrator's settings |
| [WATCH.md](WATCH.md) | Sonara Watch: following and monitoring artists, any release and other targets (labels, songs' new versions, credits, feeds, YouTube channels, discovery searches, module kinds), how checking works (the adaptive schedule, batched detection, budgets, failures, provider status), release dates with their precision and confidence, lifecycles, release day and progressive completion, upcoming releases and the release calendar, reminders, Watch notifications and digests, calendar feeds, monitoring profiles and the official ones, Release Radar, generated playlists, the Discovery Inbox, music videos and channels, external playlists, activity, your data, Rewind and the administrator's settings |
| [QUALITY.md](QUALITY.md) | Sonara Quality: analysis, integrity checks, suspected transcodes and verified lossless, spectrograms, quality profiles (tiers, the official profiles, assignments, your own view), compliance and temporary fallbacks, finding upgrades (claims, verification, masterings, the review queue), monitoring and the search budget, automatic upgrades, replacing files safely, backups of replaced audio (retention, protection, cleanup), rollbacks, playback and streaming variants, Storage optimization, history and exports, comparing versions, Collections, notifications, Rewind and the administrator's settings |
| [MIGRATION.md](MIGRATION.md) | Sonara Migration: bringing playlists, likes, ratings, follows, listening history and whole servers into Sonara from exports, streaming accounts, ListenBrainz and Last.fm, Subsonic and Navidrome, Plex, Jellyfin, Emby, Lidarr, folders, storage buckets and Sonara bundles (and the platforms Sonara can't read); connecting sources, the Migration center and the wizard, plan templates, categories, matching, metadata, automations while importing, previews and approval, jobs, the review queue, imported listening history, accounts and claim invitations, path mappings and what happens to files, synchronization and cutover, rollback, reports, exports and bundles, credentials and the administrator's settings |
| [SUBSONIC.md](SUBSONIC.md) | Subsonic apps: connecting Symfonium, Amperfy, Feishin and other Subsonic and OpenSubsonic apps, app passwords and Subsonic API keys, browsing and search, playing, quality, seeking and downloads, lyrics, favorites, ratings and plays, now playing, playlists, the shared play queue, bookmarks, what apps can't do, the administrator's settings, sign-in problems and notes for app developers |
| [TIME-MACHINE.md](TIME-MACHINE.md) | Sonara Time Machine: looking back at your own listening; turning it on, your settings and the server's; where the history comes from and how complete it is (coverage, gaps, paused history, imported history, plays known only to the day); periods; the Overview, On This Day and the Timeline; soundtracks (strategies, presets, playlists kept up to date, seeds); sessions; forgotten favorites; first known listens and milestones; artists and their journeys; missing recordings; playing recordings from back then; historical playlists, the historical library and Historical Rewind; listening eras, taste evolution and nostalgia suggestions; life chapters and memories; sharing with people on this server and Shared with me; the daily run, notifications and anniversaries; leaving things out; exporting and deleting Time Machine data; API keys; what it doesn't do yet |
| [BLEND.md](BLEND.md) | Sonara Blend: shared playlists made from the music of several people on this server; types, roles and who can do what; turning it on and the server's settings; starting a Blend, inviting by name or link and joining with consent (each switch, anonymity, viewers, declining); My privacy; how the playlist is made (modes, weightings, rules, who can play the tracks, "Why these tracks?", failures), refreshing and why a playlist is out of date; pins, added tracks, exclusions and "more or less like this"; voting and suggestions; discoveries and asking for missing music; collections and the watchlist; your copy and sharing; past playlists, a day's playlist and reconstructions; covers and cover designs; musical compatibility and My taste; statistics, influence and Blend Rewind; challenges; guests (links, what they can and can't do, their privacy); who sees what; leaving, removing and accounts; your export and deleted history; notifications and digests; archiving, deleting and Vault; extensions from modules; Flow; what it doesn't do |
| [FLOW.md](FLOW.md) | Sonara Flow: automating Sonara with workflows (triggers, conditions, actions, storage, bandwidth and costs, collections, quality, watch, migration, vault, time machine, blend, approvals, testing, limits, sharing, templates and module nodes) |

## Building on Sonara

| Guide | Contents |
|-------|----------|
| [DEVELOPERS.md](DEVELOPERS.md) | API keys and scopes, real-time events, Now Playing widgets, collection and collection profile files, quality profile files, quality history exports and stream information, Sonara Watch's routes, calendar feeds (ICS) and data export, Sonara Migration's routes, export files, bundles and migration plan files |
| [MODULES.md](MODULES.md) | Writing modules: the protocol, manifests, hooks, interface blocks, slots, custom components, providers (catalogs for collections and Sonara Watch's monitoring targets included), workflow triggers and actions, storage adapters, migration adapters, Sonara Blend extensions, the registry |
| [THEMES.md](THEMES.md) | Themes: colors, images and every part's look; the contrast rules; themes that need modules; publishing a community theme |
| [SDK.md](SDK.md) | The Python and TypeScript SDKs, the protocol contract, Sonara Blend extensions, and the versioning and deprecation policy |

## References that live with the code

These change in the same commits as the code, so they stay in the Sonara repository:
- [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md): every REST endpoint. The OpenAPI reference is also served by your server at `/api/docs`.
- [DATABASE.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/DATABASE.md): the database schema.
- [module-protocol-v1.json](https://github.com/Open-Sonara/Sonara/blob/main/docs/module-protocol-v1.json): the machine-readable module protocol.
- [PROGRESS.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/PROGRESS.md), [ROADMAP.md](https://github.com/Open-Sonara/Sonara/blob/main/ROADMAP.md) and [CHANGELOG.md](https://github.com/Open-Sonara/Sonara/blob/main/CHANGELOG.md).

## Related repositories

- [Sonara-SDK](https://github.com/Open-Sonara/Sonara-SDK): the Python and TypeScript SDKs.
- [Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules): the official modules.
- [Sonara-Registry](https://github.com/Open-Sonara/Sonara-Registry): the registry of modules, themes and templates.
- [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates): the official workflow and migration plan templates.

## Contributing

Guides track the current `main` of Sonara. When a change in Sonara alters behavior that a guide describes (configuration, the module protocol, installation), send the guide update here in a pull request that links the Sonara change.

The guides are licensed under [CC BY 4.0](LICENSE): reuse and adapt them freely, with credit.
