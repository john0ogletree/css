# Changelog

## 2027-01-02

### 01:56 ET

- Add back the Storyline `.handle-fields` rule for the per-icon handle fields.

## 2027-01-01

### 23:58 ET

- Remove the Storyline `.handle-fields` rule, since the per-icon handle fields are gone.

### 17:06 ET

- Add shared fallback colours to the `.bio-search` rules, so the search box looks right on pages that do not set the Link-in-bio colour names.

### 17:03 ET

- Move the `.bio-search` search box styles from `links.css` to `kernel.css`, so every page can use the search box from `search.embed.js`. Add the `.bio-search-hit` highlight mark style. Update the README.

### 16:48 ET

- Add the `.bio-search-list` and `.bio-search-option` styles to `links.css` for the autocomplete list under the link search box.

### 16:38 ET

- Add the `.bio-search-key` hint styles to `links.css` for the `/` key hint inside the link search box.

### 16:24 ET

- Add the link search box styles to `links.css`, and note them in the README.

### 16:00 ET

- Add `markdown.css` for the Markdown Preview site, and note it in the README.

## 2026-12-31

### 22:20 ET

- Add `2048.css` for the 2048 site, and note it in the README.

### 22:00 ET

- Add the `.sn-speed` and `.sn-speed-btn` rules to `snake.css` for the Slow, Normal, and Fast speed buttons, and note speed in the README.

### 18:25 ET

- Add `snake.css` for the Snake site, and note it in the README.

### 15:45 ET

- Add `minesweeper.css` for the Minesweeper site, and note it in the README.

### 15:17 ET

- Remove the page width caps from the page style sheets so every page fills the screen: `links.css` (`.bio-shell`), `updates.css`, `search.css`, `review.css` (`.review-shell` and the article shell), `video.css` (`.video-app`), `tip.css` (`.tip-main`, `.tip-open`, the footer), `storyline.css` (`.storyline-app`), `calc.css` (`.calculator`), and `midnight.css` (`.countdown`).

### 15:06 ET

- Add `.link-thumb` styles to `links.css` for the picture link cards on john0ogletree.github.io/Link-in-bio, and note it in the README.

## 2026-12-30

### 16:05 ET

- Remove `map.css`, `leaflet.css`, and the `images/` folder, and update the README.

### 16:01 ET

- Note the `images/` folder in the README and confirm all CSS asset paths resolve.

### 15:56 ET

- Add the Leaflet marker and layer images under `images/` so `leaflet.css` no longer points to missing files.

### 15:00 ET

- Update the remaining jao.life code comments to use the GitHub Pages addresses.

### 14:38 ET

- Update the remaining jao.life labels and description text to use the GitHub Pages addresses.

### 13:51 ET

- Move the shared style sheets to `https://john0ogletree.github.io/css/`, remove the custom domain and CNAME file, and update README links.

### 12:47 ET

- Load the css.jao.life tab icon and home-screen icons from `icon.jao.life`, allow `icon.jao.life` in the content security policy image list, and update the README.
### 12:18 ET

- Remove every utility class and utility rule from the shared style sheet family. Rewrite all site style sheets with semantic component names, fold shared parts such as `.dock`, `.tip-card*`, `.badge`, and `.site-wip` into `kernel.css` under the base layer, and update the README.

### 11:18 ET

- Add `.use-pre` and `.use .copy-status` to `video.css` so the video page needs no inline styles under its content security policy.

### 10:01 ET

- Split `kernel.css` into a shared core and per-site files: `links.css`, `calc.css`, `check.css`, `privacy.css`, `resume.css`, `review.css`, `search.css`, `storyline.css`, `updates.css`, `video.css`, and `midnight.css`. Move each site's rules into its file, update `media.css` and `tip.css`, and update the README.

### 09:36 ET

- Add `map.css`, `leaflet.css`, `player.css`, `media.css`, and `tip.css` so every site loads all of its style sheets from `css.jao.life`. Update the README.

### 09:03 ET

- Restore the regular style sheet: put back the named component and page classes in `kernel.css` and the `404.html` page instead of the utility-only rules. Keep the reduced-motion banner wrap fix by wrapping the banner track and letting the countdown shrink and wrap.

## 2026-12-29

### 23:19 ET

- Add reduced-motion wrap utilities for the banner so narrow phone screens show the full countdown and announcement without a one-character column.

### 23:11 ET

- Fix the utility-only conversion from browser checks: restore the manual Light and Dark page color rules for each `data-page` value and the print color rules for privacy and resume, remove duplicate `font-inherit` rules, keep calculator key colors and error spacing, reset spacing on links pages, keep the second banner count hidden under reduced motion, and keep `gap-x-2px` at zero row gap.

### 18:00 ET

- Remove every defined component and page class from `kernel.css`: footer, buttons, badges, filter row, contact bar, theme switch, error page, privacy footer, work-in-progress notice and the old banner markup. Add the single-purpose utilities they need, move page colour and font settings to `[data-page~="..."]` attribute selectors, and use `data-*` attributes for script hooks. Update the shared 404 page and the README.

### 00:57 ET

- Remove the brown, red, and maroon banner backgrounds from `.jao-banner[data-urgency]` and remove the unused `.bg-amber-deep`, `.bg-red-deep`, and `.bg-crimson-deep` classes. Color `.jao-banner-text` and `.jao-banner-count` instead, in the utilities layer so the color wins over `.text-white`: amber in the last 30 days, light red in the last week, and pink-red on the day and after it. Update the README.

### 00:45 ET

- Make `.jao-banner-count` sit on the banner line instead of above it: flex none, white bold text with the same right margin and small-screen sizes as the notice, and hide its second copy when motion is reduced. Update the README.

## 2026-12-27

### 17:29 ET

- Add `.search-result-poster` for the poster, title card and cover images on the search catalog cards, with a 2:3 box for films, 16:9 for TV and 1:1 for songs. Tighten the small-screen card spacing and stop link names breaking mid-word at 320 px while keeping four cards per row. Update the README.

## 2026-12-27

### 17:03 ET

- Add `.search-pager`, `.search-pager-btn` and `.search-pager-info` under `.search-page` for the Previous, page count and Next controls on `search.jao.life`. Update the README.

## 2026-12-27

### 16:52 ET

- Put the result cards on `search.jao.life` in a four-column grid (`.search-results`) at every screen width, with tighter card padding and 12 px text on small screens so four columns fit without sideways scroll. Update the README.

## 2026-12-27

### 09:12 ET

- Add `.site-wip` for the work in progress notice on jao.life, review.jao.life, updates.jao.life and privacy.jao.life. Update the README.

## 2026-12-27

### 18:00 ET

- Add `.search-wip` under `.search-page` for the work in progress notice on the search, film, cast member and other work pages at `search.jao.life`. Update the README.

## 2026-12-27

### 17:45 ET

- Add `.film-cast-role` under `.search-page` for the role line in the cast list on the other work page at `search.jao.life/work.html`.

## 2026-12-27

### 17:10 ET

- Add `.person-body`, `.person-section`, `.person-list`, `.person-item`, `.person-item-year` and `.person-work` rules under `.search-page` for the cast member pages at `search.jao.life/person.html`, and make cast names on the film page links with a 44 px tap target. Update the README.

## 2026-12-27

### 16:45 ET

- Add `.film-cast`, `.film-cast-list`, `.film-cast-item`, `.film-cast-name` and `.film-cast-other` rules under `.search-page` for the Cast and other work list on `search.jao.life/film.html`. Update the README.

## 2026-12-27

### 16:05 ET

- Bring back the `.search-page` and `.film-*` rules for the restored search site at `search.jao.life`, and update the README.

## 2026-12-27

### 13:45 ET

- Give the film description on `search.jao.life/film.html` more size and weight, and add `.film-facts` for the film facts line under it. Update the README.

## 2026-12-27

### 13:20 ET

- Style the new film page at `search.jao.life/film.html` with `.film-back`, `.film-order`, `.film-meta`, `.film-desc`, `.film-body` and `.film-error` rules under `.search-page`, and give the search result cards (`a.search-result-card`) a hover and focus style. Update the README.

## 2026-12-27

### 12:40 ET

- Remove the `.mcu-links`, `.mcu-list`, `.mcu-item`, `.mcu-order`, `.mcu-body`, `.mcu-title`, `.mcu-year`, `.mcu-tag` and `.mcu-meta` rules, since the MCU lineup page `mcu.html` was removed. Point the result card rules at `.search-result-card` instead of `.search-result a`, so a search result shows as a plain card with no link. Update the README.

Notable changes to the shared stylesheet at css.jao.life. Dates and times are Eastern Time (Augusta, Georgia), newest first.

## 2026-12-26

### 19:55 ET

- Remove the unused `.search-other-title` rule and its README mention, since the search results no longer have an Other results heading.

### 19:15 ET

- Add `.search-mcu`, `.search-saga`, `.search-saga-title`, `.search-phase`, `.search-phase-title`, `.search-group-results` and `.search-other-title` rules under `.search-page`, so search.jao.life shows MCU film results grouped under saga and phase headings, in one column at every width. Update the README.

### 18:55 ET

- Add `.mcu-links`, `.mcu-list`, `.mcu-item`, `.mcu-order`, `.mcu-body`, `.mcu-title`, `.mcu-year`, `.mcu-tag` and `.mcu-meta` rules under `.search-page` for the MCU lineup page at `search.jao.life/mcu.html`: the numbered release-order list in one column at every width, with 44 px title links, an `Added` tag for films beyond the IMDb list and an accent border on the targeted film. Update the README.

### 18:25 ET

- Add `.search-page` token blocks and rules for search.jao.life: the title, the pill search box with its `/` key chip and clear button, the result cards with a marked snippet, the empty state and the footer, in light and dark colours. Text stays at 12 px or larger, the search box, clear button and result links are at least 44 px tall, and the results are one column at every width. Update the README.

### 17:15 ET

- Keep grids in the same columns at every width. On phones the Storyline workspace keeps the editor and preview side by side, and the Storyline field pairs and download buttons keep two columns. Remove the one-column `max-w-300:grid-cols-2`, `max-w-300:gap-21`, `max-w-300:mb-10` and `max-w-480:grid-template-columns-1fr` rules. Update the README.

### 16:25 ET

- Restyle the Storyline studio with one paper-and-ink look on the masthead, studio bar, preview panel and controls, plus a canvas-theme tint on the page backdrop. Add the soft stage frame, small `4:5` guide badge, rule-of-thirds grid overlay, 2× zoom, the drag handle on the 4:5 edge, the starter overlay inside the stage, phone editor tabs, the shelf thumbnail strip and the round tip button. Update the README.

## 2026-12-24

### 20:56 ET

- Restore the Storyline guide trim to 14.84375% and the feed stage to `aspect-ratio: 4 / 5` for the 1080 × 1350 safe zone, matching Instagram's 4:5 feed crop frame. The canvas stays centered, so the feed preview shows the middle 4:5 band. Update the README.

### 20:43 ET

- Switch the Storyline guide trim to 12.5% and the feed stage to `aspect-ratio: 3 / 4` for the 1080 × 1440 safe zone. The canvas stays centered, so the feed preview shows the middle 3:4 band. Update the README.

### 20:24 ET

- Change the Storyline feed stage and crop to 4:3. Set `.page-storyline .stage.stage-feed` to `aspect-ratio: 4 / 3`, center the canvas vertically so the feed shows the middle 1080 × 810 safe zone, and set the guide trim to 28.90625% on `.page-storyline .guide`. Remove the old one-off trim utility. Update the README.

### 18:20 ET

- Move `site.js` to the `js` repo at js.jao.life. Remove the file and its README entry, and update the README to load `https://js.jao.life/site.js?v=1` and allow `https://js.jao.life` in `script-src`.

### 18:05 ET

- Make the Storyline preview panel on wide screens hug the stage: its width follows the stage cap and padding, and it sits centered in the workspace column. On screens under 900 px it still spans the column. Update the README.

### 16:45 ET

- Make the Storyline layout in `kernel.css` more compact: a smaller masthead and title, studio bar, starter cards, editor, preview stage, downloads and shelf, with tighter gaps, padding and radii and a slightly narrower page. Text stays at 12 px or larger and tap targets stay at 44 px or larger. Update the README.

### 11:03 ET

- Make the Storyline masthead title rule more specific so the large serif title shows at full size, and lower the editor heading size on small screens so it fits on one line.

### 10:58 ET

- Give Storyline a clearly new look in `kernel.css`: new light and dark colour tokens with a serif display font, an ink masthead and preview panel, a warm paper backdrop, cream editor and shelf cards, serif titles, field labels and textarea, round platform buttons, pill segmented controls, ghost buttons and download buttons, and a lime primary download button. Update the README.

### 09:29 ET

- Refresh the Storyline page look in `kernel.css`: new light and dark colour tokens, soft gradient backdrop, glass studio bar, sticky preview, rounded card panels, pill segmented controls and buttons, restyled fields, platform icons, theme swatches, downloads and shelf. Update the README.

### 09:05 ET

- Rename the Frame page styles to Storyline: `.page-frame` to `.page-storyline` and `.motion-off-frame` to `.motion-off-storyline`. Update the README.

## 2026-12-23

### 21:40 ET

- Add `.page-review` styles for the new review features: `.review-card-link` (card text link beside the Share button), `.review-search-key` (`/` key chip), `.review-month` (month and Best of headings), `.review-empty .site-btn` (Clear search), `.review-progress` (reading progress bar), `.review-spoiler` (spoiler fold), `.review-scores` (score-by-part table), `.review-article-actions` (Copy review and Share image), `.review-article-nav` (previous and next links), `.review-related` (related reviews), `.review-reading` (listening outline), `.review-best-group` (Best of groups), `.text-size-switch` and the Small and Large text size rules.
- Add print styles for the review pages, so buttons, navigation and the banner stay off paper, and note the new pieces in the README.

### 21:20 ET

- Add `.review-article-title-row` under `.page-review`, so the review title and the Share this review button share one row. The title shrinks and the button wraps below when the row is full. Remove the space and border from `.review-article-share`.

### 21:15 ET

- Move the `.review-article-share` row to the top of each review article: a bottom border and space below it, in place of the top border and space above.

### 20:40 ET

- Add `.review-article-share` under `.page-review` for the Share this review row at the end of each review article, and note it in the README.

## 2026-12-22

### 01:12 ET

- Point the Updates link in `404.html` at `updates.jao.life`.

## 2026-12-21

### 23:58 ET

- Remove the unused `.page-review .review-note` rules after the "How I review" box was removed from review.jao.life.

### 23:45 ET

- Add `.review-card-cover` and `.review-article-cover` styles under `.page-review`, so review cover art keeps a 16:9 shape and rounded edges on the card and at the top of the review. Note the cover art in the README.

### 23:25 ET

- Add `.review-article-summary` and heading and bullet list styles for the single review view under `.page-review`. Make the last list end without extra bottom space, and note the summary, headings and lists in the README.

### 15:20 ET

- Add `.page-review` rules for review.jao.life: the page background and link page colours, the header with icon, search box, category chips, review cards with rating stars, the empty state and the single review view with body paragraphs and back link. The rules reuse the link page light and dark tokens and stay in the utilities layer.

### 14:45 ET

- Add `.jao-banner-count` for the Christmas countdown line at the top of the banner strip: bold white text at 12 px or more, with tighter top padding on short screens and tighter side padding on 240 px phones.

## 2026-12-20

### 21:50 ET

- Add manual theme overrides to `kernel.css`: every page token block and the base tokens now also answer `:root[data-theme="light"]` and `:root[data-theme="dark"]`, so the new footer theme switch can override the device setting. Print rules keep their own colours.
- Add shared page pieces to `kernel.css`: `.site-foot` (about note, updated date, footer links, share and copy row), `.theme-switch` (Auto, Light, Dark buttons at 44 px or larger), `.site-btn`, `.filter-chip`, `.contact-bar`, `.error-page` and `.updates-page`. The footer and the theme switch stay off printed pages.
- Add `site.js` with the shared page helpers: the theme switch (saved in local storage as `jao-theme` in this browser only), copy buttons, share buttons with `navigator.share` and a copy fallback, and print buttons.
- Add `404.html`, the shared not-found page.
- Add `.filter-row` for the link page filter chips, and the `.updates-page` light and dark tokens used by the new Updates page.
- Add the click handler for the theme switch buttons in `site.js`, so Auto, Light and Dark change and save the theme.
- Note `site.js`, `404.html`, the theme override and the CSP rule in the css README.

### 18:55 ET

- Raise the phone context text in the Frame preview to the 12 px text floor under `.page-frame`, and delete the duplicate `.context-user strong` rule. Bump the Frame page cache to `frame-v22`.

### 17:25 ET

- Add `.page-frame` component rules in the utilities layer for the Frame studio bar, starter cards, Story/Feed preview switch, phone context layer, ghost buttons, My look row and Your shelf. The Feed preview hides the context layer and crops the canvas to 4:5.

### 00:26 ET

- Note in the css README that `@media` rules keep the normal browser syntax, such as `@media (max-height: 480px)`, and only the class names use colon variants.

## 2026-12-19

### 23:48 ET

- Use colon responsive variants in `kernel.css`: replace old prefixes such as `maxw240-`, `maxh480-`, `minw900-`, `compact-`, `print-`, `motion-reduce-`, `light-` and `can-hover-` with `max-w-240:`, `max-h-480:`, `min-w-900:`, `compact:`, `print:`, `motion-reduce:`, `light:` and `can-hover:`. Escape the colon in CSS selectors. The media conditions and every page render stay the same. Document the full variant list in the css README.

### 23:05 ET

- Share 144 more duplicate utility classes in `kernel.css`: merge repeated base, page and scoped utility rules into one class name, and update the page markup and `frame.js` to use the shared classes. Cut `kernel.css` from 79.5 KB to 69.6 KB. Every page renders the same.

### 22:08 ET

- Share 449 duplicate utility classes in `kernel.css`: 159 groups of identical rules now use one class name. Remove the duplicate rules, cut `kernel.css` from 108.8 KB to 79.5 KB, and update the page markup and `frame.js` to the shared class names. Every page renders the same.

### 21:49 ET

- Make `kernel.css` one global utility-first stylesheet again. Move every page style back from the per-site `page.css` files into `kernel.css` as single-purpose utility classes on the page elements, plus the page theme tokens under each page class in the `base` layer. Remove the `page.css` files and the `.links` component rule.
- Update the css README for the single stylesheet and the utility classes. Every site removes its `page.css` link and keeps the shared stylesheet only.

### 20:47 ET

- Split `kernel.css` into a small shared base and one page stylesheet per site. `kernel.css` keeps the base tokens, reset and focus rules, shared utility classes, banner styles, state hooks and shared components (`.badge`, `.badge-version`, `.links`, `.privacy-foot`), and drops from about 68 KB to 23 KB.
- Move the page styles into a `page.css` file in each site's own repo: the link-in-bio styles in the root repo, and `.page-calc`, `.page-check`, `.page-frame`, `.page-midnight`, `.page-privacy`, `.page-resume` and `.page-video` in their site repos. Each page loads `kernel.css` first and its `page.css` second, and keeps the same cascade layers. Every page renders the same.

### 20:37 ET

- Remove 110 dead utility classes from `kernel.css`, about 6 KB. No page or script uses them, so the pages render the same. The removed rules include old layout, spacing, size, light-mode and small-screen helpers, plus four media blocks left with no rules.

### 20:15 ET

- Add `.page-video` styles for the Video page at video.jao.life: the demo player shell, the usage code block, the feature list, the keyboard list and the footer, in light and dark colours.

### 17:58 ET

- Add `--text-primary`, `--text-secondary` and `--surface-hover` to `.page-frame`, so the tip card uses the Frame colours in light and dark.
- Give `.page-frame .frame-app` end space from `--end-space`, so the fixed dock and banner stay clear of the footer.
- Keep the banner link and close button white in `.page-frame`, with a white focus outline.

### 12:50 ET

- Add `.page-frame .download[hidden]` so the Frame Share button stays hidden on browsers that cannot share files, and the Download buttons show as the fallback.

### 12:00 ET

- Add `.page-frame .field[hidden]` and `.page-frame .handle-fields` styles for the Frame per-icon username fields: a stack of fields with a 12 px gap, hidden when the box is off.

## 2026-12-18

### 23:34 ET

- Add the Frame `Remembrance` theme swatch colours: deep slate `#1b1d2a` with soft ivory `#f3f1ec`.

### 23:04 ET

- Add `.page-frame .platforms` and `.page-frame .platform` styles for the Frame platform icon buttons: a wrap row of 44 px icon buttons with pressed, hover and active states, in light and dark colours.

### 16:59 ET

- Keep the Frame badge line height and footer links as they were, so the shared link-in-bio `.badge` and `.privacy-foot` styles do not change them.

### 16:56 ET

- Add the `.page-frame` styles for the Frame text update tool at frame.jao.life: the 9:16 preview with the 4:5 safe zone guide, the editor, options and download buttons, in light and dark colours.

### 13:18 ET

- Restructure the `.page-links` styles as a single-column link-in-bio page with a profile header, featured Resume button, pill search box and stacked link buttons.
- Make the `.link-favicon` tiles larger to fit the new link buttons.

### 13:05 ET

- Note that `.link-favicon` also styles the Resume lead card.

### 12:19 ET

- Add the `.link-favicon` tile for link page cards, with light and dark colours.

### 11:49 ET

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 03:16 ET

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

## 2026-12-17

### 20:55 ET

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.

### 20:40 ET

- Add a README page for css.jao.life.
- Add a favicon and app icons, so the page shows its icon and can open full screen from a phone home screen.
- Add a web manifest and link the icons from the GitHub Pages page.

### 19:29 ET

- Set a 12px floor on the small text classes, so text stays legible on phones.
- Set a 12px floor on the calculator and countdown small text.
- Make the link page privacy link and the check page link box 48px tall, so they meet the tap target rule.

### 19:18 ET

- Darken the calculator's muted text in light mode, so the function keys meet the contrast rule.
- Remove the unused opacity class.

### 19:05 ET

- Remove every fixed width, height and clamp limit from the page styles.
- The link, check, privacy and resume pages now fill the screen at every width.
- Text, padding, gaps, radii and heights now scale in a straight line with the screen width, with no fixed top or bottom size.
- The calculator panel scales with the screen and its parts size from the panel width. The countdown panel and its parts scale with the screen.

### 17:59 ET

- On short or narrow screens, keep the Midnight title, hide only the badge, and make the countdown numbers larger with more room around them.

### 17:53 ET

- Add daily countdown page palette and layout rules under `.page-midnight` for `midnight.jao.life`.

### 14:28 ET

- Add footer styles for the calculator. The calculator and footer now centre together, and the footer hides on very short or narrow screens and in print.

### 14:15 ET

- Match the resume email link without the removed `data-site-email` attribute, so it still wraps below 240 px wide.

### 13:10 ET

- Remove the workflow that moved this repo's pointer in the root repo.

## 2026-12-15

### 20:40 ET

- Wrap the resume email line on screens narrower than 240 px wide so the page does not scroll sideways at 200 × 200.

### 20:20 ET

- Add calculator page palette and layout rules under `.page-calc` for `calc.jao.life`.

### 14:06 ET

- Add a workflow that moves this repo's submodule pointer in the root repo as soon as `main` changes.

### 13:38 ET

- Rename `global.css` to `kernel.css`.

### 13:33 ET

- Keep the end space for the bottom dock in the narrow-screen padding rule, so the link page footer link stays clear of the dock at 240 px wide and below.

### 11:58 ET

- Add a 1600 px width cap for the link page and narrow-screen utilities for the check and privacy pages.
- Use a shrinkable middle column in the check rule grid.
- Let the resume text reach 24 px and its side padding grow on screens wider than 1600 px.

### 04:44–05:05 ET

- Add the privacy page palette and print colours, and include it in the print padding reset.

### 04:28–04:36 ET

- Add text colour aliases so the tip card matches on the check and resume pages.
- Hide the dock and banner in print and drop the extra page padding on paper.

### 04:10–04:20 ET

- Scale the check page up on TVs and wide screens, with a wider column, larger text and a taller drop area.
- Match the resume dark palette and the page font stack across all three sites.

### 03:45 ET

- Keep the old banner class styles in the base layer for cached banner scripts.

## 2026-12-14

### 23:34–00:26 ET (ends next day)

- Move all site styles into the shared stylesheet.
- Remove the version parameter from the stylesheet link.
- Make global.css utility-first, with base tokens, single-purpose utility classes, banner utilities and state hooks.

### 20:59 ET

- Add the starter global stylesheet and CNAME.
