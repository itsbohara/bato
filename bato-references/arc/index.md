# Arc.net Feature Reference Library

Captured on **2026-12-07** from `https://arc.net/` using `browser-harness` (Chrome CDP, 2x Retina element captures + full-page capture).

> **Context:** As of December 2026, `https://arc.net/` is The Browser Company's **"A farewell to Arc"** page (shutting down Arc on December 22, 2026) and showcases Arc's core signature features as live interactive browser-UI mockups showing how they map to Dia. All 6 feature showcases, interactive states, theme palettes, announcement letter, timeline, and FAQs are preserved below as UI/UX reference for **Bato**.

---

## Quick Index of Captured Screenshots

| # | File | Section / Feature | State / Notes |
|---|---|---|---|
| 00 | `screenshots/00-full-page-arc-net.png` | Full Page | Complete top-to-bottom capture of `https://arc.net/` |
| 01 | `screenshots/01-hero.png` | Hero | "A farewell to Arc" banner + team signatures |
| 02 | `screenshots/02-announcement-expanded.png` | Announcement | Full expanded farewell letter |
| 03 | `screenshots/03-timeline.png` | Timeline | Oct 22 / Nov 23 / Dec 22 deprecation milestones |
| 04 | `screenshots/04-move-to-dia-intro.png` | Feature Nav | "Bring your Arc setup to Dia" header + 6 feature anchor pills |
| 05 | `screenshots/05-feature-spaces-profiles-personal.png` | **Spaces → Profiles** | `Personal` profile active (pinned grid, Spotify active, Read Later, Road Trip folder) |
| 06 | `screenshots/06-feature-spaces-profiles-work.png` | **Spaces → Profiles** | `Work` profile active (Slack/GitHub/Notion/Figma/Calendar/Gmail favorites, H2 Launch folder) |
| 07 | `screenshots/07-feature-themes-blue-default.png` | **Themes** | Default `Blue` theme + 8-swatch picker + intensity dial (`5` / up to `11`) |
| 08a | `screenshots/08-feature-themes-green.png` | **Themes** | `Green` theme (`#3eb489` / `#c8e8ad`) |
| 08b | `screenshots/08-feature-themes-purple.png` | **Themes** | `Purple` theme (`#5f5b9e` / `#e2bebf`) |
| 08c | `screenshots/08-feature-themes-orange.png` | **Themes** | `Orange` theme (`#d87249` / `#ffd1b1`) |
| 08d | `screenshots/08-feature-themes-neutral.png` | **Themes** | `Neutral` theme (`#e3e6ec` / `#d3cdd6`) |
| 09 | `screenshots/09-feature-folders-expanded.png` | **Folders → Nestable Tab Groups** | All top-level groups expanded (`Road Trip`, `Reading List`, `Playlists`) |
| 10 | `screenshots/10-feature-folders-collapsed.png` | **Folders → Nestable Tab Groups** | `Road Trip` collapsed, revealing nested `Playlists` → `Jazz` sub-group card |
| 11 | `screenshots/11-feature-sidebar.png` | **Sidebar** | Vertical tab sidebar layout + `⌘/Ctrl + S` toggle hint |
| 12 | `screenshots/12-feature-pinned-tabs.png` | **Pinned Tabs & Favorites** | Top favorite icon tiles + pinned tab row + custom-named tabs below divider |
| 13 | `screenshots/13-feature-air-traffic-control.png` | **Air Traffic Control → Link Rules** | Modal sheet showing `Domain contains github → Open in Work`, `figma → Work`, `+ Add Rule` |
| 14 | `screenshots/14-faq-collapsed.png` | FAQ | All 8 FAQ questions overview |
| 15 | `screenshots/15-faq-expanded.png` | FAQ | Expanded FAQ item visual reference |

Open `gallery.html` in any browser to browse all screenshots visually.

---

## Arc Features Documented on `https://arc.net/`

### 1. Spaces → Profiles (`#profiles`)
- **Headline:** *Your Spaces are now Profiles*
- **Copy:** "They come over to Dia with all your info. Use Profiles for work, personal browsing, and everything in between. Swipe between them to switch contexts just like in Arc."
- **Observed UI details:**
  - Profile switcher dropdown next to traffic lights (`Personal ⌄` / `Work ⌄`).
  - Distinct 2x3 Favorites grid per profile (e.g., Personal: Gmail, Calendar, Notion, Figma, Reddit, NYT; Work: Slack, GitHub, Notion, Figma, Calendar, Gmail).
  - Separate pinned tabs, folders, and open tabs per profile.
  - Bottom profile indicator dots for swiping/switching.
- **Screenshots:** `05-feature-spaces-profiles-personal.png`, `06-feature-spaces-profiles-work.png`

### 2. Themes (`#themes`)
- **Headline:** *Give every Profile its own color*
- **Copy:** "Pick a theme for each Profile, so work and personal look different at a glance. Then turn the dial to take it from a subtle wash all the way up to 11."
- **Observed UI details:**
  - Floating pill bar with 8 color swatches (primary + secondary tint pairs):
    1. `neutral`: `#e3e6ec` / `#d3cdd6`
    2. `green`: `#3eb489` / `#c8e8ad`
    3. `blue` (default): `#3a88c4` / `#cfefe9`
    4. `purple`: `#5f5b9e` / `#e2bebf`
    5. `yellow`: `#e3ac38` / `#f9e6c0`
    6. `pink`: `#d37b8b` / `#d4d5f0`
    7. `red`: `#c1575c` / `#fcd098`
    8. `orange`: `#d87249` / `#ffd1b1`
  - Tactile rotary intensity dial (`0`–`11` with LCD readout, default `5`) controlling chrome wash strength.
- **Screenshots:** `07-feature-themes-blue-default.png`, `08-feature-themes-green.png`, `08-feature-themes-purple.png`, `08-feature-themes-orange.png`, `08-feature-themes-neutral.png`

### 3. Folders → Nestable Tab Groups (`#folders`)
- **Headline:** *Your Folders are now nestable Tab Groups*
- **Copy:** "They import from Arc with their tabs inside. Drag one Tab Group into another to nest it, just like Folders inside Folders in Arc."
- **Observed UI details:**
  - Collapsible group rows with emoji icon, title, and chevron (`⌄` expanded / `>` collapsed).
  - Tinted rounded container card around expanded group items (e.g., lavender card for `Road Trip`, mint card for `Playlists`).
  - Nested sub-group (`🎷 Jazz`) rendered inside parent group (`🎸 Playlists`) with indented nested card border.
- **Screenshots:** `09-feature-folders-expanded.png`, `10-feature-folders-collapsed.png`

### 4. Sidebar (`#sidebar`)
- **Headline:** *Keep your tabs in the Sidebar*
- **Copy:** "Choose Sidebar tabs for the familiar vertical layout. Keep your tabs close by, or hide the sidebar with `⌘`/`Ctrl` + `S` when you need to focus."
- **Observed UI details:**
  - Vertical sidebar on the left with top Favorites row, active tab pill, collapsible group card (`Reading List`), and unpinned tabs below.
  - Top toolbar in web pane includes sidebar toggle icon, back/forward, reload, and compact domain bar (`spotify.com`).
- **Screenshots:** `11-feature-sidebar.png`

### 5. Pinned Tabs & Favorites (`#pinned-tabs`)
- **Headline:** *Bring your Pinned Tabs and Favorites*
- **Copy:** "They come over from Arc when you import, with their custom names intact. Your everyday sites stay easy to reach."
- **Observed UI details:**
  - Top icon-only Favorite tiles (2-up or 3-up rounded cards).
  - Pinned tab rows above a subtle horizontal separator line.
  - Custom tab renaming preserved (e.g., NYT favicon titled `Morning paper`).
- **Screenshots:** `12-feature-pinned-tabs.png`

### 6. Air Traffic Control → Link Rules (`#air-traffic-control`)
- **Headline:** *Send every link to the right Profile*
- **Copy:** "Your Air Traffic Control routes come over from Arc exactly as you had them, as Link Rules. Dia also suggests new rules when you move tabs between Profiles."
- **Observed UI details:**
  - Clean modal sheet titled `Link Rules` with top-right `+ Add Rule` button.
  - Rule rows: `Domain [contains ⌄] [github]` → `↳ Open in [● Work ⌄]`.
  - Footer actions: `Cancel` / `Save`.
- **Screenshots:** `13-feature-air-traffic-control.png`

### 7. Additional Arc Features Mentioned in FAQ/Announcement Copy
- **Split View** (mentioned in FAQ #2: *"vertical tabs in the Sidebar, Spaces (now called Profiles), Pinned Tabs, Folders, and Split View"*)
- **Arc Data Export** (macOS: `Arc > Settings > Advanced > Export Data`; Windows: `Ctrl+, > Advanced > Export Spaces and tabs > Export Data`)

---

## Raw Extracted Data
- `arc_home_dump.json`: Full DOM dump (headings, links, buttons, images, body text)
- `extracted_content.json`: Full farewell announcement letter and all 8 FAQ questions & answers
