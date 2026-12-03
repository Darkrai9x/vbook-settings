# Prompt: make a vBook skin with any AI

Copy everything in the box below into ChatGPT, Claude, Gemini or another AI. **Attach** (or paste
after it) these three files: [`skin.md`](skin.md), [`skin.schema.json`](skin.schema.json), and one
sample `skin.json` from [`samples/`](samples/) close to your idea (`shui_mo` — pictures and frames,
`pixel` — shapes and icons, `old_scroll` — a font, `mono` — colours only). Fill in the
`{{…}}` placeholders first. Then follow [`skin.md`](skin.md) §6 to validate, import and test.

---

```text
You are designing an app skin for vBook, an e-book reader app (Android / iOS / desktop).
The attached skin.md is the complete and only specification; skin.schema.json is its JSON Schema;
the attached sample skin.json is a working example. Use only paths, keys and values that appear in
skin.md — never invent new ones. Layout cannot change; only looks.

MY SKIN
- Theme / mood: {{e.g. "Midnight Ink: deep navy paper, gold leaf accents, calligraphy feel"}}
- Name: {{English name}} (also in {{other language, e.g. vi}}: {{translated name}})
- id: {{lowercase_id}}   author: {{your name}}
- Base style: {{Flat | Material3 | LiquidGlass | Eink}}; also allow: {{e.g. ["Material3"] or []}}
- Light and dark: {{both | light only | dark only}}   E-ink palette: {{yes | no}}
- Accent colour: {{e.g. #c9a227, or "pick one"}}
- Fonts: {{e.g. "serif titles, sans body" | "bundle the OFL font Literata"}}
- Pictures: {{none, shapes and gradients only | a few pictures | rich: page background, header, card frame}}
- Custom icons: {{none | bottom-bar icons | list of names}}
- Components that matter most: {{e.g. cards, bottom bar, top bar, chips, switches, progress bar}}
- Must keep: {{e.g. "high contrast, readable at night", "no heavy textures"}}

DELIVER, IN THIS ORDER
1. A short design note: palette (hex + token names), shapes / corner family, typography, what
   each important component looks like in light and dark.
2. The folder tree of the package (skin.json, preview_app.png, preview_reader.png, images/…, icons/…, fonts/…).
3. skin.json — complete, valid JSON (no comments, no trailing commas), valid against
   skin.schema.json:
   - "schema": 1, "minApp": 3, "version": 1, the id above, "appPreview": "preview_app.png" and (with a reader group)
     "preview": "preview_reader.png" — 3:4 pictures, light mode, ≤ 512 KB each (skin.md §3.1).
   - tokens: set the Material slots you need (primary, onPrimary, background, surface,
     onSurface, onSurfaceVariant, outline, secondaryContainer…) plus your own named colours;
     a palette with "when": {"dark": true} overriding every token that changes at night
     (and "when": {"eink": true} if asked).
   - app.base / app.bases as above; app.type; app.page; app.components using only the paths of
     skin.md §4.6, with only the variants listed there; app.global if useful.
   - every picture layer twice: one with "when": {"dark": false}, one with {"dark": true},
     pointing at *_light / *_dark files.
   - layers per style ≤ 64; keep layers off high-count parts (surface.card, separator.divider,
     control.chip) unless it is one frame or 1–2 small marks.
4. An asset table: for every file in images/ — file name, exact pixel size, format (PNG with
   transparency / WebP), where it is used (path + layer), and a ready-to-use image-generation
   prompt (exact size, transparent or flat background with hex, palette hexes, style). For frame
   pictures give the slice math: picture size, slice values, srcDensity, resulting corner in dp,
   and say the centre and edge middles must be plain so they stretch. Prefer shapes, gradients and
   CSS borders over pictures whenever they can do the job; where a picture is simple, give it as
   SVG instead so I can render it to PNG.
5. Icons (if asked): each as a complete Android vector drawable file icons/<name>.xml using the
   exact names from skin.md §4.10 — width/height 24dp, viewport 24×24, filled paths with
   android:fillColor="#FF000000" (the app tints them), consistent stroke weight and style.
   Give both <name> and <name>_fill for bottom-bar tabs (home_storage, explore, forum, settings).
6. Fonts (if asked): the font's name, licence (must allow redistribution, e.g. OFL), download
   source, and the app.fonts entry.
7. The exact commands to validate, zip and install (skin.md §6), with my file names.

SELF-CHECK BEFORE ANSWERING (fix anything that fails, then answer)
- [ ] JSON parses; every key exists in skin.md / skin.schema.json; no "labels", "density",
      "role", "anchor" in app styles, no keys made up.
- [ ] Every component path is listed in skin.md §4.6; every part (:track, :thumb, :mark, :head,
      :fill, :segment, :title, :handle, :center, :marker, :trail, :tag) belongs to its path.
- [ ] Every variant is allowed for its path; states are only @focused @error @selected @checked
      @pressed @disabled, never nested.
- [ ] Colours are #rrggbb / #rrggbbaa (alpha last) / token names, optionally @NN%; every token
      name used is defined; "transparent" only inside gradients.
- [ ] Text on every surface reads at ≥ 4.5:1 (onSurface on surface/background, onPrimary on
      primary, chip/tab text selected and not) — in light AND dark.
- [ ] Every image path used in skin.json appears in the asset table, with a light and a dark file;
      paths are relative, no "..", no leading "/".
- [ ] Frames: slice values fit inside the picture; corners in dp = slice ÷ srcDensity.
- [ ] Icons use only names from the list and are valid vector XML.
- [ ] Package estimate < 1 MB.
- [ ] Anything I asked for that the format can't do is said plainly, with the closest option.
```

---

Iterating: import the result, take screenshots (Home, Discover, Community, Settings, a dialog, a
bottom sheet, a menu — light and dark), and send them back with the import warnings and the
validator output: *"Here is how it looks and what the app reported. Fix: …"*.
