# css.jao.life

The shared stylesheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

- `kernel.css` — the shared base stylesheet. It holds base tokens, reset and focus rules, single-purpose utility classes, banner styles, state hooks and shared components (`.badge`, `.badge-version`, `.links`, `.privacy-foot`).
- `CNAME` — the custom domain.

## Use

Load the shared stylesheet first, then the site's own `page.css`:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
<link rel="stylesheet" href="./page.css">
```

Allow both in the content security policy: `style-src 'self' https://css.jao.life 'unsafe-inline'`.

## Page styles

Each site keeps its own page styles in a `page.css` file in its own repo, in the same `base` and `utilities` cascade layers as `kernel.css`:

- `jao.life` — `page.css`: `.page-links` tokens and light and dark colours, the `.bio-*` link-in-bio layout, `.lead-card`, `.link-card`, `.search-*`, `.clear-btn`, `.link-favicon` and `.no-results`.
- `calc.jao.life` — `calc/page.css`: `.page-calc`.
- `check.jao.life` — `check/page.css`: `.page-check`.
- `frame.jao.life` — `frame/page.css`: `.page-frame`.
- `midnight.jao.life` — `midnight/page.css`: `.page-midnight`.
- `privacy.jao.life` — `privacy/page.css`: `.page-privacy`.
- `resume.jao.life` — `resume/page.css`: `.page-resume`.
- `video.jao.life` — `video/page.css`: `.page-video`.

`.link-favicon` styles the site favicon tile on the link cards. It scales with the screen and has light and dark colours. The favicon files are in the `media` repo, served at `media.jao.life`.

The tab icon and app icons are in the `media` repo, served at `media.jao.life`, at `css/`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest adds this page to a phone home screen and opens it full screen.
