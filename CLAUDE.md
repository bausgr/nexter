# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Nexter is a static, single-page real-estate landing page (`index.html`) styled with Sass and laid out with CSS Grid. It is a CSS Grid tutorial project and stays plain HTML + CSS: no JavaScript, framework, backend, test suite or linter.

This project overrides the global stack defaults: it is plain HTML + Sass (no TypeScript, Vue, Tailwind, Zod, Prisma or Vitest). Verify consists only of `npm run build:css` succeeding and a visual check of the page in the browser at the breakpoints below.

## Commands

```powershell
npm install
npm start            # live-server + Sass watch in parallel (sass/main.scss -> css/style.css, with source map)
npm run build:css    # production CSS: compile -> autoprefix -> compress
```

Open the page through a server (`npm start`, or the `nexter` config in `.claude/launch.json` for the browser pane), not as a `file://`/snapshot preview: the in-page `#` links and the menu need real URL fragments.

`build:css` is a three-step pipeline, each step runnable on its own:

1. `compile:sass`  — `sass/main.scss` -> `css/style.comp.css`
2. `prefix:css`    — autoprefixer -> `css/style.prefix.css`
3. `compress:css`  — compressed -> `css/style.css`

`index.html` only loads `css/style.css`. Both `npm start` and `build:css` write that same file: the watcher writes it expanded, the build writes it minified. Run `build:css` last before shipping. `style.comp.css` and `style.prefix.css` are intermediates.

## Architecture

- **Edit Sass, never the files in `css/`**: they are generated.
- `sass/main.scss` `@import`s the partials in order: `_base` (variables, reset, page grid), `_typography`, then one partial per page section (`sidebar`, `menu`, `header`, `realtors`, `features`, `story`, `card` for the home listings, `gallery`, `contact`, `footer`).
- `_base.scss` holds all design tokens (colors, fonts) and the breakpoint variables `$bp-largest` (75em), `$bp-large` (62.5em), `$bp-medium` (50em), `$bp-small` (37.5em). Media queries are desktop-first `max-width` queries nested inside each rule, using these variables.
- **Layout is one CSS Grid on `<body class="container">`** defined in `_base.scss`. Columns use named lines: `sidebar-start/end`, `full-start/end`, `center-start/end`, and eight repeated `col-start/col-end` tracks. Sections place themselves with these names (for example `grid-column: center-start / center-end`). The row template also lists explicit rows per section (header 80vh, gallery 40vw, ...), so adding, removing or reordering a top-level section in `index.html` means updating `grid-template-rows` in every breakpoint of `.container`.
- At `$bp-large` the sidebar column disappears and becomes a 6rem top row; at `$bp-medium` the rows collapse further. Check all four breakpoints after a layout change.
- **Menu is pure CSS via `:target`** (no JS by design). The burger links to `#menu`; `.menu:target` slides the panel in and `.container:has(#menu:target)` swaps the open/close links and turns the burger into an X. Close links (X and backdrop) point to `#close`, which must stay an id no element uses so the page does not jump. Menu links are in-page anchors (`#realtors`, `#features`, `#story`, `#homes`, `#gallery`, `#contact`), and following one closes the menu. Z-index values for sidebar/menu/backdrop live at the top of `_sidebar.scss` and must stay above the story image (`z-index: 20`). Known limits: no Escape key, and open/close adds browser history entries.
- The burger stays in view: `.sidebar__toggle` is sticky in the desktop sidebar column and `position: fixed` as a top bar below `$bp-large` (row 1 keeps its 6rem as a placeholder; `[id]` gets `scroll-margin-top: 6rem` there).
- `html { font-size: 62.5% }` makes `1rem = 10px` (50% below `$bp-largest`); size everything in `rem`.
- Class names follow BEM (`block__element--modifier`, e.g. `heading-4--light`, `realtors__img`).
- Icons come from `img/sprite.svg` via `<svg><use xlink:href="img/sprite.svg#icon-..."></use></svg>`.
- Fonts (Josefin Sans, Nunito) load from Google Fonts in `index.html`.
- `img/text.txt` holds the placeholder copy used in the page sections.
