# Nexter

**Your home, your freedom.** Nexter is a single-page landing page for a fictional real-estate agency. It is a practice project for **CSS Grid**: the whole layout is built with Grid, with no CSS framework and no JavaScript.

## What it shows

- **One page-level grid.** `<body>` is a single grid with named lines (`sidebar`, `full`, `center`, eight `col` tracks). Every section places itself with those names.
- **Nested grids.** The header, realtors list, features, story, property cards and gallery each use their own grid.
- **Responsive layouts.** `auto-fit` + `minmax()` for features, property cards and contact cards. The layout changes at four breakpoints, desktop-first.
- **Overlapping items.** The story images and the property cards stack elements in the same grid cells, ordered with `z-index`.
- **Image gallery.** A 14-image mosaic on an 8×7 grid, using `object-fit: cover`.
- **Pure-CSS menu.** The burger in the sidebar opens a slide-out menu with `:target` and `:has()`, and turns into an X. The burger stays in view while the page scrolls.
- **In-page navigation.** The menu and the call-to-action buttons scroll smoothly to their sections. Smooth scrolling is turned off for users who choose reduced motion.

## Technologies

| Tool | Used for |
|---|---|
| HTML5 | Page markup |
| CSS Grid | All page and component layout |
| [Sass](https://sass-lang.com/) (Dart Sass, SCSS syntax) | Variables, nesting, partials, `@extend` |
| [PostCSS](https://postcss.org/) + [Autoprefixer](https://github.com/postcss/autoprefixer) | Vendor prefixes for the production CSS |
| [live-server](https://github.com/tapio/live-server) | Local dev server with auto-reload |
| [npm-run-all](https://github.com/mysticatea/npm-run-all) | Runs the dev server and the Sass watcher together, and chains the build steps |
| Google Fonts | Josefin Sans and Nunito |
| SVG sprite | Icons |

Class names follow the BEM convention (`block__element--modifier`).

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

```bash
npm install
npm start
```

`npm start` serves the page with live-server and recompiles `sass/` into `css/style.css` whenever you save. Open the page through the server, not by double-clicking `index.html`, because the menu and the in-page links rely on URL fragments.

### Production CSS

```bash
npm run build:css
```

This compiles the Sass, adds vendor prefixes and minifies the result into `css/style.css`, which is the only stylesheet the page loads.

## Project structure

```
index.html        The page
sass/             SCSS source: main.scss imports one partial per section
css/style.css     Compiled stylesheet (generated, do not edit)
img/              Photos, logos and the SVG icon sprite
```

## Credits

Based on the Nexter project from Jonas Schmedtmann's *Advanced CSS and Sass* course. Built and extended by Chris Vasdaris: the slide-out menu, the realtor contact section and the in-page navigation were added here.

© 2026 Chris Vasdaris
