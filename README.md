# css.jao.life

The shared stylesheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

- `kernel.css` — the shared stylesheet. It holds base tokens, single-purpose utility classes and the page styles.
- `CNAME` — the custom domain.

## Use

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
```

`.page-links` and the `.bio-*` classes style the jao.life link-in-bio page: a centered profile header with a round avatar, a featured Resume button, a search box and stacked link buttons. They use light and dark colours.

`.link-favicon` styles the site favicon tile on the link cards and the Resume lead card. It scales with the screen and has light and dark colours. The favicon files are in the `media` repo, served at `media.jao.life`.

`.page-frame` styles the Frame text update tool at frame.jao.life: a 9:16 preview with the 4:5 safe zone guide, plus the editor, the platform icon buttons, the options and the share and download buttons. It uses the same light and dark colours as jao.life. The page also keeps clear end space for the tip card and banner in the fixed dock, and the banner link and close button stay white there.

`.page-video` styles the Video page at video.jao.life: the demo player shell, the usage code block, the feature list, the keyboard list and the footer. It uses light and dark colours. The player utility itself has its own `player.css` under `.vp`.

The tab icon and app icons are in the `media` repo, served at `media.jao.life`, at `css/`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest adds this page to a phone home screen and opens it full screen.
