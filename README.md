# css.jao.life

The shared stylesheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

- `kernel.css` — the single global utility-first stylesheet. It holds base tokens, reset and focus rules, banner styles (including `.jao-banner-count` for the December countdown line), state hooks, shared components (`.badge`, `.privacy-foot`, `.site-foot`, `.site-wip` (the work in progress notice used on jao.life, reviews, updates, privacy and search), `.theme-switch`, `.site-btn`, `.filter-chip`, `.contact-bar`, `.error-page`, `.updates-page`, `.search-page`) and single-purpose utility classes for every page. The `.page-review` rules style the review site at review.jao.life. The `.search-page` rules style the search site at search.jao.life, including the work in progress notice (`.search-wip`), the search box, the result cards (`.search-result-card`) in a four-column results grid (`.search-results`), the pager (`.search-pager`, `.search-pager-btn`, `.search-pager-info`), the poster images (`.search-result-poster`), the MCU saga and phase group headings in the search results (`.search-mcu`, `.search-saga`, `.search-saga-title`, `.search-phase`, `.search-phase-title`, `.search-group-results`) and the film page at `search.jao.life/film.html` (`.film-back`, `.film-order`, `.film-meta`, `.film-desc`, `.film-facts`, `.film-body`, `.film-error` and the Cast and other work list `.film-cast`, `.film-cast-list`, `.film-cast-item`, `.film-cast-name`, `.film-cast-role`, `.film-cast-other`, also used by the other work page at `search.jao.life/work.html`), and the cast member page at `search.jao.life/person.html` (`.person-body`, `.person-section`, `.person-list`, `.person-item`, `.person-item-year`, `.person-work`).
- `404.html` — the shared not-found page for the jao.life sites.
- `CNAME` — the custom domain.

## Use

Load the shared stylesheet on every page:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
```

Allow it in the content security policy: `style-src https://css.jao.life 'unsafe-inline'`. Video also loads its own `player.css`, so its policy keeps `'self'` too.

Load the shared helpers on every page with `<script src="https://js.jao.life/site.js?v=1"></script>` in the head, after the stylesheet, and allow `https://js.jao.life` in `script-src`. The helpers live in the `js` repo at js.jao.life. The script adds the Auto, Light and Dark buttons to the page footer and handles `[data-copy]`, `[data-share]` and `[data-print]` buttons. With no script the pages still work and follow the device theme.

## Page styles

All site styles live in `kernel.css`. Each page keeps small theme token blocks under its page class in the `base` layer, plus the same tokens under `:root[data-theme="light"]` and `:root[data-theme="dark"]` so the footer theme switch can override the device setting, and and puts single-purpose utility classes on its elements for layout, text, colours, states and media rules. Duplicate utility classes share one class name and one rule, so the file stays small. The semantic classes (`.page-links`, `.bio-*`, `.lead-card`, `.link-card`, `.search-*`, `.clear-btn`, `.link-favicon`, `.no-results`, `.page-calc`, `.page-check`, `.page-storyline`, `.page-midnight`, `.page-privacy`, `.page-resume`, `.page-review` and `.page-video`) stay in the markup as hooks for scripts. The Storyline page also has scoped `.page-storyline` rules in the `utilities` layer for its look: one paper-and-ink palette on the masthead, studio bar, preview panel, editor and shelf cards, with a light canvas-theme tint on the page backdrop; a soft rounded stage with a small `4:5` badge, rule-of-thirds grid, zoom, and a drag handle on the safe-zone edge; a starter overlay inside the stage; editor tabs on phones; a shelf thumbnail strip; and a small round tip button; serif headings, field labels and textarea; round platform buttons; pill segmented controls, ghost buttons and download buttons; a lime primary download button; and the shelf. The Storyline Feed preview crops the stage to 4:5 and hides the guide and phone context. The layout is compact, with small panels, short gaps and tight spacing. On wide screens the preview panel is only as wide as the stage and its padding, so it does not leave empty dark space around the stage. Its light and dark token blocks add a serif display font (`--jao-font-display`), ink panel colours (`--hero*`), the lime accent, pill states and paper card colours. The Reviews page has scoped `.page-review` rules in the same layer for its header, search with the `/` key chip, category, sort and rating chips, review cards with cover art and a Share button, month headings, empty state, reading progress bar, text size buttons, spoiler fold, score-by-part table, copy and share image actions, previous and next links, related reviews, the title row with the Listen and Share buttons, the listening outline, the Best of page, and print styles.

`.link-favicon` styles the site favicon tile on the link cards. It scales with the screen and has light and dark colours. The favicon files are in the `media` repo, served at `media.jao.life`.

The tab icon and app icons are in the `media` repo, served at `media.jao.life`, at `css/`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest adds this page to a phone home screen and opens it full screen.

## Responsive classes

Screen, print, motion and colour-scheme rules use colon variants. Keep the base utility class after the colon, such as `max-w-240:hidden`, `print:inline`, `compact:p-35rem` or `motion-reduce:transition-none-2`. In CSS selectors, escape the colon (`.max-w-240\:hidden`). The media condition stays the same as before.

`@media` rules keep the normal browser syntax, such as `@media (max-height: 480px)`. Only the class names use colon variants. The browser reads the colon in `(max-height: 480px)` as the separator between the feature and its value, so that part cannot change.

| Variant | Applies when |
| --- | --- |
| `max-w-240:` | width is 240 px or less |
| `max-w-239:` | width is 239 px or less |
| `max-w-300:` | width is 300 px or less |
| `max-h-480:` | height is 480 px or less |
| `max-h-360:` | height is 360 px or less |
| `min-w-600:` | width is 600 px or more |
| `min-w-600-max-w-899:` | width is 600 to 899 px |
| `min-w-900:` | width is 900 px or more |
| `min-w-1600:` | width is 1600 px or more |
| `compact:` | height is 420 px or less, or width is 260 px or less |
| `print:` | printed page |
| `light:` | device uses the light colour scheme |
| `motion-reduce:` | visitor asks for less motion |
| `motion-ok:` | visitor allows motion |
| `can-hover:` | device supports hover |
