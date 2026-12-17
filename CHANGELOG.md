# Orach — Changelog

Versioning: Semantic Versioning (MAJOR.MINOR.PATCH). Early versions (2.x) used a simpler scheme (+0.1 small / round up for big).

## 7.9.1
- Fixed **Before / Next in watch order** on title pages. A title that also has a card in The Defenders Saga took the Saga card's `order` (`dvData` used the lowest `order` of every card in the group), so Spider-Man: No Way Home (27 → 14), She-Hulk, Echo, Agatha All Along and Spider-Man: Brand New Day were placed among Phase 1–3 titles. `dvData` now only counts cards from the title's own section. Season-parent shows (Daredevil, Jessica Jones, Luke Cage, Iron Fist, The Punisher) keep their position. The same fix corrects these titles' position anywhere else the shared watch order is used (Home "start" picks, Discover).

## 7.9.0
- Removed **Friends' pulse** from Home, with its CSS and JS (`hmPaintPulse`, `hmAgo`, `.hm-pl*`). Ratings and comments on title pages are unchanged.

## 7.8.0
- Removed from Home: **Surprise me, with rules** and **Collections**, with their CSS and JS (`hmRoll*`, `hmChips`, `hmCollections`, `hmPaintCols`). Discover's own "Surprise me" button is unchanged.
- **Friends' pulse** stays; it shared a row with the roll card and is now its own full-width section (hidden when there are no ratings).

## 7.7.0
- **Home rebuilt.** The old Home (a title and three universe tiles) is replaced by a discovery page. It is built only from data that exists: the catalog, friends' ratings, your own ratings, and titles opened on this device. It paints from the catalog before any request is made.
- **Tonight's feature** (hero): one title with a large poster and a blurred copy of it as atmosphere (no backdrop images exist in the data sources), universe / year / format / phase, its place in the watch order, catalog description, and the IMDb score, friends' average and your own rating when they exist. The pool is the 8 highest IMDb scores; once you have rated something it becomes the highest IMDb scores you have not rated yet. The first pick changes daily; "Next pick" and the dashes step through the pool. "Add to Compare" uses the existing Compare tray.
- **Start anywhere**: the three universe doors keep the intro-video zoom (`selectFranchiseIntro`) and the "N of M rated" bar for signed-in users, and now also show the first title of the watch order (guests) or your next unrated one (signed in), which opens its title page.
- **Recently opened**: titles opened on this device (new `orach_recent` key in localStorage, last 12, never sent anywhere); hidden when empty, with a Clear link. `openDetail` records the id.
- **Surprise me, with rules**: universe, format and score filters (plus "skip titles I've rated" when signed in), live match count, a short roll animation (instant with reduced motion) and a result card with poster, meta, description and Open / Roll again.
- **Friends' pulse**: the five latest ratings (user, score, title, relative time, comment excerpt; comments containing spoiler markup are not shown), with totals. Hidden when there are no ratings.
- **Collections**: up to four shelves defined by checkable rules (top shelf, fresh releases, hidden gems and friends' favorites when ratings exist, box-office giants, the director with the most films). Each opens Discover with the matching preset (or a director search) or the Rankings box-office board.
- **Instruments**: live previews of Rankings (friends' top 3 once titles have 2+ ratings, otherwise IMDb top 3), Compare (the first ready-made matchup) and My stats (rated count, average; a Sign in button for guests).
- Performance: sections below the first screen are built when they get near the viewport (placeholders keep their height, so nothing jumps); posters load only when visible, 3 at a time, using the existing poster cache and `fetchPoster`; ratings are requested at most once and only if nobody else loaded them; unchanged sections are not redrawn.
- Removed: the old Home markup and CSS (`.home-*`, `.franchise-select-*`, `.t-*`), `updateHomeProgress`, the `body.on-home` toggle, and the now unused `images/home-bg.jpg`. New code: "ORACH 7.7 — Home" CSS block and the `HOME (7.7)` JS block (`hm*` functions).
- Not verified from the sandbox: real OMDb posters, real Supabase ratings, the Bebas Neue font, and the intro video (headless Chromium cannot play it). Renders used the local catalog with mocked ratings (test harness only, nothing mocked ships).
## 7.6.0
- **Title page rebuilt** (the page that opens from any card). New header: large poster with a blurred copy of it as atmosphere (no backdrop images exist in the data sources), universe / phase / position in the watch order, year, type, runtime and age rating, the catalog description, and actions: Rate, Compare, Share (native share sheet on phones, otherwise copies the link), Trailer (opens a YouTube search; there is no trailer data) and, once OMDb answered, View on IMDb. Two score blocks that are never mixed: **Orach** (friends' average, count, rank among rated titles, your score, gap vs IMDb) and **External** (IMDb with votes, Rotten Tomatoes, Metascore).
- "Before / Next in watch order" strip at the bottom of the header (same ordering rule as the franchise pages, the Defenders Saga last), sticky section bar (Overview, Details, Ratings, More like this).
- Details: director (opens Discover filtered by that name), writers and cast (name chips that search IMDb), genres, release date, language, country, awards, production, and the box-office fields the catalog already had. Missing fields are left out; loading shows skeletons; failed or rate-limited OMDb requests show a Retry. Seasons of a show are listed on its page.
- Ratings: tappable 1-10 scale kept in sync with the existing decimal input (same validation, same save / edit / delete code), score distribution chart and a sort (newest / highest / lowest) for the friends' list. Usernames in the list are now escaped.
- More like this: rest of the phase, more from the same director, similar IMDb score (same universe and format, within 0.4). Posters for these rows load only when scrolled into view; cached posters appear at once.
- The page paints immediately and ratings refresh afterwards (before, the previous page stayed on screen until Supabase answered); a form being typed in is never replaced by that refresh.
- Code: new title-page block (`TP*` functions, `openDetail`, `renderDetail`) replaces the old `renderDetail`; old `.detail-*`, `.score-card`, `.rate-section`, `.comment-*` CSS removed and replaced by one `ORACH 7.6` block. `cmpNorm` also keeps writers, release date, IMDb id, awards and production, and `CMP_META_V` went 1 to 2, so Compare's cached OMDb data is fetched once more. What's new has a new entry.
- Not verified from the sandbox: real OMDb / Supabase data and fonts (renders used mocked OMDb), and whether OMDb serves the larger `_SX640` poster (the page falls back to the 300px one if not).
## 7.5.0
- **Rankings rebuilt.** The old Orach Top 50 (friends' average only, logged-in users only, 50 posters requested at once, no tie rule) is replaced by six boards, each ranked by one real metric that the page states: **Friends' picks** (average Orach rating), **IMDb** (catalog score, external), **Box office** (worldwide gross or opening weekend, Marvel films only, catalog figures), **Most rated** (number of Orach ratings, activity on Orach only), **Friends vs IMDb** (Orach average minus IMDb, higher or lower direction) and **Most divided** (highest minus lowest Orach rating, 2+ ratings). Orach values are gold, external values blue; no metric is shown under another's name. There is no "trending" board because Orach has no external popularity data.
- Ranking rules: equal values share a position (standard competition ranking, marked "="); ties are listed by rating count, then IMDb score, then A-Z; filtered views are ranked again from #1 and the full-board position is shown in the "Why this rank" panel. Titles without the board's data are counted as "not ranked", never given a made-up value. Friends' average is not rounded before ranking and is shown with up to 2 decimals so equal-looking scores really are equal.
- Page: board tabs, a strip that says what is measured (source tag, sentence, counts, expandable "How this ranking works"), filters (universe with live counts, movie/series, decade, minimum ratings 1/2/3+, direction/measure where relevant), spotlight for the top three, then List (expandable "Why this rank" with neighbours, Orach / IMDb / box-office / your own rating and quick Open / Compare), Posters or Table layouts. Rows load 25 at a time; posters are requested only for rows on screen (4 at a time, existing caches). Shareable links such as `#rankings?b=gap&s=down&u=marvel&d=2010`.
- Fixes: the page no longer needs a signed-in user (ratings are loaded once if nobody loaded them yet); the old list could include hidden season entries separately. Single-rating averages are marked with a dashed chip.
- Code: new `RK` block replaces `renderRankings` / `renderRkRest` / `setRkView`, old `.rk-*` CSS removed, `showPage` and What's new updated. Layout choice migrates from the old `orach_rk_view` key.
## 7.4.0
- New **Compare** page (sidebar item after Discover; sixth tab on phones). Pick 2–4 titles and see them side by side. Selection is kept in `localStorage` (`orach_cmp`) and in the link (`#compare?t=1,3,4`, invalid ids are ignored); "Copy link" shares it.
- Ways in: search box with suggestions (same director, top-rated in the same universe; keyboard: arrows/Enter/Esc), the small + on poster cards (Franchise pages and Discover), a Compare button on title pages, ready-made matchups on the empty state (best film per universe, same director, oldest vs newest, friends' favourites when ratings exist). A tray shows the current selection on other pages. Titles can be removed or replaced in place; a fifth title is refused with a message.
- Content, only from real data: catalog (year, type, universe, director, IMDb score, box office for Marvel films), ratings on Orach (friends' average with rating count, your own rating) and OMDb (runtime, genres, cast, language, country, age rating, Metascore, Rotten Tomatoes, IMDb votes, award wins/nominations). External scores are tagged *External*, Orach ratings *Orach*.
- Presentation: written summary generated from the values (no invented text), per-category bars on a fixed scale with the leader marked (ties and single values never mark a leader), equal-weight "categories led" tally that highlights its categories on click, release timeline, shared directors/cast/genres/language/country highlighted. Runtime shows no winner on purpose. Sticky legend on scroll, phone layouts for 2–4 titles.
- OMDb use: one request per selected title (two for movies when the year-specific lookup misses), cached 30 days in `localStorage` (`cmp_meta_<id>`); a result whose year differs by more than 1 (3 for series) is discarded as a different title. Quota/network errors are not cached and show a Retry banner; "not found" is cached. Suggestions never fetch posters.
- `index.html`: new `COMPARE` block, `page-compare`, tray, card buttons, `showPage`/`init` hooks, Discover card keyboard handling ignores keys from inner buttons, What's new entry.
## 7.3.0
- **Personal Stats redesign.** The old "My profile" page (a plain list of rated titles) is now **My Stats** (menu item "My stats"), a dashboard computed only from the catalog (`MOVIES`) and the `ratings` table. Nothing is estimated: Orach has no "watched" data, so there is no watch time, and genre / cast / runtime are not in the catalog, so no favourite genre or actor.
- Overview: progress ring (rated / catalog, seasons that share a title page count once, coming-soon titles excluded), average and median score, your average gap versus everyone else's average on the same titles (needs titles others rated; the verdict sentence appears from 3 shared titles) and versus IMDb (only titles with an IMDb score).
- Sections: score histogram (click a bar to filter the list), progress and averages per universe plus phase chips (✓ when a phase is complete), highlights (favourite, lowest, biggest positive / negative gap versus others), directors you rate highest (>= 2 rated titles), average by release decade (>= 2 decades), activity by month, milestones with progress. Sections without enough data show a short hint instead of empty charts.
- Dates are when a rating was last saved (editing a rating moves it); the page says so. The list of all ratings keeps its old behaviour and gains universe chips and sorting (recent, highest, lowest, biggest gap, A–Z).
- Empty state (no ratings) points to Discover. No new dependencies, no database change; code reuses `dvData()` for the de-duplicated title list. `RELEASES` has a new entry.
## 7.2.0
- New **Discover** page (sidebar item between Star Wars and Rankings; fifth tab on phones). It filters the whole catalog (131 unique titles; seasons that share a title page count once, coming-soon titles are left out) in the browser, so changing a filter makes no network request.
- Filters (all combine): universe (multi-select, with live counts), movie/series, release year range, IMDb score range, friends' average rating (min), "Overlooked" (0–1 friend ratings), and for signed-in users "Not rated / Rated by me". Text search covers title, director, phase and year. Only metadata that exists in the catalog is offered: genre, country, language and runtime are not in the data (OMDb would need one request per title, against a shared daily quota), so those filters were deliberately left out.
- Friends' rating filters/sorts and the "Hidden gems", "Friends' favorites" presets appear only when ratings were loaded and exist; "Not rated by me" only when signed in.
- Sort: IMDb, friends' rating, most rated on Orach, newest, oldest, A–Z, watch order. Quick picks set the same controls the panel shows (clicking an active one clears it). Active filters show as removable chips with Clear all; counts per universe/type ignore their own filter so you see what a click would give.
- Empty state suggests which single filter to drop to bring titles back. Surprise me opens a random title from the current results. Copy link shares the view as `#discover?u=marvel&t=series&r=7.5-8.7` (state is kept in the URL with `replaceState`, no history spam; invalid or unavailable values are ignored).
- Results show 24 at a time ("Show more"); posters are fetched only for cards on screen, one request per title (in-flight requests are shared), using the existing poster caches. Cards are keyed, so dragging a slider does not re-create or flash them.
- Desktop: sticky filter panel on the left. Tablet/phone (<= 1100px): a Filters button opens a bottom sheet (Esc, backdrop, X, focus kept inside). `index.html` changes outside the new page: nav items, `showPage`, `restoreFromLocation` (ignores `?query` in the hash), What's new entry.
## 7.1.0
- New "What's new" panel: a "What's new" item above the account card in the sidebar (a sparkle icon in the top bar on phones) opens a drawer on desktop and a bottom sheet on phones (close with the X, a click outside, Esc, or by dragging the sheet down). The latest release is shown as a highlighted card; earlier releases sit on a timeline as collapsed cards (version, relative date such as "6 days ago" with the full date on hover, headline) that expand to show the changes, each tagged New / Improved / Fixed / Removed.
- A gold "New" marker appears next to the trigger when there is a release the visitor has not opened yet ("2 new" if several); it disappears after opening the panel. The last seen version is kept in `localStorage` (`orach_wn_seen`), so nothing is stored on the server.
- Release data lives in one `RELEASES` array at the end of the script (newest first, instructions in the comment above it); a console warning appears if its newest version differs from the `app-version` meta tag. It lists only real releases with their git dates (7.1.0, 7.0.1, 7.0.0, 6.1.3); older versions have no verifiable dates and are left out.
- Accessible: dialog role, focus moves into the panel and returns to the trigger on close, Tab is kept inside, reduced-motion respected. No new dependencies, no backdrop blur.
## 7.0.1
- DC logo on the Home tile: the logo is bigger (68px desktop / 56px phone) and `logos/dc.svg` now has a white disc behind it, so the "DC" letters are filled white instead of showing the dark background through the cut-outs.
- Comments: new spoiler tags. Wrap text in `||like this||` (or select text and press the new "🙈 Spoiler" button under the comment box); it shows as a hidden bar on the title page and is revealed by clicking it. No database change (the markup is stored inside the comment text).
- Security fix found while adding spoilers: comment text is now HTML-escaped before it is shown, and when it is put back into the edit box. Before, a comment containing HTML would have been rendered as HTML.
- Removed the whole download feature: the "Download" block on title pages, the "Manage downloads (admin)" menu item and page, the GitHub-API code behind them (`GH_*` constants, `data/downloads.json` loading/saving) and their CSS. The site no longer reads or writes anything on GitHub.
## 7.0.0
- Official release of the "cinema ledger" redesign (merged from the `redesign` branch into `main`). The previous design (6.1.3, iOS "Liquid Glass" theme) is preserved on the `old-design` branch.
- Summary of what changed since 6.1.3 (details in the 7.0.0-beta.1 – beta.19 entries below): fixed left sidebar on desktop and solid bottom tab bar on phones; search pill at the top right; Home with three universe tiles (Marvel, DC, Star Wars) with logos, background image and rated-progress bars; numbered poster cards with a ★ site-average chip and All / Movies / Series / Unrated chips; DCAMU merged into DC as a tab; redesigned title page, Rankings (Orach Top 50 only, Grid / Wide / Table views), Profile, Sign in / Register, admin pages, dialogs and toasts; per-season posters for The Defenders Saga; Supabase Auth with hashed passwords; the whole old glass theme and old navigation code removed.
- No functional changes compared with 7.0.0-beta.19 — this entry only drops the `-beta` suffix.
## 7.0.0-beta.19
- Daredevil: Born Again – Season 2 is no longer marked "coming soon": its card is now a normal, clickable card (opens the Born Again page and shares its rating with Season 1).
## 7.0.0-beta.18
- The Defenders Saga: every season card now has its own poster (Daredevil S1–S3, Jessica Jones S1–S3, Luke Cage S1–S2, Iron Fist S1–S2, The Punisher S1–S2, Daredevil: Born Again S1–S2). Posters are stored in `images/posters/` (500px WebP). Catalog entries can have an optional `poster` path; when present OMDb is not queried for that card. The title page of a multi-season show still uses the series poster.
## 7.0.0-beta.17
- Page headings now sit the same distance from the sidebar on every page except Rankings: Profile, Fix Ratings and Manage Downloads use the same centred 1500px wrap as Marvel / DC / Star Wars (their lists and toolbars keep the old 960px width), and the title page (back button, poster) uses it too (its content keeps the 1080px width). Sign in and Home stay centred; Rankings unchanged.
## 7.0.0-beta.16
- Accounts now use Supabase Auth: passwords are hashed by Supabase (bcrypt) and the site no longer reads or writes passwords in the `users` table. A username is mapped to an e-mail of the form `<hex(username)>@orach.local`; sign-in uses a real session (`signInWithPassword`) instead of the username kept in `localStorage`. Existing users were migrated with their current passwords. New passwords must be at least 6 characters.
- Ratings are saved with the signed-in user's `user_id` (needed for the row-level security rules that come with the 7.0.0 release). Row Level Security itself is NOT enabled yet.
## 7.0.0-beta.15
- Search: removed the rectangular focus outline inside the pill (the pill's gold border is the only focus indicator now). The search input now lives in its own `<form>` with a non-credential name and `type="text"`, so Chrome no longer groups it with the login fields and should stop offering saved passwords on it. Removed the old readonly-until-focus trick.
## 7.0.0-beta.14
- Rankings: switching Grid / Wide / Table no longer rebuilds the whole page. Only the list below the switch is redrawn; the top 3 stay untouched, so they no longer blink.
## 7.0.0-beta.13
- Rankings: content block is now centered in the page area instead of sticking to the left (Profile and other pages unchanged).
## 7.0.0-beta.12
- Rankings: added a Grid / Wide / Table switch (same chip style as the franchise pages) for ranks 4–50. Grid = numbered poster cards (default), Wide = large rows with poster and score bar, Table = compact rows without posters. The choice is remembered per browser.
## 7.0.0-beta.11
- Rankings redesigned to match the rest of the site: top 3 as big poster cards with a large rank number (gold frame for #1) and a ★ chip, ranks 4–50 as a numbered poster grid (same cards, number badge and ★ score as the franchise pages). On phones the top 3 become compact rows and the grid is 2 columns. Replaced the old list-row markup/CSS of Rankings (the `.rank-*` rows stay only for Profile).
## 7.0.0-beta.10
- Removed the "IMDb Animations Top 50" section completely: its tab, the list, the random-pick dice button and dialog, the `ANIME_TOP50` data, all related JS functions and CSS (including the now-unused tab and dialog styles and keyframes). Rankings now shows only the Orach Top 50 (ranked by your friends' ratings).
## 7.0.0-beta.9
- VisionQuest is out (all 8 episodes aired, finale Nov 10, 2026): removed the "coming soon" flag so it is a normal rateable card with its own title page, set the year to 2026, removed "Coming soon —" from the description and added an IMDb score (7.8, approximate — to be confirmed). It now counts in the Marvel "N of M rated" progress.
## 7.0.0-beta.8
- DCAMU now lives inside DC: the DC page has two big tabs, DCU (live action) and DCAMU (animated, by arc), each with its own progress bar and rated count; the filter chips (All / Movies / Series / Unrated) and rows follow the selected universe, and the page glow tints blue or purple. Removed the separate DCAMU page, its sidebar item, its phone tab and its Home tile (Home now has three tiles; the DC tile's progress counts DCU + DCAMU). Old `#dcamu` links and search results still work and open DC on the DCAMU tab.
## 7.0.0-beta.7
- Home: background image (Avengers: Doomsday artwork, `images/home-bg.jpg`, resized to 2048px / ~165 KB) behind the universe tiles, with a dark gradient so the heading and tiles stay readable. Only shown on Home.
## 7.0.0-beta.6
- Home: the Marvel, DC and Star Wars logos now sit on their universe tiles (new files in `logos/`; the DCAMU tile uses the DC logo). The Star Wars file had a black backing rectangle that was removed so the lettering sits on the tile.
## 7.0.0-beta.5
- Redesigned the remaining pages in the same language (solid surfaces, pill buttons, big Bebas headings): Rankings and Profile (numbered rows, larger posters, score pills), Sign in / Register, admin tables and the GitHub-token gate, dialog (random pick) and toasts. The old rules for these were replaced, not overridden.
- Franchise pages: ★ site-average chip on each poster, and an "Unrated" filter next to All / Movies / Series (titles you haven't rated yet).
- Home: when signed in, each universe tile shows a progress bar and "N of M rated".
- Cleanup: removed CSS for classes that no longer exist in the page, darker-text token raised for readable contrast, global keyboard focus ring.
## 7.0.0-beta.4
- Search box no longer triggers the browser's saved-password dropdown: it's now a real `type="search"` field (name `q`, read-only until focused, password-manager opt-outs), and the sign-in / register / admin-token fields declare their real `autocomplete` roles so the browser stops guessing that the search field is a username field.
## 7.0.0-beta.3
- Cleanup: removed the whole old glass theme and the code of the previous navigation instead of layering the redesign over it. Gone: glass tokens/blur/inner highlights everywhere (panels are now solid), the sliding + draggable nav indicator, the Rankings sub-tab indicator, the floating liquid-glass mobile tab bar and its drag logic, the old collapsible search states, the old home picker styles. New: one `.nav-item` list (sidebar on desktop), search always visible top right (icon opens it on phones), solid bottom tab bar on phones, a single place that sets the active nav item (`updateFranchiseTabs`).
## 7.0.0-beta.2
- Redesign now matches the concept: search moved to the top right; "Home" item added to the sidebar; account card (avatar + username / "Sign in") at the bottom of the sidebar; All / Movies / Series filter chips on every franchise page; new title page (large poster, big title, breadcrumb, scores beside the poster); The Defenders Saga now always sits last (it appeared between Phase 1 and Phase 2 because of its order values).
## 7.0.0-beta.1
- Redesign ("cinema ledger", branch `redesign`): desktop nav is now a fixed left sidebar (logo, always-open search, Marvel / DC / DCAMU / Star Wars / Rankings with franchise-colored dots, profile at the bottom); gold accent warmed up; home is four franchise tiles (DCAMU added); poster cards get rounder corners and a watch-order number; filter chips and big headings restyled. Mobile keeps its top bar + floating tab bar. All logic unchanged except search now also opens on focus.
## 6.1.3
- Fixed a stray "No titles found" box appearing under the nav on first click. The (collapsed) search input could be filled by browser autofill, which fired the search with that text and could not be dismissed. Search now ignores input while collapsed, always clears/hides on collapse, the results box is hidden via CSS unless the search is open, and the input is marked as non-autofillable.
## 6.1.2
- Nav tabs: the sliding yellow indicator is now perfectly symmetric inside its pill (equal gap on all four sides: 5px top/bottom/left/right on desktop). Fixed a 1px border offset and rounding of widths in the indicator positioning; same fix for the Rankings sub-tab indicator; drag clamp now matches the pill padding.
## 6.1.1
- Poster rows: removed the solid dark side overlays (visible hard edge, extra thin line at the row edges, and a band taller than the posters). The edge fade is now a mask on the row itself, so it blends with the background and is identical on left and right. Arrow buttons are centered on the poster area (not the titles) and no longer have a background box.
## 6.1.0
- Mobile: new navigation. Top bar = logo + search + profile. Section tabs (Marvel / DC / DCAMU / Star Wars / Rankings) moved to a floating liquid-glass tab bar at the bottom, with sliding indicator and drag-to-snap.
## 6.0.1
- Mobile: version badge no longer floats over posters (sits under the nav).
## 6.0.0
- Mobile responsive pass: nav, home picker, poster rows (~2.4 cards/row), stacked detail page, smaller headings, modals/admin tweaks.
## 5.2.0
- The Defenders Saga rebuilt season-by-season (21 cards, user-defined order). Seasons of one show share a single detail page + ratings (`detailId`); parent records hidden from the grid (`hidden:true`) and from global search.
## 5.1.1
- Box office moved from tags into a single box at the left of the score boxes (Opening weekend + Worldwide gross).
## 5.1.0
- Added opening-weekend (domestic) and worldwide gross for 55 Marvel theatrical films (`openingWeekend`, `worldwideGross`). Series have none. Brand New Day marked "still in theaters".
## 5.0.3
- Fixed page horizontal jump between pages with/without scrollbar (`scrollbar-gutter: stable`).
## 5.0.2
- Custom site-styled scrollbar replaces browser default.
## 5.0.1
- Fixed broken top nav (CSS Grid attempt) — reverted to flexbox.
## 5.0.0
- Database migrated Firebase Firestore -> Supabase (tables `users`, `ratings`, RLS off). Separate one-time tool `migrate-to-supabase.html` copies old data.
## 4.1.1
- Attempted grid-based nav indicator (later reverted in 5.0.1).
## 4.1.0
- Draggable nav indicator (grab, drag, snaps to nearest tab). Stronger glass effect. Fixed poster hover shadow clipping. Font-load resync for indicator.
## 4.0.0
- iOS "Liquid Glass" theme applied site-wide (nav, search, dropdowns, cards, modals, admin). Switched to SemVer.
## 3.1
- "Punisher: One Last Kill" released (no longer Coming Soon).
## 3.0
- Download links: section on each title page; owner-only admin panel (GitHub token) saving `data/downloads.json` to the repo.
## 2.5
- Visible version badge bottom-right.
## 2.3 (baseline)
- Marvel phases split into Movies/Series, Phase 6, DCAMU section (26 titles, 2 arcs).
- Home page with Marvel/DC/Star Wars picker, zoom + opening video (`videos/*-intro.mp4`), poster-row layout (horizontal, arrows).
- Rankings: Orach Top 50 + IMDb Animations Top 50 (view-only) with random dice.
- Profile menu, owner-only "Fix ratings" admin, global search, glass-style nav pill with search icon.
- Page persists on refresh; poster cache in localStorage (OMDb quota).
- Ambient visual polish (glow, shimmer headings, staggered lists).
