# Visualizer

Sonara Visualizer shows moving pictures that follow the music you play: in the full-screen player, over the whole
screen, as a calm display in the background, on a television, in a stream with OBS and in the lamps of your home. It
comes with 28 presets. You can adjust them, make your own in an editor, import presets from MilkDrop, Butterchurn,
Shadertoy and ISF, let presets take turns, have rules choose them by what plays, and give a song a timeline of its own.
It's new in Sonara 1.16.0.

**Playback comes first.** The picture follows the music and never changes it. When a device can't keep up, the
picture gets simpler and the music plays on: no preset, error or slow graphics card stops, delays or changes the sound.

**It says what it follows.** The picture follows the sound your browser plays, or an analysis the server made of the
file, or nothing at all, and the picture says which. Beats and tempo are estimated from the sound and are called
estimates.

**Flashing and motion have limits.** Large flashes stay under three a second unless you switch the limiter off on a
device of your own. Reduced motion makes every picture calm. Displays, overlays and recordings keep the limit whatever
you chose, because other people see them. Module visualizers draw in a frame of their own, outside these limits.

**It stays at home.** Your browser draws the pictures. Nothing about them leaves Sonara unless you connect another
screen, an overlay, a program or a module, or switch lamps on. Sonara contacts only lamps whose addresses an
administrator entered.

- [Who can do what](#who-can-do-what)
- [Where it is, and turning it off](#where-it-is-and-turning-it-off)
- [Opening the Visualizer](#opening-the-visualizer)
- [What the picture follows](#what-the-picture-follows)
- [When a device can't keep up](#when-a-device-cant-keep-up)
- [Flashing and motion](#flashing-and-motion)
- [Adjust the picture, and About this picture](#adjust-the-picture-and-about-this-picture)
- [The presets](#the-presets)
- [The gallery](#the-gallery)
- [Making your own presets](#making-your-own-presets)
- [Importing presets](#importing-presets)
- [Sharing presets](#sharing-presets)
- [Collections](#collections)
- [Rules](#rules)
- [Which preset shows](#which-preset-shows)
- [Timelines](#timelines)
- [Saving a picture or clip](#saving-a-picture-or-clip)
- [Your settings](#your-settings)
- [Other screens](#other-screens)
- [Overlays for streaming software](#overlays-for-streaming-software)
- [Programs with an API key](#programs-with-an-api-key)
- [Lights](#lights)
- [Workflows](#workflows)
- [A look for a playlist, Collection, Blend, era or chapter](#a-look-for-a-playlist-collection-blend-era-or-chapter)
- [A Blend's shared look](#a-blends-shared-look)
- [Themes](#themes)
- [Rewind as visuals](#rewind-as-visuals)
- [Counting which presets you use](#counting-which-presets-you-use)
- [Module visualizers](#module-visualizers)
- [Backups and the recycle bin](#backups-and-the-recycle-bin)
- [For administrators](#for-administrators)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [What the Visualizer doesn't do](#what-the-visualizer-doesnt-do)

## Who can do what

Looking at pictures, choosing presets and your own settings need no special permission beyond listening. Making
things has a permission of its own: `visualizer.use`. Lights and the server's settings are for administrators.

| Permission | Who has it by default | What it allows in the Visualizer |
|------------|-----------------------|----------------------------------|
| `library.stream` | Everyone who can listen: restricted and standard users, library managers, administrators, demo guests | Opening the Visualizer, choosing presets and collections that are there, favorites, your own settings and those of your devices, trying rules, switching a Blend's shared look off for yourself, saving a picture or clip |
| `visualizer.use` | Standard users, library managers, administrators, demo guests | Making, changing, importing, sharing and deleting presets, collections, rules and timelines; installing from the community directory; a look for a playlist, Collection, Blend, era or chapter; displays on other screens; overlays; using lights |
| `system.manage` | Administrators | Adding lights and saying who may use them, and the server's settings for the Visualizer |

A Blend's shared look is set by who may change the Blend's settings, and also needs `visualizer.use`.

Demo guests can make presets, collections, rules and timelines and open displays. They can't upload pictures, share
on the server, make overlays, use lights or follow the Visualizer with an API key.

## Where it is, and turning it off

- The **Visualizer** button in the player opens the picture. On narrow screens it is under **More**.
- **Visualizer** in the account menu opens its pages. Pin it to Your Library like any page. The pages are
  **Presets**, **Collections**, **Rules**, **Timelines**, **Displays and overlays**, **Lights** and **Settings**.
- Your settings are also at Settings → **Visualizer**, the server's at Settings → Server → **Visualizer**.

Displays and overlays need `visualizer.use`. Lights is listed when the server offers you a light, and always for
administrators, also while the Visualizer or lights are off.

### Turning it off

- **For yourself:** Visualizer → Settings → **Show the visualizer**. "Off: no Visualizer button in the player and no
  pictures on any of your devices. Your presets and settings are kept."
- **For the whole server:** Settings → Server → Visualizer → **Visualizer**. "Off: its pages are gone for everyone and
  nothing can be started. Presets and settings are kept. Visualizers that come with modules and themes go on."

Either way only the Settings page stays open, so you can turn it back on. Nothing is deleted.

## Opening the Visualizer

Press **Visualizer** in the player (its tooltip says "Visualizer (V)") or press **V**. By default the picture opens in
the full-screen player, in place of the cover, with the controls under it. **The Visualizer button opens** in your
settings chooses **Immersive** or **Ambient** instead, for each device.

The first time, a hint says: "The picture follows the music and never changes it: when it can't keep up, it gets
simpler and the music plays on." **Got it** closes it; **Settings** opens your settings.

### In the full-screen player

Under the picture are:

- the preset's name ("Preset: {name}. Choose another"), which lists the presets with a still of each;
- **Adjust the picture**;
- **Open on another screen** (see [Other screens](#other-screens));
- **Lights**, when a light is open to you (see [Lights](#lights));
- **About this picture**;
- **Ambient** ("Ambient: calm and dim, for a screen in the background") and **Immersive** ("Immersive: the picture on
  the whole screen");
- the camera, **Save a picture or clip**.

### Immersive

The picture fills the window. The controls hide after three seconds without the mouse or a touch. **Full screen (F)**
fills the screen; when the browser refuses that, a **Full screen** button appears to press. **Previous preset (P)**,
**Next preset (N)**, **Lyrics (L)**, **Queue** and **About this picture (I)** are at hand, and **Leave immersive** or
**Close the visualizer** end it. On screens 1920 pixels wide and more, the controls are larger, for a television.

### Ambient

A calm, dim picture for a screen in the background, with a clock. After a minute without anybody, it dims to
**Brightness after a minute without anybody** (50 % unless you change it). The clock and the title move a little every
few minutes, so that nothing burns into the screen. **Close by itself** ends it after a time, and **Keep the screen on
in ambient mode** stops the screen from going to sleep (browsers allow that only for pages opened over https or on the
computer itself). **Leave ambient** ends it.

### Keys

The keys are listed in **About this picture** → **Keys**.

| Key | What it does |
|-----|--------------|
| **V** | Open or close the visualizer |
| **F** | Full screen on or off (immersive) |
| **N** / **P** | Next or previous preset |
| **L** | Lyrics on or off |
| **I** | About this picture (immersive) |
| **↑** / **↓** | Stronger or calmer, by 10 % (immersive) |
| **Space** | Play or pause |
| **←** / **→** | Back or forward 5 seconds |
| **Esc** | Leave full screen, then close |

## What the picture follows

A small label on the picture says what it follows, and **About this picture** → **What it follows** explains it.

| Label | What it means |
|-------|---------------|
| **Live** | "The picture follows the sound this browser plays." It hears the music after normalization, the equalizer and fades, and before the volume: turning the volume down doesn't calm the picture. |
| **Live from {device}** | Another device of yours plays and sends what it hears. |
| **From stored analysis** | "The picture follows the server's analysis of the file instead." |
| **Not reacting: {why}** | Nothing about the sound is known here. "The picture moves calmly with the song's position, artwork and lyrics, but not with the sound." |
| **Not reacting: no sound** | Live analysis heard nothing for a few seconds. |
| **Nothing plays** | The picture rests until something plays. |
| **Starting** | "The picture is being prepared. The music isn't affected." |
| **Lighter picture** | The preset stopped; see [When a device can't keep up](#when-a-device-cant-keep-up). |

When beats come from an estimate, the explanation adds "Beats and tempo are estimated." When the picture is held back
to meet the sound from your speakers, it says by how many milliseconds.

### Stored analysis

Some players can't hear their own music:

- **iPhone and iPad.** To keep music playing in the background, Sonara plays it there without Web Audio. Live
  analysis needs the switch **Equalizer, crossfades and volume normalization** (Settings → Playback → **On this iPhone
  or iPad**); the music then stops when the browser leaves the screen. The Visualizer's own sentence calls this "Sound
  processing".
- **Music videos in an embedded player** (YouTube, Vimeo, Dailymotion), whose sound a page can't read.
- **Another device**, such as the Desktop app or a Subsonic app, that doesn't send what it hears.
- **Displays** on other screens, which never play a sound.

There the picture can follow the song's **stored analysis**: the server reads the file once when somebody needs it
and keeps what it found, 20 times a second, for the frequencies, levels, beats, tempo and the song's parts. Levels and
frequencies are measured. Beats, tempo and parts are estimates: the tempo may come out at half or double, a tempo
under 60 or over 200 BPM isn't given, and parts are found where the energy rises, drops or goes quiet, never named
"verse" or "chorus". Songs longer than an hour are analysed for their first hour.

While a song is analysed, the picture moves on its own and says so. An administrator can switch stored analysis off;
the picture then doesn't react where it can't hear. Songs on a storage location that isn't reachable now wait for it.

## When a device can't keep up

The picture watches how long its frames take and gives way before the music would suffer:

- It lowers the resolution for as long as needed (**Lower the resolution when it can't keep up**, on by default).
- When three frames take longer than a quarter of a second within ten seconds, the preset stops: "This preset was too
  much for this device. A lighter picture runs instead." **Try again** starts it again.
- A preset that stopped three times on a device doesn't start by itself there any more: "{name} stopped three times on
  this device, so it doesn't start by itself any more." It's marked "Stopped often here" and you can still choose it.
  Visualizer → Settings → This device → **Stopped too often here** → **Let it start again** takes the mark away.
- A preset that can't be shown, such as one whose shader doesn't compile, leaves the picture that was there. When the
  browser loses the graphics card, the picture starts again; the second time within a minute it goes on without
  WebGL.

**Quality** (Visualizer → Settings → **This device**) sets how much a device draws:

| Profile | What it says |
|---------|--------------|
| **Off** | No pictures on this device |
| **Battery saver** | The cover, the title and a few bars that move. Presets only where another way of drawing is chosen |
| **Minimal** | For very old or weak devices |
| **Low** | 30 frames a second, few effects |
| **Balanced** (default) | 60 frames a second, all effects |
| **High** | Full resolution and detail |
| **Ultra** | 4K and more than 60 frames a second, for strong graphics cards |
| **Custom** | Every setting by hand |

**Test this device (10 seconds)** draws a picture at High in a small box, measures it and proposes a profile ("The
music isn't affected."). **Drawing** chooses **Automatic**, **WebGL 2** (with the graphics card), **Canvas** (without
it, fewer effects) or **Lighter picture** (cover, title and bars only, the least power). **Now** shows the frames a
second, the milliseconds a frame, the way of drawing and the size while a picture is open.

## Flashing and motion

Visualizer → Settings → **Accessibility**: "Limits every picture keeps: in the player, on displays and in recordings."

- **Flashing**:
  - **Reduced**: "Large areas only ever change slowly."
  - **Limited** (default): "Large flashes are kept under three a second."
  - **Not limited**: "As the preset draws it. Only on devices where you allowed strong flashing."
- **Allow strong flashing on this device** (off): "Presets marked with strong flashing may show here without asking
  first." It's kept for each device. Switching it on, or the limiter off, asks first: "Strong flashing can be
  uncomfortable, and for people with photosensitive epilepsy it can cause seizures."
- **Reduced motion** (off): "Pictures move slowly, nothing shakes, and presets change by fading. Your device's own
  setting counts too." When your device asks for reduced motion, the switch is on and locked, and pictures don't flash
  there either.
- **Brightness** (10–100 %), **Contrast** (50–150 %), **Intensity** (0–100 %, how strongly pictures react) and
  **Speed** (0.1–2×) hold for every picture.

Every preset says how it moves ("still", "slowly and calmly", "lively but not hectic", "fast and much") and whether it
flashes: "Doesn't flash", "May flash a little" or "Flashes strongly". A preset with strong flashing asks before it
starts on a device where you didn't allow it ("{name} has strong flashing", **Cancel** or **Allow and show it**; the
latter allows such presets on this device). Rules, rotations, workflows and other screens never start one on a
device where strong flashing isn't allowed. Displays and overlays never offer them.

On displays, overlays and while a clip is recorded, the limiter stays on whatever you chose, because others see them.
Lamps change at most three times a second; see [Lights](#lights).

## Adjust the picture, and About this picture

**Adjust the picture** has **Intensity** (0–100 %) and **Brightness** (10–100 %), "Yours for every picture, also in
the settings.", and the preset's own controls (a color, a speed, how many particles), "Kept for this preset.". **Reset**
puts them back.

**About this picture** (I in immersive) says:

- **Preset**: its name and author, and **Why this preset?**: "You chose it.", "Your rule matched: …", "The Blend '…'
  shares it", "Your collection '…' plays on this device", "The preset you start with", "Comes with the theme you use",
  "What you used last", "What Sonara starts with" and the like (see [Which preset shows](#which-preset-shows));
- **Timeline**: the song's timeline, with **Not this time**, others to play instead and **Make a timeline for this
  song**;
- **What it follows**: the label from [above](#what-the-picture-follows) and what it means;
- **Drawing**: the way of drawing, frames a second, milliseconds a frame and the size;
- **Keys**.

## The presets

Sonara comes with 28 presets. They can't be changed or deleted; **Duplicate** makes a copy of your own.

| Kind | Presets |
|------|---------|
| Ambient | Aurora, Ocean, Ambient |
| Spectrum | Spectrum, Minimal |
| Particles | Stardust, Sakura |
| Cover | Halo, Vinyl |
| 3D | Nebula, Horizon, Neon City, Orrery |
| Geometry | Pulse |
| Circular | Resonance, Eclipse |
| Lyrics | Karaoke |
| Fluid | Fluid |
| Oscilloscope | Oscilloscope |
| Music video | Cinema |
| Spectrogram | Spectrogram |
| Meters | VU Meters |
| Retro | Retro CRT |
| Abstract | Feedback, Prism |
| Fractals | Genesis |
| Tunnel | Tunnel |
| Kaleidoscope | Kaleidoscope |

Feedback and Tunnel may flash a little; none of the 28 flashes strongly. Neon City and Tunnel move fast.

The kinds are Spectrum, Circular, Waveform, Oscilloscope, Spectrogram, Meters, Particles, Geometry, Color fields,
Abstract, Fractals, Kaleidoscope, Fluid, 3D, Tunnel, Retro, Cover, Lyrics, Music video, Ambient and Shaders. **Kinds of
presets** in your settings leaves kinds out: "A kind that is off is left out of lists, rotations and Sonara's choice.
You can still choose one of its presets yourself."

**Cinema** puts the song's music video into the picture while Sonara's player plays it from a file (your videos
folder, uploads, downloaded copies), and the cover when there is none. A YouTube, Vimeo or Dailymotion video plays in
its own player, and the picture stands beside it, never over or in it. See [Watching a song's
video](LISTENING.md#watching-a-songs-video).

## The gallery

Visualizer → **Presets**: "Moving pictures that follow the music you play."

- The rows are **Continue with**, **Favorites**, **Yours**, **Shared here**, **From the community**, **Module
  visualizers** and **All presets**.
- **Filters**: **Kind**, **Movement**, **Flashing**, **Light to draw** and **Shows** (a cover, lyrics, a video).
  **Order**: "Sonara's order", Name, "Used last", "Calmest first", "Lightest first", Newest.
- **Cards** show small honest marks: how a preset moves, whether it may flash, whether it's heavy to draw ("Heavy to
  draw: on a weaker device it lowers its quality by itself.") and whether it needs WebGL 2.
- **Preview**: a card plays a short preview after you rest the mouse on it, or a while after it gets the focus; never
  on touch screens, never with reduced motion, never for strong flashing, and never for shader code from an import or
  a template until you start it. Only one card plays at a time.
- **The menu** of a card: **Start**, **Preview**, favorites, **Adjust…**, **Details…**, **Use as default**, **Leave it
  out of rotations**, **Pin to the sidebar**, **Restore its settings**, **Edit**, **Duplicate**, **Share on this
  server**, **Export as a file**, **Export the original file** (for imports), **Update to {version}…** (for installed
  ones) and **Delete**. A deleted preset goes to the recycle bin, with **Undo** for ten seconds.

## Making your own presets

**Edit** or **New preset** opens the editor (`/visualizer/edit/…`). A built-in preset or somebody else's is saved as
**Save as my copy**. Your changes are kept as a draft in the browser until you save; **More** has **Back to what is
saved**, **Save as a copy** and **Download the saved file**. Ctrl+S saves, Ctrl+Z and Ctrl+Shift+Z (or Ctrl+Y) undo
and redo. When the preset was saved somewhere else meanwhile, the editor asks which to keep.

The tabs:

- **Simple**: the colors, the strength, the speed and the preset's most useful controls.
- **Layers**: up to 16 layers from the groups Backgrounds, Spectrum, Waveform, Particles, Shapes, Shaders and code,
  3D, Cover and pictures, Text, Video and Other. Each layer has a blending mode, a mask, up to 2 effects, and a
  transition for when it comes in; up to 8 effects lie over everything. Pictures can be JPEG, PNG, WebP or GIF, up to
  8 MB each.
- **React to music**: what moves with the music. Choose what a value **Listens to** (bass, beats, energy, a frequency
  band and more; estimated ones are marked), **What it moves**, **What it does**, an **Amount** (0–4×), **From level**,
  a **Curve**, **The other way round**, and how fast it **Rises in** and **Falls in**. Up to 64 connections. The
  ready-made ones connect something with one click.
- **Nodes**: the same as a graph, with up to 64 nodes and 128 wires, for combining values.
- **Controls**: up to 12 controls that people see in **Adjust the picture** ("Three to six are plenty").
- **Details**: name, description, kind, author, license, version, tags and what it's based on. **Flashing and
  motion** says what people who avoid them are told before it plays; "It can't say less than what the preview works
  out."

Code is written in a **Shader** or **MilkDrop preset** layer, in its inspector: "Sonara shader", "Shadertoy shader",
"ISF shader" or "MilkDrop preset", up to 64 KB. Imported code waits for **Run** before it runs. Errors name the line.

The preview plays **Your music** or a **Sample signal** ("made up by Sonara to try a preset, not your music"), a
64-second loop with a beat, a quiet part, a build-up, a drop and an outro to jump to. Beside it the editor says how
much the preset flashes and moves, and its **Load (estimate)** out of 100 for Balanced.

On a phone the editor shows the simple settings and the details; layers, connections and code need at least a tablet.

The file format and its JSON Schema are described for developers in
[web/docs/VISUALIZER.md](https://github.com/Open-Sonara/Sonara/blob/main/web/docs/VISUALIZER.md).

## Importing presets

Visualizer → Presets → **Import presets**. Drop or choose up to 50 files of up to 3 MB each, or paste the text of
one. "You see what works before anything is kept."

| From | Files |
|------|-------|
| Sonara | `.json`: presets, collections and packages from the registry |
| MilkDrop | `.milk` (MilkDrop 1 and 2), `.prjm` |
| Butterchurn | `.json` (the packs converted for Butterchurn) |
| Shadertoy | `.frag`, `.glsl`, `.txt`: code with `mainImage` |
| ISF | `.fs`, `.frag` |

Modules can add other formats (see [Module visualizers](#module-visualizers)).

Each file says how well it came over: "Looks as it did there", "Partly as it was" or "Not much is left of it", with the
parts that were left out. MilkDrop shaders are translated; what can't be translated is left out and named. Pictures a
MilkDrop preset names aren't loaded: the cover stands in until you choose pictures.

Each preset gets a name and a **License**: "Keep the license its maker gave it. Sharing it here or passing it on
follows that license." Without one, "it stays yours to use. Ask its maker before you share it or pass it on." **Make a
still picture on this device** draws the card's picture once, off screen; for shader code that means running the
file's code once. Imported code otherwise waits until you start it.

Nothing is kept until you save. The original file stays with the preset (**Export the original file**).

## Sharing presets

- **Share on this server** shows a preset of yours to everyone here, under **Shared here**. **Stop sharing** takes it
  back. People who use it can't change it; they can make a copy.
- **Export as a file** downloads a Sonara preset file with its pictures inside. Collections and timelines can be
  exported too.
- **From the community**: presets, collections, timelines and overlay layouts from the
  [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry), when the server has a directory (Settings →
  Modules → Directory). Without one the row says "No community directory here". **Install**, **Update** and
  **Uninstall** (to the recycle bin). An installed preset stays connected to its package: an update keeps the changes
  you made and says what no longer fits. Installing a template from the registry is described in
  [MODULES.md](MODULES.md#the-sonara-registry). The official ones are the presets **Night clock**, **Paper garden**
  and **Rain on the window**, the collection **Calm evening** (six calm built-in presets) and the overlay layout
  **Lower third**. There is no official timeline: a timeline fits one recording.

## Collections

Visualizer → **Collections**: presets that take turns.

- **Order**: "In order", "Shuffled" or "Shuffled, by weight" (each preset with a weight).
- **The next one comes**: "With every song", "After a while", "After a number of beats" or "At a quiet moment". Beats
  and quiet moments come from the song's stored analysis; songs without one change with the song.
- **Transition**: "Each preset's own" or one of Cut, Crossfade, Through black, Through a color, Out of focus, Dissolve,
  Light first, Circle, Blinds, Diagonal, Through the cover and Pieces, with how long it **Takes** (0–10 s). Changes land
  on a beat when the song's beats are known.
- **Where it plays by itself**: **Use for rotation** makes it the collection your pictures rotate through. A
  collection can also play on chosen devices, kinds of devices or with chosen themes.
- **Alt+↑** and **Alt+↓** move a preset in the list.

A preset left out of rotations, a kind you switched off and strong flashing on a device that doesn't allow it are
passed over, and the collection says why.

## Rules

Visualizer → **Rules**: rules choose presets by what plays. **Use rules** (or **Follow my rules** in your settings)
switches all of them on or off.

**Ready-made** rules start you off: **Metal** ("Metal gets a lively preset at full strength."), **Ambient**,
**Nightcore**, **Evenings** ("From nine in the evening it gets calm and dimmer.") and **Music videos** ("A song with a
music video shows the video."). You see each one and can change it before it's added.

**It fits when** all or any of up to 20 conditions fit, in groups up to three deep. The fields are Song, Artist,
Album, Genre (sub-genres count too), Mood or activity, Playlist, Collection, Blend, Time Machine (an era or chapter),
Kind of version (nightcore, live, remix …), Tempo, Energy, Year, Decade, Has a music video, Has synced lyrics, Time of
day (22:00 to 06:00 goes past midnight), Day of the week, Device, Kind of device, Theme and Screen (a phone, a
television, upright).

**Then**: **It shows** a preset or a collection; **Colors**; **Music video** ("Show the video when the song has one",
or "Show the picture quietly behind everything", which turns an open picture to ambient until a song comes that the
rule doesn't fit); **Change the strength** (0–100 %); **Change the brightness** (10–100 %). A rule may have a name.
Up to 200 rules. The first that fits decides, so their order counts; a rule that says only colors or strength leaves
the preset to what comes after it.

**Which rule would match?** tries a song, a device and a time with **Check**: each rule is marked "Decides", "Off",
"Fits, passed over", "Fits, comes later" or "Doesn't fit". A rule that names something gone is marked and passed over.
Deleted rules are gone for good.

## Which preset shows

When a song starts, the first of these that has an answer decides:

1. the preset you chose yourself (it holds for the song, until you close the tab or until you choose another, as
   **A preset you choose holds** says), or a module visualizer you started;
2. the song's timeline;
3. your rules, the look you gave a playlist, Collection, Blend, era or chapter first among them;
4. the look the Blend you play from shares;
5. a collection placed on this device, this kind of device or this theme;
6. the collection you rotate through;
7. this device's preset (**On this device, start with**);
8. your start preset (**Start with**);
9. the theme's preset;
10. what you used last;
11. what Sonara starts with.

A workflow can choose a preset too. **Why this preset?** in **About this picture** names what decided. What is
passed over (deleted, a kind you switched off, strong flashing) is skipped with its reason.

## Timelines

A timeline belongs to one recording of a song and plays with it: markers name its moments, and tracks change the
preset, the colors or a part of the picture at those moments. Your newest timeline for a song that is on plays with it
by itself; **About this picture** offers others for this time and **Not this time**.

- Make one from the song's menu (**Visualizer timeline…**) or Visualizer → **Timelines** → **Make a timeline**.
- The editor shows the song's loudness and beats. **Play from here**, **Marker**, **Track**, zoom, **Snap to beats**,
  **Loop** and **Preview** are in its toolbar. Click the song to go to a moment and drag across it to loop a part.
- **Proposals** come from the stored analysis: places where the music changes, marked "Estimated" and likely, possible
  or a guess. **Take it**, **Dismiss** or **Take all proposals**.
- Up to 500 timelines, each with up to 200 markers and 24 tracks.
- **Import a file** links a timeline someone downloaded from Sonara to a song here: by the file, then the ISRC or
  MusicBrainz id, then title, artist and length. Another version of the song never matches, since it has other times.
  When the match is unsure, **Check the timing** offers **The timing fits**, **Choose another song** and **Move
  everything by** some seconds.
- A downloaded timeline "holds no sound, no lyrics and nothing about you".
- Timelines can be shared on the server; others can play them and make copies.

A deleted timeline is "gone for good: timelines don't go to the recycle bin."

## Saving a picture or clip

The camera under the picture, **Save a picture or clip**: "Saved as a file on this device. Never with sound; the music
plays on as it is."

- **Picture**: a PNG, up to 8K or a size of your own up to 8,192 pixels, optionally with a **Transparent background**.
- **Clip**: 5 to 60 seconds at 24, 30 or 60 frames a second, up to 4K, as MP4 (H.264) or WebM (VP9 or VP8), whichever
  this browser records, with **Smaller file**, **Standard** or **High** quality. A transparent background needs WebM in
  a Chromium browser.
- **In the picture**: the song's name is ticked; the cover, lyrics and video aren't. "Covers, lyrics and videos belong
  to the people who made them: include them only in what you keep for yourself or may share."

The lighter picture and a module visualizer can't be saved. The flash limit holds while a clip is recorded.

## Your settings

Visualizer → **Settings** (also Settings → **Visualizer**). "Changes are saved at once and an open picture takes them
on." Your settings hold for every device; those under **This device** for this browser only.

| Section | Settings |
|---------|----------|
| **Starting** | **Start with** (Sonara's choice for each song, or a preset); **A preset you choose holds** (For this song, Until you close the tab, Until you choose another); **The Visualizer button opens** (this device); **Follow my rules** |
| **Look** | **Colors** (the preset's own, from the cover, from the playlist or collection that plays, from Sonara's theme, by the song's genre, by the time of day, made up for each song, or 2 to 6 colors of your own); **The colors** (stay, change slowly, change with the beat); **Shades** (as they come, one color in shades, high contrast); **Keep my colors** (rules and workflows don't change them); **Title and artist over the picture** (when a song starts, always, never); **Covers move with the music**; **Lyrics over the picture** (one line, a few lines with the sung word lit, or scrolling; where; size 0.5–2.5×; on a dark band); **Kinds of presets** |
| **Accessibility** | See [Flashing and motion](#flashing-and-motion) |
| **This device** | **Quality**, **Test this device**, **Lower the resolution when it can't keep up**, **Drawing**, **Stopped too often here**, **Picture and sound**, **On this device, start with**, **Keep the screen on in ambient mode**, **Ambient mode** (clock, dimming, moving a little, closing by itself) |
| **Privacy** | See [Privacy](#privacy) |

**Picture and sound** moves the picture up to 500 ms later or earlier against the sound: later when the picture comes
before the sound (Bluetooth speakers), earlier when it comes after. **Measure it** plays eight clicks; press M or the
button with each and Sonara takes the delay it measured. The delay the browser reports is already taken off.

Lyrics over the picture follow word timings where a song has them. Presets with lyrics of their own (Karaoke) show
them anyway; L switches them off for a picture.

## Other screens

A television, a second monitor or a tablet on a shelf can show the picture of what you play elsewhere. It never plays
a sound itself and isn't a device you can play on. Displays need `visualizer.use`.

- **On a second monitor:** **Open on another screen** under the picture → **Open**. Where the browser can place
  windows, it opens on the other screen; otherwise move the window there and choose **Full screen**. When the browser
  blocks the window: "Allow pop-ups for Sonara, or open {address} on the other screen."
- **On a television or another device:** open `https://<your server>/visualizer-display` there and sign in.
  Visualizer → **Displays and overlays** → **Show the picture on another screen** has the address with **Copy the
  address**.

**A display is signed in as you.** Whoever is at that screen can use your account in that browser, not only the
picture. On a television in a room others use, sign out when you're done (the account menu → **Sign out**; the
display page has no button for it), or sign the screen in with an account of its own. Such an account shows only what
that account plays. Changing your password signs out your other sessions, displays included.

The display's controls hide after 3.5 seconds; **Settings** there opens **This display**: **Name**, **Follows**
("Whatever plays" or one of your players), **Picture** (what the player shows, or a preset of its own), **Quality on
this screen**, **Drawing**, **Timing** (±500 ms), **Brightness**, **Around the picture** (a clock, moving text a little,
dimming the picture by up to 80 %, going dark without music) and **Keep the screen on**. These stay in that browser.
Presets that flash strongly aren't offered: "a display is seen by others."

The display says what it follows: "Live from {name}", "Stored analysis", "Not reacting", "Paused on {name}" or
"Waiting for music". It uses the live sound of the player when that player's page is open, else the stored analysis.

Visualizer → **Displays and overlays** → **Connected now** lists what follows your players this moment. **End**
disconnects one, **End all** every one; "a display stays dark until somebody connects it again on its screen". You can
also rename a display there and change what it follows, its picture and its brightness. At most 5 displays follow
one person at a time. The list of devices to play on says "{X} follows your music now." with **See them**.

**Other screens may follow my player** (in **Who may follow your music** and in your privacy settings) switches all
displays off at once.

## Overlays for streaming software

An overlay is a see-through page for OBS, Streamlabs and similar programs, with the picture and what plays, as far as
you let it be shown. It needs `visualizer.use`; demo guests can't make one.

Visualizer → **Displays and overlays** → **New overlay** makes one and opens its builder (up to 20 overlays):

- **Parts**, up to 12: **Picture**, **Title and artist**, **Cover**, **Progress**, **Spectrum** and **Lyrics**. Each
  has a place and size in percent of the page, opacity, colors, rounded corners and, for text, alignment and size.
- **The page**: **Size** (1080p, 720p, 1440p, 4K, upright, or your own from 160 × 90 to 3840 × 2160), **Frames a
  second** (10–60, 30 unless you change it), **Quality**, **Preset**, **Colors**, **Font** and **See-through**.
- **What may be shown**: **Title**, **Artist**, **Cover** and **Progress** are on, **Album** and **Lyrics** off. **Hold
  back explicit songs**, and **When nothing may be shown** ("Show nothing at all" or "Go on with the picture only").
  "Only what's switched on leaves the server for this overlay. Nothing at all while you play in a private session, a
  hidden artist or playlist, or something your account may not see."
- **Follows**: whatever plays, or one of your players.

The preview is the real overlay at its size.

**Address and streaming software**: "Whoever has this address sees the overlay. Give it only to your streaming
software, and make a new one if somebody else got it." **Copy the address** copies it (`/overlay#viz_…`).

### Adding it to OBS

The builder shows these steps with your overlay's size:

1. In OBS, add a source to your scene: **Browser**.
2. Paste the address into **URL**; don't tick **Local file**.
3. Set **Width** and **Height** to the overlay's size (1920 and 1080 unless you changed it). If its frames a second
   aren't 30, tick **Use custom frame rate** and enter them.
4. Leave **Custom CSS** as it is and choose **OK**. The overlay is see-through by itself.

Inside OBS the overlay never shows text of its own, and it draws nothing while OBS hides the source. Opened in an
ordinary browser, a wrong or switched-off address says "This overlay doesn't exist, or it's switched off."

**New address** makes a new address: "The old address stops at once, also where it's in use: put the new one in your
streaming software." **Delete overlay** ends it for good. Changes you save reach pages showing it by themselves.

Lyrics in an overlay name where they come from ("Lyrics: LRCLIB" or "Lyrics: lrc.red"). An overlay never gets the
waveform, and never anything while a private session runs.

## Programs with an API key

A program or a module with an [API key](DEVELOPERS.md#sonara-visualizer) that has the scope `visualizer:read` ("Read
the visualizer") can follow the levels, frequency bands, beats and colors of what you play, for LED strips and other
hardware. It never gets the music itself. It gets the waveform only when you switch on **Programs with an API key get
the sound's waveform**, and titles only when the key also has `playback:read`. During a private session it gets
nothing about the music. At most 5 programs follow one person at a time; they're listed under **Connected now**.

How to connect is in [DEVELOPERS.md](DEVELOPERS.md#sonara-visualizer) and
[API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md) (`/ws/visualizer`).

## Lights

Lamps that follow the music: WLED, Home Assistant, Philips Hue and OpenRGB. "The server drives them, never more than
three noticeable changes a second, never brighter than a light allows, and puts them back as they were when they're
switched off."

Lights are off on a new server. An administrator switches them on (Settings → Server → Visualizer → **Use lights**)
and adds each light on the Lights page. Using lights needs `visualizer.use`; demo guests never get them.

### Using lights

Visualizer → **Lights**, or **Lights** under the picture.

- **Your lights** → **Lights** switches them on: "Lamps follow whatever you play." It says what they do ("They follow
  the music", "The music is paused", "Nothing plays: they rest") and what they follow (live, the stored analysis, or
  calm: only the song's colors). Switching takes up to three seconds.
- **How they follow the music**: **What the lamps show** (all alike, left and right, bass, middle and treble, or a
  gradient across the zones); **Brightest** (70 % unless you change it); **Quiet** ("Dark and slow, for the
  evening."); **How they react** (calm, with the energy, with the beat); **How strongly**; **Rising** and **Falling**;
  **Colors** (the song's, or your own); **Gentle** (as your flashing setting says, always or never); **When the music
  pauses** (dim them, keep the last color, put them back); and **Which lights**.
- **Gentle** moves brightness slowly, in steps of at most a quarter, and nothing pulses with the beat. Whatever you
  choose, a light changes noticeably at most three times a second, and never gets brighter than its administrator
  allows.
- One person's music drives a light at a time; one that is busy says "Somebody else's music has it".

The lights go back as they were when you switch them off, when the player isn't heard of for a minute, when nothing
plays for a quarter of an hour, and when what they need goes away (lights switched off on the server, recovery mode,
your access). A server that stopped in the middle puts them back when it starts again within an hour; later, it
takes it that somebody has changed them by hand. "Last switched off" says why they stopped.

### Adding lights (administrators)

"Only addresses entered here are contacted; Sonara never looks for devices on the network. Keys are kept encrypted and
never shown again."

Visualizer → Lights → **Lights of this server** → **Add a light**:

| Kind | Address | What it needs |
|------|---------|---------------|
| **WLED** | `http://192.168.1.50`, in your own network | Nothing more. **How WLED is driven**: **Live** sends every LED's color over UDP 25 times a second, and WLED goes back to its own state by itself two seconds after the last; **Calm** changes a color per segment about three times a second over its normal interface, for networks where UDP doesn't get through. WLED's own master brightness counts on top of Sonara's. |
| **Home Assistant** | `https://homeassistant.local:8123`, in your network or elsewhere with https | A **Long-lived access token**, made in Home Assistant under your profile, Security. |
| **Philips Hue** | `192.168.1.20`, the bridge in your network | Pairing: choose **Pair**, press the round button on the bridge, then choose **Pair** again within 30 seconds. Save the light within 15 minutes. Sonara uses the bridge's lamps, rooms and zones over its normal interface, which takes about ten lamp commands a second: colors follow the mood and the bridge fades them, never a flash per beat. A lamp somebody switched off meanwhile stays off. |
| **OpenRGB** | `192.168.1.30:6742`, in your own network | OpenRGB's SDK server on that computer, listening on its address in the network. It has no sign-in and no encryption: whoever reaches the port can change the lights, so let a firewall admit only the Sonara server. |

WLED and OpenRGB are reached only in your own network, Home Assistant and Hue elsewhere only over https. Plain http
works only in private networks. The server itself is never an address.

- **Home Assistant over http.** At an `http://` address, or one without a scheme (the server then uses http), the page
  warns before anything is sent: "At this address the token travels unencrypted over your network: an address without
  https:// is reached over http. Use https:// where Home Assistant has it."
- **Certificates.** A Home Assistant with a certificate of its own, or a Hue bridge whose certificate Signify didn't
  sign, asks "Is this your Home Assistant?" or "Is this your bridge?" with the certificate's fingerprint. For such a
  bridge the id it gives "comes from that same certificate, so an id that matches the bridge's label proves nothing."
  To be sure, read the fingerprint from another computer in the same network and compare, for example with
  `openssl s_client -connect <address>:443 | openssl x509 -noout -fingerprint -sha256` (for Home Assistant, its port
  instead of 443). **Yes, it's mine** trusts that certificate; from then on Sonara talks only to the device that has
  it.
- **Look at it** asks the light what it has, without changing anything on it. Then **Zones**: lamps lit together,
  **Where it is** (left, middle, right) and what they **Follow** (any part, bass, middle, treble). **Use the zones
  Sonara suggests** fills them in.
- **How and for whom**: **Brightest** (80 %; nobody gets it brighter), **May pulse with the beat**, **Correct the
  colors (gamma)** for WLED and OpenRGB, **Who may use it** (Administrators, Everyone who may use lights, or Chosen
  people) and **Switched on**.
- **Check** asks the light again; **Test** shows "Three seconds of colors, then it went back as it was."; **Remove**
  puts it back first where somebody's music has it, and forgets its address and key.

A light that fails is tried again after 1, 2, 4, 8 and 16 seconds, then paused and asked again every minute;
administrators get one notice under System. A refused key or a strange certificate isn't tried again until the light
is changed or switched on again. At most 50 lights. A Docker container reaches lights by their address in your
network; for a light on the same machine as Sonara, use the machine's address in your network, not `localhost`. See
[CONFIGURATION.md](CONFIGURATION.md#sonara-visualizer-visualizer).

## Workflows

[Sonara Flow](FLOW.md#visualizer) can react to the Visualizer and change it on your devices:

- **Triggers**: **Visualizer started**, **Visualizer stopped**, **Preset changed** (only when a person chose it),
  **Display connected**, **Display disconnected** and **Preset failed**.
- **Actions**: **Open the Visualizer**, **Close the Visualizer**, **Choose a preset**, **Choose a collection of
  presets**, **Next preset**, **Set the Visualizer's colors**, **Set intensity and brightness**, **Set the
  Visualizer's quality**, **Change displays**, **Lights on** and **Lights off**.
- **Conditions** on the kind of device, the theme, light or dark, the preset, how the Visualizer is shown and how the
  device draws, and on a song's energy, danceability and loudness.

An action reaches the device over Sonara Connect. A browser may need a click before it shows a picture full screen.
Presets with strong flashing start only on devices where you allowed them. Six ready-made templates are in
[FLOW.md](FLOW.md#templates).

## A look for a playlist, Collection, Blend, era or chapter

**Visualizer for this playlist…** in a playlist's menu (for this Blend or era in theirs), or the **Visualizer** button
on a Collection's or a chapter's page, chooses what the Visualizer shows while you play from it: a preset or a
collection, colors (also those of its picture or its covers: **Use these colors**), strength, brightness and the music
video. "It comes before your other rules, and only you see it: others who play it keep their own." It's a rule of
yours, listed with your rules; **On** switches it off without deleting it and **Take it away** deletes it. Eras and
chapters need Time Machine to be on.

## A Blend's shared look

Who may change a Blend's settings can give the Blend a look of its own: **Share a look…** on the Blend's Visualizer
dialog, under "Shared with everybody in {name}". It's a preset, a collection or colors, and only presets and
collections shared with the server, since everybody in the Blend has to be able to see them. "How strong it is and the
music video stay each person's own."

- Everybody who plays from the Blend sees it, unless one of their own rules says otherwise. What you chose for this
  Blend yourself ("Just for you") comes first.
- **Show it to me** off: "your own settings decide while you play from this Blend. Nobody else is told." Your choice
  is kept.
- While the Blend is archived or has ended, its look isn't used and the page says so: "This Blend is archived or has
  ended, so its look isn't used now and your own settings decide. It comes back when the Blend is restored."
- **Stop sharing** takes it away for everybody.

See [BLEND.md](BLEND.md).

## Themes

A theme can say which preset Now Playing begins with, suggest a preset it offers, choose colors (the preset's own, the
cover's or the theme's) and a transition. The theme's page says so, for example "Visualizer: begins with Aurora.", and
"What you choose in the visualizer comes first." Installing a theme installs no preset for anybody. How a theme says
it is in [THEMES.md](THEMES.md#sonara-visualizer). The official themes Midnight, Paper, Nocturne and Ultraviolet begin
with Nebula, Sakura, Stardust and Prism in the theme's colors, in their versions for Sonara 1.16.0.

## Rewind as visuals

A Rewind with cards has **Play as visuals**: the cards one after the other, full screen, over a picture that moves
with what plays. It starts no sound and keeps your flashing and motion limits and your start preset. Arrow keys go
back and on, Space pauses, Escape closes. With the Visualizer off, the cards show without a picture.

## Counting which presets you use

Visualizer → Settings → Privacy → **Count which presets I use** (off): "How often and how long, for you only. Nothing
is counted in a private session. Off deletes the numbers." It shows **The last 30 days** there, with **Delete the
numbers**.

While counting is on, [Insights](INSIGHTS.md#dashboards) has the numbers too: the dataset **Visualizer** (time watched,
times shown, different presets, by day, week, month and preset) and the widgets **Pictures you watched** and **Time
with the Visualizer**. Nothing about songs, devices or the time of day is counted, and days older than a year go.
Administrators can switch counting off for the server.

Insights → Server has a **Visualizer** section for administrators: how often pictures opened, couldn't be drawn, were
too slow, lost the graphics card or were drawn a simpler way, by the way of drawing. It names nobody.

## Module visualizers

Modules can add to the Visualizer in three ways:

- **Presets**: presets a module brings show for everyone on the server, marked with the module's name. An update of
  the module replaces them in place, so collections and rules that name them keep working. Nobody sees them while the
  module is off; removing the module removes them.
- **Importers**: a module can read other file formats in **Import presets**. It gets the file's name and text, not who
  asks, and nothing is kept until you save.
- **Module visualizers**: a module's own picture, drawn in its own sandboxed frame instead of a preset.

The gallery's **Module visualizers** row appears while **Custom components from modules** is on in your appearance
settings and a module has a visualizer. "Drawn by your modules in their own frame, instead of a preset, so Sonara's
limits on flashing and motion don't reach into them." Once started:

- it shows in the full-screen player, immersive and ambient, and holds like a preset you chose: rules, collections and
  the song's timeline don't replace it. Choosing a preset brings Sonara's picture back;
- **About this picture** names the module and what it hears (the levels and beats, the spectrum, or nothing), and
  "Why this picture?";
- **Adjust the picture**'s intensity and brightness don't reach it, nor ambient's dimming and slow moves;
- the camera is hidden, since a module's frame can't be saved;
- it gets the waveform only when you let programs have it.

When the module goes away or custom components are switched off, Sonara's choice takes over again.

A module visualizer's frame gets what the Visualizer hears in your browser. It can pass that on to its module only
when the module may read playback and you share your listening with modules. A module's server follows the
Visualizer only with the permission `visualizer:read`, and only for people who share their listening with modules.
How to write one is in [MODULES.md](MODULES.md#components-for-the-visualizer); presets and importers are in
[Sonara Visualizer extensions](MODULES.md#sonara-visualizer-extensions).

## Backups and the recycle bin

- Deleted presets and collections go to the recycle bin with their pictures, and come back from there. Rules and
  timelines are deleted for good.
- [Vault](BACKUPS.md) keeps presets, collections, rules, timelines, overlays, lights, Blends' looks and settings with
  the database, and the pictures in presets with the kept originals. The stored analysis isn't backed up: it's made
  again.
- Presets and collections have a revision history and can be restored one by one, also as a copy.
- After a restore of the whole server (`sonara vault restore`, unless `--keep-credentials`), overlay addresses are
  taken back ("it came back with a restored backup: make a new address"). After any restore, lights are switched off
  and wait to be checked and switched on again.
- **Download my data** (Settings → Privacy) includes your presets, favorites, collections, rules, timelines, which
  pictures you uploaded (by id, not the files), the settings per device, the Blends whose shared look you turned off,
  and the usage numbers if you count them.

## For administrators

Settings → Server → **Visualizer**. "Moving pictures that follow the music, drawn by each person's browser. These
settings are for everyone on this server."

| Setting | Default | What it does |
|---------|---------|--------------|
| **Visualizer** | On | Off: its pages are gone for everyone and nothing can be started. |
| **Presets** | 500 | How many presets of their own one person may keep (1–10,000). |
| **Pictures** | 200 | How many pictures one person may upload for presets (0–5,000; 0: nobody can add any). |
| **Prepare songs when asked** | On | Stored analysis: "The server reads a song once when somebody needs it. It uses the processor for a few seconds a song." |
| **Space for it** | 256 MB | Room for stored analysis (16–10,240 MB). "The songs used longest ago go first. They can be made again." |
| **Displays** | On | People can open the Visualizer on another screen. |
| **Overlays** | On | People can make overlays. Off: those that exist show nothing. |
| **Programs with an API key** | On | Programs and modules with `visualizer:read` can follow the levels and beats of their person. |
| **Updates a second** | 30 | For each display, overlay and program, at most (1–30). |
| **Use lights** | Off | Off: the lights stay in the list and nothing is sent to them. |
| **People may count which presets they use** | On | Everyone switches counting on for themselves; it's off until they do. |

Lowering a limit keeps what is there. The setting names in the API are in
[CONFIGURATION.md](CONFIGURATION.md#sonara-visualizer-visualizer); there is no environment variable for the
Visualizer.

What to know about the work behind it:

- Stored analysis runs on the worker's `analysis` queue and needs FFmpeg. A worker started with its own list of queues
  has to include it.
- It's kept in the cache folder (`visualizer/envelopes`) and never backed up.
- Analysis of a file on a remote storage location counts as "Audio analysis and waveforms" in its transfers. Live
  analysis of music streamed straight from a bucket needs the bucket's CORS; see
  [STORAGE.md](STORAGE.md#streaming-modes).
- In recovery mode overlays, programs and lights stop.

## Privacy

Visualizer → Settings → **Privacy**: "What leaves this player, and what Sonara keeps about the presets you use."

| Setting | Default | What it does |
|---------|---------|--------------|
| **Other screens may follow my player** | On | "Displays you connect show the picture and what plays. Off: they disconnect at once." |
| **Overlays for streaming software** | On | "Pages for OBS and similar programs. Off: they stop at once." |
| **Programs with an API key get the sound's waveform** | Off | "Off: they get the levels, beats and colors only." |
| **Count which presets I use** | Off | See [Counting which presets you use](#counting-which-presets-you-use). |

- Nothing that follows your music carries the sound itself: displays, overlays, programs and modules get levels,
  frequency bands, beats and colors.
- While you play in a private session, overlays and programs get nothing about the music; your own displays go on. An
  overlay also gets nothing for hidden artists and playlists, and, if you chose, for explicit songs.
- No notification comes when a screen, an overlay or a program starts following your music. They're listed under
  **Displays and overlays** and in the list of devices to play on, and you can end them there.
- Settings → Privacy has a **Visualizer** summary of what others can see of your music through the Visualizer.

## Troubleshooting

| What you see | What to do |
|--------------|------------|
| There is no Visualizer button | You or the server turned it off, or your account can't play music. |
| The Visualizer button can't be pressed | It opens in the full-screen player, which needs a song: play something, or open it as immersive or ambient. |
| "Not reacting: no sound processing" on an iPhone or iPad | Switch on **Equalizer, crossfades and volume normalization** (Settings → Playback → On this iPhone or iPad), or let it follow the stored analysis. |
| "Not reacting: video player" | The music video plays in YouTube's, Vimeo's or Dailymotion's player, whose sound can't be read. Go back to the audio, or have the song analysed. |
| "Not reacting: press play" | Live analysis starts with the first song played in that tab. |
| "Only silence comes from it" with music from a bucket | Set the bucket's CORS (Settings → Storage → the location → Streaming → **Bucket CORS**). |
| The picture is black, or "Lighter picture" | The preset was too much for the device. Choose a lower **Quality**, **Test this device**, or set **Drawing** to **Canvas**. |
| The picture comes before or after the sound | Move **Picture and sound**, or **Measure it**. |
| A preset doesn't start by itself any more | It stopped three times there. **Stopped too often here** → **Let it start again**. |
| A preset asks before it starts | It flashes strongly. **Allow and show it**, or leave it. |
| OBS shows nothing | Check the address (a new address stops the old one), that **Overlays** are on for the server and for you, that nothing private plays, and **When nothing may be shown**. |
| A display says "Displays are switched off" | **Other screens may follow my player** is off, or the server's **Displays**. |
| Lights don't react | **Use lights** on the server, the light **Switched on** and open to you, **Check** it, and look at "Last switched off". |

More is in [TROUBLESHOOTING.md](TROUBLESHOOTING.md#visualizer).

## What the Visualizer doesn't do

- **Change the music.** It never pauses, delays or alters the sound, and it isn't an equalizer.
- **Record sound.** Pictures and clips are silent: the picture is yours, the music isn't Sonara's to export.
- **Draw over or into YouTube, Vimeo or Dailymotion players.** Their videos play beside the picture.
- **Name a song's verse or chorus.** Analysis finds sections, rises, drops and quiet parts; you name them in a
  timeline.
- **Find lights by itself.** Only addresses an administrator enters are contacted.
- **Use Hue Entertainment streaming, DMX or Art-Net.** Modules can.
- **Use WebGPU or WebGL 1.** It draws with WebGL 2, a canvas without the graphics card, or a lighter picture.
- **Run as a desktop wallpaper.**
- **Translate lyrics.** Sonara has no translations to show.
- **Take colors from artist pictures** where Sonara has none.
- **Run a module's code inside Sonara's page.** Module visualizers run in their own sandboxed frame.
