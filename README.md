# Modern Bilingual — a Persian/English Typora theme

A modern, GitHub-informed Typora 1.x theme for mixed Persian/English writing.
Every paragraph, heading, list item, table cell and quote picks its own
direction automatically from its first strong character — no RTL document
switch, no per-file tweaking.

![Modern Bilingual light](screenshots/light.png)

![Modern Bilingual Night](screenshots/dark.png)

## Files

| Path | Purpose |
| --- | --- |
| `modern-bilingual.css` | Light theme (self-contained, includes all styles) |
| `modern-bilingual-night.css` | Dark variant; imports the light theme and overrides design tokens only |
| `modern-bilingual/fonts/` | Locally bundled Open Sans (Latin) and Vazir (Persian/Arabic) WOFF2 files |
| `test/sample.md` | Bilingual test document used while building the theme |

## Installation (Typora 1.x)

1. Copy `modern-bilingual.css`, `modern-bilingual-night.css` and the
   `modern-bilingual/` folder into Typora's theme folder:

   - Linux: `~/.config/Typora/themes/`
   - macOS: `~/Library/Application Support/abnerworks.Typora/themes/`
   - Windows: `%APPDATA%\Typora\themes\`

   You can reach this folder from **Typora → Preferences → Appearance → Open
   Theme Folder** (or **File → Preferences → Open Theme Folder**).
2. Restart Typora.
3. Choose **Themes → Modern Bilingual** (light) or **Themes → Modern Bilingual
   Night** (dark) from the menu bar.

Typora 1 CSS themes are plain CSS; this is **not** a Typora 2 `theme.toml` /
`.typora-theme` package.

## How the bidi logic works

- `#write` (the whole document) stays **LTR**. Nothing outside `#write` is
  reversed, so the sidebar, menus, preference panel and controls behave
  normally.
- Paragraphs, headings, list items, blockquotes, table cells and TOC entries
  get `direction: ltr; unicode-bidi: plaintext; text-align: start`. Chromium
  derives each block's base direction from its first strong character:
  Persian blocks align right and read RTL, English blocks align left, and a
  mixed block follows whichever script appears first.
- Inline code, fenced code, source mode, URLs and MathJax output are forced
  LTR and isolated (`direction: ltr; unicode-bidi: isolate`) so tokens and
  punctuation never reorder inside Persian text.
- Tables keep `direction: ltr` on the table so column order is preserved,
  while each cell's text is direction-aware.
- Lists and quotes use inline-flow markers/rules implemented with `::before`
  pseudo-elements plus logical padding/margins. Chromium resolves
  `border-inline-start` and `padding-inline-start` against the computed
  `direction` (which stays LTR for plaintext blocks), so inline-flow markers
  are what actually move the bullet, number or bar to the left of English
  text and the right of Persian text.
- List markers follow native typography — solid disc, hollow ring and square
  for nested bullets, plus normal-weight decimal counters — in neutral ink
  colours instead of the blue accent.
- Ordered lists use `counter(list-item)`, so `start="…"` and nested numbering
  keep working. Task-list checkboxes are placed inline in the item's own
  direction (left for English, right for Persian) with a hanging indent.

## Typography

- **Latin:** Open Sans (regular, italic, bold, bold-italic), bundled locally.
- **Persian/Arabic:** Vazir (regular and bold), bundled locally. The stack is
  `"Open Sans", Vazir, …`: Open Sans has no Arabic glyphs, so Persian runs
  fall back to Vazir per glyph while Latin stays in Open Sans.
- Generous line-height (1.75 for body text), no letter-spacing tricks on
  Persian text.
- No remote fonts, no network requests, no JavaScript, no plugins.

## Visual system

- GitHub-inspired light palette (`#ffffff`, `#f6f8fa`, `#1f2328`, `#0969da`)
  with a darker GitHub-style Night variant.
- CSS custom properties for every colour (`--mb-*`), plus Typora's own chrome
  tokens (`--side-bar-bg-color`, `--active-file-bg-color`, `--select-text-bg-color`,
  `--monospace`, …).
- Neutral ink list markers (disc / ring / square, decimal counters) and
  quote rules, tinted rounded code blocks with syntax colours, soft table
  header/stripes, card-style blockquotes and GitHub-style alerts. No blue
  decorative bars or bullets at line starts; blue is reserved for links.
- Responsive `#write` width and a print/PDF stylesheet (print always uses the
  light palette, hides TOC tooltips and avoids breaking code/quotes/tables).

## Tested

Verified in a clean, isolated Typora 1.14.9 profile (Chromium 148) on Linux
with `test/sample.md`:

- English paragraphs LTR/left, Persian paragraphs RTL/right, mixed paragraphs
  follow their first strong character.
- List markers, quote rules and task checkboxes sit on the correct side for
  both scripts and use neutral ink colours; no horizontal overflow at
  1100 px, 600 px or 420 px widths.
- Inline code, URLs and MathJax (inline and display) stay LTR and readable.
- Platform font inspection confirms English prose renders in Open Sans and
  Persian prose in Vazir; no missing glyphs.
- Both themes appear in the **Themes** menu as **Modern Bilingual** and
  **Modern Bilingual Night** and load after restart.
- Typora Preferences, the file sidebar/outline, source mode and HTML/PDF
  export remain usable.

## Known limitations

- **Typora 1.x only.** Typora 2's `theme.toml` / `.typora-theme` format is
  not supported.
- Typora's HTML/PDF export strips `@font-face` rules when it inlines theme
  CSS. In the editor the bundled fonts are always used; an exported file will
  use Open Sans/Vazir only if they are installed system-wide, and otherwise
  falls back to the next font in the stack.
- Chromium does not expose a plaintext block's derived direction to selectors
  or logical border properties, so direction-aware rules are drawn as
  inline-flow pseudo-elements rather than `border-inline-start` on the
  container.
- Because each block decides its own direction, a multi-paragraph blockquote
  or list can show markers on different sides per paragraph/item; that is
  intentional.

## Font credits

Vazir by Saber Rastikerdar and Open Sans by Steve Matteson; the bundled WOFF2
files were copied unmodified from the existing local Typora theme assets and
remain under their respective upstream licenses.

## License

Theme CSS © Mohammad — MIT License (see `LICENSE`). Bundled fonts retain
their own licenses.
