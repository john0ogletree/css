# Changelog

Notable changes to the shared stylesheet at css.jao.life. Dates and times are UTC, newest first.

## 2026-12-19

### 22:58 UTC

- Add `--text-primary`, `--text-secondary` and `--surface-hover` to `.page-frame`, so the tip card uses the Frame colours in light and dark.
- Give `.page-frame .frame-app` end space from `--end-space`, so the fixed dock and banner stay clear of the footer.
- Keep the banner link and close button white in `.page-frame`, with a white focus outline.

### 17:50 UTC

- Add `.page-frame .download[hidden]` so the Frame Share button stays hidden on browsers that cannot share files, and the Download buttons show as the fallback.

### 17:00 UTC

- Add `.page-frame .field[hidden]` and `.page-frame .handle-fields` styles for the Frame per-icon username fields: a stack of fields with a 12 px gap, hidden when the box is off.

### 04:34 UTC

- Add the Frame `Remembrance` theme swatch colours: deep slate `#1b1d2a` with soft ivory `#f3f1ec`.

### 04:04 UTC

- Add `.page-frame .platforms` and `.page-frame .platform` styles for the Frame platform icon buttons: a wrap row of 44 px icon buttons with pressed, hover and active states, in light and dark colours.

## 2026-12-18

### 21:59 UTC

- Keep the Frame badge line height and footer links as they were, so the shared link-in-bio `.badge` and `.privacy-foot` styles do not change them.

### 21:56 UTC

- Add the `.page-frame` styles for the Frame text update tool at frame.jao.life: the 9:16 preview with the 4:5 safe zone guide, the editor, options and download buttons, in light and dark colours.

### 18:18 UTC

- Restructure the `.page-links` styles as a single-column link-in-bio page with a profile header, featured Resume button, pill search box and stacked link buttons.
- Make the `.link-favicon` tiles larger to fit the new link buttons.

### 18:05 UTC

- Note that `.link-favicon` also styles the Resume lead card.

### 17:19 UTC

- Add the `.link-favicon` tile for link page cards, with light and dark colours.

### 16:49 UTC

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 08:16 UTC

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

### 01:55 UTC

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.

### 01:40 UTC

- Add a README page for css.jao.life.
- Add a favicon and app icons, so the page shows its icon and can open full screen from a phone home screen.
- Add a web manifest and link the icons from the GitHub Pages page.

### 00:29 UTC

- Set a 12px floor on the small text classes, so text stays legible on phones.
- Set a 12px floor on the calculator and countdown small text.
- Make the link page privacy link and the check page link box 48px tall, so they meet the tap target rule.

### 00:18 UTC

- Darken the calculator's muted text in light mode, so the function keys meet the contrast rule.
- Remove the unused opacity class.

### 00:05 UTC

- Remove every fixed width, height and clamp limit from the page styles.
- The link, check, privacy and resume pages now fill the screen at every width.
- Text, padding, gaps, radii and heights now scale in a straight line with the screen width, with no fixed top or bottom size.
- The calculator panel scales with the screen and its parts size from the panel width. The countdown panel and its parts scale with the screen.

## 2026-12-17

### 22:59 UTC

- On short or narrow screens, keep the Midnight title, hide only the badge, and make the countdown numbers larger with more room around them.

### 22:53 UTC

- Add daily countdown page palette and layout rules under `.page-midnight` for `midnight.jao.life`.

### 19:28 UTC

- Add footer styles for the calculator. The calculator and footer now centre together, and the footer hides on very short or narrow screens and in print.

### 19:15 UTC

- Match the resume email link without the removed `data-site-email` attribute, so it still wraps below 240 px wide.

### 18:10 UTC

- Remove the workflow that moved this repo's pointer in the root repo.

## 2026-12-16

### 01:40 UTC

- Wrap the resume email line on screens narrower than 240 px wide so the page does not scroll sideways at 200 × 200.

### 01:20 UTC

- Add calculator page palette and layout rules under `.page-calc` for `calc.jao.life`.

## 2026-12-15

### 19:06 UTC

- Add a workflow that moves this repo's submodule pointer in the root repo as soon as `main` changes.

### 18:38 UTC

- Rename `global.css` to `kernel.css`.

### 18:33 UTC

- Keep the end space for the bottom dock in the narrow-screen padding rule, so the link page footer link stays clear of the dock at 240 px wide and below.

### 16:58 UTC

- Add a 1600 px width cap for the link page and narrow-screen utilities for the check and privacy pages.
- Use a shrinkable middle column in the check rule grid.
- Let the resume text reach 24 px and its side padding grow on screens wider than 1600 px.

### 09:44–10:05 UTC

- Add the privacy page palette and print colours, and include it in the print padding reset.

### 09:28–09:36 UTC

- Add text colour aliases so the tip card matches on the check and resume pages.
- Hide the dock and banner in print and drop the extra page padding on paper.

### 09:10–09:20 UTC

- Scale the check page up on TVs and wide screens, with a wider column, larger text and a taller drop area.
- Match the resume dark palette and the page font stack across all three sites.

### 08:45 UTC

- Keep the old banner class styles in the base layer for cached banner scripts.

### 04:34–05:26 UTC

- Move all site styles into the shared stylesheet.
- Remove the version parameter from the stylesheet link.
- Make global.css utility-first, with base tokens, single-purpose utility classes, banner utilities and state hooks.

### 01:59 UTC

- Add the starter global stylesheet and CNAME.
