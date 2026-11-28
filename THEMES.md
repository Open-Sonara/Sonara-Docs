# Themes

Sonara themes change its colors, corner radius and font. A theme is **data, never code**: Sonara doesn't accept stylesheets or scripts, so a theme can't break the interface, track anyone or load anything from elsewhere. Official themes live in [Open-Sonara/Sonara-Themes](https://github.com/Open-Sonara/Sonara-Themes); community themes are listed in the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry).

## Using themes

- **Administrators** install themes server-wide: from the registry (`SONARA_REGISTRY_URL`, see [MODULES.md](MODULES.md#the-sonara-registry)) or by uploading a theme's JSON. They can switch a theme off or remove it.
- **Everyone** picks one of the installed themes in their appearance settings (`theme_id` in `PUT /api/v1/me/preferences`), and still chooses dark, light or system mode. A theme with only one mode is used in that mode; the other falls back to Sonara's own colors.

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
    "preview": { "url": "https://example.org/forest/preview.png", "sha256": "<sha256 of the file>" }
  },
  "modes": {
    "dark": {
      "background": "#0d120e", "surface": "#151d17", "surface_alt": "#1d2820", "text": "#eef4ee",
      "text_muted": "#9fb3a3", "accent": "#7ccf8b", "accent_text": "#0d120e", "border": "#2a372d",
      "danger": "#ff7a7a", "success": "#7ccf8b", "warning": "#f2c25b", "focus": "#a7e3b1"
    }
  }
}
```

| Field | Rules |
|-------|-------|
| `id` | Reverse-DNS, an address you control: `community.<you>.<theme>`, `com.example.<theme>` |
| `version` | `1.2.3`. Bump it for every change; releases are never edited |
| `modes` | `dark` and/or `light`, each with exactly the twelve tokens below, as `#rrggbb` |
| `radius` | Corner radius in pixels, 0–24 |
| `font` | `system`, `serif`, `mono` or `rounded` (fonts Sonara ships; no web fonts) |
| `images` | Optional `preview` and `background`: an `https://` address and the file's SHA-256 checksum. PNG, JPEG or WebP, at most 2 MB. Sonara downloads them once, checks the checksum and serves them itself |
| `minimum_sonara_version` / `maximum_sonara_version` | The Sonara versions the theme was made for |

**Tokens:** `background` (the page), `surface` and `surface_alt` (cards, panels, rows), `text`, `text_muted`, `accent` (buttons, selections, progress), `accent_text` (text on the accent), `border`, `danger`, `success`, `warning`, `focus` (keyboard focus rings).

Anything else (`css`, `stylesheet`, `script`, `html`, unknown fields) makes Sonara refuse the theme.

## Contrast

Sonara checks every mode before installing a theme, and refuses it when a pair is too close (WCAG ratios):

| Pair | At least | Why |
|------|----------|-----|
| `text` on `background`, `surface`, `surface_alt` | 4.5:1 | Body text everywhere |
| `text_muted` on `background` | 3:1 | Secondary labels |
| `accent_text` on `accent` | 4.5:1 | Text on buttons |
| `accent` on `background` | 3:1 | Buttons, toggles and selections must stand out |
| `focus` on `background` | 3:1 | Keyboard users must see where they are |

An accent between 3:1 and 4.5:1 against the background is accepted with a warning: fine for controls, too faint for small accent-colored text. Bright saturated accents usually need a lighter shade for dark mode than for light mode (Sonara-Themes' Ultraviolet uses `#ab01e9` in light mode and `#d06bff` in dark mode for this reason).

Check a theme without installing it: `POST /api/v1/themes/check { "theme": { … } }` (administrators), or `python scripts/build_themes.py --check` in a copy of Sonara-Themes.

## Publishing a community theme

1. Put `theme.json` (and its images) in a public repository with a license.
2. Publish each version at a stable `https://` address (a GitHub release asset or a tagged raw file), with images referenced by address and checksum.
3. Add an entry for it to the [Sonara registry](https://github.com/Open-Sonara/Sonara-Registry#submitting-an-entry) (`type: "theme"`).
