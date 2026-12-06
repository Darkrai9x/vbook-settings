# vBook skins

A **skin** re-dresses vBook (Android, iOS, desktop) without changing what the app does. This file
is the single guide for writing one, by hand or with any AI (ChatGPT, Claude, Gemini…). Companions:

| File | What |
|---|---|
| [`skin.schema.json`](skin.schema.json) | JSON Schema of `skin.json` — validate before importing (§7.1) |
| [`skin-prompt.md`](skin-prompt.md) | a ready-to-paste prompt that makes an AI write a whole skin package |
| [`samples/`](samples/) | working skins to copy from (`shui_mo`, `pixel`, `phantom`, `old_scroll` use the most features) |

---

## 1. What a skin is

One package, two independent groups:

| Group | Dresses | Reference |
|---|---|---|
| `app` | everything outside the reading page: colours, text styles, fonts, icons, the page behind every screen, and each component (cards, bars, tabs, buttons, switches, dialogs, sheets…) | this file |
| `reader` | the text reading page: page colours, header / footer, pictures around the text | §5 |

A skin may have only `app`, only `reader`, or both. The user wears it in **Settings →
Personalization → Skin** (the app) and in the reader's skin store (the reading page); a skin with
both groups offers itself to the other side once.

| A skin **can** change | A skin **cannot** change |
|---|---|
| every colour of the theme (Material colour slots) and its own named colours, per light / dark / e-ink / time of day | layout: what is on a screen, where, its order, spacing between screens' blocks |
| text roles (font, weight, size factor, letter spacing), fonts it brings | text content, translations, which screens exist |
| the page behind screens (colour, gradient, pattern, pictures) | behaviour, navigation, gestures |
| each component listed in §4.6: fill, border, corners / shape, shadow, height, padding, text, pictures drawn in or over it | components not in §4.6 (they follow the colour slots only) |
| any of the app's icons (vector files) | animations beyond the `global` switches (§4.9) |
| press feel, screen transitions, haptics | anything on e-paper beyond what §4.11 allows |

Anything a skin leaves out is drawn as its **base style** draws it (`Material3`, `LiquidGlass`,
`Flat` or `Eink`), so a skin can be tiny.

## 2. Quick start (5 minutes)

1. Copy a sample folder, e.g. `samples/mono` → `my_skin/`.
2. In `skin.json` change `id` (letters, digits, `_`, `-`), `name`, and the colours in `tokens` and
   in the dark palette.
3. Validate: `npx -y ajv-cli@5 validate --spec=draft2020 --strict=false --all-errors --errors=text -s skin.schema.json -d my_skin/skin.json`
4. Zip the folder: `cd my_skin && zip -qr ../my_skin.zip . -x '.*'`
5. Send the zip to the phone, then **Settings → Personalization → Skin → Import a skin (.zip)**.
   The app installs it, puts it on, and lists anything it couldn't read.

The smallest useful skin — colours only:

```json
{
  "schema": 1, "minApp": 3, "id": "midnight_ink", "version": 1,
  "name": { "en": "Midnight Ink" }, "author": "you",
  "tokens": { "primary": "#c9a227", "background": "#f6f3ea", "surface": "#ffffff", "onSurface": "#1d1b16" },
  "palettes": [ { "when": { "dark": true },
    "tokens": { "primary": "#e0bc4a", "background": "#0f1420", "surface": "#171e2e", "onSurface": "#e8e4d8" } } ],
  "app": { "base": "Flat", "bases": ["Material3"] }
}
```

## 3. Package and limits

```
my_skin/
  skin.json        required (UTF-8)
  preview_app.png    the app's picture (`appPreview`): 3:4, light mode, e.g. 1080×1440
  preview_reader.png the reading page's picture (`preview`): 3:4, light mode, e.g. 960×1280
  images/…         pictures for layers: PNG (alpha) or WebP; JPEG also decodes
  icons/<name>.xml the skin's own icons, Android vector XML (§4.10)
  fonts/…          .ttf / .otf the skin brings (§4.3)
```

| Rule | Value |
|---|---|
| Zip layout | `skin.json` at the zip's top, or inside its one folder (`__MACOSX` ignored) |
| Package size | ≤ 32 MB zipped, ≤ 128 MB unpacked (refused past it). Aim **< 1 MB** (samples: 90–590 KB) |
| `id` | `[A-Za-z0-9_-]{1,64}`; importing the same id replaces the installed one |
| `minApp` | `3` for any skin with an `app` group; a skin asking more than this app's level (3) is refused ("needs a newer app") |
| `version` | integer ≥ 1; **bump it whenever you change icons or fonts** (they are cached by id + version) |
| Paths | relative to the package folder; a path starting with `/` or `\`, containing `..` or `:` draws nothing |
| Pictures | decoded at most ~4 megapixels (bigger is scaled down); all skin pictures share a 48 MB cache |
| Icon files | `icons/` + name matching `[a-z0-9_]{1,64}` + `.xml` |
| Previews | `appPreview` and `preview` (§3.1): PNG / JPEG / WebP, 3:4, ≤ 512 KB each |

### 3.1 Previews

Two pictures stand for the skin wherever it is listed — the skin list on the device, the store's
card and its page — each shown cropped to **3:4**:

| Key | Shows | Make it |
|---|---|---|
| `appPreview` | the app wearing the skin (Home with its cards, chips, bottom bar) | 3:4, light mode, e.g. 1080×1440 |
| `preview` | the reading page wearing it (header, text, footer) | 3:4, light mode, e.g. 960×1280 |

A skin with only one group sets that group's key (a skin for the app alone may put its picture in
either). One picture per key, one theme — not light and dark side by side: the 3:4 crop would cut
it in half. Take them from the app: screenshots of the real screens, cropped to 3:4.

When you upload the package (§7.5), the app fills the two preview slots of the upload sheet from
these keys; you may still replace or remove either before sending.

## 4. Reference

### 4.1 Top level

```json
{
  "schema": 1, "minApp": 3, "id": "sand", "version": 1,
  "name": { "en": "Sand", "vi": "Cát" },
  "author": "you",
  "preview": "preview_reader.png", "appPreview": "preview_app.png",
  "tokens": { … }, "palettes": [ … ], "timeline": [ … ], "imageSets": { … },
  "app": { … },
  "reader": { … }
}
```

`name` is by language code, `en` the fallback. `tokens`, `palettes`, `timeline`, `imageSets` are
shared by both groups — keep them at the top level (a `reader` object's own tokens are merged in
and reach the app too).

### 4.2 Colours

**Values.** `#rrggbb`, `#rrggbbaa` (alpha **last**), or another token's name; either may end in
`@NN%` for that opacity: `"line": "onSurface@12%"`, `"#000000@40%"`. No `#rgb`, no CSS names
(`red` only works if you define a token named `red`). `transparent` works only inside gradients —
elsewhere use `#00000000`. A token naming another is followed up to 4 steps.

**`palettes`** — token overrides applied in order where their `when` holds (a later one wins):

| `when` key | Holds when |
|---|---|
| `dark` | `true` / `false`: the app is in dark mode |
| `eink` | `true` / `false`: the app is on the `Eink` base |
| `time` | `"HH:mm-HH:mm"` local time (wraps midnight when the end is earlier) |
| `if` | an expression (§4.12) over `dark`, `eink`, `time.hour`, `time.minute`, `dayProgress`, `phase`: `"{phase == 'night'}"` |

A palette with `pages` is reading-page only. **`timeline`** blends tokens through the day (full
mechanics in §5.3). The app's light / dark mode decides light or dark; the clock only the hue
within it — night stops are never shown in light mode, day stops never in dark mode (§5.3, "The
hour shown"). With the dark mode set to **Follow the skin**, the whole app turns dark through the
skin's night.

**Theme slots.** A token named like a Material colour slot replaces that slot everywhere, so even
parts no component style mentions follow the skin:

`primary`, `onPrimary`, `primaryContainer`, `onPrimaryContainer`, `inversePrimary`, `secondary`,
`onSecondary`, `secondaryContainer`, `onSecondaryContainer`, `tertiary`, `onTertiary`,
`tertiaryContainer`, `onTertiaryContainer`, `background`, `onBackground`, `surface`, `onSurface`,
`surfaceVariant`, `onSurfaceVariant`, `surfaceTint`, `inverseSurface`, `inverseOnSurface`,
`error`, `onError`, `errorContainer`, `onErrorContainer`, `outline`, `outlineVariant`, `scrim`,
`surfaceBright`, `surfaceDim`, `surfaceContainerLowest`, `surfaceContainerLow`,
`surfaceContainer`, `surfaceContainerHigh`, `surfaceContainerHighest`.

Automatic fixes the app applies:

- You set a surface (`primary`, `surface`, `errorContainer`…) but not its `on…` colour → the base's
  `on…` colour if it reads at ≥ 4.5:1, else black or white. An `on…` colour you **do** give is used
  as is (except on e-ink, §4.11).
- `onSurfaceVariant` (secondary text) below 4.5:1 against `surface` is replaced by `onSurface`.
- You set `surface` without the `surfaceContainer…` steps → they follow it, 3 % apart toward its
  text colour; `surfaceBright` and `surfaceContainerLowest` become `surface`.
- `surfaceTint` defaults to `primary`.

Any other name (`ink`, `paper`, `ornament`, `gold`) is the skin's own, for styles and layers. Names
with a meaning: `bg`, `bg2`, `blob1`–`blob3`, `pattern` (page variants, §4.5), `accent` (the
outline of a `set` layer's highlight), `text` (default colour of text layers and of page
patterns; black when unset).

**`app.tokens`** — colours for the app alone, laid over the skin's after its timeline and
palettes. Use it when the app's page isn't the reader's: a skin whose reading page is red with a
paper panel sets `"app": { "tokens": { "background": "paper", "onBackground": "onSurface" } }`.
A value naming a token follows that token through the day and the dark theme. The reader never
reads them.

### 4.3 Text roles and fonts

`app.type` sets text by role:

| Role | Becomes (Material type scale) | Used for |
|---|---|---|
| `display` | display L/M/S | the largest numbers and words |
| `title` | headline L/M/S, title L | screen titles |
| `heading` | title M/S | card and section headings, row titles |
| `body` | body L/M (and S unless `caption` is set) | running text |
| `caption` | body S | small secondary text |
| `label` | label L/M/S | buttons, tabs, chips |

Each role: `font`, `weight` (100–900), `size` (a factor on the base size, 0.5–2.5; line height
scales with it), `letterSpacing` (sp, −5…20). Case and colour are per component (`text.case`,
`text.color`, §4.7).

`font` is one of: `serif`, `sans` (`sans-serif`), `mono` (`monospace`), `cursive`; a family named
in `app.fonts`; or a font file path in the package (`fonts/x.ttf`). Anything else keeps the app's
font. Text **layers** only know `serif`, `sans`, `mono` (else the app's font).

```json
"app": {
  "fonts": { "Literata": { "400": "fonts/Literata-Regular.otf", "700": "fonts/Literata-Bold.otf" } },
  "type": { "title": { "font": "Literata", "weight": 700 }, "body": { "font": "Literata" } }
}
```

A family may also be one file: `"Literata": "fonts/Literata.otf"` (weight 400). Use fonts whose
licence allows redistribution (OFL), subset them to the scripts you need, and check every letter
your readers use (Vietnamese diacritics, CJK): a missing glyph draws as a box.

### 4.4 Base style

```json
"app": { "base": "Flat", "bases": ["Material3", "Eink"] }
```

`base` (default `Material3`) is the engine the skin is drawn on; `bases` are others the user may
switch to under **Personalization → Skin → Base style** (shown when there are two or more;
`LiquidGlass` only on devices that draw glass, else `Material3`). Picking a plain *Interface
style* instead takes the skin off — so a skin is only seen on e-paper if it lists `Eink`.

| Base | What the engine keeps whatever the skin says |
|---|---|
| `Material3` | tonal palette, Material components and motion. Floating bottom bar |
| `LiquidGlass` | glass bottom bar, glass switch and slider, glass menu pane, glass film behind fields (`surface.field` ignored), its own segmented control, no dialog title bar. Colours and layers elsewhere still apply: change `primary` and add layers rather than recolouring surfaces |
| `Flat` | flat surfaces, hairlines, docked bottom bar. The richest target: every component in §4.6 is drawn |
| `Eink` | the e-paper rules (§4.11) |

### 4.5 The page behind screens — `app.page`

A style (§4.7) drawn behind every screen, replacing the user's background whenever it has a
`fill`, `layers`, or a `variant` other than `plain`:

| Key | Value |
|---|---|
| `fill` | a colour, or a CSS gradient: `"linear-gradient(180deg, background, paper)"` |
| `variant` | `plain`, `gradient` (vertical `bg` → `bg2`), `mesh` (soft blobs in `blob1`–`blob3`), `dots`, `grid` (18 dp step, in `pattern`), `noise` (grain in `pattern`); `pattern` defaults to `text` at 8 % |
| `layers` | pictures and shapes over the whole screen (§4.8), up to 256 drawn |

```json
"page": { "fill": "background", "layers": [
  { "type": "image", "src": "images/paper_light.webp", "fit": "crop", "z": -1, "when": { "dark": false } },
  { "type": "image", "src": "images/paper_dark.webp",  "fit": "crop", "z": -1, "when": { "dark": true } } ] }
```

### 4.6 Components — `app.components`

**Paths.** Each component is styled by a path `group.name[.sub][:part]`. Groups: `surface`, `bar`,
`control`, `indicator`, `toggle`, `value`, `media`, `separator`, `feedback`.

- **Inheritance** (like CSS): `control.button.primary` = `control`, then `control.button`, then
  itself, each over the last. A style on a group (`"surface": {"shape": "notch", "radius": 3}`)
  reaches every path under it — `pixel` and `phantom` set their corner shape once that way.
- **Parts** (`toggle.switch:thumb`) inherit only the same part at the levels above
  (`toggle:thumb`), not the component's own style.
- **States** are keys starting with `@` inside a style: `"@selected": { … }`. They apply after all
  levels, in the order `@focused`, `@error`, `@selected`, `@checked`, `@pressed`, `@disabled`. No
  state inside a state.
- **Who draws the container.** A style giving `fill`, `border` or `shadow` (or
  `"container": "replace"`) draws the component's box itself; without `fill` it keeps the base's
  colour, and `replace` drops the base's box entirely (transparent unless filled — use it with
  frame pictures). A style with none of those keeps the base's box and only adds `layers` and the
  other keys.
- Paths not listed below are accepted but nothing reads them.

Table keys: **P** = parts, **S** = states the app passes, **V** = allowed `variant` values. Any
`variant` not listed for a path (and any variant under `surface`, `bar`, `control`, `value`,
`media`, `separator`, `feedback` paths not listed) is skipped with a warning.

#### surface

| Path | Dresses | Useful keys |
|---|---|---|
| `surface.card` | cards, settings groups, list cards (the most-seen component) | `fill`, `border`, `radius`/`shape`, `shadow`, `layers`; `radius` sets the card shape app-wide; `padding` = row padding inside; `margin` (start value) = side margin; **V** `grouped` (one block with dividers) / `separate` (rows apart, 8 dp) |
| `surface.inset` | blocks set inside a card (a shared book, a quote) | `fill`/`border`/`shadow` → its own box; without them the block keeps its tint and takes `surface.card`'s border; `radius`/`shape` |
| `surface.dialog` | alert dialogs | `fill` (gradient OK), `border`, `shadow`, `radius` or `shape: cut` (notch/diamond keep the base corners), `content`, `layers` |
| `surface.dialog:title` | the dialog title | `text`, `content`; `variant: "bar"` **plus** a `fill`/`border`/`shadow` = a title bar edge to edge across the top, like a window caption (not on LiquidGlass); `padding` |
| `surface.sheet` | bottom sheets | `fill` (plain colour), `radius` (top corners: first two values), `border`, `layers` |
| `surface.sheet:handle` | the sheet's drag handle | `minWidth` (32), `height` (4), `shape`/`radius`, `fill`, `layers` |
| `surface.menu` | dropdown and context menus, popups | `fill` (all bases but e-ink); `radius`/`shape`, `border`, `layers` on Material3 / Flat; `shadow` sets the depth (shadow × 3 dp) of **every** overlay: menus, sheets, dialogs |
| `surface.field` | text and search fields | `fill`, `border` (`width`, `color`), `radius`/`shape`, `content` (text colour); **S** `@focused` (border colour, fill), `@error`. Not on LiquidGlass or e-ink |

Overlays (`surface.menu`, `surface.dialog`, `surface.sheet`) without a `border` of their own take
`surface.card`'s border, with `shadow` 2 unless they give one.

**Cards split across a list.** A long card is drawn as slices (one per list item). Each slice
draws the whole card — fill, border (its `style` too), shape, hard shadow and `layers` — stretched
64 dp past its cut edges and cut there, so the slices read as the one card a short list draws: a
`frame` reads as one frame round the whole card, a picture pinned to the card's top shows on the
first slice only, to its bottom on the last. A soft shadow isn't drawn on slices. Where the rows
are cards of their own (Material3, `separate`), each row wears the card and the list adds no edge
round them.

#### bar

| Path | Dresses | Useful keys |
|---|---|---|
| `bar.top` | top app bars and the tab roots' headers (Home, Discover, Community, Settings) | `fill`, `border`, `shape`, `layers` (a header picture, an edge strip); `height` 48–96 = the bar row's height; **V** `center` (centred title on pinned bars) |
| `bar.top:title` | the bar title | `text`, `content`; with `fill`/`border`/`shadow`/`layers` the title sits in a badge as wide as the words (`padding`, default `[12, 4]`) |
| `bar.bottom` | the bottom tab bar | Docked (Flat): `fill`, `border` = top line width / colour, `layers`. Floating (Material3): `fill`, `border`, `shadow`, `radius`/`shape` (unset: the cards' shape, then a capsule), `layers`. **V** `docked` (Material3 docks full width) / `floating` (Flat floats). LiquidGlass: engine glass. The middle action (`bar.bottom:center`) and the docked bar's bump take its shape, else the bar's |
| `bar.player` | the floating TTS / audio player (bubble, pill) | `fill`, `border`, `shadow`, `layers`, `radius`/`shape` (else the cards' shape, else its pill); unset: `surface.card` stands in |
| `bar.bottom:center` | the raised middle action | `height` = size, `fill`, `border`, `shadow`, `shape`, `layers` |
| `bar.rail` | the side rail on wide screens | `fill`, `border`, `shadow`, `layers` |

#### control

| Path | Dresses | S | Useful keys |
|---|---|---|---|
| `control` | every control (group level) | | `radius`/`shape` = control shape app-wide, `height` = control height, `border.width` = control border |
| `control.button` | all buttons | `@disabled` | `fill`, `content`, `border`, `radius`/`shape`; **V** `filled`, `tonal`, `outline`, `text` |
| `control.button.primary` | the main call to action ("Continue reading", "Save") | `@pressed`, `@disabled` | `fill` (gradient OK), `border`, `shadow`, `shape`, `height` (min), `content`, `text`, `layers`; **V** as `control.button` |
| `control.button.filled` | other filled buttons (sign in, compact actions) | `@disabled` | `layers` under the label; `"container": "replace"` makes them the whole button (then `content` = label colour) |
| `control.iconButton` | bar buttons: back, search, actions | `@pressed` | `height` = box size (38) in a 48 dp target; `fill`, `border`, `shadow`, `shape`, `content` = glyph colour, `layers` |
| `control.iconButton.wide` | the bar's pill beside the icon buttons (the translate pill in a top bar) | | as `control.iconButton`, which it takes; name it when the button's `layers` are a picture made for a square — a ring drawn `contain` sits in the middle of the pill. Give it a `frame` of the same picture cut across (`slice: [left, 0, right, 0]`): the ends stay round, the middle stretches |
| `control.iconButton.plain` | icon buttons inside content (a row's delete, a toolbar toggle) — **only when the path is named**, else bare | `@selected`, `@pressed`, `@disabled` | as `control.iconButton` |
| `control.chip` | chips and picker pills (genres, filters, translate pill) | `@selected` | `fill`, `border`, `shape`, `shadow`, `padding` (default `[12, 4]`), `content`, `text` (`case`, `color`), `layers` |
| `control.tile` | choice tiles (fonts, actions, plans) | `@selected`, `@pressed` | `fill`, `border`, `shadow`, `shape`, `content`, `layers` |
| `control.row` | list / settings rows | | `icon.color`, `icon.well` (a style for the shape behind the leading icon: `height` 34, `fill`, `shape`, `layers`) |
| `control.row:title` | row titles | | `text`, `content` |
| `control.iconWell` | an icon in a well (row leads, action tiles) — **only when named**, else `control.row`'s `icon.well` | | `fill`, `border`, `shape`, `content` = glyph colour, `layers` |
| `control.fab` | floating action button; unset: `control.button.primary` stands in | `@pressed` | `fill`, `content`, `radius`/`shape`, `border`, `shadow`, `container`, `layers` |
| `control.segment` | segmented controls (Material3 / Flat) | | `fill`, `border`, `shape`, `layers` |
| `control.menuItem` | rows of a menu | `@selected` | `content` (label colour) |
| `control.scrollbar` | scrollbar thumb | `@selected` (while dragged) | `fill`, `height` = thickness, `radius`/`shape` |
| `control.refresh` | pull to refresh | | `content` = the mark, `fill` = its disc |

#### indicator — the mark on the chosen item

Write marks as `@selected` styles. **V** (all indicator paths): `filled`, `tint`, `underline`,
`dot`, `outline`, `none`.

| Path | Dresses | Notes |
|---|---|---|
| `indicator` | all three below (group level) | `"indicator": {"@selected": {"variant": "filled", "fill": "primary", "content": "onPrimary"}}` |
| `indicator.tab` | tab rows | `underline` (bar along the foot, `height` 3), `dot` (`height` 6), else a well in the tab (`tint` faint accent, `outline` a border, `filled`); `content` = chosen label colour |
| `indicator.nav` | bottom bar / rail chosen tab | a solid mark puts the glyph in a colour that reads on it unless `content` says; `underline`/`dot`/`outline`/`tint` colour the glyph in the mark's `fill`; `padding` round the glyph |
| `indicator.segment` | segmented control thumb (Material3 / Flat) | `fill`, `border`, `shape`, `content`; `none` = no thumb |

#### toggle

A checkbox / radio whose style gives a `fill`, `border` or `shadow` is drawn whole by the skin.

| Path | P | S | Useful keys |
|---|---|---|---|
| `toggle.switch` (Material3 / Flat) | `:track`, `:thumb` | `@checked`, `@disabled` | track: `height` (30), `minWidth` (50), `fill`, `border`, `shadow`, `shape`, `layers` (e.g. "ON"/"OFF" text); thumb: `height` (track − 6), `fill`, `border`, `shape`; **V** `square` |
| `toggle.checkbox` | `:mark` | `@checked`, `@disabled` | `height` = size (22), `fill`, `border`, `shadow`, any `shape` incl. `diamond`; `:mark` `fill` = tick colour (the tick is the `check` icon — replaceable, §4.10) |
| `toggle.radio` | `:mark` | `@checked`, `@disabled` | as checkbox; `:mark` = inner dot: `fill`, `shape`, `height` (42 % of the box) |

```json
"toggle.radio":       { "fill": "surface", "border": { "width": 2, "color": "ink" }, "shadow": 1, "shape": "diamond", "height": 24 },
"toggle.radio:mark":  { "fill": "primary", "shape": "diamond", "height": 10 },
"toggle.switch:track": { "fill": "surface", "border": { "width": 2, "color": "ink" }, "height": 28, "minWidth": 58,
  "layers": [ { "type": "text", "value": "OFF", "rect": { "top": 0, "bottom": 0, "width": 28, "right": 4 }, "size": 11, "weight": 900, "color": "onSurfaceVariant", "align": "center", "font": "mono", "z": 0 } ],
  "@checked": { "fill": "primary", "layers": [ { "type": "text", "value": "ON", "rect": { "top": 0, "bottom": 0, "width": 28, "left": 4 }, "size": 11, "weight": 900, "color": "onPrimary", "align": "center", "font": "mono", "z": 0 } ] } }
```

#### value

| Path | P | Useful keys |
|---|---|---|
| `value.progress` (reading progress bars) | `:track`, `:fill`, `:head`, `:segment` (`@checked` = lit cell) | `height` (4); `:head` = end dot, `height` (3 × bar), drawn in its shape when it has its own fill/border/shadow; layers read `progress` (0..1); **V** `line`, `segmented` (10 cells, gap = `:segment` `margin`), `dots` |
| `value.slider` | `:track`, `:fill`, `:head` | colours on Material3; on Flat also track `height` (2–16) and a skin-drawn head (`fill`, `border`, `shadow`, `shape`, `height`). Glass and e-ink keep theirs |
| `value.circular` | `:track`, `:fill` | ring colours; **naming `value.circular` turns the Statistics pie into a ring** `height` thick (8) |
| `value.loading` (spinners) | `:track` | `fill`, `shape` (dots); **V** `ring`, `dots`, `bar`; `"container": "replace"` + `layers` = your own picture instead |
| `value.streak` (reading-streak dots on Home) | `:segment` (`@checked` = a day read) | row: `fill`, `border`, `padding`; segment: `height` (10), `minWidth`, `fill`, `border`, `shape` |

#### media

| Path | Dresses | Useful keys |
|---|---|---|
| `media.cover` | book covers — a frame round the picture, never a fill | `radius`/`shape`, `border` (incl. `double`, `dashed`), `shadow`, `layers` |
| `media.cover:tag` | labels on covers (read %, chapters) | `fill` only (text stays white: keep it dark) |
| `media.avatar` | user pictures | `border` = ring; **V** `circle`, `rounded`, `square`, or `radius`/`shape` |
| `media.greeting` | Home's day-part picture (56 × 56 dp) | `"container": "replace"` + `layers` (read `phase`, `time.hour`) replaces the sun and moon; otherwise frame/layers go round it |
| `media.illustration` | empty-screen pictures (250 × 200 dp) | `content` tints it; `"container": "replace"` + `layers` replaces it |
| `media.illustration:title` | the empty screen's title | `text` |

#### separator and feedback

| Path | P | Useful keys |
|---|---|---|
| `separator.divider` | | `fill` = line colour, `height` = thickness (1), `margin` (start) = inset; **V** `solid`, `dashed`, `dotted`, `fade`, `none` (hides dividers) |
| `separator.section` (section titles) | `:marker`, `:trail` | `text` (`case`, `font`, `color`), `content`, `layers`; **V** `plain`, `line` (a `:trail` line after: `height`, `fill`), `marker` (a `:marker` before: `height` 8, `fill`, `shape`, `layers`) |
| `feedback.badge` (counts) | | `fill`, `border`, `shape`, `content`. Counts on icons (unread messages, filters on) and beside rows; on icons, a style without `fill` keeps the app's solid red, so a count stays readable over the icon |
| `feedback.tag` (small labels: a role, a status, a version) | | `fill`, `border`, `shape`, `content`, `text` |
| `feedback.placeholder` (loading blocks; avatars stay round) | | `fill` (default: the accent at 14%), `radius`/`shape`, `border` |
| `feedback.snackbar`, `feedback.toast` | | `fill` (gradient OK), `border`, `shape`, `shadow`, `content`, `text`, `layers` |

### 4.7 Style properties

| Property | Value |
|---|---|
| `fill` | a colour (§4.2) or a CSS gradient: `"linear-gradient(135deg, primary, gold 60%)"`, `"radial-gradient(circle at 70% 20%, glow, transparent 60%)"` (grammar below). Components that paint a plain colour (sheets, menus, fields, sliders, the docked bottom bar, underline / dot marks, FAB) ignore a gradient |
| `border` | `{ "width": 1, "color": "outline", "style": "solid" \| "dashed" \| "dotted" \| "double" }`, a width, or `"none"`. Drawn in whole pixels, inside the shape; `double` adds an inner line 3 × width in |
| `radius` | dp, `"full"` (pill), or `[topStart, topEnd, bottomEnd, bottomStart]` |
| `shape` | `rounded` (default), `cut` (bevelled corners, size = `radius`, default 6), `notch` (stepped pixel corners, step = `radius`, default 3), `diamond` |
| `shadow` | 0–3. Soft depth on `rounded`; with `cut` / `notch` / `diamond` a **hard** solid copy of the shape in `onSurface`, offset shadow × 3 dp. None under a see-through `fill` or `opacity` < 1 |
| `opacity` | 0–1, the fill's |
| `padding`, `margin` | dp, `[horizontal, vertical]` or `[start, top, end, bottom]` |
| `height`, `minWidth` | dp (sizes per component, §4.6) |
| `content` | colour of text and icons inside |
| `icon` | `{ "color": …, "well": { …a style… } }` (`control.row`) |
| `text` | `{ "font", "weight", "size", "letterSpacing", "case": "normal" \| "upper", "color" }`. `case` is applied on chips, tags, section titles, row titles, bar titles and empty-screen titles; buttons and dialog titles take the rest but keep their case |
| `layers` | pictures and shapes drawn in the box (§4.8) |
| `container` | `keep` (default) or `replace` (§4.6) |
| `variant` | a ready-made look (§4.6) |

Lengths are clamped to 0–4096; `weight` 100–900; `size` 0.5–2.5.

**Gradient syntax** (anywhere a `fill` is given, and a shape layer's `gradient`, §4.8):

```
linear-gradient([<angle> | to <side> [<side>]], <stop>, <stop>, …)
radial-gradient([circle | ellipse] [<extent>] [at <x> <y>], <stop>, <stop>, …)
<stop>  = <colour> [<percent>]
```

- Colours are skin colours: tokens, `#rrggbb[aa]`, `@NN%`, and `transparent`. Up to 16 stops;
  stops without a position are spread evenly, as in CSS.
- Angle: `deg`, `turn`, `rad`, `grad`; `0deg` points up, `90deg` right, default `180deg` (down).
  `to right`, `to bottom left`… — a corner follows the box's proportions, as in CSS.
- Radial: `circle` or `ellipse` (default); extent `farthest-corner` (default), `closest-side`,
  `farthest-side`, `closest-corner`; position `at 70% 20%`, `at top right`, `at center`.
- Not supported: `repeating-…`, `conic-gradient`, lengths in px for stops or radii.
- On a progress-bar shape the gradient covers the whole box and the bar shows its share of it.
- E-ink drops gradients. On the reading page **keep a `fill` too**: apps from before gradients
  ignore `gradient` and draw `fill` instead.

### 4.8 Layers

Layers draw pictures, nine-slice frames, shapes and text **in the box of the component or part
whose style holds them**. This is the canonical layer reference; the reading page (§5.4) draws the
same layers, differing only in where they sit (anchors) and in two types (`frame` not drawn,
`texture` drawn). App rules:

| Type | Fields | In the app |
|---|---|---|
| `image` | `src`, `fit`: `crop` (default, cover), `contain`, `fill` (stretch) | ✓ (no tiling) |
| `frame` | `src`, `slice` `[left, top, right, bottom]` in picture px, `srcDensity` (picture px per dp, default 2) | ✓ |
| `shape` | `shape` `rect`/`line`/`circle`, `fill`, `fillEnd`, `gradient`, `stroke`, `strokeWidth`, `radius`, `progress` | ✓ |
| `text` | `value` (template), `size` (4–96 sp), `color`, `weight`, `italic`, `font` (`serif`/`sans`/`mono`), `align`, `letterSpacing`, `maxLines` (1–8) | ✓ |
| `set` | `set` (an `imageSets` key), `pick`, `count`, `gap`, `highlight`, `dim`, `radius` | ✓ |
| `group` | `layers`, `repeat` (≤ 32, `i`/`n` in children), `rotate`, `scale`, `translateX`, `translateY` | ✓ |
| `texture` | | ✗ reading page only |

Common keys: `rect` (below), `z`, `opacity` (0 = never drawn), `when`. `anchor` is ignored (the
box is the style's).

- **`rect`** — dp inside the box, CSS-like: a side pins that edge, `width`/`height` size it,
  neither on an axis fills it (a lone size is centred); negative values reach outside the box.
  `{}` = the whole box. `{"left":0,"right":0,"bottom":0,"height":8}` = an 8 dp strip at the foot.
- **`z`** — `< 0` under the component's content, `≥ 0` over it; same side: array order.
- **`when`** — `dark`, `eink`, `time`, `if` as in palettes. Use `@selected` / `@checked` styles for
  state looks, not expressions.
- **Expressions** (`{…}`, full grammar in §4.12) read `dark`, `eink`, `time.hour`,
  `time.minute`, `time.text` (`"21:05"`, updates every minute), `dayProgress`, `phase` (`dawn`,
  `day`, `dusk`, `night`), on progress bars `progress` (0..1), in groups `i`, `n` (and, on the
  reading page, the open book's `book.*` / `chapter.*` / `page.*`). Numbers (`opacity`, `size`,
  `rect` sides…) may be a whole `{…}`; colours, `src`, `value` may hold `{…}` parts.
- **Budget** — past **64 drawn per style** (a group counts its layers × repeats) the rest are
  skipped; the page allows **256**. Groups: 4 levels, 64 children, 256 drawn.
- A picture that can't be read (missing file, bad path) just isn't drawn — no warning.

**Frame (nine-slice).** The picture is cut by `slice` into 9: corners keep their size, edges
stretch along, the middle stretches both ways. On screen a corner is `slice ÷ srcDensity` dp:

| Picture | `slice` | `srcDensity` | Corner on screen | Example |
|---|---|---|---|---|
| 160 × 160 px | `[32,32,32,32]` | 2 | 16 dp | `shui_mo` card frame |
| 240 × 96 px | `[30,30,30,30]` | 2 | 15 dp | `shui_mo` button |
| 240 × 240 px | `[48,48,48,48]` | 3 | 16 dp, crisp on 3× phones | recommended |

Corners too big for the box shrink to fit. Put frames at `z` ≥ 0 to draw over the card's content
edge, at `z` < 0 with `"container": "replace"` to be the box itself:

```json
"surface.card": { "fill": "surface", "radius": 3, "layers": [
  { "type": "frame", "src": "images/card_frame_light.png", "slice": [32,32,32,32], "srcDensity": 2, "z": 1, "when": { "dark": false } },
  { "type": "frame", "src": "images/card_frame_dark.png",  "slice": [32,32,32,32], "srcDensity": 2, "z": 1, "when": { "dark": true } } ] },
"control.button.primary": { "container": "replace", "content": "paper", "layers": [
  { "type": "frame", "src": "images/button_light.png", "slice": [30,30,30,30], "z": -1, "when": { "dark": false } },
  { "type": "frame", "src": "images/button_dark.png",  "slice": [30,30,30,30], "z": -1, "when": { "dark": true } } ] }
```

Corner ornaments without pictures (`old_scroll`):

```json
"surface.card": { "radius": 0, "fill": "surface", "border": { "width": 1.2, "color": "ornament", "style": "double" },
  "layers": [ { "type": "shape", "shape": "circle", "fill": "ornament", "z": 1, "rect": { "left": -3, "top": -3, "width": 7, "height": 7 } },
              { "type": "shape", "shape": "circle", "fill": "ornament", "z": 1, "rect": { "right": -3, "bottom": -3, "width": 7, "height": 7 } } ] }
```

**`image` / `shape` / `text`.** `image` `fit`: `crop` (cover, default), `contain` (letterboxed),
`fill` (stretch); no tiling — draw a big enough picture. `shape`: `rect` (default), `line`
(horizontal through the box's middle, needs `stroke` + `strokeWidth`) or `circle`; `fill`,
`fillEnd` (vertical fill → fillEnd), `gradient` (§4.7, wins over `fill`), `stroke`, `strokeWidth`
(dp, 1), `radius`, `progress` (an expression 0..1 — drawn to that share of its width; a track
`fill` + a bar `fill`+`progress` with the same `rect` make a progress bar). `text`: `value` (a
template — literal text with `{expression}` parts), `size` (4–96 sp), `color`, `weight`, `italic`,
`font` (`serif`/`sans`/`mono`), `align`, `letterSpacing`, `maxLines` (1–8; overflow ends in "…");
text is vertically centred in its box (give `height` ≈ size × 1.5) and `\n` breaks a line.

**`set` layers and `imageSets`.** `imageSets` (top level, shared with the reader) names picture
series: `"moon": { "pattern": "moon/moon-{i}.png", "count": 8 }` — `{i}` is the index, `{i:2}`
zero-pads to width 2, `count` ≤ 128. A `set` layer draws from one: `pick` (an expression, §4.12)
chooses the first index (wraps modulo the set size); `count` (≤ 32) is the row length — each slot
is `(width − gap·(count−1)) / count` wide, full height, the picture cropped to it; `gap` dp between
(default 4); `radius` dp (default 2); `highlight` a 0-based slot drawn whole with an `accent`
outline while the rest are dimmed to `dim` (default 0.45; `null` = all whole). Uses: a card per
chapter (`chapterSeed % N`), a frame per page (`page.index - 1`), per hour (`time.hour`).

**`group` layers.** Children are placed in the group's box as on a page (their own `anchor` / `z`
ignored — the group's count). `repeat` (≤ 32) copies the children, each with `i` (0-based) and `n`
in scope (§4.12); each copy is turned `rotate`°, scaled `scale`, moved `translateX` / `translateY`
dp about the box's centre (these may read `i`). Limits as in the budget above: 4 levels deep, 64
children, 256 drawn by one group.

**`texture` layers** (reading page only, §5.4): `texture` is `paper`, `do` (mulberry paper),
`linen` or `aged`, with an optional `radius`. It paints the `paper` token **opaquely** then the
grain, so it goes right after the page colour, under the pictures, dosed with `opacity`.

### 4.9 `app.global`

| Key | Values |
|---|---|
| `motion` | `base`, `gentle` (softer springs), `reduced` / `none` (no animation) |
| `transition` | how screens change: `base`, `fade`, `slide`, `scale`, `none` |
| `press` | `base`; `scale` (controls squash a little); `sink` (a control with a hard shadow — `cut`/`notch`/`diamond` + `shadow` — drops into its shadow when pressed; no ripple); `none` (no ripple, no squash) |
| `haptic` | `base`, `light` (every tap the lightest tick), `none` |
| `ripple` | the press ripple's colour (a skin colour) |
| `iconStyle` | `base`, `material`, `cupertino`: the built-in icon set under the skin's own icons |

E-ink ignores `transition`, `motion` and `press`.

### 4.10 Icons

Put `icons/<name>.xml` in the package to replace that icon; every icon you don't provide stays the
app's. Format: an **Android vector drawable** (what Android Studio's *Vector Asset* and SVG→vector
converters write), `24dp` × `24dp`, viewport 24 × 24, any opaque `fillColor` — the app tints it.
`_fill` names are the selected variants of the bottom-bar tabs (`home_storage` /
`home_storage_fill`). Convert SVG with Android Studio, `npx svg2vectordrawable`, or
<https://svg2vector.com>. Strokes must be paths (`android:strokeColor` works but tinting targets
fills — prefer filled outlines).

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp" android:height="24dp" android:viewportWidth="24" android:viewportHeight="24">
    <path android:fillColor="#FF000000" android:pathData="M9,16.2L4.8,12l-1.4,1.4L9,19 21,7l-1.4,-1.4z"/>
</vector>
```

Most seen: `home_storage`, `home_storage_fill`, `explore`, `explore_fill`, `forum`, `forum_fill`,
`settings`, `settings_fill` (bottom bar), `arrow_back`, `search`, `more_vert`, `filter_list`,
`add`, `check`, `bookmark`, `keyboard_arrow_right`, `palette`, `notifications`, `language`.

All names:

`action_key`, `add`, `add_circle`, `ai_spark`, `alternate_email`, `app_registration`, `apple`, `archive`, `arrow_back`, `arrow_back_ios`, `arrow_downward`, `arrow_forward`, `arrow_insert`, `arrow_upward`, `arrow_upward_alt`, `article_shortcut`, `attachment`, `audio_file`, `autorenew`, `block`, `bookmark`, `bookmark_add`, `bookmark_fill`, `bookmark_marked`, `brightness`, `brightness_auto`, `brush`, `bug_report`, `build`, `cache`, `cast`, `category`, `chat`, `check`, `chrome_reader_mode`, `close`, `close_fullscreen`, `cloud_alert`, `cloud_done`, `cloud_download`, `cloud_sync`, `cloud_upload`, `code`, `colorize`, `colors`, `comment`, `commit`, `contact_support`, `content_copy`, `create_new_folder`, `crop_square`, `dark_mode`, `data_usage`, `delete`, `delete_sweep`, `description`, `directions_car`, `done`, `done_all`, `download`, `download_done`, `download_for_offline`, `downloading`, `drag_handle`, `draw`, `edit`, `emoji_flags`, `enable`, `error`, `expand_circle_up`, `expand_less`, `expand_more`, `explore`, `explore_fill`, `export_notes`, `extension`, `eyeglasses`, `fast_forward`, `fast_rewind`, `feature_search`, `fiber_new`, `file_download_off`, `filetype_folder`, `filter_list`, `filter_list_off`, `fingerprint`, `flex_direction`, `folder`, `folder_shared`, `format_align_center`, `format_align_justify`, `format_align_left`, `format_align_right`, `format_bold`, `format_clear`, `format_color_fill`, `format_h1`, `format_h2`, `format_h3`, `format_h6`, `format_italic`, `format_line_spacing`, `format_list_bulleted`, `format_list_bulleted_add`, `format_list_numbered`, `format_quote`, `format_size`, `format_underlined`, `format_underlined_squiggle`, `forum`, `forum_fill`, `forward_10`, `fullscreen`, `fullscreen_exit`, `google_play`, `headphones`, `help`, `hide`, `history`, `home`, `home_app_logo`, `home_storage`, `home_storage_fill`, `image`, `info`, `ios_share`, `keep`, `keep_fill`, `keyboard_arrow_down`, `keyboard_arrow_right`, `keyboard_arrow_up`, `keyboard_double_arrow_down`, `keyboard_double_arrow_left`, `keyboard_double_arrow_left4`, `keyboard_double_arrow_right`, `keyboard_double_arrow_up`, `keyboard_fill`, `kid_star`, `kid_star_fill`, `label`, `language`, `library_music`, `light_mode`, `link`, `local_fire_department`, `lock`, `lock_open`, `logo_dropbox`, `logo_google_drive`, `logo_onedrive`, `logo_opds`, `logo_webdav`, `logout`, `lowercase`, `mail`, `manage_accounts`, `mark_email_unread`, `match_case`, `minimize`, `more_horiz`, `more_vert`, `my_location`, `new_label`, `new_window`, `no_data`, `note_add`, `note_alt`, `note_stack`, `note_stack_add`, `notifications`, `notifications_active`, `notifications_off`, `paid`, `palette`, `password`, `pause`, `pause_circle_fill`, `pause_fill`, `payments`, `person`, `person_edit`, `picture_in_picture`, `place_item`, `play_arrow`, `play_arrow_fill`, `play_circle_fill`, `playlist_play`, `position_top_right`, `post_add`, `queue_music`, `redeem`, `redo`, `refresh`, `regular_expression`, `remove`, `repeat`, `repeat_one`, `replay`, `replay_10`, `replay_30`, `replay_5`, `reply`, `save`, `schedule`, `screen_rotation`, `screen_rotation_alt`, `search`, `segment`, `select_all`, `select_window`, `send_fill`, `sentiment_satisfied_fill`, `settings`, `settings_fill`, `shuffle`, `signal_cellular_alt`, `skip_next`, `skip_previous`, `sms`, `snooze`, `sort`, `speed`, `splash`, `stacks`, `stop`, `stop_fill`, `strikethrough_s`, `style`, `subtitles`, `subtitles_off`, `sunny`, `swap_horiz`, `swap_vert`, `sweep`, `swipe_down_alt`, `swipe_left`, `swipe_vertical`, `sync`, `system_update`, `text_decrease`, `text_fields`, `text_increase`, `thumb_up`, `thumb_up_fill`, `translate`, `travel_explore`, `two_pager`, `undo`, `update`, `upload`, `uppercase`, `verified`, `visibility`, `visibility_lock`, `visibility_off`, `volume_off`, `volume_up`, `warning`, `widgets`, `window_close`, `window_floating`, `window_maximize`, `window_minimize`

### 4.11 E-ink rules (base `Eink`)

Enforced by the engine — a skin can't break them:

| Rule | Effect |
|---|---|
| Colours | every token becomes one of five greys by lightness; theme `on…` colours (even ones the skin gives) are pushed to black or white unless they read at **7:1**; `onSurfaceVariant` below 7:1 becomes `onSurface` |
| No translucency | `opacity` ignored |
| No shadows | a `shadow` becomes a 1 dp ink border; borders are drawn in ink (`onSurface`) |
| No gradients | gradient fills and gradient shapes are dropped; page `variant` only `plain`, `dots`, `grid` |
| Pictures | drawn in greys |
| No motion | `transition`, `motion`, `press` ignored |
| Selection | solid tab / nav marks become ink outlines |
| Engine-only parts | the main and filled buttons, button colours, chips, FAB, badges, tags, tiles, icon buttons, icon wells, skin-drawn checkbox / radio / switch, progress bars, rings, spinners, pull to refresh, scrollbar, fields, menus, dialogs, sheet border and handle, cover frame and tags, greeting and empty-screen art, row titles, snackbar / toast |

Still yours on e-ink: colours (as greys), card / control radius, card variant and padding,
dividers, section titles, top / bottom bar, the page, layers on the parts above, fonts, icons.
Write an e-ink look with borders rather than fills and dithered pictures for texture, and give it
a palette: `{"when": {"eink": true}, "tokens": {…}}`.

### 4.12 Expressions

Written in `{…}` — in a text layer's `value`, a `set`'s `pick`, a shape's `progress`, a palette or
`when`'s `if`, and (level 2) in place of any number or as part of a colour / `src` / `set` /
`gradient`. Grammar: numbers, `'strings'`, `true` / `false`, `+ - * / %`, `== != < <= > >=`,
`&& || !`, `a ? b : c`, parentheses, and the functions below. No assignment, loops or member
access. Max 512 chars; an error yields `""` (or the field's plain fallback), never a crash.

| Variable | Value |
|---|---|
| `dark` | the app is in dark mode |
| `eink` | the app is on the `Eink` base |
| `time.hour` (0–23), `time.minute` (minutes since midnight), `dayProgress` (0..1) | 15-minute steps |
| `phase` | `'dawn'` 05–08, `'day'` 08–17, `'dusk'` 17–20, `'night'` |
| `time.text` (level 2) | `"21:05"`; a skin using it updates every minute (others every 15) |
| `battery` (level 2) | 0–100; empty when unknown |
| `progress` | a progress bar's fill, 0..1 |
| `i`, `n` (level 2) | inside a `group`: this copy's index (0-based) and the number of copies |

While a **book is open** (reading-page layers) these also read:

| Variable | Value |
|---|---|
| `book.name`, `chapter.title` | strings |
| `chapter.index`, `chapter.count` | 1-based / total |
| `page.index`, `page.count` | 1-based page in the chapter / pages in it |
| `chapter.progress`, `book.progress` | 0..1 |
| `chapterSeed` | stable 32-bit hash of (book, chapter) — "random but fixed" per chapter |
| `first` | a chapter's opening page |

| Function | Result |
|---|---|
| `percent(x)` | `42.5%` |
| `roman(n)` | `XII` (1–3999) |
| `pad(n, w)` | `007` |
| `upper(s)` | upper case |
| `pick(i, a, b, …)` | the i-th (wrapping) of the choices |
| `if(c, a, b)` | a or b |
| `min max clamp(x,lo,hi) lerp(a,b,t) floor round abs sin` | maths |

Examples: `"{page.index} / {page.count}"`, `"{roman(chapter.index)} · {upper(book.name)}"`,
`"{pick(chapterSeed % 4, 'Xuân', 'Hạ', 'Thu', 'Đông')}"`,
`"{phase == 'night' ? 'NIGHT WATCH' : 'DAY WATCH'}"`.

**Values as expressions (level 2).** Any of these may be written as one `{…}` expression instead
of a number, worked out per draw: `opacity`, `size`, `weight`, `letterSpacing`, `maxLines`,
`strokeWidth`, `radius`, `gap`, `dim`, `highlight`, `count`, `rotate`, `scale`, `translateX`,
`translateY`, `repeat`, and every side or size of `rect`. Colours, `src`, `set` and `gradient` may
hold `{…}` parts anywhere, like a text's `value`: `"fill": "{i == realm ? 'gold' : 'muted'}"`,
`"src": "realm/{floor(book.progress * 9)}.png"`. A value that doesn't work out (bad syntax, not a
number) falls back to the plain field's.

## 5. The reader group (the reading page)

The `reader` group dresses the text reading page: page colours, a header and footer of its own,
pictures around the text, colours that change with the time of day. It **shares** `tokens`,
`palettes`, `timeline` and `imageSets` with the `app` group (§4.1), and draws the **same layers**
(§4.8), **gradients** (§4.7) and **expressions** (§4.12) — this section covers only what is
reader-specific: the `body` / `spine` geometry, the anchors, the `texture` layer, and the
reading-text-only expression variables (§4.12). A skin may carry a `reader` group, an `app` group,
or both.

The reading text itself is the app's: the skin only sets its **box** (`body`) and its **colour**
(the `text` token). A reader skin **cannot** change the text's font / size / line spacing, bring
custom fonts (layers know only `serif` / `sans` / `mono`, or the reader's font), animate, blur,
decorate per paragraph, draw vertical text, or run JavaScript / HTML / network. `frame` layers are
parsed but **not drawn** on the reading page (bake nine-slice effects into a plain picture); draw
pictures as given.

### 5.1 Geometry — the `body` box

All lengths are **dp** (≈ 1/160 inch). A phone page is ~360–430 dp wide, 700–900 dp tall; a
tablet / unfolded foldable shows **two pages side by side**, each drawn with the full skin;
landscape makes pages short and wide. Design for any size.

`body` is the text box, in from the page's safe edges; it replaces the user's margins while the
skin is worn, and the app's own header / footer is hidden (yours go in the `top` / `bottom` bands):

| Key | Default | Meaning |
|---|---|---|
| `top` | 48 | page top … body top (the top band's height) |
| `bottom` | 40 | body bottom … page bottom (the bottom band's height) |
| `left`, `right` | 24 | the text inset from the page edges |
| `firstTop` (level 2) | — | the text's top on a chapter's **opening page** only, for a taller header there (a banner on the first page, a slim running head after). That page holds less text (at most half the text height); paged reading only (scrolling ignores it); the `body` / `top` anchors follow it on that page |

Four anchor boxes per page (and a fifth, `spine`, on two-page spreads — §5.2):

```
┌──────────── page (whole page, inside display cutouts) ────────────┐
│  top band  = page top … body top          (height = body.top)     │
│  ┌──────────────────── body (the text) ───────────────────────┐   │
│  │ left/right = body.left / body.right in from the page edges │   │
│  └────────────────────────────────────────────────────────────┘   │
│  bottom band = body bottom … page bottom  (height = body.bottom)  │
└────────────────────────────────────────────────────────────────────┘
```

A layer's `anchor` picks which box it sits in: `page`, `body`, `top`, `bottom` or `spine`; `rect`
then places it inside that box (§5.4). Idiom: paper behind the text =
`"anchor": "body", "rect": { "left": -14, "right": -14, "top": -12, "bottom": -12 }`.

Status bar: the page box excludes display cutouts only. Readers usually hide the status bar, but
when it shows it overlaps the first ~24 dp of the top band on phones without a cutout — keep
important header text below `top: 14`, and give `body.top` ≥ ~90 when the top band holds a header.

### 5.2 The spine — `spine`

`spine` is the band down the fold of a **two-page spread** (the reader's two-page layout with "Book
spine" on): centred on the fold, `spine.width` dp each side, from the top of the text to its
bottom. Layers anchored to it are drawn on spreads only — stitching, a ribbon bookmark, a gilded
edge, a pattern down the gutter. The `spine` object sets how the fold itself is drawn (the user's
"Book spine" switch still turns it off):

| Key | Default | Meaning |
|---|---|---|
| `style` | `shade` | `shade` (the paper darkening into the fold), `line` (a rule), `stitch` (a dashed thread), `none` (nothing — only your `spine` layers) |
| `color` | black (shade) / `text` (line, stitch) | a skin colour |
| `strength` | `1` | depth of the shade, 0–2 |
| `width` | `40` | dp each side of the fold: the shade's reach and the `spine` anchor's half width (4–160) |
| `lineWidth` | `1` | dp, for `line` / `stitch` (0.5–8) |

```json
"spine": { "style": "stitch", "color": "petal", "lineWidth": 1.5, "width": 24 },
"layers": [
  { "type": "image", "src": "images/ribbon.png", "anchor": "spine", "fit": "contain",
    "rect": { "top": -4, "height": 120 }, "z": 1 }
]
```

E-ink: `shade` becomes a hairline; `line` / `stitch` stay, in ink.

### 5.3 Reader colours

Colour values and resolution are as in the app (§4.2): `tokens` → `timeline` (at the current time)
→ each `palettes` entry whose `when` holds, in order (later wins). Tokens the reader reads: `text`
(the book's text colour) and `background` (the page colour under all layers); also `paper` (the
base colour of `texture` layers, fallback `background`) and `accent` (the outline of a `set`'s
highlighted picture). Every other name is yours.

**`timeline`** blends tokens through the day: stops `{ "at": "HH:mm", "tokens": {…} }`, every colour
blended (Oklab) between two stops, wrapping round midnight; the clock moves in 15-minute steps.
Each stop should list every token that changes. To **switch** rather than blend (day → night with
light text on dark), put two stops ≤ 15 min apart:

```json
"timeline": [
  { "at": "00:00", "tokens": NIGHT }, { "at": "05:15", "tokens": NIGHT },
  { "at": "05:30", "tokens": DAWN },  { "at": "09:00", "tokens": DAY },
  { "at": "17:00", "tokens": DAY },   { "at": "18:30", "tokens": DUSK },
  { "at": "19:45", "tokens": DUSK },  { "at": "20:00", "tokens": NIGHT }
]
```

Never blend `text` from dark to light across an hour: mid-way the text and the page are the same
grey. Colours that don't affect legibility (sky, fog, accents) may blend freely.

**The hour shown.** A stop is a *night* stop when its text colour (`onBackground`, else `text`) is
light — else, without one, when its `background` is dark. The theme decides light or dark, the
clock only the hue within it:

- Light mode, the clock in the skin's night (or on the way into it): held at the last day stop
  before it — dusk until dawn.
- Dark mode, the clock in the skin's day: held at the last night stop; the `dark` palette on top.
- A skin whose stops are all of one kind follows the clock as is.

That held hour is what everything else reads too: `time` in `when`, `phase` and `dayProgress` —
so a layer `"when": { "time": "20:00-05:30" }` (stars) shows only when night is really drawn.
`time.text`, `time.hour`, `time.minute` keep the real clock. Theme settings offer a dark mode
**Follow the skin** (for a skin with both kinds of stops): the app is dark exactly through the
skin's night stops.

**`palettes`**: `{ "when": { "dark": true }, "tokens": NIGHT }` — the app's dark mode. Add one
whenever the day colours are light. E-ink devices: every colour becomes black or white and
pictures, sets and textures are not drawn — the skin must still read as text + lines.

### 5.4 Reader layers and anchors

The reading page draws the layers of §4.8 (`image`, `shape`, `set`, `text`, `group`, `texture`) —
their fields, the gradient grammar (§4.7) and the expression language (§4.12) are identical.
Reading-page differences:

- **`anchor`** chooses the box the layer sits in: `page` (default; `texture` defaults to `body`),
  `body`, `top`, `bottom`, `spine` (§5.1–5.2). `rect` then places the layer inside it, CSS-absolute
  (dp, negatives reach outside): `left`+`right` pin both sides (width ignored); `left`(+`width`)
  from the left (no width stretches to the right edge); `right`(+`width`) from the right; `width`
  only is centred; nothing fills the axis — same for `top`/`bottom`/`height`; `rect: {}` = the
  whole box.
- **`z`** defaults to `-1` for `image`/`shape`/`texture` (under the text) and `1` for `set`/`text`
  (over it); same side draws in array order. Layers over the text (`z ≥ 0`) must not cover the body
  except as a faint overlay (scanlines at ~22 % are the limit).
- **`when`** takes `pages` (`"first"` = a chapter's opening page / `"other"`), plus `dark`, `time`,
  `if` as in the app (§4.2, §4.8); all given must hold. (With no clock a `time` condition is
  false.)
- **`texture`** is reading-page only (§4.8); **`frame`** is parsed but not drawn here.
- Layers reaching an edge of the `page` anchor (a side at 0, or a fill) are drawn to the screen's
  edge, under the status bar and cutout; text layers stay inside.

```json
{ "type": "set", "set": "moon", "pick": "chapterSeed % 8", "count": 1, "anchor": "top",
  "rect": { "right": 22, "top": 14, "width": 56, "height": 56 } },
{ "type": "text", "value": "{chapter.title}", "anchor": "top",
  "rect": { "left": 28, "right": 110, "top": 40, "height": 26 }, "size": 17, "color": "ink", "weight": 600 },
{ "type": "texture", "texture": "aged", "anchor": "page", "rect": {}, "opacity": 0.4, "z": -2 }
```

Group limits on a page are larger than in the app: 256 layers drawn by one group and **512 by the
whole skin** on a page (the app's per-style budget is 64 drawn, 256 for `page`).

### 5.5 Pictures

- Use only pictures you may share: your own, public domain or CC0. No game textures, film stills,
  characters or logos. Note where each comes from.
- Vector art (SVG) rasterised to PNG works well; render it with a browser (e.g. Chrome headless
  screenshot) — some converters drop strokes on unfilled shapes.
- Size for the place it's drawn: a picture across the top band should be about 7× as wide as tall
  (e.g. 1820 × 260) so `crop` cuts the sides, not the sky; whole-page overlays about 720 × 1280.
- PNG with alpha for line art and anything with transparent parts; WebP (quality ~85) for large or
  photographic pictures. Check transparency survived the export.
- Pixel art: draw each art pixel as a 4–8 px square so it stays crisp when scaled up.

(General asset sizes and the image-model prompting tips in §6 apply here too.)

### 5.6 Design rules

1. **One surface.** Header, footer and page share one tone. A dark band around a light sheet of
   paper reads as two things stuck together. If the day page is light, the header is light too.
2. **Text never over busy art.** Leave clear sky behind header text; put scenery under or beside
   it. Over a picture, use a solid/opaque pill behind the text.
3. **Contrast ≥ 4.5 : 1** for `text` on its background at **every** timeline stop and in the
   dark palette. Labels on light skies use `ink`/`muted`, not white.
4. **Switch, don't blend, day ↔ night** (§5.3). Provide a dark palette.
5. **Restraint.** One focal picture (corner branch, moon, cameo), small labels (8–10 sp,
   letter-spaced caps), one accent colour. Whole-page overlays (petals, snow, stars) at 30–90 %
   under the paper card, not over the text.
6. **Body card.** A card (`shape` with `fill`, `radius`) behind the body
   (`"anchor":"body","rect":{"left":-14,"right":-14,"top":-12,"bottom":-12}`) gives text a calm
   ground on top of scenery.
7. **Readable header hierarchy:** kicker (tiny caps) → chapter title (15–17, weight 600–700) →
   book name (9–10, muted).
8. **Footer:** page `n / m` or a folio, a progress line, book percent — 8.5–12 sp.

### 5.7 A minimal reader skin

Paper page, header (book name kicker + chapter title + accent rule), footer (progress line,
page n/m, book percent), texture lighter at night, day/night switch and a dark palette:

```json
{
 "schema": 1,
 "minApp": 1,
 "id": "template",
 "version": 1,
 "name": { "en": "Template", "vi": "Mẫu" },
 "description": { "en": "A calm paper page with a title header and a progress footer.", "vi": "Trang giấy dịu, tiêu đề trên, tiến độ dưới." },
 "author": "vBook",
 "preview": "preview.jpg",
 "tokens": {
  "background": "#f4efe4",
  "text": "#2a2420",
  "ink": "#2a2420",
  "accent": "#a0522d",
  "paper": "background",
  "muted": "ink@55%",
  "faint": "ink@14%"
 },
 "timeline": [
  { "at": "00:00", "tokens": { "background": "#1c1916", "text": "#e6dccb", "ink": "#e6dccb", "accent": "#d98a5c" } },
  { "at": "05:15", "tokens": { "background": "#1c1916", "text": "#e6dccb", "ink": "#e6dccb", "accent": "#d98a5c" } },
  { "at": "05:30", "tokens": { "background": "#f4efe4", "text": "#2a2420", "ink": "#2a2420", "accent": "#a0522d" } },
  { "at": "19:45", "tokens": { "background": "#f1e6d2", "text": "#2a2420", "ink": "#2a2420", "accent": "#a0522d" } },
  { "at": "20:00", "tokens": { "background": "#1c1916", "text": "#e6dccb", "ink": "#e6dccb", "accent": "#d98a5c" } }
 ],
 "palettes": [
  { "when": { "dark": true }, "tokens": { "background": "#1c1916", "text": "#e6dccb", "ink": "#e6dccb", "accent": "#d98a5c" } }
 ],
 "body": { "top": 100, "bottom": 64, "left": 30, "right": 30 },
 "layers": [
  { "type": "texture", "texture": "paper", "anchor": "page", "rect": {}, "opacity": 0.35, "z": -2, "when": { "dark": false, "time": "05:30-20:00" } },
  { "type": "texture", "texture": "paper", "anchor": "page", "rect": {}, "opacity": 0.12, "z": -2, "when": { "time": "20:00-05:30" } },
  { "type": "text", "value": "{upper(book.name)}", "anchor": "top", "rect": { "left": 28, "right": 28, "top": 22, "height": 14 }, "size": 8.5, "color": "accent", "letterSpacing": 2, "font": "serif" },
  { "type": "text", "value": "{chapter.title}", "anchor": "top", "rect": { "left": 28, "right": 28, "top": 40, "height": 26 }, "size": 16, "color": "ink", "weight": 600 },
  { "type": "shape", "anchor": "top", "rect": { "left": 28, "top": 74, "width": 48, "height": 2 }, "fill": "accent", "z": 1 },
  { "type": "shape", "anchor": "bottom", "rect": { "left": 30, "right": 30, "top": 16, "height": 1.5 }, "fill": "faint", "z": 1 },
  { "type": "shape", "anchor": "bottom", "rect": { "left": 30, "right": 30, "top": 16, "height": 1.5 }, "fill": "accent", "progress": "chapter.progress", "z": 1 },
  { "type": "text", "value": "{page.index} / {page.count}", "anchor": "bottom", "rect": { "top": 28, "width": 120, "height": 18 }, "size": 11, "color": "ink", "align": "center" },
  { "type": "text", "value": "{percent(book.progress)}", "anchor": "bottom", "rect": { "right": 30, "top": 30, "width": 90, "height": 14 }, "size": 9, "color": "muted", "align": "end" }
 ]
}
```

### 5.8 Reader checklist

- [ ] `id` set; `version` bumped after a change; `en` + `vi` name and description.
- [ ] `minApp: 2` if it uses expressions as values, `when.if`, `firstTop`, `time.text`, `battery` or groups.
- [ ] No text over busy pictures without a card or pill behind it; header text ≥ `top: 14`.
- [ ] Day, dusk, night and dark mode all legible; day ↔ night switches, not blends.
- [ ] Two-page spread and short landscape pages look right.
- [ ] Pictures may be shared; transparent where they should be; package small.
- [ ] `preview` (`preview_reader.png`): a real-looking page, 3:4, light mode (§3.1).
- [ ] With an `app` group: `appPreview` (`preview_app.png`): the home screen, 3:4, light mode (§3.1).

## 6. Assets guide (for AI-generated art)

| Use | Size (px) | Format | Placed with |
|---|---|---|---|
| Page background (whole screen) | 1080 × 2340 | WebP q≈80, ≤ 60 KB | `page.layers` `image` `fit: crop`, `rect: {}` |
| Header picture behind the top bar | 1080 × 400 | WebP | `bar.top` `image` `fit: crop`, `z: -1` (set `height` 72–96) |
| Edge strip (brush line, bricks, rule) | 1080 × 18–60 | PNG, transparent | `image` `fit: fill`, `rect: {"left":0,"right":0,"bottom":0,"height":6–20}` |
| Bottom scenery (hills, city) | 1080 × 540 | PNG, transparent top | page `image`, `rect: {"left":0,"right":0,"bottom":0,"height":200}` |
| Card / dialog frame | 240 × 240, corners 48 | PNG, transparent middle | `frame`, `slice: [48,48,48,48]`, `srcDensity: 3` |
| Button frame | 360 × 144, corners 45 | PNG | `frame`, `slice: [45,45,45,45]`, `srcDensity: 3`, `container: replace` |
| Corner ornament / sprig | 480 × 480 or 620 × 760 | PNG, transparent | `image` `fit: contain` with a small `rect` |
| Small mark (seal, marker, well picture) | 48–144 square | PNG, transparent | `contain` in a 14–40 dp box |
| Icons | 24 × 24 viewport | vector XML | `icons/<name>.xml` |
| App preview | 1080 × 1440 (3:4), ≤ 512 KB | PNG / JPEG | `"appPreview": "preview_app.png"` (§3.1) |
| Reading-page preview | 960 × 1280 (3:4), ≤ 512 KB | PNG / JPEG | `"preview": "preview_reader.png"` (§3.1) |

- **Light / dark pairs**: make each picture twice (`x_light.png`, `x_dark.png`) and list both layers
  with `"when": {"dark": false}` / `{"dark": true}` — every sample does this.
- Transparent PNG for anything drawn over content; check the alpha survived export. WebP for big
  opaque pictures.
- Keep the whole package < ~1 MB: flat colours and simple shapes compress to a few KB; a page
  background of grain or paper texture rarely needs more than 40 KB.
- Pixel art: draw each art pixel as a 4–8 px square so scaling keeps it crisp.
- Use only art you may share (your own, CC0, or generated with rights). No game textures, logos or
  characters.
- Prompting an image model: give the exact pixel size, "transparent background" (or "flat
  background colour #xxxxxx"), the palette hexes from your tokens, and for frames "a decorative
  border; corners must fit in the outer 48 px; the centre and the middle of each edge must be
  plain and uniform so they can stretch".

## 7. Testing

### 7.1 Validate the JSON

```bash
# Node (no install needed)
npx -y ajv-cli@5 validate --spec=draft2020 --strict=false --all-errors --errors=text \
  -s skin.schema.json -d my_skin/skin.json

# Python
pip install jsonschema && python3 -c "import json,jsonschema,sys; s=json.load(open('skin.schema.json')); \
[print(e.json_path, e.message) for e in jsonschema.Draft202012Validator(s).iter_errors(json.load(open('my_skin/skin.json')))]"
```

The schema catches unknown keys (including typos inside layers, which the app ignores
silently), bad values and wrong types. It doesn't check that files exist or that a `variant`
suits its path — the import warnings do the latter.

### 7.2 Import in the app

1. Zip the folder's content (macOS / Linux: `cd my_skin && zip -qr ../my_skin.zip . -x '.*'`;
   Windows: select the files → *Send to → Compressed (zipped) folder*).
2. Put the zip on the device, then **Settings → Personalization → Skin**, tap the import button
   (*Import a skin (.zip)*), pick the file. Opening the zip from the app's file import works too.
3. The app answers *Installed and wearing \<name\>* followed by a bullet list of what it couldn't
   read in the `app` group (§8). Paste that list back to whoever (or whatever AI) wrote the skin.
4. With several `bases`, try each under **Skin → Base style**.

### 7.3 Live edit loop (developer server)

1. Unlock developer mode: **Settings**, tap the **Version** line at the bottom 7 times quickly
   (*Developer mode enabled*).
2. **Settings → Web service → Developer mode** switch on (allow local-network access if asked).
   Its subtitle shows the address, e.g. `http://192.168.1.23:8080` (port: *Server port* on the same
   screen, default 8080). On desktop you can also run `vBook dev start` (see `extension-api.md` →
   Developer Server). The phone and your computer must be on the same network.
3. Post the zip — the app installs it and puts it on at once:

```bash
cd my_skin && zip -qr /tmp/skin.zip . -x '.*' && \
  curl -s --data-binary @/tmp/skin.zip "http://192.168.1.23:8080/skin/install?apply=app"
# {"code":200,"data":{"id":"my_skin","scopes":["app"],"applied":["app"],"warnings":[]}}
```

`apply` = `app`, `reader` or `both` (default: every group the skin has). Errors come back as
`{"code":403,"message":"…"}` (`package too big`, `no skin.json`, `bad id`, `needs a newer app`…).
Re-post on every save:

```bash
fswatch -o my_skin | while read; do (cd my_skin && zip -qr /tmp/skin.zip . -x '.*') && \
  curl -s --data-binary @/tmp/skin.zip "http://192.168.1.23:8080/skin/install?apply=app"; echo; done
```

Caches while live-posting: pictures are cached by file path — after changing a picture, **rename
it** (`header_v2.webp`) or re-import through the store (which clears the picture cache) or restart
the app. Icons and fonts are cached by skin version — **bump `version`** after changing them.

### 7.4 Checklist

- [ ] Schema validation passes; import shows no warnings.
- [ ] Light **and** dark mode (system or app setting) — every picture has its pair.
- [ ] Each base in `base` + `bases`; if `Eink` is listed, on e-ink: text readable, no lost borders.
- [ ] Screens: Home (greeting, streak dots, continue-reading card, progress), Discover (chips, tabs,
      search field), Community (header, posts, tags, avatars), Settings (rows, icon wells,
      switches, section titles), Personalization (tiles, segmented control, radio / checkbox),
      Statistics (ring), a long list (cards split across slices, dividers), an empty screen.
- [ ] Overlays: a dialog (title, buttons), a bottom sheet (handle, edge), a dropdown menu
      (selected row), a toast / snackbar.
- [ ] Contrast: body text ≥ 4.5:1 on `surface` and `background`, labels on `primary`, chip and
      tab text in both states.
- [ ] Performance: scroll a long list fast — no stutter. Keep layers off high-count parts
      (`surface.card`, `separator.divider`, `control.chip`, `control.row` wells) or keep them to 1–2
      small pictures; avoid big pictures on them.
- [ ] Package size < ~1 MB; previews present, 3:4, each ≤ 512 KB (§3.1).

### 7.5 Upload to the store

Uploading is for Premium accounts: **Settings → Personalization → Skin → Store**, the upload button.
The upload sheet has three slots:

1. **Skin package** — the `.zip`. The app checks it (installs it on the device) and shows its name,
   `id`, `version` and groups; replace or remove it there.
2. **Previews shown in the store: App** and 3. **Reader** — filled from the package's `appPreview` /
   `preview` (§3.1), marked *From the package*; tap to add one, or replace / remove the picked one.
   A slot for a group the skin doesn't dress is greyed out and not sent.

*Submit* sends it; a moderator reviews it before it shows in the store, and **My skins** shows how
the review went. The store refuses, and the sheet says why:

| Message | Fix |
|---|---|
| already uploaded this version | each upload needs a new `version`: raise it in `skin.json` and zip again |
| package is over 2 MB | the store takes packages up to **2 MB**: shrink pictures (WebP), subset fonts |
| a preview is over 512 KB | previews up to **512 KB** each: JPEG / WebP, or a smaller size |
| sign-in has expired | sign in again |
| account isn't Premium on the server | restore the purchase, or sign in with the account that bought Premium |
| the store didn't accept the package | not a valid `.zip`, or `skin.json` missing |

## 8. Troubleshooting

| You see | Meaning / fix |
|---|---|
| `app.X: unknown, skipped` / `path.key: unknown, skipped` | a key the app doesn't know (typo, wrong level). Check §4.6–4.9 |
| `app.components.X: not a component path` / `unknown group` | the path must start with one of the nine groups and look like `group.name[:part]` |
| `path.@x: unknown state` / `a state within a state` | states are `@focused`, `@error`, `@selected`, `@checked`, `@pressed`, `@disabled`, one level only |
| `path.variant: 'v' isn't one of …` | that variant doesn't exist for that path (§4.6); an empty list means the path has none |
| `path.key: 'v' isn't one of …` | a value outside its list (`shape`, `border.style`, `container`, `global.*`, `text.case`) |
| `path.border: not a width, "none" or an object`, `radius: …`, `padding: …`, `not a length`, `not a text value` | wrong type: numbers for lengths, strings for colours |
| `path.layers: N layer(s) unreadable, skipped` | a layer without `type`, of an unknown type, missing `src` / `set` / `value`, or with a wrong field type |
| `path.layers: past 64 drawn, N layer(s) skipped` (256 on `page`) | too many layers in one style; a `group` counts children × `repeat` |
| `app.fonts.F.W: … isn't a .ttf / .otf in the package` / `not a weight 100..900` | font path or weight key wrong |
| `minApp: a skin for the app alone needs 3` | set `"minApp": 3` |
| Import fails: `not a zip` / `no skin.json` / `unreadable skin.json: …` / `bad id` / `needs a newer app` / `package too big` | zip layout (§3), JSON syntax (validate), `id` pattern, `minApp` ≤ 3, size |
| A picture doesn't show | wrong path or name case, `..`/absolute path, file not in the zip, `when` never true, `opacity` 0, `rect` with zero size. No warning is given |
| My change doesn't show | pictures: rename the file or re-import via the store; icons / fonts: bump `version`; check the skin is worn (Settings → Personalization → Skin) and that you edited the right base (§4.4) |
| A component ignores its style | it's drawn by the engine on that base (§4.4, §4.11), or the path needs naming explicitly (`control.iconButton.plain`, `control.iconWell`), or the style lacks `fill`/`border`/`shadow` so the base box stays |
| Gradient shows as a flat colour | that component paints a plain colour (§4.7), or e-ink |
| Text colour not what I set on e-ink | the 7:1 rule (§4.11) |
| Secondary text turned dark / light | `onSurfaceVariant` was below 4.5:1 on `surface` (§4.2) |
| Shadow missing | `opacity` < 1 or a see-through `fill`, or e-ink |
| Fonts show boxes | the font lacks those glyphs — use a font covering your scripts |

## 9. Working with an AI

1. **Brief.** Attach `skin.md`, `skin.schema.json` and one sample `skin.json` close to your idea
   (`shui_mo` for pictures and frames, `pixel` for shapes + icons, `old_scroll` for fonts, `mono`
   for a colours-only skin). Or paste [`skin-prompt.md`](skin-prompt.md) with your idea filled in.
2. **Say what you want**: theme and mood, base (`Flat` is the richest), allowed bases, light and
   dark, one accent colour, which components matter most, pictures or shapes only.
3. **Validate** its `skin.json` (§7.1) and paste the errors back.
4. **Art**: ask it for a list of picture files with exact pixel sizes (§6) and an image prompt for
   each; generate them with an image model; or ask for SVG and render it to PNG. Ask for icons as
   Android vector XML with the exact names (§4.10).
5. **Iterate with screenshots**: import, take screenshots of the screens in §7.4 in light and dark,
   send them with the warnings list, and ask for specific fixes ("chip text unreadable when
   selected", "card frame corners too big").
