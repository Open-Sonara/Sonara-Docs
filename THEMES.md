# Themes

Sonara themes change its colors, corner radius, fonts, background images and the look of every part of the interface: the seek bar, player bar, Now Playing, sidebar, cards, buttons, track rows, headers, page background, typography, effects and icons. A theme is **data, never code**: Sonara doesn't accept stylesheets or scripts, so a theme can't break the interface, track anyone or load anything from elsewhere. A theme that needs more than Sonara's built-in variants can use a module's sandboxed custom component (a different seek bar, a visualizer, spinning artwork, an animated background) and require that module. Official themes live in [Open-Sonara/Sonara-Themes](https://github.com/Open-Sonara/Sonara-Themes); community themes are listed in the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry).

## Using themes

- **Administrators** install themes server-wide: from the registry (set in Settings → Modules → Directory or with `SONARA_REGISTRY_URL`, see [MODULES.md](MODULES.md#the-sonara-registry)) or by uploading a theme's JSON. They can switch a theme off or remove it.
- **Everyone** picks one of the installed themes in their appearance settings (`theme_id` in `PUT /api/v1/me/preferences`), and still chooses dark, light or system mode. A theme with only one mode is used in that mode; the other falls back to Sonara's own colors. People can override single parts of a theme, such as the seek bar, in their appearance settings.

## The format

```json
{
  "id": "community.you.forest",
  "type": "theme",
  "name": "Forest",
  "version": "1.0.0",
  "author": "Your Name",
  "license": "MIT",
  "description": "Moss greens on dark bark.",
  "minimum_sonara_version": "1.0.0",
  "radius": 10,
  "font": "rounded",
  "images": {
    "preview": { "url": "https://example.org/forest/preview.png", "sha256": "<sha256 of the file>" },
    "background": { "url": "https://example.org/forest/canopy.webp", "sha256": "<sha256>", "fit": "top", "opacity": 0.9 }
  },
  "components": {
    "seek_bar": { "style": "mirrored", "bars": 120, "gap": 2 },
    "cards": { "shadow": "soft", "hover": "zoom" },
    "buttons": { "shape": "pill" },
    "headers": { "style": "gradient" },
    "background": { "style": "image" }
  },
  "modes": {
    "dark": {
      "background": "#0d120e", "surface": "#151d17", "surface_alt": "#1d2820", "text": "#eef4ee",
      "text_muted": "#9fb3a3", "accent": "#7ccf8b", "accent_text": "#0d120e", "border": "#2a372d",
      "danger": "#ff7a7a", "success": "#7ccf8b", "warning": "#f2c25b", "focus": "#a7e3b1",
      "sidebar": "#0a0f0b", "glow": "#3f8f4e", "waveform_played": "#7ccf8b", "waveform_rest": "#2f3d32"
    }
  }
}
```

| Field | Rules |
|-------|-------|
| `id` | Reverse-DNS, an address you control: `community.<you>.<theme>`, `com.example.<theme>` |
| `version` | `1.2.3`. Bump it for every change; releases are never edited |
| `modes` | `dark` and/or `light`, each with the twelve tokens below (and any of the optional ones), as `#rrggbb` |
| `radius` | Corner radius in pixels, 0–24 |
| `font` | `system`, `serif`, `mono` or `rounded` (fonts Sonara ships; no web fonts) |
| `images` | Optional `preview`, and backgrounds: `background` (the page), `sidebar`, `player`, `panel` (the right-hand panel) and `login` (the sign-in page). Each is an `https://` address and the file's SHA-256 checksum; backgrounds may add `fit` (`cover`, `top`, `tile`, `contain`; default `top`) and `opacity` (0.05–1). PNG, JPEG or WebP, at most 2 MB. Sonara downloads them once, checks the checksum and serves them itself |
| `components` | The variant each part uses (below). Leave out what you don't change |
| `requires` | Up to five modules the theme needs: `[{ "type": "module", "id": "…", "minimum_version": "1.0.0" }]` |
| `suggests` | Templates offered with the theme, such as a layout: `[{ "type": "template", "id": "…" }]` |
| `minimum_sonara_version` / `maximum_sonara_version` | The Sonara versions the theme was made for |

**Tokens:** `background` (the page), `surface` and `surface_alt` (cards, panels, rows), `text`, `text_muted`, `accent` (buttons, selections, progress), `accent_text` (text on the accent), `border`, `danger`, `success`, `warning`, `focus` (keyboard focus rings).

**Optional tokens:** `sidebar`, `player` and `panel` (those areas' own background), `glow` (glows and gradients), `waveform_played` and `waveform_rest` (the waveform seek bar's two tones).

Anything else (`css`, `stylesheet`, `script`, `html`, unknown fields) makes Sonara refuse the theme. [theme-schema-v1.json](https://github.com/Open-Sonara/Sonara/blob/main/docs/theme-schema-v1.json) is the whole format as JSON Schema: point your editor at it (`"$schema"` isn't part of the format, so keep it out of the file you publish, or use your editor's schema mapping).

## Components

Every part is optional, and every field in it too; Sonara's own look is the default.

| Part | Fields |
|------|--------|
| `seek_bar` | `style`: `plain` (default: a slim line), `thin`, `waveform`, `mirrored` (bars above and below a center line), `dots` or `module`; `bars` 40–160; `gap` 0–4 px; `rounded`; `component` (with `module`); `fallback`: the style used when a track has no waveform or the component isn't available |
| `player_bar` | `layout`: `standard`, `centered`, `compact`, `floating`; `artwork`: `square`, `rounded`, `circle`, `hidden`; `background`: `solid`, `blur`, `transparent` |
| `now_playing` | `artwork`: `square`, `rounded`, `circle`, `vinyl`; `chips` (format, quality and genre chips); `background`: `none`, `artwork_blur`, `glow`; `artwork_component`; `visualizer` (a module's component); for Sonara Visualizer `visualizer_preset`, `visualizer_palette` and `visualizer_transition` (see [Sonara Visualizer](#sonara-visualizer)) |
| `sidebar` | `style`: `solid`, `transparent`, `glass`; `active` (the current page): `pill`, `bar`, `tint`; `icons` |
| `cards` | `artwork_radius` 0–48 (default: the theme's radius); `artists`: `circle`, `rounded`, `square`; `shadow`: `none`, `soft`, `glow`; `hover`: `none`, `lift`, `glow`, `zoom`; `titles`: `below`, `overlay` |
| `buttons` | `shape`: `pill`, `rounded`, `square`; `style`: `solid`, `soft`, `outline` |
| `track_rows` | `striped`, `artwork`, `numbers`; `hover`: `tint`, `outline` |
| `headers` | `style`: `plain`, `gradient`, `artwork_blur`, `glow` |
| `background` | `style`: `solid`, `gradient` (background to the `glow` token), `glow`, `image` (needs `images.background`); `gradient_angle` 0–360; `component` |
| `typography` | `heading_font` (one of the fonts; default: the theme's font); `scale` 0.85–1.25; `heading_weight` 400, 500, 600, 700 or 800; `letter_spacing`: `tight`, `normal`, `wide`; `uppercase_labels` |
| `effects` | `glow`: `none`, `soft`, `strong`; `blur` (frosted panels and menus); `motion`: `full`, `reduced`, `none` (a person's reduced-motion setting always wins); `borders`: `none`, `subtle`, `strong`; `scrollbars`: `thin`, `default`, `hidden` (no scrollbars; everything still scrolls; from Sonara 1.16.1, so a theme that uses it needs `sonara` `>=1.16.1`) |
| `icons` | `stroke`: `thin`, `regular`, `bold` |

### Using a module's component

`seek_bar.component`, `now_playing.artwork_component`, `now_playing.visualizer` and `background.component` name a module's custom component as `"<module id>:<component id>"` (see [MODULES.md](MODULES.md#custom-components)). The module must be listed in `requires`. When it isn't installed and enabled, or a person switched custom components off, Sonara uses the built-in look (for the seek bar, `fallback`).

```json
"requires": [{ "type": "module", "id": "io.github.open-sonara.spectrum", "minimum_version": "1.0.0" }],
"components": {
  "seek_bar": { "style": "module", "component": "io.github.open-sonara.spectrum:bars", "fallback": "waveform" },
  "now_playing": { "visualizer": "io.github.open-sonara.spectrum:spectrum" }
}
```

**Installing together:** when an administrator installs a theme from the registry, Sonara shows the modules it requires and can install them in the same step (`with_requirements`). Each module's permissions are still reviewed, and the module still has to be enabled. A theme installed by upload shows which of its modules are missing.

### Sonara Visualizer

Since 1.16.0 a theme can say how [Sonara Visualizer](VISUALIZER.md#themes) looks with it. These three fields of
`now_playing` need `minimum_sonara_version` `1.16.0` or later; a theme with an older one is refused with
"components.now_playing.visualizer_… need minimum_sonara_version 1.16.0 or later".

| Field | What it says |
|-------|--------------|
| `visualizer_preset` | The preset the picture begins with: one that comes with Sonara (`builtin:aurora`), or the id of a `visualizer_preset` template the theme lists in `suggests` (up to 64 characters) |
| `visualizer_palette` | Where the colors come from: `preset` (the preset's own), `artwork` (the cover) or `theme` (the theme's colors) |
| `visualizer_transition` | How presets change: `cut`, `crossfade`, `black`, `color`, `blur`, `dissolve`, `luminance`, `circle`, `blinds`, `diagonal`, `artwork` or `particles` |

```json
"minimum_sonara_version": "1.16.0",
"components": {
  "now_playing": { "visualizer_preset": "builtin:aurora", "visualizer_palette": "theme", "visualizer_transition": "crossfade" }
}
```

- What a person chooses in the Visualizer always comes first: their own preset, rules, collections and start preset.
  The theme's preset comes after those, before the preset they used last.
- A preset that isn't Sonara's must be a template in `suggests`; otherwise the theme is refused ("names a template that
  isn't in suggests"). Installing a theme installs no template for anybody. The suggested preset counts once a person
  has it or somebody here shares it; until then the theme's page offers it.
- The theme's page says what it sets, for example "Visualizer: begins with Aurora, uses the theme's colors." and "What
  you choose in the visualizer comes first."
- `now_playing.visualizer` stays a module's component (see above); it isn't one of Sonara's presets.
- Sonara checks only the form of `visualizer_preset` and `visualizer_transition`, and passes over a preset of its own
  that it doesn't have. `python scripts/build_themes.py --check` in a copy of Sonara-Themes is stricter: one of the 28
  presets that come with Sonara and don't flash (not Feedback or Tunnel), and one of the twelve transitions.
- The official themes begin like this, with the theme's colors, from these versions on (older servers get the earlier
  versions):

  | Theme | Version | Preset | Transition |
  |-------|---------|--------|------------|
  | Midnight | 1.1.0 | Nebula | `crossfade` |
  | Paper | 1.1.0 | Sakura | `dissolve` |
  | Nocturne | 1.2.0 | Stardust | `blur` |
  | Ultraviolet | 1.1.0 | Prism | `luminance` |

## Contrast

Sonara checks every mode before installing a theme, and refuses it when a pair is too close (WCAG ratios):

| Pair | At least | Why |
|------|----------|-----|
| `text` on `background`, `surface`, `surface_alt` | 4.5:1 | Body text everywhere |
| `text_muted` on `background` | 3:1 | Secondary labels |
| `accent_text` on `accent` | 4.5:1 | Text on buttons |
| `accent` on `background` | 3:1 | Buttons, toggles and selections must stand out |
| `focus` on `background` | 3:1 | Keyboard users must see where they are |
| `text` on `sidebar`, `player`, `panel` (when set) | 4.5:1 | Text in those areas |
| `waveform_played` on `player` (or `background`) | 3:1 | The played part of the seek bar must be visible |

A `waveform_rest` below 1.5:1 against its background gets a warning. An accent between 3:1 and 4.5:1 against the background is accepted with a warning: fine for controls, too faint for small accent-colored text. Bright saturated accents usually need a lighter shade for dark mode than for light mode (Sonara-Themes' Ultraviolet uses `#ab01e9` in light mode and `#d06bff` in dark mode for this reason).

Check a theme without installing it: `POST /api/v1/themes/check { "theme": { … } }` (administrators), or `python scripts/build_themes.py --check` in a copy of Sonara-Themes.

## Publishing a community theme

1. Put `theme.json` (and its images) in a public repository with a license.
2. Publish each version at a stable `https://` address (a GitHub release asset or a tagged raw file), with images referenced by address and checksum.
3. Add an entry for it to the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry#submitting-an-entry) (`type: "theme"`).
