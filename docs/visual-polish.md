# Gödle visual refinement

## What changed

- **Type and color.** Controls inherit the system font. Headings have tighter spacing and less glow. Digits use tabular spacing in cells, the timer, score, result and difficulty value. Shared colors give dark mode charcoal panels and cyan accents, and light mode white panels and a deeper teal. Borders and softer shadows separate surfaces.
- **Layout.** Border-box sizing keeps the rules, cells, difficulty meter and footer within the page. The empty board takes less space before play. Rules have colored bullets and more line spacing. Prompts wrap, and smaller screens use tighter spacing and fluid square cells so all five code digits fit.
- **Board and results.** Stronger cell edges, visible focus outlines and a quieter green final-row border distinguish the active digit. Completed cells retain full opacity. Gray and final feedback digits use dark ink. CSS `contrast-color()` adapts dark-theme digits to custom feedback colors on the board and preview. Browsers without support keep the existing theme text colors for those hints. The hint, stars, result panel, retry message and copy confirmation have updated spacing, contrast or fade timing.
- **Controls.** Start, Submit, Retry, Hint and login buttons have darker labels and separate hover and disabled states. The book link keeps its gradient with less glare and mixed-case text. Share buttons have adjusted contrast, padding and subtler hover feedback. The difficulty slider can shrink beside its button. Footer and game links have more legible theme colors.
- **Menu and keyboard.** The account and streak wrap clear of the menu button. The drawer uses the available viewport height, reserves room for Close and has a more compact login panel. Hidden menu controls leave the tab order. Focus rings cover buttons, links, inputs and the theme switch. Color selectors and the unlock heading use the theme accent.
- **Motion.** Feedback scales less, hover movement is smaller and fades are shorter. Reduced motion disables animations, transitions, hover lifts, cell scaling and confetti. The only script change selects instant scrolling for focused cells and hints when reduced motion is active.

Puzzle data, answer checks, scoring, timing, sharing, authentication, streaks, rating and hint preference logic are unchanged. No runtime dependencies or database changes are required for these styles.

## Verification

Run `npm ci` and `npm test` with Playwright Chromium installed, or use `CHROMIUM_PATH=/usr/bin/chromium npm test` with system Chromium.

- Playwright checks the menu and account layout at 320, 390, 600, 601, 768, 960, 961 and 1440 pixels. At 320 and 1440 pixels it checks page width, keyboard focus, Tab and Escape, digits, arrow keys, empty Backspace and Delete, Enter, incomplete guesses, hints, a wrong code, retry, a win and copied results. The browser clock checks the bonus at 60 and 61 seconds and the stopped timer. Reduced-motion checks cover animations and scrolling.
- Existing tests cover sign-in providers, unlocks, saved colors, errors, theme changes, streaks, sharing and ratings. Browser tests mock Supabase, clipboard and social destinations. PGlite runs the existing migration and access checks in isolation. No live accounts, production writes or public posts were used.
- Local review images in `work/visual-review/` compare the same guest puzzle from December 1, 2026 at 0:32. The desktop viewport was 1440 × 960 and the emulated phones were 390 × 844 and 320 × 640. Captures cover start, menu, play in both themes and a win. The original page extended 16 pixels beyond each phone width. The revised page fits both. Screenshots are excluded from source control. Physical devices and other browser engines were outside this check.
