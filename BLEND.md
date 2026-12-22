# Blend

Sonara Blend makes playlists from the music of several people on one server. A Blend is a shared playlist made from the
taste of everyone in it, made again on a schedule or when something changes, with votes, suggestions, discoveries, a
history of past playlists, statistics, a Rewind of its own and optional games.

**It uses only what each person shares.** Nothing about you is read for a Blend before you join it, and then only what
your switches allow. You can share less at any time, and it counts at once.

**It's private to the people in it.** Everyone else gets "not found", server administrators included. Administrators see
that a Blend exists, its name, owner, status, size and dates, and nothing in it.

**It never downloads or deletes music.** Music that's missing can be asked for, and that goes through the usual
acquisition rules, as the person who asks. Leaving a Blend or deleting one never touches anybody's music or listening
history.

- [What a Blend is](#what-a-blend-is)
- [Who can do what](#who-can-do-what)
- [Turning it on](#turning-it-on)
- [Starting a Blend](#starting-a-blend)
- [Inviting people](#inviting-people)
- [Joining](#joining)
- [My privacy](#my-privacy)
- [How the playlist is made](#how-the-playlist-is-made)
- [Refreshing](#refreshing)
- [Shaping the playlist](#shaping-the-playlist)
- [Voting and suggestions](#voting-and-suggestions)
- [Discoveries](#discoveries)
- [Collections and the watchlist](#collections-and-the-watchlist)
- [Your copy and sharing](#your-copy-and-sharing)
- [Past playlists and history](#past-playlists-and-history)
- [Covers](#covers)
- [The Visualizer](#the-visualizer)
- [Musical compatibility](#musical-compatibility)
- [My taste](#my-taste)
- [Statistics and what you found through each other](#statistics-and-what-you-found-through-each-other)
- [Blend Rewind](#blend-rewind)
- [Challenges](#challenges)
- [Guests](#guests)
- [Who sees what](#who-sees-what)
- [Leaving, removing and accounts](#leaving-removing-and-accounts)
- [Your data](#your-data)
- [Notifications](#notifications)
- [Archiving, ending and deleting](#archiving-ending-and-deleting)
- [Extensions from modules](#extensions-from-modules)
- [Automating it](#automating-it)
- [Keyboard and screen readers](#keyboard-and-screen-readers)
- [API keys and apps](#api-keys-and-apps)
- [What Blend doesn't do](#what-blend-doesnt-do)

## What a Blend is

A Blend has an owner who starts it, the people who join, and a playlist made from their music. Everyone in it hears the
same playlist, apart from tracks somebody's library restrictions hide from them (see [Who can play the
tracks](#who-can-play-the-tracks)).

### Types

The type only sets the rules a Blend starts with. You can change every rule when you start it and later.

| Type | For | What it starts with |
|------|-----|---------------------|
| **Duo** | Two people | The usual rules. No guests; viewers don't count towards the two. |
| **Group** | Three or more people | The usual rules. |
| **Family** | A household | Maximum compatibility, clean music only, and one veto is enough to take any track out. |
| **Party** | Energetic music that flows | Maximum compatibility, 80 tracks, a smooth order, at most 2 tracks per artist and 1 per album, energy at least 55 and danceability at least 50. A new playlist only when somebody asks, not when tastes change. |
| **Discovery** | Music that's new to the people in it | Discovery mode, about 20% familiar music, a track that left stays away for 60 days, at least half new tracks with each refresh, music from outside the library on. |
| **Throwback** | Earlier years of everyone's listening | Nostalgia mode, a new playlist every month, only music someone knows. |
| **Genre** | Everyone's taste within the genres you pick | The usual rules; you pick the genres under **What's in it**. |
| **Temporary** | A Blend that ends on a date | A new playlist every day, and an end date you must set. |
| **Custom** | Setting every rule yourself | Custom mode: your own mix of sources. |

The usual rules: Balanced mode, everyone counts the same, 50 tracks, about 70% familiar music, at most 3 tracks per
artist and 2 per album, one version of each song, a track that left stays away for 14 days, tracks everyone can play, a
smooth order, a new playlist every Monday at 6:00 in the Blend's time zone, and again when someone joins, leaves or
their taste changes a lot. Voting is on without vetoes.

A Blend works with fewer people than its type is for (a Group of two, for example); its page says so.

### Roles

| Role | Can |
|------|-----|
| **Owner** | Everything: runs the Blend, hands it over, archives and deletes it. There is always exactly one. |
| **Administrator** | Changes the rules, invites and manages people, makes a new playlist. Makes guest links and changes settings unless the owner turns that off. Can't make or remove administrators, hand the Blend over or delete it. |
| **Curator** | Votes, suggests, adds, removes, pins and reorders tracks, approves suggestions. Makes a new playlist unless the owner turns that off; invites people if the owner turns that on. |
| **Participant** | Their taste counts. They vote and suggest unless the owner turns that off; the owner can also let them add tracks, approve, make a new playlist or invite. |
| **Viewer** | Listens along. Nothing about them is used, and they appear only in the list of who is in the Blend. |
| **Guest** | Takes part without an account, with the music they entered (see [Guests](#guests)). |

Only the owner changes what roles may do (Settings → **What roles may do**). Everyone but viewers and guests takes part
with their music: they can start challenges and reconstructions and join goals.

Some rights also need the server permission `blend.use` on the person's account (see below). A restricted user who is an
administrator of a Blend still can't make a new playlist, invite, change settings or manage people.

### Statuses

- **Active**: it refreshes as its rules say.
- **Paused**: it doesn't refresh by itself (Settings → **Paused**). Everything else works.
- **Archived**: kept as it is. Nothing changes until the owner restores it.
- **Ended**: its end date has passed. Restoring it needs a new date, or none.

In an archived or ended Blend people can still look at everything, leave, change their privacy choices and
notifications, and take back their own notes. The owner can still hand it over and delete it.

## Who can do what

Blend has one permission of its own, `blend.use`. Everything else uses permissions Sonara already has.

| Permission | Who has it by default | What it allows in Blend |
|------------|-----------------------|-------------------------|
| `library.stream` | Everyone who can listen: restricted and standard users, library managers, administrators, demo guests | Opening Blends, being invited, joining, looking, voting, suggesting, leaving; My taste |
| `blend.use` | Standard users, library managers, administrators | Starting Blends; in a Blend, as the role allows: making new playlists, inviting, making guest links, changing settings, managing people. Also needed to take a Blend over. |
| `playlists.create` | Standard users, library managers, administrators, demo guests | **Share as a playlist** |
| `collections.use` | Standard users, library managers, administrators | Collections the Blend shares with you, and saving its tracks to your own |
| `acquisition.request` | Library managers, administrators | Requesting music the Blend found that isn't in the library (without it, it goes on your wishlist) |
| `system.manage` | Administrators | The server's Blend settings and the list of every Blend |

Demo guests can't start, join or be invited to a Blend, and can't download a taste document.

## Turning it on

Blend is on by default. **Blends** in the account menu opens it. Its pages are **Blends** (yours, with invitations
waiting and archived ones), **Invitations**, **My taste** and **Settings**. Each Blend has the tabs **Overview**,
**Playlist**, **Participants**, **Musical compatibility**, **Discoveries**, **Votes and suggestions**, **History**,
**Challenges**, **Collections**, **Settings** and **My privacy**; tabs with nothing for you yet are left out.

Blends you're in are also in Your Library, like playlists: "Blend · 4 participants", with play and shuffle once there's
a playlist. You can pin one, move it into a folder or remove it from Your Library ("The Blend is hidden from Your
Library. You stay in it; its page has 'Show in Your Library'"). **Create Blend** is in Your Library's + menu, **New
Blend** is beside **New playlist**, Discover has a row of your Blends, and search has a **Blends** group with your
Blends by name.

### Your preferences

Blends → **Settings**. None of these change a Blend you're in already.

- **People may invite me by name** (on). Off: nobody finds you when they invite people, and whoever tries gets the same
  answer as for anyone who can't be invited. Links people send you still work.
- **What I share when I join**: what the switches start with when you join a Blend. Only what that Blend asks for starts
  on, and you choose again each time.
- **Notifications**: what new Blends start with, kind by kind (see [Notifications](#notifications)).
- **Quiet hours** (off, From and Until): notifications by email, push or chat wait until they end, in your time zone. In
  Sonara they arrive as usual.

### For administrators

Blends → Settings → **Server settings** (also Settings → **Blend**), with `system.manage`. They work while Blend is off.
Every setting and its range is in [CONFIGURATION.md](CONFIGURATION.md#sonara-blend-blend).

- **Blend is on for this server** (on). Off: Blend pages say it's off and nothing runs; nothing is deleted. Routes
  answer 409 `blends_disabled`, and search has no Blends group.
- **Invitation links** (on). Off: people can only be invited by name, and links that exist stop working.
- **Guests** (off). People without an account, through guest links. Off suspends the guests who joined; they come back
  when it's on again, until their date.
- **Music from outside the library** (on). Blends may look for new music at this server's discovery providers, which get
  artist and genre names and nothing else.
- **Compare how music sounds** (on). Off: comparisons use genres and artists only, without loading the library's sound
  index. For small machines.
- **Routine Blend notifications**: each at once (default), once a day or once a week. People can choose otherwise for
  themselves.
- Limits: people in one Blend, tracks in a playlist, Blends one person may own, hours between automatic refreshes,
  minutes between refreshes people ask for, Blend jobs at once, scheduled refreshes every 15 minutes, past playlists
  kept per Blend, days an invitation may work, guests in one Blend, days a guest link may work.

**Every Blend on this server** lists each Blend's name, owner ("Without their name" when the owner takes part
anonymously), status, how many people are in it, how many playlists it has, when it started and when it was last made.
Not its tracks, votes, notes or what anyone shares. **Delete** sends a Blend to its owner's recycle bin. The list isn't
shown while Blend is off.

Blend's work runs on the worker's `blend` queue (a worker consumes every queue unless you limit it). A schedule every 15
minutes, `blend.tick`, starts refreshes that are due (the ones waiting longest first), ends Blends whose date has
passed, closes invitations, suggestions and exclusions that ran out, ends guests whose time is over, and counts
anonymous votes. Similar-artist lookups are kept by each worker for up to an hour, or until the library changes. Blend
adds no environment variables.

## Starting a Blend

**New Blend** (`blend.use`) has five steps. Going back loses nothing.

1. **Type**: the type, a name, a description, an end date (needed for a Temporary Blend) and the time zone. Refreshes
   and "today" follow the Blend's time zone; it starts as yours.
2. **People**: people to invite by name with their role, a message with the invitations, **Also make a link** for people
   with an account here who aren't in the list (see [Inviting people](#inviting-people)), and **Allow guests** where the
   server allows them.
3. **Rules**: the rules (see [How the playlist is made](#how-the-playlist-is-made)), voting, and **What it asks of
   people**: the switches you propose. Asking doesn't turn anything on; each person decides when they join.
4. **What you share**: starting a Blend is joining it, so you choose your own switches. You start it under your name;
   once at least three people's taste counts, you can take part without it under My privacy.
5. **Review**, then **Start the Blend**.

The first playlist is made when someone joins, or when you ask for it (**Make the first playlist**). One person may own
20 open Blends by default; archived and ended ones don't count.

## Inviting people

Participants → **Invite more people**, with the right to invite. You can give the roles your own role allows:
participant or viewer with the right to invite, curator if you also manage people, administrator if you also manage
administrators, never owner.

- **By name**: search people of this server by username or display name. They get a notification and find the invitation
  under **Invitations**.
- **By link**: for people who have an account here (a group chat, for example). You choose the role, how long it works
  (up to the server's **Days an invitation may work**) and how often it can be used (once by default; "As long as
  there's room" is possible). **The address is shown once**: Sonara keeps only a hash of it.

**Invitations waiting for an answer** lists yours (everybody's for people who manage members). **Ask again** starts the
time anew and notifies the person again; for a link it makes a new address, and the old one stops working. **Take back**
ends an invitation; whoever joined with it stays.

Nobody learns that someone declined or takes part without their name: both look like someone who hasn't answered.
Inviting someone who can't be invited (no such person, a turned-off account, someone who doesn't want invitations,
someone who is in the Blend already) always gives the same answer: "This person can't be invited."

A link stops working when it runs out, is used up or taken back, when the Blend is archived, and when whoever made it
leaves or may no longer invite. Every link that doesn't work gives the same answer, without saying why.

## Joining

Open the invitation (from the notification, **Invitations** or the link). Being invited shares nothing, and looking at
an invitation shares nothing. You see who invites you, the Blend's name, who is in it (those who show their name), how
full it is, and its rules in plain words: the mode, how people count, familiar or new, who can play the tracks, how
often it's made, voting and extensions.

**How you take part**:

- **With my taste**: your music counts, by the switches below.
- **Only listen along**: as a viewer. Nothing about you is used, whatever the switches say. You can change it later.

**What you share**: each switch says whether the Blend asks for it. A switch starts on only if the Blend asks for it and
your own defaults allow it.

| Switch | What it shares | Default |
|--------|----------------|---------|
| **Favorite artists** | Artists you like or play a lot | On |
| **Favorite tracks and albums** | Tracks and albums you like, rate or play | On |
| **Genres and sound** | Genres, moods, languages, decades and how your music sounds | On |
| **Listening history** | What you played. Off: only your likes, ratings and preferences count. | On |
| **Listening statistics** | Numbers about you: your share, plays and listening time | On |
| **Your name beside tracks** | Off: your taste still counts, without your name | On |
| **Earlier years** | Music from more than 12 months ago, such as forgotten favorites | On |
| **Musical compatibility** | Scores that compare your music with other people's | On |
| **Clean or explicit preference** | Whether you prefer clean or explicit versions | On |
| **Private listening sessions** | Plays from private sessions started since 1.14 | Off |
| **Modules** | Extensions of this server may work with your taste, without your name | Off |

With favorite artists, tracks and genres all off, the Blend gets nothing about your music; the dialog offers to join as
a viewer instead.

- **Take part without my name**: offered once at least three people's taste counts. You appear as "Participant" beside
  tracks, votes and notes. See [Who sees what](#who-sees-what) for its limits.
- **Only use my listening from today on**: earlier listening doesn't count. You can pick another day up to today.

The preview beside the switches shows your own data as this Blend would get it with these choices: your name or "without
your name", artists, tracks, albums, genres, decades, languages, moods, forgotten favorites, how many things you dislike
(counted, never named), your numbers and the time your history covers. Only you see it, and looking at it shares
nothing. When Sonara doesn't know your taste yet, **Work out my taste now** starts it.

**Join** (or **Join as a viewer**). When the Blend changed what it asks for while you were deciding, Sonara says so and
asks you to look again. When there's no place left, you can't join until someone leaves or the owner makes room.

**Decline** tells nobody, and you aren't notified of invitations to that Blend for 30 days.

A Blend can ask for more later. You keep sharing what you shared until you confirm the new request under My privacy.

## My privacy

Each Blend's **My privacy** is yours alone: nobody else can read or change it, whatever their role.

- **Now**: what others see of you in this Blend, in sentences.
- **What you share**: the same switches as when joining, anonymity and "from today on". Each change counts at once, also
  in an archived Blend and for what is stored already: reasons, names and notes are written from today's switches
  whenever they're read, and scores and other numbers worked out from more than you share now are deleted. The others
  only see that the playlist is made again. Sharing less always works. When the Blend asks for more, you keep sharing
  what you shared until you **Confirm my choices**.
- **Your record**: every choice you made in this Blend, with when it was given and when it was replaced.
- **Notifications**: see [Notifications](#notifications).

Turning **Listening statistics** or **Musical compatibility** off takes back your own numbers and scores. What others
found through you stays until you turn **Your name beside tracks** off, or stop sharing what it rests on (your
favorites, genres or listening history).

Viewers have no My privacy page: nothing about them is used.

## How the playlist is made

A job on the server makes the playlist from what each person shares: their favorites, what they played, their likes,
ratings and hides, and their version preferences. Nobody else's listening is used, not even as "popular" or "similar
listeners".

### Where taste comes from

Sonara keeps a taste profile for each person, made from their own listening and kept current by itself (new plays count
within about six hours). It reads [Time Machine](TIME-MACHINE.md)'s counts once your history is counted, else the last
12 months. Imported listening history counts only as its import's **Count for recommendations** says, Time Machine's
exclusions apply, artists you hide on your public profile are left out with their tracks, and plays from private
sessions count only with that switch. Little known about something means "can't say", never "you don't like it".

Someone with little listening in Sonara yet counts less: their taste counts in compatibility scores from about 50 plays
or 10 likes. Until then their likes and similar music count more for them in the playlist, and the playlist says so.

### Modes

| Mode | Makes |
|------|-------|
| **Maximum compatibility** | Tracks everyone is likely to enjoy. A track counts as much as the person who likes it least. |
| **Balanced** | Shared favorites and each person's own. |
| **Discovery** | Mostly music the participants don't know yet: at most 40% known music. |
| **Comfort** | Only music someone here already knows and likes. |
| **Equal representation** | Takes turns, so everyone gets the same share. |
| **Experimental** | Music that connects different tastes, first. |
| **Nostalgia** | Music from earlier years of everyone's listening. Without chosen years: what people played in earlier years and releases from at least five years ago. |
| **Custom** | Your own mix of sources: shared favorites, each person's favorites, recently enjoyed, forgotten favorites, similar artists, related recordings, new to everyone, connecting tastes and something different, each with its weight. |

### How people count

| Weighting | Means |
|-----------|-------|
| **Equal** | Everyone counts the same. |
| **Compatibility first** | People whose taste is close to the others' count more. |
| **Listening history** | People who listen more count a little more, at most twice. |
| **Round robin** | Picks are made for one person after the other. |
| **Host first** | The host's taste counts most. Nobody else is guaranteed a share. |
| **Least represented first** | Whoever got least in the last playlists counts more now. |
| **Custom** | You set how much each person counts (0 to 10, in Participants). Nobody is guaranteed a share. |

Apart from Host first and Custom, everyone whose taste counts gets at least half an equal share of the tracks made for
everyone.

### Rules

Settings → **Rules** (with the right to change settings):

- **Length**: 10 to 500 tracks (at most the server's limit), or 30 to 1,440 minutes.
- **Familiar music**: how much of each person's part is music somebody in the Blend knows, where there is enough. It
  holds for each person's part, so a newcomer's or a guest's own favorites come in too.
- **Music nobody here knows yet** (on). Off: only music someone in the Blend already knows.
- **Music that connects tastes** (on): tracks between what different people like.
- **Music from outside the library** (off): suggestions found through this server's music services; nothing is
  downloaded by itself. Needs the server's switch.
- **Who can play the tracks** (see below) and **Order**: Smooth (neighboring tracks fit in tempo, key and energy),
  Shuffled, Alternating (takes turns between participants) or Best matches first.
- **Variety**: tracks per artist and per album at most, days before a track that left comes back (0 to 365), and how
  many tracks are new with a refresh, at least and at most (pinned tracks always stay).
- **One version of each song** (on). Off: a live version and the studio one may both be in it. **Two versions when
  people clearly prefer different ones** (off: the version the group as a whole prefers). **Versions left out**: kinds
  of versions, such as live or remixes.
- **What's in it**: **Clean music only** (explicit tracks stay out; a clean version is used where there is one), genres
  to include or leave out, artists left out, languages, **Only recently added music** (added within a number of days),
  **Look back at earlier years** (from a year, to a year) and **Sound** (energy and danceability at least, a tempo
  range; only for tracks whose sound was analyzed).
- **Made again by itself when**: see [Refreshing](#refreshing).
- **Collections**: see [Collections and the watchlist](#collections-and-the-watchlist).

New rules make the playlist out of date and refresh it. When two people edit the settings at once, the page keeps your
edits and says what the other person changed.

**Try other rules** (beside the current playlist) makes a playlist only to look at: with the Blend's own rules, or with
other ones if you may change settings. It shows what would come and what would leave, and each person's part. It changes
nothing, only you see it, and it's kept for 30 minutes.

### Who can play the tracks

| Choice | Means |
|--------|-------|
| **Everyone can play it** (default) | Only tracks every participant may and can play. |
| **Whoever is listening can play it** | Each person sees the tracks they can play. |
| **At least one person can play it** | Others see the tracks they can't play as references. |
| **Known to a music service** | Also tracks that aren't in the library but can be found outside. |
| **Doesn't matter** | Any recording, playable or not. |

Tracks your library restrictions hide are left out for you and counted ("Some tracks aren't available to you"), never
named. When you can't play a recording but can play the same one from another release, or another version of the song,
you get that one in its place, marked as such; votes, notes and exclusions stay about the Blend's recording.

### Why these tracks?

Every track says why it's there, such as "You and Ana like this", naming only people who show their name beside tracks.
**Why these tracks?** shows each person's part of the tracks made for everyone against the part the weighting gives
them, and the rules the playlist was made with. Parts are shown for you and the people who share their numbers and their
name; when only one person would be missing, nobody's part is shown, since the rest would give it away.

The playlist also says what held it back, for example:

- "The participants' tastes have little in common, so this leans on each person's own favorites."
- "There weren't enough fitting tracks, so the playlist is shorter than you asked for."
- "Some participants' latest listening isn't counted yet."
- "Some participants have little listening in Sonara yet, so likes and similar music count more for them."
- "For some participants only the last 12 months of listening are known, because Time Machine is off."
- "Some tracks haven't been analyzed yet, so their sound couldn't be compared."
- "Participants with a turned-off account aren't counted."
- "Music from outside the library is turned off on this server."
- "An extension didn't answer, so Sonara's own way was used." (`module_failed:<key>`)

### When it can't be made

When a new playlist can't be made, **the last one stays**, and the Blend says what went wrong and what to do:

| Problem | What to do |
|---------|------------|
| Nobody shares enough | Invite someone, or change what you share under My privacy. |
| No track fits the rules | Loosen them, or add music to the library. |
| The library is empty | Add music, then ask for a new playlist. |
| A temporary problem | Sonara tries again with the next refresh; you can also ask now. |
| The worker stopped while it was working | Try again when it's running. |
| The worker is an older version | Ask the server's administrator to update it. |
| Something else failed | Try again. If it keeps failing, ask the administrator to look at the worker's log. |

After a failure you can always try again at once. The owner and administrators get one notification per cause.

## Refreshing

A Blend makes a new playlist:

- on its schedule: **Only when asked**, **Every day**, **Every week** (on a weekday) or **Every month** (on a day),
  around an hour, in the Blend's time zone;
- when **Someone joins**, **Someone leaves**, **Someone's taste changed a lot** or **New music arrives in the library**,
  as its settings say (the first three are on by default);
- when somebody asks: **New playlist now** (with the right to make one);
- when a workflow asks.

Automatic refreshes come at most once an hour by default (the server's **Hours between automatic refreshes**), and
people can ask again 5 minutes after the last one (**Minutes between refreshes people ask for**). A Blend has one
playlist on its way at a time, however many people ask. When someone joins or leaves, the settings change or somebody
asks while one is being made, that one stops and a new one follows.

Between refreshes the Blend says what changed since the playlist was made: "Since this playlist was made: someone
joined, new music. The next playlist takes it in." The reasons are: the Blend was created, scheduled refresh, someone
joined, someone left, tastes changed, new music in the library, asked for, started by a workflow, settings changed (also
when someone changes what they share, without saying who), votes, tried again.

Votes, exclusions, pins and added tracks are kept with every new playlist. **Paused** stops automatic refreshes.

## Shaping the playlist

The Playlist page has two parts: **Added by people** first, in their order, then **Made for everyone**.

- **Add tracks** (curators, and people the owner allows) searches the library and adds tracks to the added ones at once,
  with a note and optionally without your name. Drag them to reorder, or use Alt with the arrow keys. A track a veto, an
  exclusion or a rule keeps out isn't added, and Sonara says so without saying whose it was. Added tracks count against
  the server's **Tracks in a playlist**.
- **Pin** keeps a generated track in every playlist until somebody unpins it. A veto removes the pin too.
- **Remove** takes an added track out for good, or a generated one out of the current playlist (a later playlist may
  pick it again; to keep it out, leave it out).
- **Leave out of this Blend**: a recording, every version of a song, an artist, a genre with its subgenres, a language,
  a kind of version or explicit music, always or until a day. Leaving out **for me** needs only the right to vote and
  shapes the next playlists from the next 15-minute tick on; nobody learns it exists. Leaving out **for the Blend**
  needs the right to change settings and acts on the current playlist at once. Both are listed under Votes and
  suggestions.
- **More like this** and **Less like this** steer every later playlist towards or away from the track's artists and
  genres, each person's voice once, until they take it back.
- **Suggest another version** offers another version of the track (see [Voting and
  suggestions](#voting-and-suggestions)).
- **Notes**: one per person and track, readable by everyone in the Blend.

Every change to added and pinned tracks acts on the current playlist at once.

## Voting and suggestions

People who may vote react to tracks: like, love, dislike or skip, and "more" or "less like this". Reactions count in
this Blend only. Each vote can also be used once for your own recommendations: a like becomes a favorite, a dislike or
veto hides the track from your recommendations, "more" and "less" go to Discover. Taking the vote back doesn't undo
that.

The Blend's rule (Settings → **Voting**, **Vetoes and approval**) decides what votes do:

| Rule | Decides |
|------|---------|
| **No vetoes** | Nothing; votes only influence the next playlist. |
| **One veto is enough** | A track leaves as soon as one person vetoes it. |
| **Enough negative votes** | A track leaves when enough people dislike or veto it: a number of people or a share of them. |
| **More than half must approve** | Rejected as soon as that can't happen anymore. |
| **Everyone must approve** | One vote against rejects. |
| **The host must approve** | The owner's vote. |

**Votes decide on** suggestions, discoveries (with suggestions) or everything. A veto acts at once on the current
playlist, every later one and on suggestions; the track comes back when the veto is taken back. With an approval rule
for everything, generated tracks stay while the vote is open (7 days by default, 1 to 90); rejected ones, and ones
nobody decided on in time, are missing from the next playlist. Likes aren't approvals. Who may vote is counted when the
votes are counted: someone who leaves takes their votes along, and someone who joins is asked too.

**Suggest tracks** (with the right to suggest) offers a library track or something the Blend discovered, with a note and
optionally without your name. **Suggest another version** offers another version of a track in the playlist, when Sonara
knows the two are the same song. A suggestion is open for the voting time; each person may have 50 open ones. People who
may approve decide at once; where suggestions are voted on, approving and rejecting are votes, and suggesting is your
vote for it. An approved track joins the added ones as "Suggested by …"; an approved version takes the place of the one
it replaces. A rejection never says who.

**Votes without a name.** A vote is anonymous when you ask for it, and always when you take part without your name or
don't show it beside tracks. Until the next tick (at most 15 minutes) only you see it; then it counts, with everything
that follows from it. Nothing else about the Blend changes when it's cast. Changing it or taking it back waits the same
way. With two people voting, the other one knows whose vote it was, and the page says so beside the button. The owner
can turn anonymous vetoes off (**Vetoes without names**).

Votes and suggestions list the rule in sentences, open and decided suggestions, and what is left out for you and for the
Blend.

## Discoveries

After a playlist is made, a Blend looks for music new to everyone in it, at most once a day: from the library, from what
Discover found for participants, and, when the Blend and the server allow it, from the server's discovery providers.
"New to everyone" goes only as far as people share what they played. **Look for new music** (with the right to make a
new playlist) starts a search now.

Each discovery says where it came from and where it is (new, added, requested, available, rejected), and how many people
like it (totals only). From a discovery you can:

- vote on it, where the rule covers discoveries;
- **Turn it down** for the Blend: it isn't offered or picked here again (with the right to approve, or for any voter
  under "One veto is enough"). Nobody is told who;
- **Not for me**: Sonara doesn't suggest it to you anywhere; the Blend isn't told;
- **Put it on my wishlist**; the Blend isn't told;
- **Request it**, when it isn't in the library: see below.

**Requesting music.** Always as the person who asks, with their permission, limits and quality rules, through
[Collections](COLLECTIONS.md)' requests. There is one request whoever asks and from however many Blends. Without
`acquisition.request` it goes on your wishlist. The others only see that it was requested. **Nothing is downloaded
unless the server's acquisition rules allow it.**

When something a Blend waited for arrives (by request, import or scan), its discovery becomes available, the playlist is
out of date and people are told once. A track of the playlist that can't be played anymore is said once too (not when
more than five go at once, which means a drive or storage location is gone). Merged tracks, artists and genres are
merged in Blends too.

## Collections and the watchlist

The **Collections** tab links ordinary [collections](COLLECTIONS.md) of the Blend's owner to the Blend:

| Role | Holds |
|------|-------|
| **Shared favorites** | Tracks everyone in the Blend likes (fills itself) |
| **Discoveries** | Music the Blend found that's new to someone in it (fills itself) |
| **Watchlist** | Music people in the Blend want that isn't in the library yet |
| **Album** | An album you want to have completely |
| **Artist** | An artist whose releases you want to have |
| **Genre** | Everything in the library in one genre |
| **Archive** | Every track that was ever in the Blend's playlist (fills itself) |
| **Curated** | Tracks you pick together |

Curators make one in the owner's name; the owner can also link one of their own. A Blend has at most one shared
favorites, discoveries, watchlist and archive collection, and at most 30 collections. The self-filling ones follow
**Keep shared favorites**, **Keep discoveries** and **Keep tracks that left in an archive** (all on); what someone took
out stays out.

Everyone in the Blend reads them on this tab, each only the recordings they may see. They are also shared in Collections
with the participants as they come and go, but not with people whose library is restricted, people without
`collections.use` or anonymous participants, and with nobody while the owner is anonymous. When the Blend gets a new
owner, collections made for it go with it (with monitoring and requests turned off); one the old owner linked stays
theirs. Deleting the Blend keeps the collections and ends the shares. Removing an item never deletes a file.

**The watchlist** holds what people want that isn't in the library. Anyone who may suggest adds to it; the first item
makes it and needs a curator. Its mode, chosen by the collection's owner, decides what Collections does with it, within
the server's monitoring and acquisition settings and the owner's own permission:

| Mode | Does |
|------|------|
| **Off** (start) | Nothing is searched for or requested. |
| **Suggest** | Sonara looks for sources. You decide what to request. |
| **Wishlist** | What's wanted goes on your wishlist. |
| **Ask** | What's found is requested and waits for approval. |
| **Auto** | What's found is requested right away. |

Requests from the watchlist are made in the owner's name.

**Save to my collections** (on a track list) puts recordings into a collection of your own; nobody in the Blend learns
of it.

## Your copy and sharing

**Keep it in my playlists** (off) puts a private playlist in your library that follows every new playlist with the
tracks you can play. Changes by hand arrive within a quarter of an hour. You can rename, move, download and delete it,
not edit or share it. It shows the covers of its tracks, never the Blend's cover. Each update's revisions are in
[Vault](BACKUPS.md). Turning it off asks whether to keep it as an ordinary playlist of yours or delete it (to the
recycle bin); deleting it stops keeping. Not for demo guests.

**Share as a playlist** (`playlists.create`) makes an ordinary playlist of yours with the tracks of the current playlist
you can play, in its order, shared with the participants you choose (people with an account whose name you can see), as
viewers or collaborators. It doesn't change with the Blend.

A playlist that became ordinary (you left, turned keeping off, or the Blend was deleted) loses any cover the Blend drew,
so nothing you share or copy carries other people's initials.

## Past playlists and history

The **History** tab has **How it changed**, **Statistics**, **Influence**, **Blend Rewind** and **Time Machine**.

**Past playlists.** The newest 30 playlists (the server's **Past playlists kept per Blend**), the last one of every
month and the ones marked to keep stay. Each says what came and what left with it, and the rules it was made with.
Curators can keep the current playlist as it is now, or mark an older one to keep (at most 100 per Blend). **Save as
playlist** makes an ordinary private playlist of yours from one; recordings outside the library get an empty place that
fills when they arrive. What you see in a past playlist follows your restrictions and everyone's switches as they are
now.

**How it changed** shows musical compatibility over time (a chart with a table, and a readout you can move along with
the keyboard), artists and genres that became shared here, what someone plays clearly more or less of than the year
before, what people found through each other and liked, and milestones (plays, shared favorites, months, years,
compatibility).

**What it looked like on a day** (Time Machine tab) shows the playlist as it was at the end of a day, in the Blend's
time zone, from the day the Blend was made. When old playlists are gone, Sonara shows the tracks it still knows, without
order and reasons, or the nearest playlist, and says so.

**Reconstruct a time** makes a playlist of what the participants listened to then, from their own [Time
Machine](TIME-MACHINE.md): when the Blend was made (30 days either side), six months ago, a year ago, or a month,
season, year or range you choose. Choose what it's about: what at least two people played a lot, that and then
everyone's own favorites in turns, everything at least two played, or what was shared then and nobody played for six
months. Only people who share their listening history, earlier years and favorite tracks are read, and only people who
take part with their music can start one (not viewers). The latest 10 are kept; the same time and focus replaces the
earlier one.

**A reconstruction was never the Blend's playlist**, and it always says so: "Reconstructed from listening history, not a
past playlist". It also says how much of that time the history covers: whose listening is in it out of how many take
part, and for how many of them the history covers all, part or none of that time (counts only, never who). Nothing is
filled in for time the history doesn't cover. It's counted again when somebody withdraws or leaves.

Drawn covers never reach a playlist you can share: kept copies show their tracks' covers, and saved or shared playlists
are ordinary ones.

## Covers

Settings → **Cover**, with the right to change settings:

- **Album covers** (default): up to four covers from the playlist, put together in each person's browser from covers
  they may see. No picture is stored.
- **Drawn layouts**: **Initials** (of everyone who shares their name in the Blend), **Artists** (up to four artists from
  the playlist) or **Colors** (the colors of the playlist's covers and the name), with or without the title. A preview
  shows the picture before you choose it.
- **A design**: one of your Blend cover designs (see below).
- **An upload**: JPEG, PNG, WebP or GIF up to 20 MB. Sonara turns it upright, makes it at most 1,600 pixels and leaves
  out what cameras write into files.

A drawn cover is one picture for everybody. It shows only albums and artists every participant may see, and initials
only of people who show their name (the others are counted, "+2"). It's drawn again when what it shows changes, never
over an upload. **When someone leaves, takes part without their name or hides it, a cover with initials is deleted at
once and drawn again without them.** The name is written on covers in Latin and Cyrillic letters; other names are left
off the picture.

**Designs** are a template kind, **Blend cover** (`blend_artwork`), applied from the templates page. A design is data
only: a layout (grid, row, circles or plain, 1 to 16 tiles), what fills the tiles (covers, artists or initials), a
background (from the covers, the main genre, the participants' colors or fixed colors) and the title. You can keep up to
50; a Blend that uses one keeps its own copy. The official designs are **Record shelf** (six covers side by side like
records on a shelf, with the name across the top), **Round table** (a circle with the initials of everyone who shares
their name, in their colors; everyone else is counted) and **Gig poster** (the name in large letters on the colors of
the main genre).

A Blend can also use a module's cover (see [Extensions from modules](#extensions-from-modules)); it's drawn again with
each new playlist.

## The Visualizer

With [Sonara Visualizer](VISUALIZER.md) (Sonara 1.16.0 and later), **Visualizer for this Blend…** in the menu of the
Blend's playlist chooses what the Visualizer shows while you play from the Blend, just for you. Who may change the
Blend's settings can also **Share a look…** with everybody in it: a preset or a collection of presets shared with the
server, or colors. How strong it is and the music video stay each person's own.

- What you chose for the Blend yourself comes first, and so do your own rules that say otherwise.
- **Show it to me** off: your own settings decide while you play from the Blend. Nobody else is told.
- While the Blend is archived or has ended, its look isn't used; it comes back when the Blend is restored.
- **Stop sharing** takes it away for everybody.

See [A Blend's shared look](VISUALIZER.md#a-blends-shared-look).

## Musical compatibility

**Musical compatibility** (in Blends with more than one person) gives a score from 0 to 100 for how similar the
participants' music is. It's about music, not about people. Only people whose **Musical compatibility** switch is on are
compared, and nobody is told who turned it off.

- **The score** is the mean of the pairs that have one, with the least and most similar pair beside it (not in a small
  group where one person isn't named).
- **Categories**: artists, tracks, genres, subgenres, eras, sound, languages, listening habits, versions and discovery.
  Each says what it rests on: listening (**measured**), audio analysis or a module (**estimated**), or likes and answers
  only (**chosen**).
- **Pairs**: the pairs you may see (both named to you), yours first, with what both have.

**No score is made from too little.** You see "not enough data yet" and why: too few people, not compared yet, too
little listening (a score needs about 50 plays or 10 likes on both sides), too few categories, or someone shares less
since. A category without enough information is left out; missing information never counts as different taste.

**What your tastes have in common** lists tracks, artists, albums, genres and subgenres two or more people enjoy, one
song in different recordings, what one person enjoys and others don't know, which of that fits the others' taste and
why, **What connects your tastes** (a shared genre, an artist in both, covers, remixes, collaborations, a similar sound)
and **Where your music differs**. **Play** and **Save** work on its lists.

Comparing is done by a background job after something changes; opening the page never compares. Every day with a change
keeps its point, and points are never computed again, so an import or a new method doesn't rewrite the past. The
server's **Compare how music sounds** off compares genres and artists only.

To leave compatibility: turn **Musical compatibility** off under My privacy. Your scores are deleted, and the score is
worked out again without you.

## My taste

Blends → **My taste** shows what Sonara knows about your own music: what it rests on (Time Machine, the last 12 months,
or likes only), your music now beside the long term, artists, genres, decades, languages, moods, sound, versions,
habits, and "not enough yet" where that's so. Only you can read it, and opening it shares nothing. **Build again** works
it out anew (6 times an hour).

**The taste document** (`sonara-taste-<date>.json`) is for taking part as a guest in a Blend on another server: you
upload it there yourself; servers exchange nothing. You choose what goes in (artists, tracks, genres, history, earlier
years, clean or explicit preference) and how long it's valid (30 days by default, up to 366). It holds weights that tell
an order, never plays, counts, listening dates, dislikes, file details, your name or account, or ids of this server's
music. At most 512 KB.

**Extensions of your taste** lists taste extensions from modules (see [Extensions from
modules](#extensions-from-modules)). Each person turns them on for themselves, and your taste is then worked out again.

## Statistics and what you found through each other

**What counts as a play**: one started from the Blend or from your kept copy, of a recording that was in the Blend's
playlist at that time (up to 12 hours after it left, for a queue that goes on). Something put into the queue by hand
doesn't count, nor do plays from [Subsonic apps](SUBSONIC.md), which don't say where they started. Only people who share
their listening history and statistics are counted, from the day they joined (or their "from" day), the last 12 months
without **Earlier years**, without private sessions unless they share them. Viewers are never counted.

**Statistics** (all time, a year, a month or the last days, in the Blend's time zone): plays, listening time, the most
played tracks, artists and genres, months, and each person's plays, part of the playlist, added tracks and votes. It
says how many people are counted ("3 of 4 participants"). People who aren't named to you are added up as "others"; in a
small group where that would give someone away, only your own row is apart. Anonymous votes are in no number. Cards from
a statistics extension appear below, asked once a day.

**Together**, on the same page since 1.15.0, has numbers about all of you and never about one person: the genres you
played from the Blend month by month, the kinds of recordings, how much of the playlist was played, what you found
through each other and whether it was liked or played again, how evenly the playlist comes from everybody, and
milestones. Each of these numbers needs three people with a part in it, because of two each could work out the
other's. With fewer, as in a Duo, the part says so and stays empty.

[Sonara Insights](INSIGHTS.md) counts your own listening, not the Blend's. A [card](INSIGHTS.md#cards) made there can show
you this Blend's numbers, but it can't be shared: the others didn't agree to that.

**Influence** (a daily job) shows what the Blend showed someone from somebody else's taste:

- **Confirmed**: something that happened in the Blend. "Ben first played this from the Blend. It came from you." A first
  play needs the listener's whole history (earlier years on, no "from" day).
- **May have**: a guess, always worded "may have": a first play somewhere else within 30 days after the Blend had it, or
  someone playing more of an introducer's main artist or genre than before.

The person something came from must show their name beside tracks.

Everything here follows the switches as they are now: someone who turns statistics off, leaves or is removed is out of
every number, past recaps and challenges at once.

## Blend Rewind

**Blend Rewind** recaps a month, a year or all time, like your own [Rewind](LISTENING.md): listening time, variety, the
top track, artist and genre, and cards of its own: shared tracks, discoveries, unexpected favorites, genres you got into
together, compatibility, contributions and forgotten shared favorites. Cards without enough behind them are missing, and
it says how many people are counted ("3 of 4 participants").

Months and years that are over are made a few hours after they end, in the Blend's time zone, and then stay. The running
ones are made when someone looks, at most every 6 hours. A Blend that reaches its end date gets its all-time Rewind. A
recap can still be made in an archived Blend.

## Challenges

Challenges are optional games. Nobody is in one until they start it, there is no timer, each quiz can be answered once,
and nothing counts for Rewind's high scores. **They don't change normal playback.** A question's clip pauses what was
playing, and your music goes on where it was when the clip stops or ends, or when you leave the question. A clip never
counts as a play.

| Challenge | Asks | Needs |
|-----------|------|-------|
| **Who added it?** | who put a track into the playlist | three tracks added with a name |
| **Who plays it most?** | who listens to an artist the most | two people who share listening history and artists |
| **Which one do you share?** | which of four tracks two people like | favorite tracks |
| **Find the original** | the original recording among other versions | songs with a known original |
| **Guess the song** | a track of this Blend from a few seconds of it | FFmpeg on the server |
| **Will they like it?** | what someone said about a track | three votes with a name |
| **Questions from extensions** | what the Blend's challenge extensions write | such an extension, and people who share with modules |
| **Find tracks everyone likes** (goal) | tracks everybody likes, since it was made | voting on |
| **Explore a favorite genre** (goal) | different tracks of someone's favorite genre you played since you joined | that person's genres; you share history, statistics and genres |

A quiz has 3 to 10 questions; difficulty sets the clip length (Easy 15 seconds, Normal 10, Hard 5, Expert 3). Clips have
a text alternative. People in questions are named, so they must show their name and share statistics, and can't be
anonymous. Questions only use music everyone in the Blend may see. A Blend has at most 20 open challenges.

Only people who take part with their music start challenges and join goals. Viewers can play a quiz for themselves, and
only they see how they did. When a kind isn't possible now, the page says what's missing ("It takes at least three votes
by people who show their name and numbers."). A challenge about somebody who withdraws loses those questions, for
everyone, and disappears when none are left. Whoever made a challenge, or people who may change settings, close or
delete it.

## Guests

Guests take part without an account, through a link. Two switches let them in, both off by default: the server's
**Guests** and the Blend's **Allow guests** (when starting it, or Settings → **Guests**). Guests count as participants
towards the Blend's size.

### Guest links

Participants → **Make a guest link** (the owner, and administrators unless the owner turns that off). Choose how long it
works (7 days by default, at most the server's **Days a guest link may work**) and how often it can be used (1 to 50;
the page suggests once). A Blend can have 10 open links; a Duo can't have guests. **The link is shown once.**

A link's time is the last moment to join **and** the end of every guest who joined with it, never after the Blend's own
end. A link works only while whoever made it may make guest links: it stops while they may not and works again when they
may. It closes for good when they leave, are removed or get a role without guest links. **Take back** a link and nobody
joins with it anymore; guests who did stay.

The guests list shows each guest's name (always with "(guest)" behind it), until when they stay, the day they were last
seen, and whether they entered music (never what). **Remove** ends a guest's access now and deletes their name, what
they entered, their ratings and votes.

### What guests do

A guest opens the link (a page at `/blend-guest`, outside the app, with no sign-in), sees the Blend's name, cover, end
date and whether it's full, and agrees before anything is stored. Then they:

- enter a name (up to 32 characters, shown with "(guest)"), or **Stay anonymous**;
- choose **Show my name beside tracks** and **Compare my music with other people's** (both off until they turn them on);
- tick **Remember me on this device**, or not (off: they can't come back after closing the tab);
- enter music: artists and genres they like, a few answers (music you know or new to you, calm or energetic, originals
  or remixes too, explicit lyrics, decades, languages), a list of tracks (one "Artist - Title" per line, or a CSV or M3U
  file; up to 500 tracks, only titles and artists are kept), or a taste document from their own Sonara;
- see the playlist's titles, artists, albums and covers, and which tracks are there for them;
- rate tracks from 1 to 5. Where guests vote, 1 and 2 are a dislike in the Blend, 4 a like and 5 a love; elsewhere a
  rating only tells their taste;
- approve or reject what's being voted on, where guests vote (the owner can turn that off), and see how their votes
  ended: never who voted how, or how many.

Guests **can't** play or download anything, search, see who is in the Blend, see scores or other people's votes, suggest
or veto. They see what the Blend's owner may see, without explicit tracks where the Blend leaves them out.

**Leave and delete** ends their part at once and deletes their name, everything they entered, ratings and votes. It also
works after the Blend ended and while guests or Blend are off.

### When guests end

- At their link's time, or the Blend's end. An expired guest can't do anything more and is deleted by the next tick.
- When they leave, or the host removes them.
- When the Blend's **Allow guests** is turned off: its links close and its guests are removed with everything they gave.
  The server's **Guests** off only suspends them.
- When the Blend is deleted, before it goes to the recycle bin, and when a backup of the whole server is restored.
  Guests and links never come back from the recycle bin or a backup.

### Guests' privacy

- **What the host sees**: the guests list above. For an anonymous guest: "Participant", no color, no day they were last
  seen or joined, not whether they entered music, and they're listed after the others. What an anonymous guest enters or
  rates counts from the next tick on, so the playlist isn't marked out of date the moment they do.
- **What other participants see**: that a guest joined and left, and, by the guest's own switches, their name beside
  tracks, named likes and votes, and shared artists.
- **What stays private**: nobody gets the list of what a guest entered or uploaded. Typed artist names aren't looked up,
  so no answer says whether the library has an artist. The audit log says that a guest joined, without their name,
  address or id.
- **Deleted**: leaving, removal and expiry delete the name, entries, ratings, votes and scores. The page says: "Backups
  this server made before may keep a copy until they're replaced."
- **A forwarded or stolen link** works for whoever has it; that's what a link is. Limit its uses, keep its time short,
  take it back and watch who came. It can't be used to take over a guest who joined: joining makes a new guest. The
  token is behind `#` in the address, which browsers don't send to the server; the page takes it out of the address at
  once and sends it in the body. The browser's own history may still keep the address as it was first opened.
- **A stolen guest token**: someone who can read that browser's storage can act as that guest until their date. They see
  the same titles, what the guest entered and their votes, and nothing of the app. Without **Remember me on this
  device** it's kept only for that tab. Either side can end it: **Leave and delete**, or **Remove** by the host.
- **What a playlist says**: an artist a guest named who turns up in a later playlist is in the library. That can't be
  avoided when their taste is to count.
- Cover links guests get are signed and don't expire.

Proxies in front of Sonara should keep guests' tokens out of their logs: see
[INSTALLATION.md](INSTALLATION.md#4-reverse-proxy).

## Who sees what

- **People outside the Blend**, administrators included, get "not found". Administrators have the list of every Blend
  (name, owner, status, size, dates) and nothing in it.
- **People in it** see who is in it (those who show their name, the owner first, then in the order people joined, then
  those without a name), the playlist as their own restrictions allow, reasons, votes and notes by the switches of the
  people they're about. What someone shares is in no list.
- **Names** appear only as people chose: anonymous people are "Participant" everywhere, and reasons mention someone only
  while their **Your name beside tracks** is on. In small groups where leaving out one name would give it away, reasons
  that rest on tastes name nobody but you, and numbers are added up.
- **Your own data** (My privacy, My taste, your exclusions, your notification choices) only you see.

**Taking part without your name has limits.** Your role and whether you're a guest still show, which in a small Blend
can tell who you are. Someone who joins without a name gets an id that says nothing about when they joined, and lists
put them after the named people. But turning anonymous later only hides your name from then on: people who saw the list
before may remember it. In a Blend of two, the other person knows whose anonymous vote it was.

**Private listening sessions** (Settings → Privacy → **Private listening session**) are left out of Blends unless you
turn **Private listening sessions** on. Sessions are recorded from Sonara 1.14.0 on; plays from private sessions before
that can't be told apart from other plays, and Blends say so.

What people do without their name is recorded in the audit log without who did it.

## Leaving, removing and accounts

**Leave** (Overview or Participants) asks what becomes of:

- **Tracks you added**: leave them in the Blend without your name, or take them out;
- **Your copy of the playlist**: keep it as an ordinary playlist of yours, or delete it.

Leaving deletes at once your votes, vetoes, exclusions, notes, answers to challenges, suggestions nobody decided on,
your scores with others, what you took up from or brought to others, your switches, your notifications about this Blend,
your open invitations to others, discoveries found for your taste alone that nobody voted on, and your taste profile
when no other Blend uses it. Others stop naming you, and texts that named you are written again without your name.
Joining again starts anew. Leaving works in an archived Blend too.

**The owner can't leave without handing the Blend over** (Participants → **Hand over**, to someone who takes part under
their name and has `blend.use`). The old owner stays as an administrator. Or the owner archives or deletes it.

**Removing someone** (people who manage members; administrators also need to manage administrators) deletes what leaving
deletes, and ends the Blend's open links, so nobody comes straight back with one. Nobody can change their own role or
the owner's. A viewer made a participant shares nothing until they choose; a participant made a viewer isn't used
anymore.

**Accounts.** Deleting an account ends its memberships like leaving. A Blend it owned passes to whoever has been in it
longest of its administrators, else its curators, else its participants (with an active account and `blend.use`), or is
deleted when there's nobody. A turned-off account keeps its places, nothing about the person is used meanwhile, and
people who manage members see it as away, to free the place.

## Your data

**Your export** (Settings → Privacy → **Download my data**) has a `blends` section: for each Blend your role, switches,
votes (also anonymous ones), notes, suggestions, exclusions, tracks you added, answers to challenges and invitations you
sent, plus what the Blend found about you as it shows it to you now (what you found through others and how much others
found through you), your own part of its Rewinds (while you share listening history and statistics), and statistics
cards about you from extensions. Also every consent record (also of Blends you left), your invitations and your stored
taste profiles. Nothing about other people: no names, who something came from or who liked a track with you, nobody
else's votes or numbers.

**Deleting your listening history** (Settings → Privacy) also deletes your taste profiles, the scores, influence,
recaps, statistics from extensions, challenge questions and reconstructions from that time, and has the playlists of
your Blends made again. Jobs of your Blends that were reading it (what people found through each other, Blend Rewind,
reconstructions, challenges) start over without it, as the same job, so nothing built from the deleted history is saved.
[Vault](BACKUPS.md) does both again when an older point is restored.

## Notifications

| Kind | Who gets it | Default |
|------|-------------|---------|
| **Invitations** | The invited person, if they accept invitations | On |
| **New participants** | Everyone else | Off |
| **New playlists** | Everyone but whoever asked for it | Off |
| **Discoveries** | Everyone, one per search | On |
| **Suggestions** | Everyone else | On |
| **Voting results** | Whoever suggested it; everyone when a vote decided | On |
| **Shared favorites** | Everyone, when everyone likes the same track | On |
| **Now in the library** | Everyone, when a track the Blend waited for arrives | On |
| **Compatibility milestones** | Everyone, at 50 and 75 | On |
| **Blend Rewind** | Everyone, when a recap is ready | On |
| **Ending soon** | Everyone, up to 3 days before the end | On |
| **Problems** | The owner and administrators, once per cause | On |
| **Ownership** | The new owner, also in a muted Blend | On |
| **Messages from workflows** | Everyone, when a participant's Sonara Flow workflow says something | On |

Each Blend's My privacy → **Notifications** has **Mute this Blend** and each kind (or "As in your Blend settings").
**How Blend notifications reach you**: at once, once a day or once a week, a summary per Blend; the server's **Routine
Blend notifications** is the default. Invitations, messages, ending soon, problems and ownership always come at once.
Quiet hours hold notifications sent outside Sonara (email, push, chat), not what Sonara shows.

Texts are written for whoever reads them: nobody is told about a recording they may not see, and participants are named
only as they chose. Unread notifications of the same kind and Blend merge. Blend notifications are never sent to
modules.

There are no notifications for milestones, challenges, tracks that can't be played anymore or liked discoveries; those
are events for [Sonara Flow](FLOW.md#blend) and modules.

## Archiving, ending and deleting

- **Archive** (the owner): it stays readable; nothing changes or refreshes until it's restored.
- **End date**: a Blend ends by itself on its date (a Temporary Blend must have one). People get **Ending soon** first.
- **Restore** (the owner): an ended Blend needs a new end date, or none (a Temporary one needs a date). Restoring counts
  against the owner's limit of open Blends.
- **Delete** (the owner; or an administrator from the list of every Blend): it goes to the owner's [recycle
  bin](BACKUPS.md#the-recycle-bin) with its playlists, votes and history. Guests end first, the way they end when they
  leave. Playlists people kept become ordinary ones, and collections stay with their owner.

From the recycle bin everything comes back except jobs, links and guests. A cover the Blend drew is drawn again (an
upload comes back as it was), kept playlists stay ordinary, and linked collections are shared with who is in it now.

**Backups.** [Vault](BACKUPS.md) backs Blends up without their jobs and taste profiles. After any restore:

- people who left, were removed or no longer have an active account are former participants, without votes, exclusions
  and notes;
- people who changed what they share since share nothing and are anonymous until they confirm their choices;
- no guest, guest link or other open invitation comes back;
- the playlist is out of date, and nothing is made while recovery mode is on.

A Blend that still exists gets only its settings and missing playlists back from a backup, never people, votes or
consent. A Blend can't be copied from a backup: people agreed to the one they joined.

## Extensions from modules

Modules with the permission `blend:extend` can offer extensions (Settings → **Extensions**, with the right to change
settings; at most 10 per Blend):

| Kind | Does | Per Blend |
|------|------|-----------|
| Compatibility | Scores how similar people's music is | One |
| Strategy | Ranks the tracks a playlist could have | One |
| Voting | Decides with the votes it's given | One |
| Cover | Draws the Blend's cover | One |
| Rule | Leaves tracks out | Several |
| Statistics | Adds cards to Statistics, once a day | Several |
| Challenge | Writes questions | Several |
| Taste profile | Adds to your own taste; each person turns it on for themselves | — |

Extensions only get people who turned **Modules** on, as references without names, accounts, roles or numbers of plays,
and not which Blend it is. A compatibility extension also needs **Musical compatibility**, statistics **Listening
statistics**, challenges **Listening statistics** and **Your name beside tracks** and nobody anonymous. Guests are never
sent. When a module doesn't answer, was turned off or answers something that doesn't fit, Sonara uses its own way and
the playlist says `module_failed:<key>`. Questions from extensions name the module that wrote them. An extension's
settings are shown only to people who may change the Blend's settings, also in previews. What modules can do is in
[MODULES.md](MODULES.md#sonara-blend-extensions).

## Automating it

[Sonara Flow](FLOW.md#blend) has Blend triggers, conditions and actions, and five templates: **When Everyone Likes a
Discovery**, **Refresh When Someone Joins**, **Weekly Blend Digest**, **Archive a Blend When It Ends** and **Ask for
Missing Tracks**. Blend actions run in personal workflows only, as their owner, with that person's role in the Blend.

## Keyboard and screen readers

- Dialogs return focus to what opened them.
- Added tracks reorder with Alt and the arrow keys as well as by dragging.
- Charts (compatibility over time, parts in "Why these tracks?") have a table beside them; the compatibility chart has a
  readout you move with the arrow keys.
- Challenges have no timer, and each clip has a text alternative.

## API keys and apps

API keys with `playlists:read` can read the list of your Blends, a Blend, its tracks and its past playlists, without
anyone's name. Everything else is refused. API keys never get the live `blend` channel.

[Subsonic apps](SUBSONIC.md) see the playlist a Blend keeps in your library (**Keep it in my playlists**) as a read-only
playlist. Blends themselves aren't in apps, and plays from apps don't count in Blend statistics.

## What Blend doesn't do

- **Listening together in sync.** Everyone plays the Blend on their own; group playback is left for a later feature.
- **Blends across servers.** Servers exchange nothing; someone from another server takes part as a guest with a taste
  document they upload themselves.
- **Guests listening.** Guests see titles and covers and can't play anything.
- **Profile pictures.** People are shown by initials and colors.
- **Acoustic character, instrumentation and audio embeddings** in comparisons. Sound compares energy, danceability,
  tempo and mood where tracks were analyzed.
- **Telling private plays from before 1.14.0 apart** from other plays.
- **Plays from Subsonic apps** in Blend statistics.
- **Learning a mode from feedback.** Votes and "more" or "less like this" steer single artists and genres.
- **Voting rules or cover drawing of your own** other than through modules. Cover designs are data, not code.
- **Copying a Blend from a backup**, and Blends in Migration bundles.
- **Names in other scripts than Latin and Cyrillic** on drawn covers.
- **One quiet-hours setting** for all of Sonara: Blend's quiet hours are its own.
- **Recap cards from modules.** Extensions add statistics cards, not Rewind cards.
