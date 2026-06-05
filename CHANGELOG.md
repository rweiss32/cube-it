# Changelog

All notable changes to **קוביאות (Kubiyot)** will be documented here.

Format: `[version] YYYY-MM-DD — description`

---

## [0.40.0] 2026-06-05 - All participants get the same letters

## [0.39.0] 2026-05-05 — improve rules box: accurate wording, joker tile icons, letter bank bullet

- Rewrote all five rule bullets with accurate game mechanics (category selection, round wins)
- Added inline joker tile icons (★ regular, 2×2 vowel grid) matching the actual game tiles
- Added letter bank bullet explaining tile carry-over from round 2 onward

## [0.38.6] 2026-05-02 — increase AI validation timeout from 15s to 20s

- AI word validation now waits up to 20 seconds before timing out (up from 15s)

## [0.38.5] 2026-05-01 — make CPU pick shorter words more often

- CPU now picks uniformly at random from all valid words instead of favoring the longest one

## [0.38.4] 2026-04-30 — add 15s timeout to AI validation request

- AI word validation now aborts after 15 seconds if the server doesn't respond
- On timeout the fetch throws an AbortError, caught as a network error — word is accepted with a "could not verify" warning

## [0.38.3] 2026-04-30 — timer not starting when round begins after direct word submission

- Fixed `startTimer` to always clear and null the stale interval handle before calling `resumeTimer`
- Previously, `clearInterval` without nulling left a truthy handle that caused `resumeTimer` to bail early

## [0.38.2] 2026-04-30 — block tile interactions while waiting for AI validation

- Tile clicks, deselections, bank tile picks, and space insertion are now ignored while the AI is validating a word
- Added `aiValidating` flag and `setAiValidating()` to gate all tile-mutating functions during the AI request
- Space button is also visually disabled during AI validation

## [0.38.1] 2026-04-25 — manifest: maskable icon purpose and matching splash background color

- PWA icons now declare `"purpose": "any maskable"` for correct adaptive icon shape on Android
- Splash screen `background_color` changed from white to `#2a2a50` to match the app theme color
- Corrected sw.js fetch handler comment to list current external APIs

## [0.38.0] 2026-04-25 — paused timer blinks during AI word validation

- Timer text blinks (slow pulse) while the AI validates a submitted word, signalling the wait

## [0.37.1] 2026-04-25 — web review fixes — phase state, a11y, dead code, touch targets

- Fixed `state.phase` never updating, so feedback form now captures round/score/tiles during play
- Accessibility: added `aria-live` to error and AI-checking regions, focus trap in feedback modal, ARIA role and close button on wiki sheet, `aria-label` on word-preview tiles, `aria-hidden` on confetti canvas
- Removed dead Wiktionary code, fixed timer bar height overflow, increased wiki button touch target to 44px

## [0.37.0] 2026-04-25 — pause timer during AI word validation

- Round timer pauses while the AI validates a submitted word
- Timer text and progress bar turn gray to signal the paused state
- Timer resumes automatically if the word is rejected, allowing another attempt

## [0.36.1] 2026-04-25 — words editor: search, alphabetical sort, and web review fixes

- Category search filter and alphabetical sorting in the words editor sidebar
- Accessibility fixes: keyboard navigation, dialog focus traps, ARIA roles and labels
- Bug fixes: `'use strict'` placement, XSS escape in confirm dialog, double-render on Enter+blur

## [0.36.0] 2026-04-24 — in-app feedback form with screenshot and device info

- 💬 button in header opens a modal to send bug reports, feature requests, or general feedback
- Captures game state, device/browser info, and an optional screenshot (sent as email attachment)
- Sender name persisted in localStorage; emails delivered via Resend to the developer

## [0.35.0] 2026-04-24 — companion hourglass redesign with animations and progress ring

- Gradient sand fills, gradient SVG frame, glass shine reflections and glowing pinch-point dot
- Animated falling sand particles at the pinch point while timer runs
- Circular progress ring around countdown (teal → gold → red as time runs low)
- Glass-morphism card, backdrop-blur header, duration buttons fit one line on mobile

## [0.34.0] 2026-04-24 — AI word validation with animated indicator and multi-word support

- Words not in the category list are validated by AI (Gemma via Vercel proxy), including multi-word terms
- Animated teal pill badge with blinking dots shown while waiting for AI response
- Only valid (true) results cached — incorrect AI rejections don't get permanently locked in

## [0.33.1] 2026-04-23 — add animals words to in-nature category

- Added animal-related words to the in-nature category word list

## [0.33.0] 2026-04-23 — add Merge button and current file display to words editor tool

- Words editor now shows the currently open filename in the header
- New "Merge" button lets you merge a second `.txt` file into the loaded one — adds new words/categories, skips duplicates, shows a summary
- Merge button is disabled until a file is loaded

## [0.32.1] 2026-04-23 — enforce joker limits for CPU tile draw (same caps as player)

- CPU now draws tiles with the same per-round joker caps as the player (vowel ☆ and regular ★ limits enforced)
- Fixes a bug where the CPU could receive an unrestricted number of jokers from the remaining pool

## [0.32.0] 2026-04-23 — vowel joker tile redesigned as 2×2 letter grid (א ה / ו י) with vertical divider; fix double-joker resolution cancellation bug

- Vowel joker tile (☆) now displays all 4 vowel letters (א ה / ו י) in a 2×2 grid with a thin vertical divider, replacing the two-line text layout
- Fixed bug where selecting a letter for the first joker caused the second joker's modal to be immediately cancelled due to click-event propagation onto a detached DOM element

## [0.31.1] 2026-04-23 — fix: space button smaller with label

- Space button reduced in size (120px × 32px) and now shows "space" text label

## [0.31.0] 2026-04-23 — always show word suggestions after each round

- Suggestions (💡 יכולת לשחק) now appear after every round, regardless of whether the player submitted a word

## [0.30.0] 2026-04-23 — companion timer page for physical game players

- New `companion.html` page with an animated SVG hourglass timer (configurable: 60 / 90 / 120 / 180 sec, default 120)
- Audio buzzer via Web Audio API when time runs out; last-used duration persisted to localStorage
- Start screen now has a link to the companion page (opens in new tab)

## [0.29.1] 2026-04-14 - Updated list of words

## [0.29.0] 2026-04-05 — letter bank — previous round words displayed on the table as clickable tiles, player picks one tile per round to use directly in their word

- After each round, both player and CPU words are laid out on the table as readable tile rows (player tiles cream, CPU tiles coral)
- Player can tap any bank tile during the round to place it directly into their current word; tapping it again in the word returns it to the bank
- CPU auto-picks one tile from the bank at the start of each round

## [0.28.0] 2026-04-05 — table redesign — smaller tray and tiles placed on a green felt table, opponent (CPU) tiles shown face-down at the north end, chosen word tiles anchored near the player's tray, table fills the screen height

- Redesigned game table as a full green felt surface with north (opponent) and south (player) zones; table now stretches to fill the viewport
- Player tiles and tray made smaller with padding gaps; opponent tiles shown as small face-down wooden tiles at the top
- Definition card and timer reduced in size to give more room to the table

## [0.27.1] 2026-03-30 — Put all cubes in the same line


## [0.27.0] 2026-03-30 — support 2-word terms (e.g. בית ספר) with a spacebar button in the tile tray

- Added a blue spacebar button to the tile tray for inserting a space between two words
- 2-word terms (e.g. בית ספר) now supported in categories, validation, scoring, and result display
- Updated word editor and convert tool to allow one internal space per word

## [0.26.3] 2026-03-28 — remove CPU reaction text from result screen

- Removed CPU reaction phrases (e.g. "קל מדי 😏", "כל הכבוד! 👏") from the result screen
- Removed `CPU_REACTIONS` constant and `randomReaction` function entirely

## [0.26.2] 2026-03-28 — correct letter pool counts (62 tiles total)

- Fixed letter pool: total reduced from 70 to 62 tiles to match the physical game
- Adjusted counts for א, ה, ו, י, ל, מ, ע, צ and others to correct values

## [0.26.1] 2026-03-28 — show category and score panes on result and gameover screens, matching game screen layout

- Category (definition) pane now appears on result and gameover screens, identical to the game screen
- Score bar on result and gameover screens matches game screen exactly: player score, "סיבוב X / Y" center, CPU score
- Gameover screen replaced plain final-score text with the shared score-bar component

## [0.26.0] 2026-03-28 — move winner badge into result card and add confetti on win

- Winner text ("ניצחת!" / "אבי ניצח") now appears inside the winner's card, above the word label, with colored pill background — top banner removed
- Canvas confetti animation bursts on player win (120 particles, 3.5s, pointer-events: none)

## [0.25.1] 2026-03-28 — fix: clarify tiles label to mention drag-to-reorder

- Updated tiles section label to "לחץ על אות כדי להוסיף למילה או גרור כדי לסדר:" — now mentions both tap and drag gestures

## [0.25.0] 2026-03-28 — replace auto Wikipedia popup with clickable W icon next to each word

- Wikipedia no longer auto-pops after a round; a circled serif W button appears next to each word when a Wikipedia article exists
- Button appears for both the player's word and the CPU's word independently
- Fixed re-open bug: button click no longer bubbles to the document close-listener; stale listeners are cleaned up on each open

## [0.24.0] 2026-03-28 — expand all category word lists to 200+ words

- Expanded every category in `data/categories.txt` to at least 200 words
- Added thematically appropriate Hebrew words (max 8 letters) across all 35 categories
- Regenerated `data/categories.js` from updated source

## [0.23.17] 2026-03-28 — chore: project structure cleanup and README

- Added README.md with project overview, local dev instructions, word list editing guide, and hooks setup
- Fixed manifest.json: start_url changed to "/" and added purpose field to icons
- Moved unused source assets (logo_heb.png, source jpeg) to design/ folder

## [0.23.16] 2026-03-28 — fix: sw.js skipWaiting and clients.claim inside waitUntil chains

- `skipWaiting()` now runs only after `c.addAll(STATIC)` resolves — prevents a broken worker from activating if any cached asset fails to fetch on install
- `clients.claim()` now runs only after old caches are fully deleted — prevents clients being claimed mid-cleanup

## [0.23.15] 2026-03-28 — fix: focus trap for joker modal and settings sheet

- Added `trapFocus(container, e)` helper that constrains Tab/Shift+Tab cycling to focusable elements within a dialog
- Joker modal and settings sheet key handlers now call `trapFocus` on Tab, preventing focus from escaping to background content

## [0.23.14] 2026-03-28 — chore: settings checkbox a11y, tile size in compact layout, merge duplicate CSS, visible class for info boxes, aria-hidden emojis, DOM caching in render loop

- Fixed settings toggles missing accessible names (`aria-label` on each checkbox); added `.tile` to compact breakpoint so 8 tiles fit in one row on phones; merged duplicate `.joker-box` CSS rule
- Replaced `style.display` mutations on info boxes with a `.visible` CSS class; wrapped `🎲` emojis in `aria-hidden`; removed redundant keydown listener removal in `onJokerKey`
- Cached `g-tiles` and `g-word-preview` DOM refs in `renderTiles` and passed to `initTileDrag` to avoid 16 `getElementById` calls per render

## [0.23.13] 2026-03-28 — fix: compact game screen on short-viewport phones

- Added `@media (max-height: 800px)` breakpoint that reduces gaps, card padding, font sizes, and word-preview height
- Fixes "שלח מילה" button being clipped on phones with tall browser chrome (e.g. OnePlus 12)

## [0.23.12] 2026-03-28 — fix: gray out next-round button while CPU is thinking

- Added `.btn-gold:disabled` CSS rule — button now appears grayed out (muted gradient, `opacity: 0.6`, `cursor: not-allowed`) while the CPU thinking animation plays
- Button was already functionally disabled; this makes the disabled state visually obvious to the player

## [0.23.11] 2026-03-28 — chore: fix stale once-listener bug, aria roles, aria-hidden emojis, touch targets, inline styles, timer DOM caching, aria-pressed on tiles

- Fixed stale `{ once: true }` click listener on settings and wiki sheet — pressing Escape no longer leaves a dangling listener that could close a freshly-reopened panel
- Added `role="dialog"` + `aria-modal` to joker modal and settings sheet; `aria-pressed` on tile buttons; `aria-hidden` on all decorative 🧑/⚙️ emojis
- Moved last three inline styles to CSS classes; cached `g-timer`/`g-timer-bar` at module level; enlarged touch targets for settings and joker-close buttons

## [0.23.10] 2026-03-28 — chore: minor code and accessibility polish

- Added `noreferrer` to external purchase links
- Wrapped decorative chars (▶ ✓ ✕ ↺ ★) in `aria-hidden` spans so screen readers skip them
- Simplified redundant `letter === '★' ? '★' : letter` to just `letter`
- Removed stale `<!-- VERSION: 0.21.1 -->` HTML comment

## [0.23.9] 2026-03-28 — chore: DOM query caching, magic number constants, inline styles to CSS classes

- Cached g-timer-bar, g-tiles, and g-word-preview DOM references to avoid repeated lookups in hot paths
- Extracted CPU thinking delay values into named constants (CPU_THINK_BASE_MS, etc.)
- Replaced inline styles on game/result screen elements with CSS classes

## [0.23.8] 2026-03-28 — fix: replace innerHTML with safe DOM construction

- Replaced innerHTML in suggestions and game-over score with DOM API calls
- Eliminates potential XSS if word data or CPU name ever contains HTML characters

## [0.23.7] 2026-03-28 — fix: focus management for joker modal and bottom sheets

- Joker modal now focuses the first letter button on open and restores focus to the submit button on close
- Escape key closes the joker modal, settings sheet, and Wikipedia sheet
- Keydown listeners are properly cleaned up when each panel closes

## [0.23.6] 2026-03-28 — fix: timer bar width on narrow screens

- Changed `.timer-bar-bg` from fixed `300px` to `100%` to prevent horizontal overflow on small devices

## [0.23.5] 2026-03-28 — chore: support full file review mode in /web-code-review skill

- `/web-code-review <filename>` now reads and reviews the entire file instead of just the diff

## [0.23.4] 2026-03-28 — fix: joker modal closes immediately on multi-joker words

- Fixed bug where picking the first joker letter immediately cancelled the second joker modal
- Root cause: click event bubbled to a stale onOutside listener after the letter grid was rebuilt, with a detached target that tricked closest() into returning null

## [0.23.3] 2026-03-28 — fix: show assigned letters in multi-joker preview

- Fixed bug where already-assigned jokers always showed '?' in the preview when assigning multiple jokers
- Each resolved joker now correctly displays its chosen letter while the next joker is being assigned

## [0.23.2] 2026-03-28 — chore: add /web-code-review skill

- Added `/web-code-review` Claude Code skill for expert HTML/CSS/JS review
- Covers bugs, security, readability, accessibility, performance, and mobile

## [0.23.1] 2026-03-28 — fix: center word in Wikipedia panel

- Centered the word title in the Wikipedia bottom sheet header

## [0.23.0] 2026-03-27 — Bug fix: score updates after CPU reveal

- Fixed bug where the score was updated while the CPU was still "thinking"
- Score now stays at its pre-round value during the thinking animation
- Score updates only after the CPU word is fully revealed, together with the result banner

## [0.22.1] 2026-03-27 — words-editor improvements

- Header shows live total category and word counts
- Input box accepts comma-separated words (e.g. בית,כלב,ספר) — all added in one go
- Error message stays visible until user starts typing again
- File picker remembers last used folder within the session
- Drag & drop a .txt file onto the page to open it

## [0.22.0] 2026-03-27 — Expanded word lists

- Added many new words across categories in data/categories.txt

## [0.21.2] 2026-03-27 — words-editor tool improvements

- Renamed tool to cube-it-words-editor.html
- Words sorted alphabetically in the saved file (not just in display)
- Remove word: ✕ button on each word chip
- Edit word: click word label to edit inline (Enter saves, Escape cancels)
- Delete category: trash icon with confirmation dialog
- Edit category name: pencil icon to rename inline
- Drag & drop a .txt file onto the page to open it (no button needed)
- File picker remembers last used folder across opens in the same session
- Fixed input field showing "undefined" when selecting a category

## [0.21.1] 2026-03-27 — Prevent text selection on tiles

- Added user-select: none to tiles to prevent letters from being highlighted when dragging

## [0.21.0] 2026-03-27 — Drag tile to word-builder area

- Long-press a tile and drag it to the word-builder area to add it to the word
- Word area highlights with a dashed green border when hovered during drag
- Tile shifts in the tray reset when hovering over the word area
- Complements short-press — both gestures still work

## [0.20.0] 2026-03-27 — Drag to reorder tiles

- Long-press a tile (400ms) to drag it to a new position in the tray
- Tile is inserted at the drop position; tiles in between shift to fill the gap
- Short tap still selects the letter for the word as before
- Works on touch (mobile) and mouse (desktop)
- Haptic feedback on drag start

## [0.19.0] 2026-03-27 — Full PWA support (offline + install prompt)

- Added service worker (sw.js) with cache-first strategy for all static assets
- App works fully offline after first load (except Wiktionary/Wikipedia lookups)
- Browser will offer "Add to home screen" install prompt
- Cache versioned to match app version — auto-invalidates on deploy

## [0.18.1] 2026-03-27 — merge command for convert_lists_tool

- New `merge <file.txt>` command to merge a categories.txt-format file into data/categories.txt
- New categories are appended; existing categories get new words added, duplicates skipped
- `-v` flag prints per-category detail: added words, skipped duplicates, no-change categories
- Intra-file duplicates in the input are silently ignored

## [0.18.0] 2026-03-26 — Settings panel

- Gear icon in header opens a settings bottom sheet
- Toggle to enable/disable sounds
- Toggle to enable/disable Wikipedia popup
- Settings persisted in localStorage

## [0.17.6] 2026-03-26 — Rename words.txt to categories.txt

- Renamed data/words.txt → data/categories.txt for consistency with categories.js
- Added auto-generated header to categories.js

## [0.17.5] 2026-03-26 — Joker modal cancel (X button + click outside)

- Added ✕ button to close joker modal without picking a letter
- Clicking outside the joker box also cancels it
- Cancelling silently aborts the word submission

## [0.17.4] 2026-03-26 — Wikipedia bottom sheet after successful word

- Show Hebrew Wikipedia summary as a slide-up bottom sheet on the result screen
- Dismisses on any tap; auto-closes when advancing to next round
- No-op when Wikipedia has no entry for the word

## [0.17.3] 2026-03-26 — Wikipedia popup after successful word

- After each round, if the player submitted a word, fetch its Hebrew Wikipedia summary
- Display it in a dismissible popup after the CPU reveal animation
- If no Wikipedia entry exists, nothing is shown

## [0.17.2] 2026-03-26 — Reorganize project files

- Moved logo files to assets/
- Moved words.txt and categories.js to data/
- Updated all references in index.html and tools/convert_lists_tool.js

## [0.17.1] 2026-03-26 — Use official cube-it.co.il icon

- Replaced generated icons with the official icon from cube-it.co.il

## [0.17.0] 2026-03-26 — PWA manifest + home screen icon

- manifest.json with app name, RTL/Hebrew locale, theme color (#2a2a50)
- icons/icon-192.png and icons/icon-512.png (white logo on indigo background)
- apple-touch-icon for iOS support
- theme-color meta tag colors the browser chrome on Android

## [0.16.0] 2026-03-26 — words.txt + convert_lists_tool

- words.txt: plain-text source of truth for all category word lists (comma-separated, no spaces, correct final Hebrew letters)
- tools/convert_lists_tool.js: bidirectional converter (js2txt / txt2js) with validation
- .githooks/pre-push: auto-validates and rebuilds categories.js before every push
- Fixed 73 pre-existing data issues (duplicates, non-Hebrew chars, wrong final letter forms)

## [0.15.0] 2026-03-26 — Fixed 5 sec timout

## [0.15.0] 2026-03-26 — Word suggestions when player misses a round

- If player submits no word, result screen shows 1 short + 1 longer word they could have played from their tiles
- Only words from the active category are suggested

## [0.14.1] 2026-03-26 - Expand word lists
- Added more words to the category lists

## [0.14.0] 2026-03-26 — Human-like CPU opponent

- CPU gets a random Hebrew name (דני, מיכל, שירה, ...) — same name for all 5 rounds, changes per game
- Female names (מיכל, רונית, שירה, נועה, תמר) use correct gendered forms: "חושבת", "ניצחה"
- Animated thinking dots (3 bouncing dots) shown while CPU decides its word
- CPU "thinks" before revealing its word — delay scales with word length (1.5–4s)
- CPU word is revealed letter by letter (typewriter effect)
- CPU occasionally picks a suboptimal word (25% chance) — not always the longest
- Flavor reaction shown after each round ("כל הכבוד! 👏", "קל מדי 😏", etc.)
- CPU label changed to "המילה של X" format
- CPU name replaces "מחשב" everywhere: score bar, banners, game-over screen

## [0.13.0] 2026-03-26 — Fix warning message shown on result screen

- Category/Wiktionary warnings now displayed on the result screen (not the game screen where they were immediately hidden)
- Warning shown in amber below the score bar

## [0.12.1] 2026-03-26 — Fix header overlapping content + category validation

- Body padding-top now measured dynamically from actual header height (fixes overlap on all screen sizes)
- Submitted word checked against category word list first (no API call needed)
- If not in list, falls back to Wiktionary; if valid Hebrew but not in list, shows warning to user

## [0.12.0] 2026-03-26 — Expanded word lists

- ~50-89 words per category (filtered to max 8 letters, no phrases)
- Compact format: 8 words per line in categories.js

## [0.11.0] 2026-03-26 — Max 2 of any letter in player's hand

- When dealing 8 tiles, player cannot receive more than 2 of the same letter
- Jokers (★) also capped at 2 per hand
- CPU draw is unchanged

## [0.10.1] 2026-03-25 — Fix Wiktionary lookup for words with final letters

- norm() was stripping final forms before API call (מתן looked up as מתנ)
- Wiktionary now receives the correctly spelled word with final letter forms

## [0.10.0] 2026-03-25 — Correct final Hebrew letter forms

- Submitted word automatically gets final letter form (מ→ם, נ→ן, פ→ף, כ→ך, צ→ץ)
- Wiktionary lookup now uses the correctly spelled word
- Final forms shown in result screen and error messages

## [0.9.0] 2026-03-25 — Sound effects

- Click sound on tile selection and next-round button
- Confirmation sound on word submission
- Happy jingle on game start
- Fanfare on win, descending tone on lose
- All synthesized via Web Audio API (no external files)

## [0.8.0] 2026-03-25 — Light mode + dark mode support

- White background by default
- Automatically switches to dark theme when OS is in dark mode
- Uses CSS custom properties for all theme-sensitive colors

## [0.7.0] 2026-03-25 — External categories file

- Categories moved to external `categories.js` (easy to edit without touching game code)
- All 35 real game categories with word lists for CPU player
- Logo artifact removed, responsive sizing for mobile (min(60%, 544px))

## [0.6.0] 2026-03-25 — Real logo image

- Replaced CSS tile divs with logo_heb.png (1417×363 RGBA)
- Displayed at 64px height in the header, width auto-scales

## [0.5.0] 2026-03-25 — Purchase CTA

- Start screen: subtle banner linking to cube-it.co.il with a short product pitch
- Game-over screen: prominent CTA after the game ends ("אהבת? קנה את הגרסה המלאה!")
- Both links open in a new tab

## [0.4.0] 2026-03-25 — Joker letter assignment

- When a submitted word contains joker tiles, a modal appears asking the player to pick a letter for each joker
- Word preview in the modal highlights the current joker being assigned
- Multiple jokers handled sequentially (joker 1 of N, then 2 of N...)
- Resolved word is then validated via Wiktionary as usual

## [0.3.0] 2026-03-25 — Hebrew word validation

- Player's submitted word is validated against Hebrew Wiktionary API
- "בודק במילון..." spinner shown during async check
- Submit and Clear buttons disabled while checking
- Invalid words are rejected with a clear error message
- Network errors: word is accepted with a warning (graceful fallback)
- Results cached per session — repeated words skip the API call

## [0.2.0] 2026-03-25 — Logo banner

- Persistent top header on all screens with colored 3D-style cube tiles spelling קוביאות
- Cube colors match the PDF logo (ק=rose, ו=teal, ב=blue, י=purple, א=mint, ו=amber, ת=crimson)
- Each cube has alternating tilt to mimic the tumbling cubes style from the PDF
- Version number displayed in the header (bottom-right of banner)
- Removed old gradient text logo and fixed version badge

## [0.1.0] 2026-03-25 — Initial draft

- Single-player vs computer, Fast Mode only
- 8 Hebrew letter categories with hardcoded word lists
- 5 rounds, 2-minute countdown timer per round
- Tile-click interface to build words (no keyboard input)
- Computer AI picks longest word it can spell from its tiles
- Score tracking and result screen per round
- Game-over summary screen
- Version badge displayed in bottom-left corner
