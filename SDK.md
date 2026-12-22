# Sonara SDKs

Sonara has two official software development kits. Both cover the REST API, real-time events and the module protocol, and come with testing tools. They live in their own repository, [Open-Sonara/Sonara-SDK](https://github.com/Open-Sonara/Sonara-SDK). Modules built with them, including the example to start from, are in [Open-Sonara/Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules). The SDKs are MIT-licensed, so modules and tools built with them can use any license.

| | Python | TypeScript / JavaScript |
|-|--------|-------------------------|
| Location | [Sonara-SDK/python](https://github.com/Open-Sonara/Sonara-SDK/tree/main/python) (`sonara-sdk`) | [Sonara-SDK/typescript](https://github.com/Open-Sonara/Sonara-SDK/tree/main/typescript) (`sonara-sdk`) |
| Runtime | Python 3.11+, `httpx` | Node 20+ (the API client and events also work in browsers); no runtime dependencies |
| API client | `SonaraClient` | `SonaraClient` |
| Events | `events()` (server-sent events) and `socket_events()` (WebSocket), both resuming with `since` | `events()` (server-sent events) and `socketEvents()` from `sonara-sdk/socket` (WebSocket, Node), both resuming with `since` |
| Modules | `Module` (decorators) | `Module` (`sonara-sdk/module`) |
| Workflow triggers and actions (Sonara Flow) | `@module.automation_action`, `module.automation_trigger`, `module.fire()`, `sonara_sdk.automation` | `module.automationAction()`, `module.automationTrigger()`, `module.fire()`, `ActionError` |
| UI blocks | `sonara_sdk.ui` | `ui` |
| Manifests | `Manifest` with `check()` | `Manifest` type with `checkManifest()` |
| Logging | `sonara_sdk.log.configure_logging()` | `sonara-sdk/log` `createLogger()` |
| Testing | `SonaraHarness`, `MockSonara` (with real event streams) | `SonaraHarness`, `MockSonara` (`sonara-sdk/testing`, with real event streams) |
| Directory tools | `sonara-registry` (checksums, keys, signatures) | — |

[Listening Journal](https://github.com/Open-Sonara/Sonara-Modules/tree/main/listening-journal) in Sonara-Modules is a complete module built with the Python SDK. It includes a manifest, interface extensions, hooks, a music service, tests and a Dockerfile.

## Install

The packages aren't on PyPI or npm yet:

```bash
pip install "sonara-sdk @ git+https://github.com/Open-Sonara/Sonara-SDK#subdirectory=python"
```

For TypeScript, clone the repository and build `typescript/`. See the [Sonara-SDK README](https://github.com/Open-Sonara/Sonara-SDK#install).

## The protocol contract

[module-protocol-v1.json](https://github.com/Open-Sonara/Sonara/blob/main/docs/module-protocol-v1.json) is generated from the server's code and checked by its tests. It lists the permissions, events, capabilities, interface keys, block types and badge tones, the manifest rules the server enforces (which interface groups show content and which take blocks only, refresh and component height limits, what a static module can't have, the custom component asset types and path pattern), plus the request signature format with a test vector. Regenerate it in the Sonara repository after changing any of them:

```bash
cd server && uv run python -m sonara.services.modules.protocol > ../docs/module-protocol-v1.json
```

The SDK repository keeps a copy (`scripts/sync_protocol.py` there fetches it), and both SDKs test their constants against it. A protocol change in Sonara therefore shows up as a failing SDK test until the SDKs catch up.

`scripts/sync_protocol.py` also copies Sonara Visualizer's catalog (`catalog.json`) into both SDKs, which check preset documents against it, and their tests run the shared vectors in `testdata/visualizer-presets.json`, recorded from Sonara's own check.

## Authentication

- **Scripts and services** use an API key (Settings → API keys). A key reaches only what its scopes allow, and never the administration endpoints. See [DEVELOPERS.md](DEVELOPERS.md).
- **Modules** don't need you to create a key. Sonara creates a service account and a scoped key when an administrator enables the module, and sends them with `POST /sonara/v1/activate`. The SDKs keep them, and `module.client()` returns a client that uses that key.
- **The module's secret is shared first.** The SDKs verify the activation's signature like every request, so a module only accepts an activation signed with the secret it knows (`SONARA_MODULE_SECRET`). Either copy Sonara's secret from the module's page into the module, or start the module with your own secret and give Sonara the same value when registering it (see [MODULES.md](MODULES.md#activation-and-the-modules-secret)). A module without a secret refuses activation (`401`) and logs how to fix it. For local development only, `Module(..., insecure_activation=True)`, `new Module(id, { insecureActivation: true })` or `SONARA_INSECURE_ACTIVATION=1` accept the first activation unsigned, as SDK 1.0 did.
- **Public pages** shouldn't contain keys at all. Use the public profile and widget endpoints instead.

Both clients:
- send `Authorization: Bearer <key>`;
- have helpers for what modules hand to Sonara: library scans (`start_scan()`/`scans()`, `startScan()`/`scans()`), files for the Inbox (`upload_to_inbox()`, `uploadToInbox()`) and analysis results (`store_analysis()`, `remove_analysis()`, `analysis_results()`; `storeAnalysis()`, `removeAnalysis()`, `analysisResults()`);
- retry `429` and `503` answers (honoring `Retry-After`);
- raise `SonaraAPIError` with `status`, `code`, `message`, `details` and `fields`, which holds the field errors of a `validation_error`.

## Events

`events()` connects to `GET /api/v1/events?channels=&since=`. After a dropped connection it reconnects with the last `seq`, and the server replays what was missed (the last 200 events per user, for a day). `ping` and `hello` frames are skipped.

The WebSocket clients (`socket_events()` and `SonaraSocket` in Python; `socketEvents()` and `SonaraSocket` from `sonara-sdk/socket` in TypeScript) speak the `/api/v1/ws` protocol: they subscribe to the channels you ask for, skip `hello`, `snapshot`, `ping`, `pong` and `subscribed`, pass `resync` on (refetch the state when you get it), and reconnect with `since`. They need no extra packages; the TypeScript one runs in Node (browsers use their own `WebSocket` with the session cookie). A module's service key gets the channels its grants cover (see [MODULES.md](MODULES.md#real-time-events)).

What moves with the music in Sonara Visualizer isn't an event: a key with `visualizer:read` reads it from the WebSocket `/ws/visualizer` (at the server's address, not under `/api/v1`) as a `reader`; a module's key names the person with `user_id` (see [MODULES.md](MODULES.md#real-time-events) and [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md)). The SDKs have no client for it yet; their READMEs show the hello and the frames.

## Writing a module

A module is a web service that answers Sonara's signed requests (see [MODULES.md](MODULES.md)). With an SDK you register handlers, and the SDK does the rest:
- it checks every signature in constant time and refuses requests older than five minutes;
- it handles `activate`, `configure`, `deactivate`, `uninstall` and `health`;
- it dispatches hooks, UI pages, actions, provider operations, recognition, workflow actions, storage calls, the questions of Sonara Blend and Sonara Insights, and Sonara Visualizer importers;
- it answers `500` with the error when a handler fails, so Sonara logs it and retries hooks. Raising or throwing `NotFound` answers `404`, which providers use to mean "not found" rather than "unavailable".

With a manifest passed to `Module`, `GET /manifest.json` serves it, so administrators can register the module by its address (`http://my-module:8080/manifest.json`).

```python
module = Module("community.example.hello", manifest=manifest)

@module.on("playback.completed")
def played(event): ...

@module.ui("/cards/status")
def status(request): return ui.page("Status", ui.text(f"Hello {request.user_id}"))

@module.provider("search_tracks")
def search(request): return {"tracks": [...]}

@module.on_configure
def configured(config): ...

module.serve(port=8080)
```

```ts
const module = new Module("community.example.hello", { manifest });
module.on("playback.completed", (event) => { /* … */ });
module.ui("/cards/status", (request) => ui.page("Status", [ui.text(`Hello ${request.userId}`)]));
module.provider("search_tracks", async () => ({ tracks: [] }));
module.serve(8080);
```

**Storage adapters** (SDK 1.1): `module.storage_provider("key", provider, …)` in Python and `module.storageProvider(key, spec, provider)` in TypeScript register an object store Sonara can keep media in. The provider implements `list`, `head` and `read`, and optionally `test`, `write`, `copy`, `delete` and `usage`. The SDK serves the signed storage calls, streams ranged reads with `Content-Range`, keeps uploads in a temporary file and hands them to `write` only after their size and SHA-256 match, maps errors to the protocol (`ObjectNotFound` 404, `AccessDenied` 403, `ProviderUnavailable` 503…) and replaces secret settings with `***` in messages. `storage_manifest()` / `storageManifest()` build the manifest's `storage` section. See [Storage adapters](MODULES.md#storage-adapters).

### Sonara Blend extensions

A module granted `blend:extend` can add to [Sonara Blend](BLEND.md#extensions-from-modules) (Sonara 1.14.0 and later): compatibility scores, ranking and leaving out tracks, counting votes, statistics cards, challenge questions, covers and taste profiles. [MODULES.md](MODULES.md#sonara-blend-extensions) has the kinds and what Sonara sends. `@module.blend_extension("key", kind=…, label=…, fields=…)` in Python and `module.blendExtension(key, spec, handler)` in TypeScript declare an extension and answer its calls; `module.blend_manifest()` and `module.blendManifest()` build the manifest's `blend_extensions`. Set `minimum_sonara_version` to `1.14.0`: older servers refuse the section.

- Handlers get a typed request (`BlendRequest` in Python; `BlendRequests` and `BlendAnswers` in TypeScript, typed from the extension's `kind`). A `taste_profile` handler gets the person's id from `X-Sonara-User` (`request.user_id`, or `context.userId` in TypeScript).
- Before an answer goes out, the SDK checks it the way Sonara reads it (`blend.answer_problems` and `blendAnswerProblems`: shapes, references, ranges, sizes, plain text, square PNGs) and logs what Sonara would refuse.
- `png_answer` and `png_size` (`pngAnswer`, `pngSize`) help with covers. `blend.SWITCHES`, `blend.PARTS` and `blend.TOP` (`BLEND_SWITCHES`, `BLEND_PARTS`, `BLEND_TOP`) say who and what each kind gets.
- `Manifest.check()` and `checkManifest()` check the section offline, like the server.

### Sonara Insights extensions

A module granted `insights:extend` can add to [Sonara Insights](INSIGHTS.md) (Sonara 1.15.0 and later): a number per day, labels for the library's tracks, parts of dashboards and reports, what a storage provider charged, and file formats. [MODULES.md](MODULES.md#sonara-insights-extensions) has the kinds, what Sonara sends and what it accepts. `@module.insights_extension("key", kind=…, label=…, …)` in Python and `module.insightsExtension(key, spec, handler)` in TypeScript declare an extension and answer its calls; `module.insights_manifest()` and `module.insightsManifest()` build the manifest's `insights_extensions`. Set `minimum_sonara_version` to `1.15.0`: older servers refuse the section.

```python
usual = {"type": "integer", "title": "Minutes on a usual day", "default": 60, "minimum": 1}

@module.insights_extension("mood", kind="metric", scope="personal", label="Mood", unit="score", combine="average",
                           inputs=["listening_days"], fields={"usual": usual})
def mood(request):
    usual_ms = request.config["usual"] * 60_000
    days = request.inputs.get("listening_days", [])  # not there when the person keeps it to themselves
    return {"values": [{"day": d["day"], "value": round(min(100, 100 * d["listened_ms"] / usual_ms))} for d in days]}
```

- Handlers get a typed request (`InsightsRequest` in Python; `InsightsRequests` and `InsightsAnswers` in TypeScript, typed from the extension's `kind`). The inputs a person keeps to themselves are in `request.withheld`, and the person's id is `request.user_id` (`context.userId` in TypeScript), only for personal extensions and file formats.
- Before an answer goes out, the SDK checks it the way Sonara reads it (`insights.answer_problems` and `insightsAnswerProblems`: days, labels, blocks, charts, charges, files and sizes) and logs what Sonara would refuse.
- `insights.chart()` and `insightsChart()` make a chart for a widget or report. An `export` handler may return the file's text or bytes as they are; `insights.file_answer` and `fileAnswer` do the same by hand.
- The modules' servers read up to 20 MB of a request for these calls, because a table to write as a file can be long (2 MB for others).
- `Manifest.check()` and `checkManifest()` check the section offline, like the server.

### Sonara Visualizer extensions

A module granted `visualizer:extend` can add to [Sonara Visualizer](VISUALIZER.md) (Sonara 1.16.0 and later): preset documents among its own files, and importers that turn other programs' preset files into preset documents. [MODULES.md](MODULES.md#sonara-visualizer-extensions) has the rules and what Sonara sends. `@module.visualizer_importer("key", label=…, suffixes=[…], timeout_ms=…)` in Python and `module.visualizerImporter(key, spec, handler)` in TypeScript declare an importer and answer its calls; `module.visualizer_presets(key, label=…, files=[…])` and `module.visualizerPresets(key, spec)` declare presets; `module.visualizer_manifest()` and `module.visualizerManifest()` build the manifest's `visualizer_extensions`. Set `minimum_sonara_version` to `1.16.0`: older servers refuse the section.

```python
@module.visualizer_importer("milkdrop", label="MilkDrop presets", suffixes=[".milk"])
def milkdrop(request):
    if "[preset" not in request.text:
        raise visualizer.ImportRefused("This isn't a MilkDrop preset.")
    return visualizer.import_answer(convert(request.name, request.text), notes=["Per-pixel equations aren't taken over."])
```

- Handlers get a `VisualizerRequest` (`name` and `text` of the file, never who chose it). Raising `ImportRefused` (`visualizer.ImportRefused` in Python) answers `{ error }` with its sentence.
- Before an answer goes out, the SDK checks it the way Sonara reads it (`visualizer.answer_problems` and `visualizerAnswerProblems`), document included, and logs what Sonara would refuse.
- `visualizer.check_preset(document)` and `checkPreset(document)` check a preset document as Sonara does, against a copy of the Visualizer's catalog that the SDK carries: what Sonara refuses (paths and sentences, like its 422 answer), the keys it leaves out, and the flashing and motion it raises to what the layers do. They also refuse a picture whose bytes aren't a JPEG, PNG, GIF or WebP, which Sonara would fail to store.
- `visualizer.preset_file_problems(manifest, folder)` and `presetFileProblems(manifest, folder)` check the preset files a module ships, offline.
- The modules' servers read up to 4 MB of a request for these calls (2 MB for others).
- `Manifest.check()` and `checkManifest()` check the section offline, like the server, as well as the `audio.analysis` capability (only for the target `visualizer`, and only with `minimum_sonara_version` 1.16.0). The TypeScript SDK's `sonara-sdk/component` has the `analysis` message's types (`AnalysisMessage`).

## Testing

- **`SonaraHarness`** activates a module with a random secret and a fake key, then calls it the way Sonara does: signed hooks, UI pages, actions, provider operations, workflow actions, storage calls (`harness.storage(key)`) and health. No network is involved. `MemoryStorage` is an in-memory storage adapter to test against.
- **`MockSonara`** is a real HTTP server on localhost. It serves an in-memory library (tracks, search, now playing, playlists, scans, Inbox uploads, analysis results) for code that uses the API client, and real event streams: `emit(type, payload)` sends an event to `GET /api/v1/events` (server-sent events, with replay after `since`) and to the `/api/v1/ws` WebSocket. It answers with the same error envelope as Sonara.
- The harness shares a secret with the module and signs the activation, as an administrator would.
- **Blend extensions:** `harness.blend(key)` calls an extension as Sonara does and checks its answer. `blend.sample_request(kind)` and `sampleBlendRequest(kind)` build a request with made-up references, and `solid_png()` and `solidPng()` make a picture to answer a cover with.
- **Insights extensions:** `harness.insights(key)` calls an extension as Sonara does and checks its answer. Call it once more with `withheld=[…]` (`{ withheld: […] }` in TypeScript) to see what people get who keep an input. `insights.sample_request(kind)` and `sampleInsightsRequest(kind)` build a made-up request.
- **Visualizer importers:** `harness.visualizer(key)` calls an importer as Sonara does, with a made-up file (`visualizer.sample_request()` and `sampleVisualizerRequest()`) or your own `name` and `text`, and checks its answer like Sonara.

The signature algorithm is tested against the same vector, from the protocol file, in the server and both SDKs, so all three always agree.

## Versioning and compatibility

- **The protocol** is versioned: `sonara_api_version: "1"` in manifests, and `/sonara/v1/...` for requests to modules. Sonara refuses manifests for an API version it doesn't speak.
- **Within a version,** changes are additive only:
  - new optional fields in requests, answers and events;
  - new events and new block types, which a module never receives unless it asks for them;
  - new endpoints.
  Modules must ignore fields they don't know.
- **Removing or changing** something needs a new API version. The old version keeps working for at least two minor Sonara releases, and for at least six months, after the new one ships. The deprecation is announced in the [CHANGELOG](https://github.com/Open-Sonara/Sonara/blob/main/CHANGELOG.md), and during that time successful answers of a deprecated endpoint carry `Deprecation: @<unix time>` (RFC 9745), `Sunset: <HTTP date>` (RFC 8594) once the removal date is known, and `Link: <announcement>; rel="deprecation"`. Watch for them in your client's logs. No endpoint is deprecated today.
- **The REST API** (`/api/v1`) follows the same rules; see [API.md](https://github.com/Open-Sonara/Sonara/blob/main/docs/API.md).
- **The SDKs** follow semantic versioning. A major SDK version is tied to an API version.

## Publishing a module

1. Publish the container image and the manifest at a stable `https://` address, one manifest per release.
2. Compute the checksum with `sonara-registry release manifest.json <url>`, which also signs the manifest if you pass `--key`.
3. Open a pull request against a module directory, or run your own directory. See [MODULES.md](MODULES.md#community-module-directory). Modules can also be contributed to [Sonara-Modules](https://github.com/Open-Sonara/Sonara-Modules).

Sonara never installs or updates a module by itself. An administrator chooses each release. It is registered switched off, and its permissions wait for review.
