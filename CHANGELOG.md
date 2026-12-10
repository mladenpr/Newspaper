# Changelog

All notable changes to Newspaper are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org) as described in
[VERSIONING.md](VERSIONING.md).

## [Unreleased]

Nothing yet.

## [1.4.0] — 2026-12-10

### Added

- Graph view styling. Each kind of node now has its own ink: notes in
  blue-black, the open note and hover highlight in the clay accent, tags in
  sage, attachments in ochre, and unresolved links in a faint sand. Link
  lines are lighter hairlines, so clusters read before connections. The
  graph controls panel is a hairline-framed sidebar box with letterspaced
  section heads.
- A **Graph view** section in Style Settings:
  - **Graph palette** — Editorial (default) / Ink (the quiet monochrome) /
    Claret (red-pencil notes) / Sections (teal notes, plum tags, orange
    attachments) / Custom, with light-and-dark colour pickers for notes, the
    open note, tags, attachments, unresolved links, lines and labels.
  - **Link lines** — Hairline (default) / Faint / Ink / Clay.
  - **Graph backdrop** — Plain paper (default) / Dot grid / Graph paper,
    for the global and the local graph.
- `--newsprint-graph-*` variables for one-line CSS snippets.

### Changed

- The graph view no longer uses Obsidian's default greys: notes are
  blue-black instead of muted ink. Choose the **Ink** palette for a look
  close to the previous one.

## [1.3.0] — 2026-09-21

### Added

- **Claret** heading colour preset — the classic broadsheet headline red
  for H1–H3 and the note title, lifted to a soft rose in dark mode.
- **Highlight colour** preset for `==highlighted==` text: Marker yellow
  (default) / Rose / Sage / Sky, each a translucent wash tuned for light
  and dark mode.

## [1.2.0] — 2026-09-21

### Added

- Heading colours in Style Settings: an Ink / Accent / Muted / Custom
  preset (Accent and Muted colour H1–H3 and the note title), plus per-level
  light-and-dark colour pickers for H1–H6 that apply under Custom.

### Changed

- The H6 kicker now takes its colour from Obsidian's `--h6-color` variable
  (still muted by default) so it can be themed like the other levels.

## [1.1.0] — 2026-09-10

Theme options, with and without the Style Settings plugin.

### Added

- Style Settings support: a **Newspaper** section with text width, focus
  mode, line height, sans-serif interface, justified text with hyphenation,
  drop cap, hide masthead/section rules, paper tone (Ivory / Bright /
  Sepia), ink tone (Charcoal / True black), link underline style, blockquote
  style, table style, and alternate checkbox states.
- Plugin-free per-note widths via the `narrow`, `wide` and `full`
  cssclasses, and `--newsprint-line-width` / `--newsprint-line-height`
  variables for one-line CSS snippets.

## [1.0.1] — 2026-09-01

Compatibility fixes for the community directory's automated review.

### Fixed

- Link underline tinting no longer uses `color-mix()`; the hairline
  underline colour now comes from the accent variables, which render
  identically and work on older engines.
- Raised `minAppVersion` to 1.5.0 so the declared floor matches the
  support level of the `text-decoration-*` properties the underline
  styling relies on.
- Removed placeholder-style wording ("coming soon") from the README's
  installation section, flagged by the automated review.

## [1.0.0] — 2026-09-01

Initial release.

### Added

- Serif reading typography: Charter / Iowan Old Style / Georgia system
  stack, 1.7 leading, ~42 em measure, old-style figures in running text and
  lining tabular figures in tables and code.
- Editorial heading scale with tightened display tracking; note title as a
  masthead with hairline rule; `H2` column-divider rules; `H5` in small
  caps; `H6` as an uppercase kicker.
- Newspaper furniture: pull-quote blockquotes, double-rule `---` dividers,
  financial-page tables, hairline callout boxes with uppercase labels,
  newspaper-style underlined links.
- Warm light palette (ivory paper, warm near-black ink, clay/claret accent)
  and warm charcoal dark palette; muted ink-like section colours for
  callouts in both modes.
- Quiet interface: Georgia serif chrome at small sizes, opaque warm window
  frame (no grey glass with Translucent window), warm caret and selection,
  reduced corner radii, warm scrollbars.
