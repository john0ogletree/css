# css.jao.life

The shared stylesheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

- `kernel.css` — the single global utility-first stylesheet. It holds base tokens, reset and focus rules, banner styles, state hooks, shared components (`.badge`, `.privacy-foot`) and single-purpose utility classes for every page.
- `CNAME` — the custom domain.

## Use

Load the shared stylesheet on every page:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
```

Allow it in the content security policy: `style-src https://css.jao.life 'unsafe-inline'`. Video also loads its own `player.css`, so its policy keeps `'self'` too.

## Page styles

All site styles live in `kernel.css`. Each page keeps small theme token blocks under its page class in the `base` layer, and puts single-purpose utility classes on its elements for layout, text, colours, states and media rules. Duplicate utility classes share one class name and one rule, so the file stays small. The semantic classes (`.page-links`, `.bio-*`, `.lead-card`, `.link-card`, `.search-*`, `.clear-btn`, `.link-favicon`, `.no-results`, `.page-calc`, `.page-check`, `.page-frame`, `.page-midnight`, `.page-privacy`, `.page-resume` and `.page-video`) stay in the markup as hooks for scripts. The Frame page also has scoped `.page-frame` rules in the `utilities` layer for its studio bar, starter cards, preview switch, phone context, My look row and Your shelf.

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
| `max-w-480:` | width is 480 px or less |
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
