# Sonara Flow

Sonara Flow automates Sonara. A **workflow** waits for something to happen (a track is imported, you like a song, it's Monday morning, a webhook arrives), checks what you want checked, and then does things: adds tracks to playlists, asks for a download, sends a notification, scans the library, and so on.

You build workflows in the web app under **Flow**, on a canvas where you connect steps, or with a simpler rule builder ("when … if … then …"). Nothing needs code. Workflows run in the background, on their own worker queue, so music playback never waits for them and a failing workflow never interrupts it.

This guide explains how workflows behave. The full API is in [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md) ("Sonara Flow").

## Who can use it

| Permission | Who has it by default | What it allows |
|------------|-----------------------|----------------|
| `flow.use` ("Use automations") | Administrators, library managers, standard users | Personal workflows: create, edit, test and run them; share them |
| `flow.manage` ("Manage automations") | Administrators | System workflows, everyone's workflows and runs, and Settings → Flow |

Demo guests can't use Flow.

**Three kinds of workflow:**
- **Personal** workflows are yours. They act as you: they only see what you can see and only do what your permissions allow.
- **Shared** workflows are personal workflows you shared with people or roles, to view, run or edit. They still act as you, the owner, whoever runs them.
- **System** workflows belong to the server, for administrators: library maintenance, acquisition, storage. They act as the system. Only people with `flow.manage` see, create, edit or turn them on. Steps that work on someone's things (playlists, playback, the wishlist, recommendations) name that person in their **For whom** setting; the step then needs that person to hold the permission too, and their content restrictions apply. Personal and shared workflows always act for their owner, and leave that setting empty.

**Every step needs a permission.** Each kind of step says which Sonara permission it needs ("Add to playlist" needs `playlists.create`, for example). The workflow's owner must hold it when the step runs, or the step fails with `permission_missing`. Someone who runs a workflow they don't own (a person it's shared with, or an administrator) must also hold every permission its steps need.

## Building a workflow

A workflow is a graph: **nodes** (the steps) joined by **connections**. Every workflow starts with at least one trigger; the other nodes run when the nodes before them finish. Each node has a settings panel, and shows its last result on the canvas.

**Drafts and versions.** The editor saves your changes as a draft automatically. **Publish** checks the draft and stores it as a new, numbered version; that's the version that runs. A run always finishes on the version it started with, even if you publish again meanwhile. A workflow can only be turned on once it has a published version, and new workflows start switched off.

**Checks.** The editor shows problems as you work: missing settings, connections to outputs that don't exist, loops (a workflow can't loop back on itself; use For Each or Wait Until to repeat things), and nodes nothing leads to. Drafts are saved anyway; publishing needs them fixed. A workflow can have up to 300 nodes and 600 connections.

## Triggers: when it starts

| Trigger | Starts the workflow |
|---------|---------------------|
| **Events** | When something happens in Sonara. **Library:** track discovered by a scan, imported, removed, identification requested, identified or not identified, metadata updated, genre assigned, duplicate detected, analysis completed, missing file detected, original recording missing, alternative recording discovered, new album, new artist, library scan started or completed. **Acquisition:** download requested, started, completed or failed, approval requested, playlist synchronization completed, new external playlist entry, new authorized source for a wishlist entry. **Playback:** track started, completed, skipped or paused, queue finished, playback moved to another device, listening milestones (a track's 10th, 25th … 1000th play; 1, 10 … 10,000 hours of listening). **You:** track liked, track disliked ("Don't recommend"), playlist created or changed, track added to a playlist, artist followed, preferences changed (which ones, never their values), discovery mixes made, Rewind made, notification received, new account registered. **System:** Sonara started, scheduled maintenance completed, storage running low, backup completed, an integration unavailable, a module installed or updated, a background job failed. Modules and event webhooks can receive the same events ([MODULES.md](MODULES.md#hooks)). |
| **On a schedule** | Every few minutes, hourly, daily, weekly, monthly, once at a date and time, or on a cron schedule, in a time zone you choose. If the server was down when a run was due, it runs once when it's back, not once for every missed time. |
| **Run manually** | When someone starts it: from the editor, or from the menu of a track, album, artist or playlist (the workflow then runs on that item). |
| **Webhook received** | When something posts JSON (up to 64 KB) to the workflow's secret address. The address is shown once, after publishing; you can generate a new one. With a signing secret, requests must be signed (HMAC-SHA256 over the timestamp and the body, like Sonara's own webhooks). |
| **API request** | `POST /api/v1/flow/workflows/{id}/run` with an API key that has the `flow:run` scope (Settings → Developer). |
| **Module events** | When a module fires one of its triggers (see [Module nodes](#module-nodes)). |

**Whose events.** Personal and shared workflows only receive events about their owner (your playback, your likes, your playlists) and library or system events their owner may see. System workflows receive everything.

**Filters.** Event triggers have an optional "Only when" condition, checked before anything is recorded. Events that don't match never start a run and leave no trace, which keeps the history clean (for example, "Track imported, only when the genre contains Rock").

## Conditions: what to check

Conditions decide whether a workflow continues, and which branch it takes. They're used by **If**, **Filter**, **Switch** (with conditions) and **Wait Until**, and by trigger filters.

A condition compares a **field** with a value, and conditions can be combined with **all of** (and), **any of** (or) and **not**, nested up to 10 levels. Fields come in groups:

- **Music metadata:** title, artist, album, genre, genre or parent genre, subgenre, mood, activity, language, release year, explicit content, custom tags, recording version (cover, remix, nightcore…).
- **Audio:** BPM, musical key, duration, codec, bitrate, sample rate, bit depth, file size, fingerprint and metadata confidence, audio quality (from hi-res lossless to low-quality lossy).
- **Library:** the recording exists locally, it's an alternative version, its original exists, a music video exists, a duplicate exists, the album is complete, the track is in a playlist, the track is in a library folder, the track has missing metadata (which details).
- **Listening** (yours; server totals in system workflows): play count, skip count, last played, favorite, rating, listening time, frequently played artist.
- **System:** free disk space (the lowest, the data folder's, or the track's library folder's), download queue size, workers online, a worker available, available music services, time of day, day of week, the owner's permissions.

Fields whose values name something (a playlist, a library folder, a recording version) offer a picker for the value. Expressions reach the same values: `{{trigger.track.bpm}}`, `{{system.free_bytes}}`.

**Operators:** equals, does not equal, contains, does not contain, starts with, ends with, greater or less than (or equal), between, exists, does not exist, is empty, is not empty, **matches** a pattern, and within (or not within) the last period. Text comparisons ignore case. Patterns are simple wildcards, `*` for any text and `?` for one character (`*remix*`), never regular expressions, so they can't be made to run forever. Periods are written like `45m`, `12h`, `7d`, `2w` or `1d12h`.

A condition can also compare anything a workflow knows, with an expression: `expr:nodes.find.count` greater than `0`.

## Actions: what it does

Actions use Sonara's own features, with their usual rules: metadata locks are respected, downloads only ever come from your authorized sources, and nothing is deleted unless you turn on an explicit "permanently" option. The catalogue in the editor lists every action with its permission. They are grouped like this:

- **Library:** scan the library or a folder, identify a recording, fingerprint and analyze audio, refresh metadata, assign genres and moods, add or remove tags, update or lock metadata, organize files, move a recording to another library, flag it for review, move a file to quarantine.
- **Discovery:** find the original recording, covers, nightcore versions and remixes, music videos, related artists, similar tracks and missing album tracks; add a recording to the wishlist.
- **Acquisition:** queue an authorized download, request approval, retry or cancel a download, pause or resume the download queue, sync an external playlist, change a download's priority. Workflows never skip the authorized sources, even when an administrator owns them: every download a workflow asks for is marked automatic, so the authorized-source list is checked when it's requested and again when it downloads. **Approval follows the owner:** whether a workflow's download waits for approval depends on whom it's for, exactly as if that person asked: the owner of a personal or shared workflow, or the person a system workflow's step names (with nobody named, it waits whenever Settings → Acquisition requires approval). So an administrator's workflow downloads without approval when the administrator could; only the source list is forced. "Request acquisition approval" always waits for an approval. Queueing, requesting approval and retrying count toward the workflow's **downloads per day** (25 by default; over it the step fails with `limit_reached:daily_acquisitions`), on top of Sonara's own limits: acquisition on or off, the pause, durations, sizes, free space, duplicates and the discovery storage quota.
- **Playlists:** create, add or remove tracks, refresh a smart playlist, duplicate, export, create a folder, change the artwork.
- **Playback** (on your own devices only): start, pause, resume, add to the queue, play next, volume, shuffle, repeat, move playback to another device.
- **Notifications:** in-app notifications, a Discord or generic webhook (one you set up in Settings → Notifications, picked by name), an alert to administrators, a request for manual review.
- **System:** a library report, an integrity check, a backup, refreshing an integration, "less like this" feedback for recommendations, and running another workflow.

Modules can add their own actions (see [Module nodes](#module-nodes)).

Every action has an optional **Failed** output. When it's connected, a failure continues there (with the error's code and message) instead of failing the run.

Actions that move files (organize, move to another library, quarantine) are marked as changes that can't be undone, and do nothing until their confirmation ("I understand this moves the file") is on. No action deletes audio. Metadata changes leave locked fields alone unless the step's "Change locked fields" option is on, and every change is in the metadata history. Actions that find several things (similar tracks, missing album tracks, versions…) give `items` and `count`, ready for For Each.

## Logic

| Node | What it does | Outputs |
|------|--------------|---------|
| **If** | Checks a condition | `true`, `false` |
| **Switch** | Picks the first case whose value or condition matches | one per case, and `default` |
| **Filter** | Keeps the items of a list that match a condition | `out` (the kept items), `empty` |
| **For Each** | Runs the steps connected to `item` once per item (`item` and `index` are available there), a few at a time if you like | `item`, then `done` with every item's result |
| **Parallel** | Runs its branches at the same time, at most so many at once | `out` |
| **Merge** | Waits for every incoming branch (or continues on the first) | `out` |
| **Wait** | Pauses for a while | `out` |
| **Wait Until** | Checks a condition every so often (at least every minute) until it holds or a deadline passes | `met`, `timeout` |
| **Approval** | Asks people to approve or reject | `approved`, `rejected`, `expired` |
| **Stop** | Ends the run, as completed or failed | none |
| **Sub-workflow** | Runs another workflow with inputs and waits for it | `out`, `error` |

Branches that aren't taken are skipped, and a node whose every input was skipped is skipped too. Waits and approvals don't hold anything up: the run is parked and picked up again when it's time (checked about once a minute). For Each and Filter handle at most 500 items by default.

## Variables and expressions

Text settings can contain **expressions** in double braces: `Imported {{track.title}} by {{track.artist}} into {{library.name}}.` A setting that is exactly one expression keeps its type, so `{{nodes.find.items}}` is a list, not text.

**What you can refer to:**
- `trigger`: what started the run, for example `trigger.track.title` or `trigger.playlist.name` (things named by id, like `track_id`, are looked up as the owner sees them). Shortcuts: `{{track.title}}` means `{{trigger.track.title}}`, and the same goes for `library`, `playlist` and the other parts of the trigger.
- `vars`: the workflow's variables (set in the editor) and those set during the run by **Set variable**.
- `nodes.<node id>`: the output of an earlier step, such as `nodes.find.count`.
- `item` and `index`: inside For Each and Filter.
- `execution` (`id`, `started_at`, `workflow.name`, `test`), `user` (the owner's id, name and user name; empty for system workflows), `now`, and `system` (free disk space, download queue…).

**The language** is Sonara's own and deliberately small: paths (`a.b`, `a[0]`, `a["key"]`), text, numbers, `true`, `false`, `null`, lists, comparisons, `and`, `or`, `not`, arithmetic, and filters written `value | name(arguments)`: `lower`, `upper`, `trim`, `length`, `default(x)`, `join(", ")`, `first`, `last`, `round(n)`, `truncate(n)`, `date("%Y-%m-%d")`, `number`, `text`, `bool`, `unique`, `sort`, `split`, `replace`, `sum`, `abs`. It never runs Python, JavaScript or shell commands. Something missing is simply empty; it never fails a run. Expressions are limited in length and in how much work they can do, so a mistake can't hang the server.

**Transform nodes** reshape data: render text from a template, pick a value at a path, work on lists (first, last, count, join, sort, unique, slice), do arithmetic, and work with dates.

**Secrets** (a webhook's signing secret, a module's token) are stored encrypted, shown only as "set", never exported and removed from run logs.

## Approvals

An **Approval** node pauses the run and asks for a decision: people who hold a permission you choose (by default `flow.manage`), or people you pick by name. They get a notification and decide under **Flow → Approvals**, optionally with a note. The run continues on `approved` or `rejected`; if nobody decides before the deadline (three days by default), it continues on `expired`.

## Testing

**Test** runs the draft (or a version) without changing anything:
- actions that support it only describe what they would do ("Would add “Song” to “Gym”");
- read-only steps really run, so you see real data;
- waits don't wait, and approvals take the answer you choose (approved by default);
- you can give a sample: a track, album, artist or playlist, or a raw payload, used as what started the run.

Test runs never count toward limits, and anything they cause never starts other workflows.

## Runs and history

Every run is listed with its steps, their inputs and outputs (secrets removed), errors, retries and timings. A run is **pending** (queued), **running**, **waiting**, **awaiting approval**, **completed**, **partial** (finished, but a branch failed into a Failed output), **failed**, **cancelled**, **timed out**, or **skipped** (it didn't start: a rate limit, a cooldown, a duplicate event, or loop protection, with the reason).

You can cancel a run (waiting steps stop at once; a running step finishes first) or retry it with the same trigger on the current version. Finished runs are kept 30 days, failed ones 60.

**Failures and retries.** A step that fails can be retried automatically, with a growing pause between tries (30 seconds, then a minute, and so on, at most an hour); set this per node or for the whole workflow. Steps that only change Sonara's database are re-run safely after a restart; steps that reach the outside world (a webhook, a module, a player) fail as "interrupted" instead, and their retry policy decides.

## Limits and loop protection

Automations can trigger each other. Flow prevents runaway chains:

- **Events caused by a workflow don't start other workflows** unless those workflows allow it ("Start from events caused by workflows", off by default).
- When they do, a chain stops after a maximum depth (3 by default), and a workflow never starts again within its own chain. Those runs are recorded as skipped ("loop prevented", "too deep"), and the workflow shows a warning.
- The editor warns when enabled workflows could start each other in a loop, and explains how.
- The same event starts a workflow at most once.

**Per workflow** (in its options, within the server's limits): runs per hour (60 by default), a cooldown between runs, how many of its runs may run at once (1 by default; more wait their turn), downloads per day (25 by default), a time limit, a limit on actions per run, a default retry policy, and what happens after an action's last retry (stop the run, or let the other branches finish). A workflow that fails 5 times in a row, or hits its hourly limit 3 hours running, is **suspended** and its owner (for system workflows, the administrators) notified; resume it once it's fixed. Runs over a rate limit or cooldown are recorded as skipped (at most one row a minute per workflow, with a count). A run that goes over its actions or loop items fails with `limit_reached:<which>`, and one that goes over its minutes is timed out.

**Per server** (Settings → Flow, `flow.manage`):

| Setting | Default | Meaning |
|---------|---------|---------|
| Flow on | on | Off: no trigger fires and no run starts (waiting runs stay waiting) |
| Emergency stop | off | Like off, shown as an alert; running steps finish their current step, then stop |
| Runs at once | 4 | Across the server |
| Maximum depth | 3 | How many workflow-caused hops a chain may have |
| Actions per run | 200 | |
| Minutes per run | 60 | Running time, not counting waits and approvals |
| Runs per hour | 60 | The default for each workflow |
| Events from workflows start workflows | off | The default for new workflows |
| Items per loop | 500 | For Each and Filter |
| Downloads per day | 25 | The default for each workflow |
| History | 30 days | Failures are kept twice as long |

**Fixed limits:** 300 nodes and 600 connections per workflow, 64 KB of settings per node and 1 MB per workflow; expressions up to 1,000 characters and 10,000 evaluation steps; conditions nested up to 10 levels; webhook bodies up to 64 KB; imported files up to 2 MB.

## Sharing

The owner (or someone with `flow.manage`) shares a personal workflow with people or roles:
- **view**: see it and its runs;
- **run**: also run it, if they hold the permissions its steps need;
- **edit**: also change and publish it. Their changes are recorded; the workflow still acts as its owner.

Sharing a workflow turns it into a shared one. System workflows aren't shared: everyone with `flow.manage` manages them. **Duplicate** makes your own copy (someone else's workflow becomes your personal one, without its secrets).

## Import and export

**Export** saves a workflow as a file (`<name>.sonara-flow.json`) you can keep, share or import on another server. The file never contains:
- secrets;
- things that only exist on your server, picked by id: webhooks, devices, playlists, playlist folders, people (including whom a system workflow's step acts for), library folders, subscriptions, other workflows (an expression that finds them, like `{{trigger.playlist.id}}`, is kept);
- anything about you: owner, shares, run history.

It lists what was removed (so whoever imports it is asked to choose again), the permissions its steps need and the modules it uses.

**Import** (Flow → Import) checks the file first: its format and version, its size (at most 2 MB), and its graph (unknown kinds of steps, broken connections or loops refuse it). Then it creates the workflow **switched off and unpublished**, owned by you. It's personal, unless the file is a system workflow and you have `flow.manage`. Before anything can run, you see a review:

- the permissions it uses, and which of them you lack (steps that need those would fail);
- what it can change for good, with its "permanently delete"-style options (and "change locked metadata too") already **turned off**: turn them back on in the editor only if you mean it;
- what it sends outside Sonara (webhooks, modules) and whether it can be started from outside (webhook triggers);
- modules it needs that aren't installed or enabled;
- the settings to fill in again.

**An imported workflow never runs before you've reviewed it, published it and turned it on.**

## Templates

Templates are ready-made workflows to start from (Flow → Templates, or when creating a workflow). They come from the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry) your server reads: the **official** ones, maintained in [Sonara-Templates](https://github.com/Open-Sonara/Sonara-Templates) and signed with the Sonara project's key, and community ones. Each shows what it needs: permissions and modules.

Using a template downloads it (its checksum and signature are checked), then imports it exactly like a file: you get your own copy, switched off, with the same review and the settings to fill in (a playlist, a Discord webhook…).

## Module nodes

Modules can add their own **triggers** (the module starts workflows with its events) and **actions** (workflows call the module), shown in the editor under the module's name. An administrator grants these when installing the module (the permissions `automation:triggers` and `automation:actions`).

- Sonara only calls a module's action when the workflow's owner holds the permission the action declares, and sends the module the step's settings in a signed request.
- In test runs, a module action is either asked to describe what it would do (when the module supports it) or skipped.
- Events a module fires about a person only reach that person's workflows, and only if they share their activity with modules (Settings → Privacy).
- If the module is disabled or loses the permission, its nodes become unavailable: the editor says why, workflows that use them can't be published or turned on, and their steps fail. They come back when the module does.

For module developers, the protocol is in [MODULES.md](MODULES.md#automation-sonara-flow), and the SDKs implement it ([SDK.md](SDK.md)).
