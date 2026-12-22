# Backups and recovery (Sonara Vault)

Sonara Vault backs up your Sonara server and brings it back. It keeps **recovery points** of the database, the
configuration, the secret key and artwork, and when you choose, your audio files, music videos, kept originals and
extensions. Points are stored on this server and on [storage locations](STORAGE.md), encrypted with keys you keep a
copy of, checked, test-restored and kept for as long as your policies say. Vault also keeps a recycle bin, the history
of what people configure, and a recovery point before Sonara deletes or rewrites something that matters.

**Every server starts with one policy.** *Essential Protection* backs up the database, the configuration, the secret
key and artwork every night to this server's backup folder (on a server updated from 1.11, it follows your old backup
settings). It doesn't copy your music, and a copy on this server doesn't survive losing this server. To protect more,
add a destination off this server and a policy that includes audio.

**Nothing at a destination is deleted behind your back.** Retention removes only the points your policies let go,
garbage collection waits a day before it deletes what no point needs, and forgetting a destination leaves everything
that's stored there.

**An encrypted backup is only as safe as your copy of its key.** If this server is lost, the recovery kit, the
recovery passphrase or an offline key is the only way to read encrypted backups. If every copy is lost too, nobody can
read them: not you, not Sonara, not its developers, not your storage provider. There is no back door.

**Restores show what they'll do first.** A selective restore starts with a preview and can be undone; a whole-server
restore asks you to type `RESTORE` and then keeps the server in recovery mode until an administrator approves.

- [What Vault protects](#what-vault-protects)
- [Upgrading from Sonara 1.11](#upgrading-from-sonara-111)
- [Who can do what](#who-can-do-what)
- [The Vault center](#the-vault-center)
- [Destinations](#destinations)
- [Encryption keys](#encryption-keys)
- [Policies](#policies)
- [Official profiles](#official-profiles)
- [Schedules](#schedules)
- [Retention and garbage collection](#retention-and-garbage-collection)
- [Budgets and costs](#budgets-and-costs)
- [The 3-2-1 assessment](#the-3-2-1-assessment)
- [Recovery objectives](#recovery-objectives)
- [Backing up now](#backing-up-now)
- [Recovery points](#recovery-points)
- [Verification](#verification)
- [Restore tests](#restore-tests)
- [The Explorer](#the-explorer)
- [Restoring part of a backup](#restoring-part-of-a-backup)
- [The recycle bin](#the-recycle-bin)
- [Deletion records and your data in backups](#deletion-records-and-your-data-in-backups)
- [Revision history](#revision-history)
- [Protected operations](#protected-operations)
- [Recovering a whole server](#recovering-a-whole-server)
- [Recovery mode](#recovery-mode)
- [Restoring only the database](#restoring-only-the-database)
- [Notifications](#notifications)
- [Reports](#reports)
- [Automating it](#automating-it)
- [What Vault doesn't do yet](#what-vault-doesnt-do-yet)

## What Vault protects

A policy chooses what goes into its points:

| Category | What it holds |
|----------|---------------|
| Database | Everything in PostgreSQL in one consistent snapshot: the catalog, playlists and folders, favorites and ratings, listening history, Rewind, Time Machine (memories, life chapters, eras, soundtracks, shares), Blends (without their jobs and taste profiles), [Sonara Insights](INSIGHTS.md) (dashboards, reports and their results, achievements, cards, measurements of the library and the server), [Sonara Visualizer](VISUALIZER.md) (presets, collections, rules, timelines, overlays, lights, Blends' looks, settings and counts of use), accounts and preferences, collections, Quality, Watch, Migration, Flow workflows, storage and module configuration, lyrics, relationships and settings. Sonara keeps running while it's read. |
| Configuration | Settings, profiles, storage rules and locations, module configurations, workflows, themes and Vault policies, as a file that can be read without the database. Credentials and secrets are left out. Always comes with the database. |
| Secret key | The instance secret that decrypts stored credentials (storage access keys, webhooks, integrations, two-factor secrets). Off unless a policy includes it. |
| Artwork | Original cover and artist images. Thumbnails are made again. |
| Audio | The audio files in the library folders you choose, alternate masterings and kept versions included. Read-only folders are read, never written. |
| Replaced originals | Originals [Sonara Quality](QUALITY.md) replaced that are still on disk and not covered by a verified Quality backup. |
| Music videos | Music video files and uploads. |
| Kept originals | The inbox quarantine, the duplicates backup folder, the compilations archive, and the images people attach to [Time Machine](TIME-MACHINE.md#memories) memories and life chapters (`<data dir>/timemachine/images`), and the pictures in [Visualizer](VISUALIZER.md) presets (`<data dir>/visualizer/images`). |
| Extensions | Installed module and theme files. |

**Never backed up**, because Sonara makes them again: transcodes, thumbnails, the storage cache, staging folders,
spectrograms, the Visualizer's stored analysis, the video cache, generated variants, exports (files made from Insights
too), what modules last answered for Insights, migration temporary files, downloads in progress and Redis (presence,
rate limits and the job queue). Plays waiting to be sent to ListenBrainz or Last.fm are left out too: they have been
sent since, and would be sent twice. Sign-in sessions are left out of the database on purpose: after a restore
everyone signs in again.

**The secret key** is left out when:

- it comes from `SONARA_SECRET_KEY`. The environment variable is never part of a backup: keep that value safe
  yourself.
- the destination is off this server and not encrypted, unless Storage allows it (`remote_backups_include_secret_key`
  in [STORAGE.md](STORAGE.md#settings-and-environment)).

A point's page says which categories it holds and why something is missing (for example "the secret key comes from
the environment, so it isn't backed up").

**Keep these yourself:** font files you put in `<data dir>/fonts` for [pictures and PDF
files](CONFIGURATION.md#fonts-for-pictures-and-pdf-files) aren't in any category. Put them back by hand on a new server;
without them, names in those scripts are drawn as `[…]` in pictures and PDF files.

**Kinds of recovery points:**

| Kind | What it is |
|------|------------|
| Full backup | Everything the policy includes. |
| Incremental backup | What changed since the previous point. Restoring it reads the points it builds on. |
| Differential backup | What changed since the last full backup. |
| Database and configuration | No media. |
| Media only | No database. |
| Configuration only | The configuration file alone. |
| Before an operation | Made before a protected operation (see [Protected operations](#protected-operations)). |
| Before an update | Made before Sonara updates its database (see [the pre-upgrade backup](#the-pre-upgrade-backup)). |
| Earlier database backup | A backup made by Sonara 1.11 or earlier. |

Identical content is stored once per destination: a file that's in ten points, or in two libraries, takes the space
of one. Audio is stored as it is; it's already compressed.

**Treat backups like passwords.** Every point with the database holds password hashes and listening history, and a
point with the secret key can decrypt the stored credentials. Encrypt destinations that are off this server.

## Upgrading from Sonara 1.11

Sonara 1.12.0 replaces the backups of 1.11 with Vault. Here's what the update does, and what to do afterwards.

### The pre-upgrade backup

Before Sonara updates its database, it writes a recovery point of the database and configuration to this server's
backup folder (the kind *Before an update*). This happens on every update that changes the database, including the
one from 1.11, when the `api` container starts (`sonara api`) or when you run `sonara migrate`.

- It's kept for 30 days (the Vault setting `operation_points_days`).
- It doesn't hold the secret key or artwork.
- A fresh installation has nothing to back up and gets none.

**If the backup fails, Sonara doesn't start.** The log says "Sonara didn't start: …" with the reason, and how to go
on: fix the backup folder (`SONARA_BACKUP_DIR`: free space, permissions, the mount), or set
`SONARA_VAULT_PREUPGRADE_BACKUP=off` to update without this backup. With `off`, Sonara logs a warning and updates
anyway. See [CONFIGURATION.md](CONFIGURATION.md#environment-variables).

### Essential Protection from your old settings

The first time Vault starts and finds no policy, it creates **Essential Protection** from the `backups` settings of
1.11 (on a fresh installation, from their defaults):

| 1.11 setting | Becomes |
|--------------|---------|
| Scheduled backups on or off | The policy is on or off |
| Daily or weekly | Every day, or every Sunday, at 03:00 in Vault's time zone (UTC unless you change it), with a random delay of up to 15 minutes; missed runs are caught up |
| Keep (7 by default) | Keep the newest 7 daily (or weekly) points |
| Include the secret key, include artwork | Database and configuration, plus the secret key and artwork when they were on |
| A `backups` routing rule in Storage | A destination on that location ("*location* (backups)", prefix `sonara-vault`, not encrypted) instead of this server's folder; with *keep a local copy* on, this server's folder too |

This happens once. Changing the `backups` settings afterwards changes nothing, and deleting every policy doesn't bring
Essential Protection back. In Vault → Policies, the official Essential Protection profile lists it as in use.

Like the official profile, the converted policy checks every stored object weekly, runs a database restore test every
month, and expects its newest point to be at most 2 days old (8 days for weekly backups). Open it to change any of
this (see [Policies](#policies)).

### Your earlier backups

Backup files 1.11 made stay in the backup folder and appear in Vault as recovery points of the kind *Earlier database
backup*. You can download them and restore them (see [Restoring only the database](#restoring-only-the-database)).
Retention never removes them: delete them on their point page when you no longer need them (administrators with
`system.manage`). A backup that was queued or running during the update is marked failed ("Interrupted by the update
to Sonara Vault.").

Sonara 1.11 can't read recovery points. To go back to 1.11, restore one of these 1.11 backup files with 1.11's own
`sonara restore`.

### What moved

- **Settings → Backups** opens Sonara Vault.
- **Settings → Maintenance** has no backup section, and the background settings have no maintenance hour. Backups run
  on their policy's schedule (Vault → Scheduled backups).
- The setup summary shows Essential Protection.
- `docker compose exec api sonara backup` now writes a recovery point (see [Backing up now](#backing-up-now)).
- The hook event `backup.completed` still fires for points that hold the database.

### After the update

1. Open Vault → Policies and check Essential Protection: its schedule, what it keeps and where.
2. Add a destination off this server (see [Destinations](#destinations)). For a destination you don't control the
   disks of, create an encryption key and download its recovery kit first (see [Encryption keys](#encryption-keys)).
3. Add scheduled verification and restore tests, and a recovery point objective, to your policies.
4. Run a restore test (see [Restore tests](#restore-tests)) so you know a restore works and how long it takes.

## Who can do what

Vault has three permissions.

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `vault.use` | Standard users, library managers, administrators | Your own recycle bin, revision history and restores (your playlists, folders, collections and workflows); the Explorer for your own things, starting from what changed between two dates; the jobs you started; your protected operations; your Vault notifications |
| `vault.restore` | Library managers, administrators | Also: listing and browsing recovery points; restoring recordings, albums, artists, audio files, quality and collection profiles and library-wide collections; everyone's protected operations, and rolling them back |
| `vault.manage` | Administrators | Everything: policies, destinations, keys, recovery points, retention, verification, restore tests, protection rules, reports, settings, everyone's jobs and data, recovery mode |

Restricted users and demo guests don't have `vault.use`. **API keys never reach Vault**, whatever their scopes, and
neither do modules: Vault is only for people who are signed in.

What you can see and restore from an old point follows your permissions **today**: a point shows only what you may see
now, and data of people who were deleted after the point never shows and never comes back.

## The Vault center

Open it from the user menu → **Vault**, the sidebar's **Vault**, or Settings → Backups. The list on the left (chips on
a phone) shows only the sections you may open.

| Section | Who sees it | What it's for |
|---------|-------------|---------------|
| **Backups** | | |
| Overview | `vault.manage` | The last good backup, the last verified point, the last restore test and the next scheduled backup; open alerts; how well each kind of data is protected; the 3-2-1 card; recovery objectives; jobs in progress; **Back up now** |
| Recovery points | `vault.restore` | Every point with its status and verification; a point's page |
| Policies | `vault.manage` | What is backed up, where, when and for how long |
| Destinations | `vault.manage` | Where points are stored |
| Scheduled backups | `vault.manage` | The next runs of each policy, and skipped or overdue runs with their reasons |
| Active jobs | `vault.use` | Backups, verifications, restores and the rest, with progress and why a job waits; pause, resume, cancel. Yours, or everyone's for administrators |
| **Recovery** | | |
| Explorer | `vault.use` | What a point holds, and what changed between two points or two dates |
| Recycle bin | `vault.use` | Deleted things you can still bring back |
| Revision history | `vault.use` | Earlier versions of playlists, workflows, profiles and settings |
| Restore center | `vault.use` | Your restores, their previews and results |
| Restore tests | `vault.manage` | Test restores into a temporary database |
| Recovery mode | `vault.manage` | The checklist after a whole-server restore |
| **Health and reports** | | |
| Protection health | `vault.manage` | Recovery objectives, overdue verifications and restore tests, damaged objects, unprotected data, keys without a recovery copy, PostgreSQL WAL archiving |
| Protected operations | `vault.use` | Operations Sonara protected before it deleted or rewrote something |
| Storage usage | `vault.manage` | Space used per destination and policy, deduplication, budgets and estimated costs |
| Reports | `vault.manage` | Backup, protection, restore test and usage reports |
| **Settings** | `vault.use` | Your notifications; for administrators also encryption keys, protection for risky operations and the server settings |

**Protection per kind of data** (on the Overview and Protection health): *Complete*, *Partial*, *Not included* (left
out on purpose), *Not in this backup* (no enabled policy includes it), *Nothing to back up*, or *Not protected*
(a policy includes it but no usable point holds it). Categories you have to opt into, such as the secret key, are
marked.

## Destinations

A destination is where a policy stores its points.

- **This server's backup folder** (the built-in destination) is always there: `<SONARA_BACKUP_DIR>/vault/repo`, which
  is `/data/backups/vault/repo` with the provided Compose file. It can't be removed. It protects against mistakes, not
  against losing the disk or the server.
- **A destination on a storage location**: any location you added in [Sonara Storage](STORAGE.md) (an S3-compatible
  bucket, a local folder, an SMB or NFS share), with a prefix inside it (`sonara-vault` by default).

**Adding one** (Vault → Destinations, `vault.manage`): choose the location, a name and a prefix, whether to encrypt it
and with which key, and optionally its role, failure domain, a quota and immutable days.

- The location must be enabled, read-write and not a library location.
- The prefix can't be or overlap a folder where Sonara keeps media, backups or archives. The top-level prefixes
  `backups`, `audio-backups` and `archived` are reserved.
- A prefix that already holds a Sonara Vault repository is **adopted**: its points are registered again. Its
  encryption must match, and no other destination may use it.
- Once a location holds a destination, Storage won't delete it, change its bucket, prefix or folder, or turn it into a
  library.

**Test connection** writes, reads back and deletes a small probe, and writes the repository header if it's missing.
The steps are *connect*, *write*, *read*, *delete* and *repository*; the first that fails says why. Transfer windows
and pauses don't apply to the test.

**Encryption** is `none` or `age` (see [Encryption keys](#encryption-keys)). It can be switched on or off only while
nothing is stored at the destination; another key can be chosen at any time (new objects use it). An encrypted
destination off this server needs a key with a recovery copy.

**Quota**: the most a destination may hold. A backup that would go over it skips what doesn't fit (see [Budgets and
costs](#budgets-and-costs)).

**Forget** removes a destination from Sonara and **never deletes anything at the destination**. It's refused for the
built-in destination, while a policy or a Vault job uses it, and while Quality backups or Migration undo data are
stored only there. When points still have copies there, Sonara asks you to confirm and then forgets its records of
them; the points keep their other copies. Adding the same location and prefix again adopts what's there.

### Roles and failure domains

Sonara works out a destination's **role**:

| Role | When | What it protects against |
|------|------|--------------------------|
| Local rollback | The built-in destination, a folder on the same disk as a library or the backup folder, an S3 endpoint on this machine | Mistakes: a deleted playlist, a bad update. Not a dead disk or a lost server |
| Independent | A public cloud provider (AWS, Cloudflare R2, Backblaze B2, Wasabi, Google Cloud Storage), or a destination you declare independent | Losing this server |
| Unknown | Self-hosted S3, SMB and NFS shares, other disks Sonara can't place | Declare what it is |

You can declare a role. When a fact Sonara sees contradicts it (an "independent" folder on the server's own disk),
Sonara overrules it and says so.

The optional **failure domain** describes what the destination shares with others: hardware group, site, provider
account, region, offline (for rotated or disconnected media) and notes. The [3-2-1 assessment](#the-3-2-1-assessment)
reads it.

### What "immutable" means

Sonara labels each destination with what actually keeps its backups from being deleted, as the provider reports it:

| Label | What it means |
|-------|---------------|
| Provider-enforced (WORM) | S3 Object Lock in compliance mode on what Sonara writes. The provider refuses to delete the objects before their retention ends, whoever asks. |
| Provider-enforced, removable by an administrator | Object Lock in governance mode. Ordinary deletes are refused, but the account owner or a credential allowed to bypass governance retention can remove them. |
| Application-level only | Versioning without Object Lock, or Object Lock without a retention period, or Sonara's own holds (pinned points). Sonara won't delete them, but anyone with the account's credentials can. |
| None | Nothing at the provider keeps deleted backups: local disks, shares, Garage, MEGA S4. |
| Unknown | The provider didn't say. Cloudflare R2's bucket locks are set in Cloudflare and can't be read through the S3 API, so an R2 destination is always unknown. |

- **Versioning isn't immutability.** Old versions can be deleted by anyone with the credentials.
- **Object Lock is set up at the provider**, usually when the bucket is created. Sonara detects it; it doesn't turn
  it on.
- **Immutable days** set a retention on every new object Sonara writes (the bucket's default mode, else governance).
  It needs a bucket with Object Lock, otherwise Sonara refuses it.
- Cloudflare R2, Garage and MEGA S4 don't offer Object Lock retention through the S3 API.
- Points under a provider lock wait for it to pass before retention can remove them.

Sonara doesn't claim that any of this makes backups safe from ransomware. It tells you what the provider enforces.

## Encryption keys

Vault encrypts with [age](https://age-encryption.org) X25519 keys. Each key is stored in Sonara's database, encrypted
with the instance secret. If you lose this server, you need **a recovery copy** of the key to read what it encrypted.

**Without a recovery copy, encrypted backups are lost with the server.** If the server is gone and you have no
recovery kit, passphrase or offline key for a key, the backups it encrypted can't be read by anyone: not Sonara, not
its developers, not your storage provider. There's no reset and no back door, because a back door would also let
anyone who copied your bucket read your library and your users' data.

### Creating a key and its recovery copies

In Vault → Settings → Encryption keys (`vault.manage`):

1. **Create a key.** It starts without a recovery copy, and the alert "key has no recovery path" stays open until it
   has one. A key without a recovery copy can't encrypt a destination off this server.
2. **Download the recovery kit.** You type your password again (people without a password confirm). The kit is a text
   file, `sonara-vault-recovery-kit-vk_….txt`, made on that request and never stored. Every download is recorded in
   the audit log. Keep it offline: printed, or on a USB stick in a safe place, never next to the backups. Anyone who
   holds it can read every backup the key encrypted.
3. **Optionally set a recovery passphrase.** It must be 12 to 1,024 characters long, use at least 6 different
   characters, not be only digits and not contain your username. Sonara writes the key, locked with the passphrase,
   as `keys/<key id>.pass.age` on every destination that uses it. The passphrase itself is never stored: keep it in
   your password manager.
4. **Optionally add offline keys.** On another computer, run

   ```bash
   age-keygen -pq=false -o offline-key.txt
   ```

   keep `offline-key.txt` there, and paste the public key it prints (`age1…`) into Sonara. Sonara writes the key,
   encrypted to it, as `keys/<key id>.offline.age` on every destination that uses the key. Up to 10 per key.
   Post-quantum keys (`age1pq…`) aren't supported; `-pq=false` makes sure `age-keygen` makes a classic one.

With the passphrase you can also open the key file with `age` itself:
`AGE_PASSPHRASE=… age -d -j batchpass keys/<key id>.pass.age`.

Removing an offline key that is the key's only recovery copy opens the alert again.

### Rotating a key

**Rotate** makes a new key and moves the destinations to it:

1. The new key gets the old key's offline keys.
2. When a destination off this server uses the old key, the rotation waits for the new key's recovery copy
   ("Waiting for the new key's recovery kit, passphrase or offline key"). Download its kit or set its passphrase.
3. Each destination switches to the new key.
4. The old key is retired: it encrypts nothing new but still decrypts what it wrote.

**Existing backups aren't encrypted again.** Points made before the rotation still need the old key, so keep the old
key's recovery kit for as long as you keep those points.

## Policies

A policy says what is backed up, where, when and how long it's kept. Vault → Policies lists them with their state,
next run and 3-2-1 assessment. The editor (`vault.manage`) has these sections:

- **Name and state.** A name, a description, *Turned on*, and *Reviewed* (an imported policy needs a review before it
  runs).
- **What to back up.** The backup type (full, incremental, differential, database and configuration, media only,
  configuration only), the categories, and for audio the library folders (all of them, or the ones you pick).
- **Where to keep the copies.** One or more destinations, and *Require encryption* (every destination must be
  encrypted, and encryption can't be switched off under it).
- **When to run.** See [Schedules](#schedules). For incremental and differential backups, *A full backup every … runs*
  and *… days*.
- **How long to keep points.** See [Retention](#retention-and-garbage-collection).
- **Verification and restore tests.** *Verify every … days* with the share of *Files sampled at each check (%)*, and
  *Check the newest point in depth every … days*; *Test a restore every … days* and *What a restore test restores*.
- **Budgets.** *Most storage to use*, *Most data to send each month* and *Most to spend each month* (see [Budgets and
  costs](#budgets-and-costs)).
- **Failures, notifications and objectives.** The priority (essential, normal or low: which jobs go first), the
  recovery objectives (see [Recovery objectives](#recovery-objectives)) and the protection target (none, 3-2-1 or
  3-2-1-1-0, checked live as you choose destinations).
- **Assignments.** See below.

**Compression and failures:**

- *Compression*. **Automatic** (the default) compresses the database archive, the configuration snapshot and the file
  lists, and stores media as they are (audio is already compressed). **Gzip, media too** also compresses audio,
  artwork, videos, other files and the secret key, stored as `….gz` objects. **None** compresses nothing: every file is
  stored exactly as it is. A file already on the destination is reused however it was stored; restores, checks, the
  Explorer, restore tests and the command line read both, and each point's manifest records its compression.
- *Tries after a failure* (3 by default, up to 10): a policy's backup that fails is tried again that many times, after
  1, 2, 4… minutes. A worker that stopped in the middle counts as a try; waiting and pausing don't. With no tries left,
  the run has failed. One-off backups are tried up to five times.
- *Tell me after … failed runs in a row* (1 by default): the alert opens at the first failed run, and the notification
  is sent once that many runs in a row failed or couldn't start. A successful backup starts the count again.
- *Notify from* (warning by default): the policy's own notifications below this level aren't sent ("Backup failed" is
  a warning the first time and critical from the second failure in a row; "Backup partly stored" is a warning).
  Critical ones are always sent, and alerts are recorded either way. From *Information*, every completed backup is
  announced too. Each person's own choice in Vault → Settings still applies (see [Notifications](#notifications)).
- *Block protected operations while backups fail*: while the policy's latest backup has failed, the operations it
  protects are refused, with the policy named: the operation kinds its assignments name, or, when it has no operation
  assignments, every operation whose protection isn't off. A successful backup lifts the block, and an administrator's
  override still lets an operation through (see [Protected operations](#protected-operations)).

**Assignments** attach a policy to everything, a library folder, a collection or an operation kind. An operation
assignment marked *required* makes that operation's protection required whatever the protection settings say (see
[Protected operations](#protected-operations)). The other assignments are informational: they show which policies
cover a library or collection.

**Deleting a policy** asks you to confirm. Its points stay, listed "from a deleted policy", and retention keeps
treating them with the rules the policy had. Its schedule and alerts go.

**Export and import.** **Export** saves a policy as a `backup_policy` file without its destinations, library folders,
keys, credentials, ids or time zone. **Import a policy** creates it turned off, without destinations, and needing
review. The same file works as a template from the registry.

## Official profiles

Below your policies, Vault → Policies lists eight official profiles. **Use** creates an ordinary policy from one: you
choose the destinations, and the policy is yours to change; later releases never change it. Each profile says what it
needs and which of your policies were made from it.

| Profile | What it backs up | When | Keeps | Checks | Needs |
|---------|------------------|------|-------|--------|-------|
| Essential Protection | Database and configuration | Daily at 03:00 | 7 daily, 4 weekly, 6 monthly | All stored objects checked weekly; a database restore test every month; newest point at most 2 days old | One destination |
| Music Library Protection | Database, configuration, artwork, audio, replaced originals, music videos, kept originals (incremental, a full backup every 30 days) | Daily at 02:00 | 7 daily, 4 weekly, 12 monthly | 5 % of files verified weekly, everything every 90 days; a sample restore test monthly; newest point at most 2 days old | One destination |
| Hybrid Cloud Protection | The same as Music Library Protection | Daily at 02:30 | The same | The same; target 3-2-1 | Two destinations, one of them off-site and encrypted |
| Audiophile Archive | Database, configuration, audio, replaced originals, kept originals, artwork (incremental, a full backup every 90 days); no compression | Daily at 01:30 | 7 daily, 8 weekly, 24 monthly, yearly forever; the 2 newest verified points always | 10 % verified weekly, everything every 30 days; a sample restore test monthly; target 3-2-1; essential priority | One destination |
| Minimal Storage | Database, configuration, audio, artwork (incremental, a full backup every 90 days) | Daily at 03:30 | The last 3, 7 daily, 4 weekly | 2 % verified every 14 days; a database restore test every 90 days; low priority | One destination |
| Maximum Protection | Everything, extensions included (incremental, a full backup every 30 days); encryption required | Every 6 hours | 24 hourly, 14 daily, 8 weekly, 24 monthly, 5 yearly; the 3 newest verified points always | 10 % verified weekly, everything every 30 days; a sample restore test every 14 days; target 3-2-1-1-0; newest point at most 12 hours old | Two destinations: one off-site, one independent of this server |
| Pre-operation Safety | Not a policy: opens the protection settings for risky operations | | | | |
| Disaster Recovery | Everything plus the secret key, full backups, encryption required | Sundays at 04:00 | 4 weekly, 12 monthly, 3 yearly; the 2 newest verified points always | 10 % verified weekly, everything every 30 days; a sample restore test monthly; target 3-2-1; newest point at most 8 days old | An encrypted off-site destination, independent of this server |

Essential Protection and Minimal Storage leave out kept originals, so their points don't hold the images people
attach to Time Machine memories and life chapters: a restore from them brings the memories and chapters back, but an
image whose file is gone (or every image, on a server recovered onto a new machine) is missing. Use a policy with
kept originals if those images matter.

Disaster Recovery also lists what a backup can't hold and you must keep yourself: the recovery kit, your Compose,
`.env` and Caddy files and your domain, the same or a newer Sonara version, PostgreSQL of the same major version or
newer, your storage provider accounts, the library mounts and the accounts of outside services.

## Schedules

A schedule is one of:

- **Manual**: only when someone runs it.
- **Every … minutes** (15 minutes to 7 days), **hourly** (*Minute past the hour*), **daily** (*Time*), **weekly**
  (days and time), **monthly** (*Day of the month* and time), **every quarter** (the month of the quarter, the day and
  the time), **every year** (the month, the day and the time), or a **cron expression**.

Runs follow the policy's **time zone** (Vault's time zone unless you choose one), daylight saving time included.

- **Random delay**: up to this many minutes after the scheduled time, the same for every run of the policy, so
  policies don't all start at once. At most 6 hours and at most half the time between runs.
- **Catch up missed runs**: when Sonara was off at the scheduled time, one run makes up for the missed ones. Without
  it, a late run is skipped ("missed").

Vault → **Scheduled backups** shows the next runs of each policy and what was skipped: another backup of the policy
was still running (*overlap*), the server was in recovery mode, or the run was missed.

A policy with no successful backup within 1.5 times its interval (or its recovery point objective, when that's
shorter) is **overdue**: an alert opens and the event `vault.backup_overdue` is sent once per overdue period.

## Retention and garbage collection

### Retention

Retention decides which points to keep. The rules work like restic's `forget`, in the policy's time zone, and are
combined: a point is kept when any rule keeps it.

| Rule | Keeps |
|------|-------|
| Last | The newest *n* points |
| Hourly, daily, weekly, monthly, yearly | The newest point of each of the newest *n* hours, days, ISO weeks, months or years that have points (`-1` keeps every period) |
| Everything from the last … days | Every point within that many days of the newest |
| Verified points always kept | The newest *n* verified points (1 by default) |

When a rule still has periods left but no older points to fill them, it also keeps the oldest point. For example,
*7 daily* on a policy that has run for three days keeps the newest point of each of those days and the very first
point.

**Whatever the rules say, Vault keeps:**

- pinned points, and points protected until a date;
- the policy's newest complete point, and its newest verified ones;
- the newest verified point holding the database;
- points an open restore, restore test or check is using;
- the points an incremental point still builds on;
- points made before an operation or an update, for `operation_points_days` (30 days by default);
- one-off backups (made without a policy), for the same `operation_points_days`; pin one to keep it;
- earlier 1.11 backups, which retention never removes (delete them on their point page);
- points under a provider lock, until it passes.

Nothing is removed in recovery mode.

Retention runs after each backup and once a day. A verified point that will go within 7 days opens an alert and sends
`vault.recovery_point_expiring`; pin it to keep it. A point's page says which rules keep it, or that it will go the
next time retention runs.

Points are removed by retention, not by hand. The exception is an earlier 1.11 backup, which an administrator can
delete on its page.

### Garbage collection

After retention removes points, garbage collection ("Clean-up of unused data") deletes the stored objects nothing
needs any more. It deletes an object only when:

- no point's manifest names it, and nothing else in Sonara holds it: Quality's audio backups, Migration's undo data,
  protected operations, the recycle bin;
- it was written or last reused more than 24 hours ago, and before the oldest running backup started;
- no provider lock is left on it.

It **waits while a backup or a protection job runs** ("Waiting for a backup to finish"), and while recovery mode is
on. When any manifest at the destination can't be read, it deletes nothing and fails with the alert about a broken
backup chain. Key files and deletion records are never collected. While garbage collection runs on a destination, a
backup to it waits a few minutes.

## Budgets and costs

Limits are checked **before each object** is stored:

| Limit | Set on | Counts |
|-------|--------|--------|
| Quota | The destination | Everything stored there |
| Most storage to use | The policy | What the policy's points take there |
| Most data to send each month | The policy | Uploads and downloads this calendar month (UTC) |
| Most to spend each month | The policy | The month's estimated cost |

When a limit is reached during a backup, **the files not yet stored are skipped** and the point is *Partial* ("some
files were skipped to stay within a budget"). When the database itself doesn't fit, that destination's copy fails.
The alert "quota reached" opens and `vault.backup_quota_reached` is sent once a month. At 80 % of a limit, Vault sends
`vault.retention_threshold_reached` once a month, with how many points retention could remove.

A job can also wait for Storage: "Waiting for the transfer window", or "Waiting: a storage or transfer limit was
reached" when Storage refuses a transfer. It tries again later on its own.

**Costs are estimates**, made from the location's pricing in Storage at flat prices (no free allowances or tiers). They
are never your provider's bill. Without prices, or when a policy's currency differs from the prices', there's no cost
and no cost limit. Vault → **Storage usage** shows, per month, destination and policy, the stored bytes, transfers,
requests and estimated cost, and what deduplication saved.

## The 3-2-1 assessment

A policy can aim for **3-2-1** (three copies, on two failure domains, one off-site) or **3-2-1-1-0** (also one
immutable or offline copy, and zero errors). Vault checks the policy's destinations and shows each check as *met*,
*not met* or *unknown*, with the reason:

| Check | Needs | Counts |
|-------|-------|--------|
| Copies | 3 | Your original, plus one per distinct storage location |
| Failure domains | 2 | This server, each provider account, each declared hardware group. Buckets or prefixes on one account count once |
| Off-site | 1 | A destination declared off-site, or a public cloud not declared on-site |
| Immutable | 1 (3-2-1-1-0) | Provider-enforced retention on what Sonara writes, or a destination declared offline. Versioning doesn't count |
| Zero errors | (3-2-1-1-0) | The latest verification and the latest restore test passed |

A policy without a target is "not assessed".

## Recovery objectives

- **Recovery point objective** (*Newest point at most … minutes old*): how much you can afford to lose.
- **Recovery time objective** (*A restore takes at most … minutes*): how long a restore may take.

Vault checks them every day against what really happened and shows each policy as *met*, *at risk*, *missed* or
*unknown*, with the reasons: the newest usable point and its age, whether it has a copy that survives losing this
server, when it was last verified and restore-tested.

The restore time is **measured** when a full restore test or a whole-server restore ran, and otherwise **estimated**
from the point's size and the speed recent restore tests reached. A measured time wins. Without either, the time
objective is unknown. A missed point objective is critical; a missed time objective is critical when measured and a
warning when estimated. Each sends `vault.recovery_objective_violated` once, when it's first missed.

## Backing up now

**Back up now** on the Overview (or **Run now** on a policy, `vault.manage`) runs a policy now, or makes a one-off
backup, "Database and configuration, on this server only" (the database, the configuration and the secret key, in
this server's backup folder). Before it starts, it shows what the backup would store and move: new data, data already
stored and reused, files not checked yet, the transfer and the monthly cost. These are **estimates**. It also warns
when every copy would be on this server, the backup folder is on the same disk as the data, a destination isn't
encrypted, or a quota or budget may not be enough. You can add a note, kept with the point.

From the command line, `sonara backup` makes the same one-off point:

```bash
docker compose exec api sonara backup                     # database, configuration, secret key and artwork
docker compose exec api sonara backup --no-secret-key --no-artwork
docker compose exec api sonara backup --output /data/backups/before-change.tar.gz   # a plain archive file instead
```

It exits with 2 when the point is only partial. `--output` writes a plain archive (the database, and the secret key
and artwork unless left out) that you can restore with `sonara restore` (see [Restoring only the
database](#restoring-only-the-database)).

**One-off points belong to no policy.** Retention keeps them as long as operation points (*Keep operation recovery
points (days)* in Vault's settings, 30 days by default), then removes them, unless they're pinned or are the newest
verified point holding the database. Pin one to keep it for good.

A backup runs in the background: you can leave the page. If it's interrupted (a restart, a lost connection), it
continues where it stopped. Running several Vault jobs at once is limited by the setting *Vault jobs at once* (1 by
default).

## Recovery points

Vault → **Recovery points** (`vault.restore`) lists every point with filters for policy, kind, status and
verification.

**Status:** *Being created*, *Complete*, *Partial* (something couldn't be stored: the point's page says what),
*Failed*, *Expired* (retention let it go), *Deleted*.

A **point's page** shows:

- what each category holds, and why something is missing: files that were missing or changed while the backup read
  them, files skipped to stay within a budget, library folders left out, the secret key left out;
- the chain: which full point an incremental or differential one builds on;
- its copies per destination, and their state (*Stored, not verified*, *Verified*, *Missing*…);
- its verification runs, and why retention keeps it;
- a note, **Pin** (retention never removes a pinned point) and **Verify now**.

**Download database archive** is offered to administrators only for earlier 1.11 backups and for unencrypted copies.

## Verification

Verification checks that a point can be read. Each level includes the ones before it:

| Level | Checks |
|-------|--------|
| Manifest readable | The manifest decrypts and names only the repository's own objects |
| Objects exist | Every object is there |
| Sizes match | Every object has its size |
| Checksums match | The stored bytes' SHA-256 |
| Decrypts and matches | Every object decrypts and its content matches |
| Database archive valid | The database archive's tables, revision and row counts |
| Backup chain valid | Every point an incremental point builds on |
| Sample restored | 5 files restored into a drill folder and checked |
| Full restore tested | Only from a full restore test |

**Verify now** on a point checks every copy (or one destination). Policies also verify on their own:

- every *Verify every … days*, a share of each destination's objects (*Files sampled at each check*, the least
  recently checked first, at most 5,000) is decrypted and checked, and the newest point's objects are checked to be
  there with their sizes;
- every *Check the newest point in depth every … days*, the newest point is read back instead: every object it stored
  (for an incremental point, what it added) decrypted and checked, the database archive checked, and up to 5 files
  restored into a drill folder, checked and removed.

A policy whose newest point hasn't been verified within its interval opens a "verification overdue" alert.

When a verification finds a missing or damaged object, every point that names it becomes *Partial*, an alert opens and
`vault.verification_failed` is sent. A point's verification badge is the strongest level it passed since its last
failure: *Not verified*, *Stored, not verified*, *Integrity verified*, *Sample restore passed*, *Full restore tested*
or *Verification failed*.

## Restore tests

A restore test restores a point into a **temporary database** (`sonara_vault_test_…`) and, for media, a drill folder,
checks it, and drops both afterwards, even when a check fails. Nothing else connects to the copy, and your server is
never changed.

Vault → **Restore tests** (`vault.manage`), or a policy's *Test a restore every … days*:

| Scope | Restores and checks |
|-------|---------------------|
| Database and settings | The database: row counts, the schema at the current version, foreign keys, users and roles, the catalog, playlist references, relationships, the configuration, PostgreSQL's index check (`amcheck`), that the key is available, the configuration snapshot |
| Database and a sample of media | Also 5 audio files, checked against their SHA-256 and decoded with FFmpeg |
| Everything | Also every audio file the point holds, decoding 5. Measures how long a whole restore takes, for the [recovery time objective](#recovery-objectives). It can transfer a lot |

**Restore tests need a database role that may create databases.** Without it, a test ends as **Couldn't run here**:
nothing was restored or changed. The PostgreSQL in Sonara's Compose file runs as its superuser, so this works there.
With your own PostgreSQL, allow it:

```sql
ALTER ROLE sonara CREATEDB;
```

(use the role in your `SONARA_DATABASE_URL`). The [selective restore](#restoring-part-of-a-backup) needs the same.

Without FFmpeg, files are checked but not decoded. A passed test sends `vault.restore_test_completed`; a failed one
opens an alert and sends `vault.restore_test_failed`. Leftover test databases and drill folders from an interrupted
test are removed by the daily maintenance.

## The Explorer

Vault → **Explorer** shows what a recovery point holds and what changed. The first time a point is opened, Sonara reads
its catalog into an index on this server ("Rebuild of the recovery index"); the page shows the progress and opens when
it's ready.

- **What changed between two dates** (everyone with `vault.use`): Sonara compares the readable points nearest to each
  date and says how far each one is from the date you asked. Points with only media or only settings aren't used.
- **Browse a point** (from Recovery points, `vault.restore`): counts per kind (artists, albums, tracks, playlists,
  folders, collections, workflows, Blends, dashboards, reports, Visualizer presets and collections, profiles, settings,
  accounts), and the lists, with search. *Include what was
  already deleted* also shows what was already deleted when the point was made.
- **Compare two points**: how many things were added, removed and changed, per kind. Click a count to list them.
- Sections for what was deleted since the point, its configuration (administrators), and the protected operations
  recorded with or since it.

What you see follows your permissions today: your own things with `vault.use`; library items and files with
`vault.restore`; accounts and settings with `vault.manage`. Accounts come back only with a [whole-server
restore](#recovering-a-whole-server).

[Blends](BLEND.md#archiving-ending-and-deleting) are listed (kind `blends`) for their owners. People with `vault.manage`
see them there and in the recycle bin too, without who runs them. A Blend that still exists gets back only its settings
and the playlists it's missing, never people, votes or consent. A Blend can't be restored as a copy: people agreed to
the one they joined. **Undo** takes out the playlists that were added and puts the settings back. A restore of a Blend
is shown only to whoever started it. After any restore, also of the whole server, no Blend guest comes back: their part
ends the way it ends when they leave, and guest links and open Blend invitations end too.

**Dashboards and reports** of [Sonara Insights](INSIGHTS.md) are listed for their owners, and can come back one by one or
as a copy. Like a workflow, a report that ran by itself comes back turned off until its owner turns it on, and the people
who got it don't come back with it. A dashboard or report that still exists can get its
content back ("Use the backup's version"): who gets it, and whether it's your default dashboard, stay as they are now.

**Presets and collections** of [Sonara Visualizer](VISUALIZER.md#backups-and-the-recycle-bin) are listed for their
owners (kinds `visualizer_presets` and `visualizer_collections`), and can come back one by one or as a copy. What
comes back is checked again, like a file somebody imports: a preset this version of Sonara can't draw any more
doesn't come back, and the restore says why. The files of a preset's pictures aren't read from the point: a picture
that isn't on the server any more is taken out of the preset, and the restore says so. One that comes back is
private, whoever saw it before; one that exists and gets the backup's content keeps who sees it now. A copy is your
own, no longer tied to the package it was installed from. Neither can come back past the number of presets or
collections a person may keep.

Time Machine's [Historical library](TIME-MACHINE.md#historical-library) shows the same points to people with
`vault.use`, limited to the tracks, albums, artists and their own playlists a point held. It opens a point only when
asked (the same index job, with Vault's transfer budgets and windows), can make a new playlist from what the point
held, and restores nothing: restoring is done here.

## Restoring part of a backup

From the Explorer, select things and choose **Restore**. You can restore up to 500 items at once:

- recordings (with their files and the artist and album rows they need), albums, playlists (optionally with their
  missing recordings), playlist folders, collections, quality profiles, collection profiles, workflows, your
  dashboards and reports of Insights, your Visualizer presets and collections;
- audio files (their bytes), into their own library or another writable one;
- settings groups, from the point's configuration.

Music videos, personal preferences and metadata are shown as not supported, with the reason.

**Preview first.** Sonara works out what the restore would do and writes nothing. Each item says where it stands:
*Missing now*, *Exists now*, *Matches a current one* (the same recording found by MusicBrainz id, ISRC, the file's
checksum or its names), *Not in this point*, *Not yours*, *Owner gone* or *Can't be restored*. A preview not started
within an hour expires.

**When something exists now**, the conflict policy decides:

| Policy | Does |
|--------|------|
| Only what's missing (default) | Leaves what exists alone; restores only what's missing |
| Keep what's there, add what's missing | Keeps every current value and adds the backup's missing parts: a playlist's removed entries come back at its end, a recording's deleted ratings come back |
| Fill in empty values | Like the one before, and fills empty current values from the backup (never ids, references, dates or states) |
| Use the backup's version | Replaces it with the backup's version, with the same ids; current audio files stay |
| Restore as copies | Restores the backup's version beside the current one, under new ids |
| Let me decide for each | The preview lists the conflicts, and you choose one of the above, or *Skip*, for each |

Things to know:

- **Undo.** Before anything is overwritten, Sonara keeps a safety snapshot. **Undo** on the restore puts back what it
  overwrote; what it added stays.
- **Workflows and scheduled reports come back turned off**, waiting for review.
- **Deletions stay deleted.** What was permanently deleted after the point is deleted again after the restore.
- **Files** are written under a temporary name, checked against their SHA-256 and moved into place without
  overwriting anything (a numbered name when the path is taken). Read-only and disabled libraries are never written.
  A file the point doesn't have, or a storage location that can't be reached, is listed with the reason and a link to
  Collections → Missing (`/collections/missing`), where you can find the recording again. Vault never fetches a
  missing recording from anywhere else.
- **Recordings, albums and the other database items** are read from a temporary copy of the point's database
  (`sonara_vault_stage_…`, kept for an hour, then dropped). This needs the database role to be allowed to create
  databases, like [restore tests](#restore-tests). Without it, those items show as not available; files and settings
  still restore.
- The preview estimates what will be downloaded, but not what that costs.

The **Restore center** lists your restores (everyone's for administrators), with their preview, progress and results.
You get a notification when a restore ends.

## The recycle bin

Deleting is reversible until an entry expires or someone deletes it permanently. Vault → **Recycle bin**.

**What goes there:**

- **Recordings, albums, artists and audio files** you move there with **Move to recycle bin** (on the album, artist
  and recording pages, and on a recording's files; `library.manage`). A recording in the bin disappears from browsing,
  search, streaming, smart playlists, Flow and Subsonic apps, while its playlist slots, likes, ratings, plays and
  history stay attached. An album or artist is one entry, and its recordings can also come back one by one. When you
  choose to move the files too, files of managed, writable libraries go to `<library>/.sonara-trash/<entry id>/`.
  Scans never look there; don't delete or exclude that folder by hand. Files of read-only or unmanaged libraries stay
  where they are, and the entry says why.
- **Everything else, from its usual delete**: playlists (also when a Subsonic app deletes one), playlist folders,
  collections, collection and quality profiles, Flow workflows, tags, genres, followed artists and source
  subscriptions.
- **Blends** their owner (or an administrator) deletes, into the owner's bin. Their guests end first, the way they end
  when they leave. From the bin everything comes back except jobs, links and guests: a cover the Blend drew is drawn
  again, playlists people kept stay ordinary ones, and linked collections are shared with who is in the Blend now.
- **Dashboards and reports** of Insights. The results of a report go when it's deleted, except the ones its owner kept:
  those are its results again when it comes back. A report that ran by itself comes back turned off, with the people who
  got it and still have an account. Shares of Insights, links, cards, saved filters and files don't go to the bin.
- **Presets and collections** of the [Visualizer](VISUALIZER.md#backups-and-the-recycle-bin), with the pictures a
  preset uses: those stay as long as the entry does. A preset is checked again when it comes back; one this version
  of Sonara can't draw any more stays in the bin (`invalid_document`). One whose package was installed again
  meanwhile comes back as a preset of your own. The Visualizer's rules and timelines are deleted for good.

Demo guests' and modules' deletes don't go to the bin.

**Who sees what:** your own things with `vault.use`, library items, tags and genres with `vault.restore`, everything
with `vault.manage`.

**Restoring** brings an entry back with its old ids (recordings with their files; a file whose path was taken comes back
under a numbered name), or, for playlists, folders, collections, profiles, workflows, dashboards, reports and the
Visualizer's presets and collections, **as a copy** named "… (restored)". Workflows come back turned off.

**Expiry.** Entries are kept for 30 days (the Vault setting `recycle_bin_days`). The owner (administrators for library
items) is told three days before. Snapshot entries then go for good. Library items become *Expired* but stay
restorable until someone deletes them permanently, unless the setting *Delete files when bin entries expire*
(`recycle_bin_purge_files`) is on.

**Deleting permanently** shows first what would go: the recordings and files, what they're attached to (playlist slots,
favorites, plays), the recovery points that still hold them and until when, and the protected copies of their files.
You confirm by typing the number of items. Library items are protected first, like any [protected
operation](#protected-operations). Playlist slots and listening history keep the recording's title and artist as
text. Files held in `.sonara-trash` are deleted; files Sonara never moved stay on disk, and scans skip them from then
on.

## Deletion records and your data in backups

Some deletions must survive a restore. Sonara records them:

- a deleted account (with that person's bin entries);
- deleted listening history (all of it, or the plays someone chose), Watch data and Time Machine data. Administrators see
  that somebody deleted plays and when, not which;
- what Insights kept about someone, when they choose **Delete all my analytics**;
- leaving or being removed from a [Blend](BLEND.md#leaving-removing-and-accounts), and sharing less with one;
- permanent deletions from the recycle bin.

Each record is added to `<config dir>/vault/deletions.jsonl` (`/data/config/vault/deletions.jsonl`) and copied to every
destination as `deletions/<id>.json`, encrypted like the destination. **After any restore of an older point, the newer
records are applied again**, so the account, the history and purged things stay deleted (never the last active
administrator).

**Your data in backups** (on the recycle bin page, and in the dialogs for deleting your history, your account, Watch
data, Time Machine data or what Insights keeps) shows which recovery points made before a deletion still hold the deleted
data, and until when: retention, pinned points and provider locks decide that, and nothing can shorten a provider lock. A
restore never brings the deleted data back: the deletion is applied again.

For [Time Machine data](TIME-MACHINE.md#deleting-time-machine-data), applying it again deletes the memories, life
chapters, images, eras, soundtracks, shares, exclusions and the rest that the restored point brings back from before
the deletion. Time Machine's counts of the restored listening history stay, since they match it.

For plays someone chose and deleted, the record holds only ids, moments and checksums, never titles, so the same plays
are found and deleted again. For **Delete all my analytics**, applying it again deletes the finished reports, shares,
links, cards, achievements and the rest that the restored point brings back from before the deletion, and the dashboards
and reports too when they were chosen.

For Blends, applying the records again makes people who left or were removed former participants, without votes,
exclusions and notes, and people who changed what they share since share nothing and are anonymous until they confirm
their choices. Applying a deleted listening history again also deletes what Blends made of it. The administrators'
list of records only says which Blend a record is about, never who.

## Revision history

Sonara keeps earlier versions of what people configure, just before each change:

| What | Where to find its history |
|------|---------------------------|
| Playlists and smart playlists | The playlist's **History** tab |
| Playlist folders | Vault → Revision history |
| Flow workflows | **Versions** in the Flow editor |
| Settings | **History** on the settings pages |
| Collection profiles, quality profiles, storage rules | **History** on their pages |
| Module settings, themes | **History** on their pages |
| Visualizer presets and collections | Vault → Revision history |
| Recording, album and artist metadata | **History** in the metadata editor |

Vault → **Revision history** lists them all.

- **One revision per item every 10 minutes** (`revision_window_min`; 0 keeps one per change). A significant change,
  such as replacing a playlist's entries, always gets its own.
- Kept for 365 days, at most 100 per item (`revision_days`, `revision_max_per_entity`).
- **Restoring a revision keeps the current state as a revision first**, so it can be undone.
- A playlist can restore its entries (the default), replace everything, or come back as a duplicate.
- A workflow version is restored into the draft, to review before you publish it; a version that could do something
  risky turns the workflow off.
- A Visualizer preset or collection is restored like a change made now, so it's checked by today's rules.
- Metadata restores a single field or a whole change, and asks what to do when the value changed since: refuse, skip
  or overwrite (`metadata.edit` and `vault.restore`). Metadata history is kept forever unless you set
  `metadata_history_days`.
- Secrets never go into a revision.

Time Machine's [Historical playlists](TIME-MACHINE.md#historical-playlists) read the same playlist revisions
(`vault.use`): a playlist as it was on a date, each version, and what was removed over time. Saving a version there
makes a new playlist and leaves the original alone; restoring the playlist itself is done here or from the recycle
bin. Playlists Time Machine keeps up to date save a revision of their old entries before each refresh.

## Protected operations

Before Sonara deletes or rewrites something important, it **protects** it: it captures the rows that go, stores the
current bytes of files as verified objects, or makes a recovery point of the database. This happens inside Sonara,
whatever starts the operation: the website, an app, the Subsonic API, a background task, Flow, a migration or the
command line.

Each kind of operation is **required** (it runs only once it's protected), **best effort** (a failure is recorded and
the operation goes on) or **off** (only recorded):

| Operation | Protects | Default |
|-----------|----------|---------|
| Removing a library folder | A database point | Required |
| Deleting recordings permanently | Rows | Required |
| Deleting audio files permanently | Files | Required |
| Rolling back an inbox import | Rows | Required |
| Deleting a file from the inbox | Files | Required |
| Removing an original after cutting a compilation | Files | Required |
| Replacing audio with a better version (Quality) | Files (Quality's verified backup counts) | Required |
| Deleting the source after a storage move | Files | Required |
| Deleting an account | A database point | Required |
| Updating the database | A database point | Required |
| Merging duplicates | Rows | Best effort |
| Writing tags into audio files | Files | Best effort |
| Merging artists or albums | Rows | Best effort |
| Replacing a playlist | A playlist revision | Best effort |
| Importing with Sonara Migration | A database point | Best effort |
| Collections clean-up | Files | Best effort |
| Organizing files, bulk metadata edits, replacing a workflow, changing settings | — | Off |
| Deleting personal data | Recorded only: what was deleted isn't kept | Off |
| A workflow's own recovery point | — | Always off |

Change them in Vault → Settings → **Protection for risky operations**. A policy assigned to an operation and marked
*required* makes it required whatever the setting says. Operations keep their files and points on the destination
chosen in *Where operations keep files* (this server's folder by default). A database point no older than an hour
(*Reuse a database point up to … minutes old*) is reused instead of making a new one.

**Pending and blocked:**

- Rows and up to 50 files (2 GiB) are protected at once. Anything bigger, or a database point that doesn't exist yet,
  runs as a job: the request answers that protection is **pending**, and the website tries again on its own for about
  three minutes. Sending the same request again within an hour goes on once the job has finished.
- When the protection a required operation needs can't be made (the destination is missing, turned off, unreachable
  or paused, a file is missing or unreadable, storing failed…), the operation is **blocked**: nothing is deleted, and
  the reason is shown.
- A policy with *Block protected operations while backups fail* blocks the operations it protects while its latest
  backup has failed (see [Policies](#policies)).

**Override.** An administrator (`vault.manage`) can let a blocked operation run without its protection: give a reason,
then send the operation again within 30 minutes. Rows are still captured. Overrides are recorded in the audit log and
never come from Flow.

**Rollback.** Vault → **Protected operations** lists operations and their status: *protecting*, *protected*,
*blocked*, *overridden*, *running*, *completed*, *failed*, *rolled back*. You see your own; `vault.restore` and
`vault.manage` see everyone's. **Roll back** (`vault.restore`) shows first what it would put back. Rows come back with
their ids (rows that exist again are kept); files come back from their verified objects, under a numbered name when
the path is taken. An operation that never reported how it ended is marked failed after two days (thirty for
imports).

## Recovering a whole server

Use this when the server that ran Sonara is gone, or its database is unusable, and you have a Vault repository
somewhere else: a bucket, a folder on another disk, or a copy of this server's backup folder
(`<SONARA_BACKUP_DIR>/vault/repo`).

### What you need

1. **The repository.** For a bucket: its address (`s3://bucket/prefix`), the endpoint URL for services other than
   AWS, the region if it needs one, and an access key that can read it. Or the folder.
2. **If it's encrypted, one recovery copy of its key**: the recovery kit file, the recovery passphrase, or the offline
   key file you made with `age-keygen -pq=false`. If keys were rotated, the kit of every key that wrote the points you
   restore.
3. **This version of Sonara or a newer one**, installed, with its PostgreSQL reachable. An empty database is fine.
4. **Your music**: the same disks mounted, or a copy. Storage locations must be reachable for files stored there.

The command line reads folders and S3-compatible buckets. Other destinations (shares, offline media) must first be
copied to a folder.

### Steps

1. **Install Sonara and stop it.** Set up the database, `SONARA_DATA_DIR` and `SONARA_LIBRARY_BASES` the way you will
   run it. With Docker, start only the database and Redis:

   ```bash
   docker compose up -d postgres redis
   docker compose stop gateway web api worker scheduler
   ```

   Run the commands below in a one-off container with the repository folder or key files mounted. The container's
   entrypoint runs `sonara`, so in Docker you replace `sonara` with `docker compose run --rm -it -v …:/backup api`,
   and pass environment variables with `-e`:

   ```bash
   docker compose run --rm -it -v /mnt/backup:/backup api vault points --repo /backup/vault/repo
   docker compose run --rm -it -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -v /mnt/backup:/backup api \
     vault points --repo s3://my-bucket/sonara-vault --key-file /backup/sonara-vault-recovery-kit-vk_0123456789.txt
   ```

   `sonara vault points` and `sonara vault verify` need no database, so you can also run them anywhere Sonara is
   installed, before you set up the new server.

2. **The secret key.**
   - If your old server set `SONARA_SECRET_KEY`, set the same value on the new one. It's never part of a backup.
   - Otherwise leave it unset: the restore puts the backed-up secret key in place, if your policy included it.
   - Without either, stored credentials (storage access keys, webhooks, integrations) can't be decrypted. You enter
     them again after the restore.

3. **List the recovery points.**

   ```bash
   sonara vault points --repo s3://my-bucket/sonara-vault --endpoint https://s3.example.com --region eu-central-1 \
     --key-file /backup/sonara-vault-recovery-kit-vk_0123456789.txt
   ```

   - Bucket credentials come from `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, or from an AWS-style
     `--credentials-file` (with `--profile`).
   - For a folder, use `--repo /backup/vault/repo`.
   - Instead of `--key-file`, use `--passphrase-env VAULT_PASSPHRASE` after `export VAULT_PASSPHRASE='…'` (never put
     the passphrase on the command line), or `--identity-file /backup/offline-key.txt`. `--key-file` and
     `--identity-file` can be given more than once.
   - `--json` prints JSON.

4. **Check the point you want.** Pick the newest complete point that holds the database.

   ```bash
   sonara vault verify --repo … --key-file … --point <point id>
   ```

   By default this decrypts every object and checks the database archive (`--level` goes from `manifest` to
   `database`). "Passed" means it's intact. Exit code 2 lists what's damaged: choose an older point, or restore anyway
   and accept the damaged files as missing.

5. **Plan path changes.** If your music or storage moved, give one `--map OLD=NEW` per change:
   - a library folder: `--map /music=/srv/music`. The new folder must be inside `SONARA_LIBRARY_BASES`.
   - a local storage folder: `--map /old/storage=/new/storage`.
   - a bucket: `--map s3://old-bucket/prefix=s3://new-bucket/prefix`.
   - an S3 endpoint: `--map https://old.example.com=https://new.example.com`.

6. **Restore.**

   ```bash
   sonara vault restore --repo … --key-file … --point <point id> --map /music=/srv/music
   ```

   - It refuses while a worker, the scheduler or another connection to the database is running.
   - Type `RESTORE` when asked (`--yes` skips the question). **It replaces everything in this installation's
     database.** A point from an older Sonara is migrated to this version; a point from a newer one is refused.
   - Then it restores the secret key (keys are sealed again with what you gave on the command line), applies your
     maps and tests every storage location, and restores missing media files. Each file is checked against its
     SHA-256 before it takes its place, free space is checked first, and read-only libraries are never written.
   - `--media all` also replaces files that differ from the backup (the old ones are kept as `.before-restore`);
     `--media none` restores the database only.
   - Then it applies the deletions made after the point again, signs everyone out and revokes unused invitations, and
     revokes API keys, Subsonic app passwords and API keys, widget tokens (cards on other websites and the Visualizer's
     overlays too), calendar feeds and Flow webhook tokens unless you add `--keep-credentials`. An overlay then
     needs a new address (**New address** on it). Finally it registers the repository's points.
   - What people showed others of their statistics is closed, because they may have taken it back since: every link to
     statistics, every share of Insights and Time Machine and every public page ends, also with `--keep-credentials`,
     and so do the 30-day statistics and the played songs at public addresses. Their owners can share again. Nobody
     else can open reports made before. Reports that go to other people, and those whose owner may no longer make
     them, are turned off until the owner turns them on. Now Playing at a public address is as it was in the backup:
     turn it off in Settings → Privacy if it should stay off.
   - The Visualizer's lights come back switched off and unchecked, also with `--keep-credentials`: a copy of the
     server on another network must not switch somebody's lamps. An administrator presses **Check** on each
     one and turns **Switched on** on again.
   - **If it stops** (no free space, a lost connection, Ctrl-C): fix the cause and run the same command again. It
     continues from its checkpoint (in `<SONARA_BACKUP_DIR>/vault/work/cli-restore-<point>`, or `--work-dir`) and
     never restores the database twice.

   Exit codes: 0 done, 1 refused or failed, 2 verification found damage.

7. **Start Sonara** (`docker compose up -d`). It starts in [recovery mode](#recovery-mode). Everyone signs in again.
8. **Review the checklist** in Vault → Recovery mode, run the checks, and **approve production activation**.
9. **Afterwards:** create new API keys and Subsonic app passwords (or keys), check your policies and destinations, run
   a backup, and run a restore test so the next recovery's time is known.

**If you lost every recovery copy of a key**, the backups it encrypted can't be read. What you can still do:

- If the old server's disk still exists, its database and `config/secret.key` hold the keys. Bring that server back
  up, or copy both to a new server, and download a new recovery kit.
- Unencrypted destinations, such as this server's backup folder, are readable without a key.
- Your music files aren't inside the database. They stay wherever you stored them, and a fresh Sonara can scan them
  again. You lose what only the database held: playlists, history, edits, settings.

### Moving to a new server

The same steps move Sonara to a new machine: copy this server's backup folder (or use a destination both machines
can reach), install Sonara on the new machine with the same `SONARA_LIBRARY_BASES` and mounts, and restore with
`sonara vault restore`, using `--map` for whatever moved. If the old installation used `SONARA_SECRET_KEY`, set the
same value on the new one.

## Recovery mode

After `sonara vault restore`, Sonara starts in **recovery mode**, so nothing acts on the restored data before you've
looked at it:

- only the essential schedules run (disk check, session clean-up, storage health, usage and module health), and no
  backup runs on a schedule;
- Flow starts no runs, and downloads don't start;
- Blends make no playlists (a restored Blend's playlist is out of date until then);
- Insights counts nothing, and no report runs by itself;
- the Visualizer's overlays, programs with an API key and lights get nothing, and no song is analysed for it;
- no plays are sent to ListenBrainz or Last.fm. Afterwards each account's sign-in is checked first, and plays from
  before the restore are never sent;
- webhook and module deliveries wait, and notifications are kept but not sent outward;
- retention removes nothing.

Everyone with `vault.use` sees a banner ("Sonara was restored from a backup and is in recovery mode…").

Vault → **Recovery mode** (`vault.manage`) shows the checklist: the database, the secret key and credentials to enter
again, storage changes, media (restored, already present, kept, unavailable, missing from the backup, damaged),
deletions applied again, credentials revoked, caches, checks, playback, integrations and automation (webhooks,
modules, providers, unhealthy locations, held deliveries and notifications, workflows, pending runs and queued
downloads, with their counts).

1. **Run checks**: the same database checks as a [restore test](#restore-tests) on the restored database, and the
   first 10 seconds of up to 3 audio files decoded.
2. Review the integrations and the waiting automation.
3. **Approve** production activation (you confirm). Schedules, Flow and downloads start again, the held deliveries and
   notifications go out, and `vault.restore_completed` is sent.

## Restoring only the database

`sonara restore` replaces this installation's database from a backup archive file, or from a point listed in Sonara:

```bash
docker compose stop gateway web api worker scheduler
docker compose run --rm -it api restore /data/backups/sonara-backup-20261128-030000-a1b2c3.tar.gz
docker compose run --rm -it api restore --backup-id <point id>
docker compose up -d
```

- It shows what the backup holds and asks you to type `RESTORE` (`--yes` skips the question).
- It works with files from `sonara backup --output` and from Sonara 1.11 and earlier, across PostgreSQL versions and
  from older Sonara versions (it migrates afterwards). Backups from a newer Sonara are refused: update first.
- `--backup-id` takes an earlier 1.11 backup or a Vault recovery point. For a recovery point, only its database
  comes back (decrypted with this server's key); use `sonara vault restore` for the secret key, files and the rest.
- It refuses while Sonara's processes are still connected.

The restore builds the backup's database beside the current one (in the schema `sonara_restoring`): it creates the
schema at the backup's revision, loads every table, checks the foreign keys and marks jobs that were running at the
time as failed. Only when all of that worked does it swap the two in one short transaction and drop the old one; if
anything fails, the current database is left as it was. Then it puts the secret key and artwork back when the file
has them (the old key is kept as `secret.key.before-restore`) and migrates to the current version. It works with
PostgreSQL's default settings: there's no need to raise `max_locks_per_transaction`. Sessions aren't
restored: everyone signs in again. What people showed others of their statistics is closed here too, as after
`sonara vault restore`, and reports that go to other people are turned off until their owner turns them on. Unlike
`sonara vault restore`, it doesn't apply deletion records again, doesn't revoke API keys, app passwords or widget
tokens (cards on other websites and the Visualizer's overlays too), and doesn't start recovery mode. The
Visualizer's lights come back switched off here too.

The database user must own the database, which is the case with the provided Compose file. Library folders are
restored as records only: mount your music at the same container paths as before, or move them with
`sonara library relocate` (see [INSTALLATION.md](INSTALLATION.md)), and run a scan.

## Notifications

Vault notifications have their own category, **Backups and recovery** (`vault`).

- **Administrators** (`vault.manage`) get the ones about backups, verifications, restore tests and alerts. A failed
  backup is a warning, and critical from the second failure in a row. A policy's *Tell me after … failed runs in a
  row* and *Notify from* decide which of its own backup notifications are sent (see [Policies](#policies)).
- **Everyone** gets their own: restores they asked for, recycle bin entries about to expire.

In Vault → Settings, each person chooses **which ones** (from info, warning or critical) and whether routine ones
arrive at once or in a **daily or weekly digest**. Critical ones (a backup that failed for good, a broken backup
chain, an unavailable destination…), a missed recovery objective and an operation blocked by its protection always
arrive at once. Muting the category in your notification settings silences all of them, critical ones included.

The server's defaults are in the server settings: `notification_min_severity` (info) and `digest_frequency` (off).

## Reports

Vault → **Reports** (`vault.manage`) makes a report for a period (the last 7 days by default, up to a year):

- **Backup summary**: backups by status, points by status and kind, new data, verifications, the last successful
  backup and verification, alerts, destinations and their health.
- **Protection**: protected operations by status and kind, blocked and overridden ones, audio with and without a
  stored copy, deleted items still recoverable, operation points.
- **Restore tests**: tests by status and scope, average duration, media sampled, restores.
- **Usage**: per destination, stored data, objects, transfers, requests and estimated cost, and what deduplication
  saved. Costs are estimates, never the provider's bill.

With *Weekly backup summary* on (the default), Vault makes a backup summary once a week and tells the administrators.

## Automating it

- **[Sonara Flow](FLOW.md#vault)** has ten Vault conditions, twelve actions and sixteen official templates (daily
  database protection, 3-2-1, restore drills, budget protection and more). Flow can request a restore only after a
  preview and an approval, and can never override protection.
- **Modules and event webhooks** receive the sixteen `vault.*` events (see [MODULES.md](MODULES.md#hooks)). Neither
  can call Vault itself.
- **PostgreSQL point-in-time recovery**: Protection health reports whether PostgreSQL archives its write-ahead log on
  its own. Sonara doesn't set it up, verify it or restore from it.

The server settings for Vault are listed in [CONFIGURATION.md](CONFIGURATION.md#sonara-vault-vault).

## What Vault doesn't do yet

- Point-in-time recovery inside Sonara (it's detected only), and physical database backups.
- Isolated Docker restore environments or a second Sonara for drills: restore tests use a temporary database.
- Deduplication of parts of files: whole files are stored once (audio is already compressed).
- `pg_dump` dumps. Sonara's own consistent dump needs no PostgreSQL client and restores across versions.
- Post-quantum encryption keys.
- Encrypting existing objects again after a key rotation.
- Shares, offline media and module storage in the command-line recovery: copy such a repository to a folder first.
- Managing Cloudflare R2 bucket locks (detected only; they aren't available through the S3 API).
- Fonts in `<data dir>/fonts` and files you made from Insights.
- restic and kopia repositories as destinations.
- Recording which template a policy or workflow was made from.
- Deleting a recovery point by hand (except earlier 1.11 backups).
