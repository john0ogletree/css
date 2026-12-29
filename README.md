# css.jao.life

The shared style sheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

## In plain words

A style sheet is a file that tells web pages how to look: colours, text sizes, spacing, and layout.
This one shared file keeps all the jao.life sites looking like part of the same family.

## Words used here

- **CSS:** the style language of web pages. A style sheet is written in CSS.
- **Utility class:** a label in the page's text that tells the browser one small style to use. For example, `.mt-6px` adds a small top margin.
- **Utility class:** a style with one small job, such as setting a colour or a space.
- **Theme:** a set of colours and text styles for light or dark mode.
- **Font:** a set of letter shapes.
- **Media query:** a style rule for a certain screen size or device setting.
- **Script / helper script:** a set of instructions for the browser. The shared helper script adds the theme switch and handles buttons.
- **Content security policy:** a safety rule that limits which other sites a page may load files from.
- **Web manifest:** a small setup file. It gives a page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen.

## What is here

- `kernel.css` — the one shared style sheet. It holds the base settings, rules for when a keyboard or pointer selects a control (focus rules), colour and font settings for each site, and single-purpose utility classes only. It has no component or page classes.
- `404.html` — the shared not-found page for the jao.life sites.
- `CNAME` — the custom domain name.

Every component (badges, footer, privacy footer, work-in-progress notice, theme switch, buttons, filter buttons, contact bar, error page, updates page, search page, and each site's parts) is built from utility classes in the page markup. The page's colour and font settings are selected by a `data-page` attribute on the body, such as `data-page="links review"`; the settings use `[data-page~="..."]` selectors, not classes.

## How to use it

Load the shared style sheet on the pages that use it:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
```

Allow it in the page's content security policy:

`style-src https://css.jao.life 'unsafe-inline'`

The content security policy is a safety rule that says which sites a page may load files from.
Video also loads its own `player.css`, so its rule keeps `'self'` too.

Load the shared helpers on those pages with this tag in the head, after the style sheet:

```html
<script src="https://js.jao.life/site.js?v=2"></script>
```

Allow `https://js.jao.life` in `script-src`. The helpers live in the `js` repo at `js.jao.life`.
The script adds the **Auto**, **Light**, and **Dark** buttons to the page footer and handles `[data-copy]`, `[data-share]`, and `[data-print]` buttons.
With no script, the pages still work and follow the device theme.

## How pages use the style sheet

Most page styles live in `kernel.css`.
Some pages keep extra styles: the map uses `map.css`, the video player uses `player.css`, the media and tip pages have a style block inside the page, and the tip widget keeps its styles inside its shadow root.
Each page that uses `kernel.css` has colour and font settings under its `[data-page~="..."]` attribute selector, plus the same settings for the light and dark themes. That lets the footer theme switch override the device setting.
The page then puts small utility class names on its elements for layout, text, colours, states, and screen rules. Each utility class does one job. When two pages need the same rule, they share one utility class, so the file stays small. Pages use `data-*` attributes, not class names, for script hooks.

The Storyline page uses utilities for its paper-and-ink look: masthead, studio bar, preview panel, editor, shelf cards, rounded stage, 4:5 label, grid, zoom, drag bar, starter overlay, phone tabs, thumbnail strip, round tip button, serif text, and lime download button.
The Storyline Feed preview crops the stage to 4:5 and hides the guide and phone context.
On wide screens, the preview panel is only as wide as the stage and its padding, so it does not leave empty dark space around the stage.

The Reviews page uses utilities for its header, search box with the `/` key hint, category, sort, and rating buttons, review cards with cover art and a Share button, empty state, reading progress bar, text size buttons, spoiler fold, score-by-part table, copy and share image actions, previous and next links, related reviews, the title row with Listen and Share buttons, the Best of page, and print styles.

The small site icon tile on the link cards uses utilities; it grows and shrinks with the screen and has light and dark colours. The icon files are in the `media` repo at `media.jao.life`.

The tab icon and home-screen icons for css.jao.life are in the `media` repo at `media.jao.life/css/`.
The tab icon follows the light or dark setting of the device. The home-screen icons stay black on white.
The web manifest adds this page to a phone home screen and opens it full screen.

## Screen rule class names

Rules for screen size, printing, animation, and the light or dark setting use a prefix with a colon.
Put the prefix before the property name, such as `max-w-240:hidden`, `print:inline`, `compact:p-35rem`, or `motion-reduce:transition-none-2`.
In a style sheet, write a backslash before the colon: `.max-w-240\:hidden`.

`@media` is the browser's way to write a rule for a screen size. Those rules keep the normal browser syntax, such as `@media (max-height: 480px)`.
Only the class names use colon prefixes. The browser reads the colon in `(max-height: 480px)` as the separator between the feature and its value, so that part cannot change.

| Prefix | When it applies |
| --- | --- |
| `max-w-240:` | Width is 240 px or less |
| `max-w-239:` | Width is 239 px or less |
| `max-w-300:` | Width is 300 px or less |
| `max-h-480:` | Height is 480 px or less |
| `max-h-360:` | Height is 360 px or less |
| `min-w-600:` | Width is 600 px or more |
| `min-w-600-max-w-899:` | Width is 600 to 899 px |
| `min-w-900:` | Width is 900 px or more |
| `min-w-1600:` | Width is 1600 px or more |
| `compact:` | Height is 420 px or less, or width is 260 px or less |
| `print:` | Printed page |
| `light:` | Device uses the light colour scheme |
| `motion-reduce:` | Visitor asks for less motion |
| `motion-ok:` | Visitor allows motion |
| `can-hover:` | Device supports hover |
