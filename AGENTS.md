# Typewriter

Typewriter is a Valley theme: a typed manuscript on warm paper. Light is cream bond paper with near-black ink; Dark is a warm ribbon-black with cream ink. The research behind it lives in the development realm at `research/typewriter/`.

## Decisions

- Typography (18 Dec): notes, headings, code and panel titles use Courier Prime (a heavier, more legible Courier); the interface uses IBM Plex Sans 400/500. Thin system Courier is never the default. A user's own font choice still applies. Note text is set at 87.5% of the user's text size (14px at the default 16px), the same as every Valley theme; code and headings scale from it. Never above that (18 Dec: +4px read as far too big, and 94% still read oversized).
- Paper on paper (18 Dec): panes, sidebars, tab strip and status bar are separated by tone only (pane, chrome, well, raised), never by rules or outlines. Only controls (inputs, buttons, checkboxes, switches) carry a border. Menus and popovers float on a soft two-layer shadow with a hairline.
- No accent edge bars, stripes, offset shadows, ruled lines or paper textures (18 Dec). The active tab, Icon Rail item, file and selected Settings row are an ink tint, never a frame; the active tab's corner pseudo-elements are hidden.
- Radius: 2px on controls, 3px on menus, 0 on tabs and content blocks.
- Colour (18 Dec): ribbon red (`#a82a1f` Light, `#ee8b7c` Dark) is rare: checked tasks, switches on, highlights. Carbon blue (`#2f4c86` Light, `#a3b7e6` Dark) carries external links, tags and selection. Internal links are ink with an underline. Primary buttons are ink on paper.
- Manuscript conventions: the horizontal rule is a centred `*  *  *`; quotes are indented without a bar; h3 is underlined; h5/h6 are small capitals by letter-spacing; tags are plain coloured text, no pill; tables have a header rule and row rules, no vertical lines or outer frame.
- Tooltips follow the theme in both modes (ink chip in Light, cream chip in Dark).
- Every Light and Dark text pair stays at least 4.5:1 on every surface and every control border at least 3:1; recheck both modes after any colour change.
- The theme ships its own icon for every system icon id (18 Dec), registered in `config.json`; `-active` variants only for bookmarks, home, data-hub and panels-menu. Icon language: 24px grid, 1.6 stroke, square caps, miter joins, round keycaps, platen knobs, type bars, paper sheets, asterisks and a desk bell as motifs. Plugin rail icons belong to their plugins.
- Everything bundled is redistributable: theme code and artwork are MIT; fonts are Courier Prime and IBM Plex Sans under the SIL Open Font License 1.1 with their licence texts in `assets/fonts/`.
- Public files name no other application, theme, typewriter brand or author: describe the look, never its origin.
- Nothing copyrighted enters the repository: CSS is written from scratch in Valley tokens, artwork is original, and gallery screenshots show only synthetic content (hide plugin footer surfaces that show real media titles).
