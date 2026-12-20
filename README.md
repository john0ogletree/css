# css.jao.life

The shared stylesheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

- `kernel.css` — the single global utility-first stylesheet. It holds base tokens, reset and focus rules, banner styles, state hooks, shared components (`.badge`, `.badge-version`, `.privacy-foot`) and single-purpose utility classes for every page.
- `CNAME` — the custom domain.

## Use

Load the shared stylesheet on every page:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
```

Allow it in the content security policy: `style-src https://css.jao.life 'unsafe-inline'`. Video also loads its own `player.css`, so its policy keeps `'self'` too.

## Page styles

All site styles live in `kernel.css`. Each page keeps small theme token blocks under its page class in the `base` layer, and puts single-purpose utility classes on its elements for layout, text, colours, states and media rules. Duplicate utility classes share one class name and one rule, so the file stays small. The semantic classes (`.page-links`, `.bio-*`, `.lead-card`, `.link-card`, `.search-*`, `.clear-btn`, `.link-favicon`, `.no-results`, `.page-calc`, `.page-check`, `.page-frame`, `.page-midnight`, `.page-privacy`, `.page-resume` and `.page-video`) stay in the markup as hooks for scripts.

`.link-favicon` styles the site favicon tile on the link cards. It scales with the screen and has light and dark colours. The favicon files are in the `media` repo, served at `media.jao.life`.

The tab icon and app icons are in the `media` repo, served at `media.jao.life`, at `css/`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest adds this page to a phone home screen and opens it full screen.
