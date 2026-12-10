# Newspaper

A minimalist newspaper theme for [Obsidian](https://obsidian.md).

Editorial typography in the spirit of the finer papers — warm ivory paper, a
quiet interface, and serifs that are a pleasure to read and to write with.
Think the article pages of the *Financial Times* or Anthropic's essays, not
an industrial dashboard.

![Newspaper in light and dark mode](docs/assets/hero.png)

## Typography first

- Notes are set in a classic text serif — Charter, Iowan Old Style, or
  Georgia, whichever your system has — with generous 1.7 leading and a
  comfortable ~42 em column. No font files are bundled and no network is
  used: the theme works offline, on desktop and mobile, out of the box.
- The interface is set in Georgia — the classic screen serif — at small,
  quiet sizes, so the whole app reads like one printed page.
- Old-style figures in running text; lining tabular figures in tables and
  code, where numbers must line up.
- A restrained heading scale with tightened tracking on the display sizes.
  The note title acts as a masthead with a hairline rule; `H2` section
  heads carry thin column-divider rules; `H5` is set in small caps; and
  `H6` works as a **kicker** — the little uppercase label newspapers place
  above a headline.

![The heading scale and inline styles](docs/assets/typography.png)

## Newspaper furniture

- Blockquotes read as pull quotes: italic serif against a slim clay rule.
- `---` renders as the classic double rule between sections.
- Tables are financial-page tables: horizontal hairlines only, a strong
  opening rule, and letterspaced uppercase column heads.
- Callouts become sidebar boxes — hairline frame, the faintest wash of
  colour, uppercase sans label.
- Links are underlined the way newspapers do it: a hairline underline that
  darkens on hover.

![Quotes, rules, tables, callouts, tasks and tags](docs/assets/furniture.png)

## Warm, not industrial

- Light mode is warm ivory paper with near-black warm ink and a clay/claret
  accent.
- Dark mode is a warm charcoal — newsprint under a reading lamp, never pure
  black.
- Every grey is mixed with a little brown; the palette of section colours
  (used by callouts and highlights) is muted and ink-like in both modes.

![Dark mode](docs/assets/darkmode.png)

## A graph with a point of view

- Each kind of node has its own ink: notes in blue-black, the open note in
  the clay accent, tags in sage, attachments in ochre, and links to notes
  that do not exist yet in a faint sand.
- Links are light hairlines, so the clusters read before the wiring.
- Four palettes plus Custom, three line strengths, and an optional dot-grid
  or graph-paper backdrop — see Settings below.
- A theme can colour nodes only by kind. To colour notes by folder, tag or
  topic, add **Groups** in the graph's own settings; the theme's section
  colours make good group colours (light / dark): teal `#20756c` /
  `#82b3aa`, blue `#3e688c` / `#8faec7`, plum `#6f5589` / `#ac97c4`, rose
  `#9c4f68` / `#c495a7`, orange `#b4642b` / `#ce9a66`, sage `#5d7a48` /
  `#9cb287`.

![Graph palettes in light and dark mode: Editorial, Ink, Claret, Sections](docs/assets/graph.png)

*The images above are previews rendered from the theme's palette and type
styles; exact appearance in Obsidian depends on your platform's fonts and
settings.*

## Installation

### From the community themes

In Obsidian, open **Settings → Appearance → Themes → Manage**, search for
**Newspaper**, and select **Use**. If the theme is not listed yet — the
directory submission may still be under review — install it manually or
via BRAT below.

### Manual

1. In your vault, create the folder `.obsidian/themes/Newspaper/`.
2. Copy `manifest.json` and `theme.css` from this repository into it.
3. In Obsidian, open **Settings → Appearance → Themes** and select
   **Newspaper**.

### Via BRAT

If you use the [BRAT](https://github.com/TfTHacker/obsidian42-brat) plugin,
add `mladenpr/Newspaper` as a beta theme.

## Recommended fonts (optional)

Newspaper looks right out of the box on macOS, Windows, iOS and Android.
If you want to get even closer to the FT / Anthropic article feel, install
one of these free text serifs — the theme picks Charter up automatically,
or set the others under **Settings → Appearance → Font**:

- [Charter](https://practicaltypography.com/charter.html) — bundled with
  macOS/iOS already; a superb, screen-tuned text serif.
- [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) —
  warm, contemporary, excellent at text sizes.
- [Newsreader](https://fonts.google.com/specimen/Newsreader) — designed
  specifically for on-screen news text.

## Tips

- The accent colour follows your own choice in
  **Settings → Appearance → Accent color**; leave it untouched to keep the
  theme's clay/claret default.
- Turn on **Readable line length** for the proper single-column measure.
- Write `###### like this` above a heading for a newspaper-style kicker.
- The interface defaults to **Georgia**; your own choice under
  **Settings → Appearance → Font** always wins, so set a sans there if
  you prefer quieter chrome (or flip **Sans-serif interface** in Style
  Settings). Note text is controlled separately under **Text font**.
- The theme keeps the window frame **opaque paper** even when
  **Settings → Appearance → Translucent window** is on — no grey glass.
  If you still see system material anywhere (macOS Liquid Glass), turn
  that setting off.

## Settings

Newspaper works out of the box with no plugins. Install the free
[Style Settings](https://github.com/mgmeyers/obsidian-style-settings)
community plugin and a **Newspaper** section appears under
**Settings → Style Settings** with:

- **Layout** — text width slider; focus mode (hides the ribbon and status
  bar and fades the tab bar until hovered; also a command).
- **Typography** — line height; sans-serif interface; justified text with
  hyphenation; a drop cap on the lead paragraph; hide the masthead and
  section rules.
- **Headings** — colour preset: Ink / Accent / Muted / Claret (H1–H3 and
  the note title) / Custom, with per-level light-and-dark colour pickers
  for all six levels when Custom is selected.
- **Paper & ink** — light paper tone (Ivory / Bright / Sepia) and dark ink
  tone (Charcoal / True black for OLED screens).
- **Elements** — link underlines (hairline / on hover / none); blockquote
  style (left rule / centered pull quote); table style (hairlines / zebra
  rows); highlight colour (marker yellow / rose / sage / sky); alternate
  checkboxes (`[-]` cancelled, `[>]` forwarded,
  `[<]` scheduled, `[?]` question, `[!]` important, `[i]` info, `[*]` star).
- **Graph view** — palette (Editorial / Ink / Claret / Sections / Custom,
  with light-and-dark pickers for notes, open note, tags, attachments,
  unresolved links, lines and labels); link line strength (hairline / faint
  / ink / clay); backdrop (plain paper / dot grid / graph paper).

### Without Style Settings

- **Per-note width**: add `narrow`, `wide` or `full` to a note's
  `cssclasses` property — no plugin needed.
- **Global width or line height**: a one-line CSS snippet
  (**Settings → Appearance → CSS snippets**):

  ```css
  body { --newsprint-line-width: 55em; --newsprint-line-height: 1.6; }
  ```

- **Graph colours**: the same way, override any `--newsprint-graph-*`
  variable (`-node`, `-focus`, `-tag`, `-attachment`, `-unresolved`,
  `-line`, `-text`, `-highlight`):

  ```css
  .theme-light { --newsprint-graph-node: #2f4a3a; }
  .theme-dark  { --newsprint-graph-node: #a9c2b0; }
  ```

- The remaining options are switched by a class on `body`, which only the
  plugin can add; their rules live under "16 · SETTINGS" in `theme.css` if
  you want to copy one into a snippet permanently.

## Versioning and releases

Newspaper uses Semantic Versioning; the rules for what counts as a patch,
minor, or major change — and the release procedure — are documented in
[VERSIONING.md](VERSIONING.md). Every notable change is recorded in the
[CHANGELOG](CHANGELOG.md). Releases are published automatically by a
[GitHub Actions workflow](.github/workflows/release.yml) when a version tag
is pushed.

## License

[MIT](LICENSE)
