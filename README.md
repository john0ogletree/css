# css.jao.life

The shared style sheet for the jao.life sites, served at [css.jao.life](https://css.jao.life).

## In plain words

A style sheet is a file that tells web pages how to look: colours, text sizes, spacing, and layout.
This one shared file keeps all the jao.life sites looking like part of the same family.

## Words used here

- **CSS:** the style language of web pages. A style sheet is written in CSS.
- **Class name:** a label in the page's text that tells the browser which style to use. For example, `.page-review` is a class name.
- **Utility class:** a style with one small job, such as setting a colour or a space.
- **Theme:** a set of colours and text styles for light or dark mode.
- **Font:** a set of letter shapes.
- **Media query:** a style rule for a certain screen size or device setting.
- **Script / helper script:** a set of instructions for the browser. The shared helper script adds the theme switch and handles buttons.
- **Content security policy:** a safety rule that limits which other sites a page may load files from.
- **Web manifest:** a small setup file. It gives a page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen.

## What is here

- `kernel.css` — the shared style sheet for the family. It holds the base settings, rules for when a keyboard or pointer selects a control (focus rules), banner styles, shared parts, and the small single-purpose classes that more than one site uses.
- `links.css` — the jao.life links page styles.
- `calc.css` — the calculator page styles.
- `check.css` — the check page styles.
- `privacy.css` — the privacy policy page styles.
- `resume.css` — the resume page styles.
- `review.css` — the review page styles.
- `search.css` — the search page styles.
- `storyline.css` — the Storyline page styles.
- `updates.css` — the updates page styles.
- `video.css` — the video page styles.
- `midnight.css` — the Midnight page styles.
- `map.css` — the map page styles.
- `leaflet.css` — the Leaflet 1.9.4 map styles, copied unchanged.
- `player.css` — the video player styles.
- `media.css` — the pictures page styles.
- `tip.css` — the tip page styles.
- `404.html` — the shared not-found page for the jao.life sites.
- `CNAME` — the custom domain name.

The shared parts include badges (small labels), the footer, the privacy footer, the work-in-progress notice, the theme switch, buttons, filter buttons, the contact bar, and the error page.
Each site loads `kernel.css` and then its own page file. The shared file holds what more than one site uses. A page file holds that site's colour and font settings, layout rules, and classes used only on that page. The 404 page loads only `kernel.css`.

## How to use it

Load the shared style sheet and the page style sheet on each page:

```html
<link rel="stylesheet" href="https://css.jao.life/kernel.css">
<link rel="stylesheet" href="https://css.jao.life/video.css">
```

Use the page file for the site: `links.css`, `calc.css`, `check.css`, `privacy.css`, `resume.css`, `review.css`, `search.css`, `storyline.css`, `updates.css`, `video.css`, `midnight.css`, `media.css`, or `tip.css`.
The map page loads `leaflet.css` and `map.css` instead. The 404 page loads only `kernel.css`.

Allow it in the page's content security policy:

`style-src https://css.jao.life 'unsafe-inline'`

The content security policy is a safety rule that says which sites a page may load files from.
Every site loads all of its style sheets from `https://css.jao.life`, so this rule is enough for styles.

Load the shared helpers on those pages with this tag in the head, after the style sheet:

```html
<script src="https://js.jao.life/site.js?v=1"></script>
```

Allow `https://js.jao.life` in `script-src`. The helpers live in the `js` repo at `js.jao.life`.
The script adds the **Auto**, **Light**, and **Dark** buttons to the page footer and handles `[data-copy]`, `[data-share]`, and `[data-print]` buttons.
With no script, the pages still work and follow the device theme.

## How pages use the style sheet

Every site loads all of its style sheets from `css.jao.life`: the shared `kernel.css` and its own page file. The map page loads `map.css` and `leaflet.css`. The video page also loads `player.css`, and the tip page loads `tip.css`. The tip widget keeps its own styles inside its shadow root, inside `tip.embed.js`.
Each page file has colour and font settings under its page class, plus the same settings for the light and dark themes. That lets the footer theme switch override the device setting.
The page then puts small class names on its elements for layout, text, colours, states, and screen rules. Each class name does one job. When two sites need the same rule, they share one class in `kernel.css`, so the shared file stays small.

Some class names in the page text must stay in step with the page's script or styles. Check these before you rename them:
`.page-links`, `.link-card`, `.search-*`, `.page-calc`, `.page-check`, `.page-storyline`, `.page-midnight`, `.page-privacy`, `.page-resume`, `.page-review`, and `.page-video`.

The Storyline page file has extra `.page-storyline` rules for its paper-and-ink look. These cover the masthead, studio bar, preview panel, editor, shelf cards, rounded stage, 4:5 label, grid, zoom, drag bar, starter overlay, phone tabs, thumbnail strip, round tip button, serif text (letters with small strokes at the ends), and lime download button.
The Storyline Feed preview crops the stage to 4:5 and hides the guide and phone context.
On wide screens, the preview panel is only as wide as the stage and its padding, so it does not leave empty dark space around the stage.

The Reviews page file has extra `.page-review` rules for its header, search box with the `/` key hint, category, sort, and rating buttons, review cards with cover art and a Share button, empty state, reading progress bar, text size buttons, spoiler fold, score-by-part table, copy and share image actions, previous and next links, related reviews, the title row with Listen and Share buttons, the Best of page, and print styles.

`.link-favicon` styles the small site icon tile on the link cards. It grows and shrinks with the screen and has light and dark colours. The icon files are in the `media` repo at `media.jao.life`.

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
