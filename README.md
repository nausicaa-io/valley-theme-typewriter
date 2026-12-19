<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Typewriter</h1>

<p align="center">
  Write on warm paper in a typed face: Courier Prime for your notes, a quiet sans for the interface, ribbon red used sparingly and carbon-blue links.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-typewriter%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-typewriter?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A short-story draft in a typed face on warm paper, with a checklist, a word-count table and a quote, beside the file tree.">
</picture>

## A typed page

Notes, headings and code are set in Courier Prime in a typed line of about 65 characters. Third-level headings are underlined, quotes are indented without a bar, a horizontal rule becomes a centred `*  *  *`, and tables keep only a header rule and row rules. Internal links are ink with an underline; external links and tags are plain carbon-blue text.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same draft open for editing, showing its checklist, table and a short code block.">
</picture>

While you edit, the caret is ribbon red and code sits on a slightly deeper paper tone, with keywords in red, strings in blue and numbers in amber. Checked tasks and highlights take the red; everything else stays ink on paper.

## Plugins on the same paper

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week calendar with the studio's meetings and events on warm paper.">
</picture>

Calendar and every other plugin page take the paper tones, the ink and the IBM Plex Sans interface. Panes, sidebars, the tab strip and the status bar are separated by tone only, never by lines, and the active tab or row is an ink tint rather than a frame.

## Bond paper or ribbon black

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/settings.png">
  <img src="gallery/light/settings.png" alt="The Themes page in Settings with this theme selected and its own icons in the side navigation.">
</picture>

Light is cream bond paper with near-black ink; Dark is a warm ribbon black with cream ink. The theme follows Valley's Light and Dark appearance, which you switch in the status bar, and brings its own drawing for every system icon, as in the Settings navigation.

## What the theme includes

- **Icons.** Every system icon redrawn for the theme: 335 icons in `assets/icons/`, drawn with keycaps, platen knobs, type bars, paper sheets, asterisks and a desk bell.
- **Details.** Corners of 2px on controls and 3px on menus, square tabs and content blocks. Only controls carry a border; menus and popovers float on a soft shadow. Checkboxes fill ribbon red when checked, fifth- and sixth-level headings are set in spaced capitals, and tooltips follow the theme in both modes.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Paper | `#fbf8f1` | `#1d1c1a` | Note page |
| Chrome | `#f1ede3` | `#171614` | Icon Rail, sidebars, tab strip, status bar |
| Well | `#ece7db` | `#262522` | Code, inline code, callouts, embeds |
| Raised | `#fffdf9` | `#2b2a27` | Menus, modals, inputs |
| Ink | `#23211d` | `#e4ded0` | Body text |
| Title ink | `#151412` | `#f2ede2` | Headings, bold, internal links, primary buttons |
| Secondary | `#5b574d` | `#b4ad9c` | Sidebar text, metadata, code comments |
| Tertiary | `#676255` | `#9d9686` | Placeholders, counts |
| Ribbon red | `#a82a1f` | `#ee8b7c` | Accent: caret, checked tasks, switches, highlights |
| Carbon blue | `#2f4c86` | `#a3b7e6` | External links, tags, selection, info |
| Amber | `#7a5a12` | `#d9b36c` | Warnings, numbers in code |
| Green | `#3e6b3a` | `#9cc79a` | Success, tips |
| Control border | `#8a8474` | `#7d776b` | Inputs, checkboxes, switch tracks |

## Fonts

- **Courier Prime** (notes, headings, code and panel titles; regular, italic, bold and bold italic) — SIL Open Font License 1.1, text in `assets/fonts/courier-prime-ofl.txt`.
- **IBM Plex Sans** (interface; regular and medium) — SIL Open Font License 1.1, text in `assets/fonts/ibm-plex-sans-ofl.txt`.

A font you choose yourself in Valley still applies.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on the note page | 15.15:1 | 12.69:1 |
| Secondary text on the note page | 6.79:1 | 7.62:1 |
| Links and tags (carbon blue) on the note page | 7.92:1 | 8.49:1 |
| Control borders on the note page | 3.51:1 | 3.82:1 |

Body text meets 4.5:1 in both modes.

---

## About this repository

- `manifest.json` defines the theme identity: id `typewriter`, name, version, description and author.
- `config.json` declares the bundled fonts (six WOFF2 files in `assets/fonts/`) and registers the icon set: 331 system icon ids, drawn as 335 SVG files in `assets/icons/` because bookmarks, home, data-hub and panels-menu also have an active variant.
- `theme.css` holds the whole look as Valley design tokens scoped to `[data-design-theme='typewriter']`, with one block for Light and one for Dark.
- `icon.svg` is the theme's icon in Valley; `gallery/icon.svg` is the header tile of this page.
- `SHOWCASE.md` and `gallery/` are the Community and website previews; `tests/showcase/shots.json` lists the four gallery shots.
- `community.json` carries the Community listing metadata.

## Installation

Download [this repository](https://github.com/nausicaa-io/valley-theme-typewriter) (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
