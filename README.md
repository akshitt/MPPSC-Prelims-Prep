# MPPSC Prelims Prep

Live online-only PWA for MPPSC SSE Prelims: **https://akshitt.github.io/MPPSC-Prelims-Prep/**

100% static web app (HTML + D3/TopoJSON + 173 visually audited Wikimedia WebP photos). Installable on laptop & mobile via Chrome/Safari with zero device data caching (network-only Service Worker).

## File Map
- `index.html` (~1.79 MB) — Main **5-pillar app** (`Practice`, `Atlas`, `Vault`, `Memory`, `Mastery`) with sub-mode strips covering all 11 views: **Jumpstarter (4-Day)**, **Syllabus (10 / 175 Keywords · 1,268+ Fact Rows · 503 Traps)**, **PYQ Bank (900)**, **Theme Bank (450)**, **2027 Drill (25)**, **Trap Arena (24)**, **Trends & Radar** (with Stats & JSON Backup), **Data Bank (12)**, **MP Vault (23)**, **MP Map (55)** (full-width canvas, horizontal collapsible Themes + inline Legend bar, floating overlay Dossier), and **Drainage (8)**. Styled in a **Gond & Bhimbetka Tribal Illuminated** theme (`Fraunces` + `Plus Jakarta Sans`, sandstone/geru/sal-forest/brass palette, Maheshwari geometric trim, tribal medallion & compass rose). Includes a **Global Command Palette** (`#cmdPaletteModal`). **Warning: large data-embedded file — inspect/patch via Python scripts, do not `read_file` in full.**
- `thematic-notes.html` (~1.16 MB) — Standalone consolidated Pastel Comic notes page covering all **30 recurring themes** & **450 interactive MCQs**, linked from **Vault → Thematic Notes · 30** (opens in a new tab).
- `manifest.webmanifest` — Full mobile + desktop PWA manifest with shortcuts, icons & screenshots.
- `sw.js` — Network-only Service Worker (purges legacy caches on activate; zero CacheStorage).
- `.nojekyll` — Disables Jekyll on GitHub Pages.
- `assets/images/*.webp` — 180 verified local assets (`55/55` unique district lead images + `8` zero-overlap vector `drainage_*.webp` tributary maps).
- `assets/vendor/` — Local `d3.min.js`, `topojson-client.min.js`, and `mp-topo.js` (`window.MP_TOPO_LOCAL`).
- `assets/icons/` — Supersampled PNG icons (`192`, `512`, `512-maskable`, `apple-touch-icon`, `favicon`).
- `assets/screenshots/` — Real desktop (`1280x800`) & mobile (`390x844`) PWA Rich Install screenshots.

## Data Structures (inside `index.html`)
- `DATA` — `{ units[10], pyqs[900], predicted[25], traps[24], tables[12], districts[55], mapQuiz[25], mpGkTrend[9], isfrVisual[5], mapExtra, vaultCards[23] }` (`mapExtra` includes `MP_RIVERS[9]`, `MP_RANGES[4]` for Vindhya/Kaimur/Satpura/Maikal, and `MAP_PINS[51]`). Also defines `MP_PESA_DATA[20]` (`cov: Full|Partial`, `tribe`, `note`) powering the **PESA (20)** MP Map theme (5 Full + 15 Partial = 20 notified districts / 89 blocks; notes Pandhurna 2023 split).
- `THEME_META` (30 themes) & `THEME_BANK` (450 original PYQ-inspired MCQs, 15/theme).
- `IMG_CATALOG` (216 entries), `VAULT_IMAGES` (all 23 Vault cards), `DISTRICT_IMAGES` (55/55), `RIVER_IMAGES` (11), `ENTITY_IMG_RULES` (190 rules, revealed-only thumbnails on PYQ/Theme Bank/Drill/Traps).
- `JUMPSTARTER_DATA` — 4-Day interactive workbench (Days 1–3 zoomable D3 maps + Day 4 pure filterable Polity workbench; zero pen diagrams).
- `SYLLABUS_MP_MAP` (175 keywords, 788 quick-pills, 1,268 structured dossier rows, 503 traps) — Each entry has `pills[{t,c}]`, `rows[{l,c,x}]` (`c`: `core|time|geo|mp`), and `traps[]` using inline `{{m:}}`/`{{y:}}`/`{{p:}}`/`{{t:}}` tags rendered by `formatSylPills()`.
- `DRAINAGE_DATA` (8 major rivers: Narmada, Chambal, Betwa, Son, Tapti, Mahi, Sindh, Ken) — Verified upstream→downstream `rbt[]`/`lbt[]` arrays, `rbtMnem`/`lbtMnem`, basin filters (`west|yamuna|ganga`), prelims `facts[]`, and click-to-zoom lightbox pointing to `assets/images/drainage_<slug>.webp`.
- `localStorage` key: `mppsc_master_v1` (includes `sylStudied`).
