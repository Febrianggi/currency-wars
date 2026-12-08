# Changelog

**English** · [Bahasa Indonesia](CHANGELOG.id.md)

Commit-by-commit change history and modified files in this repository (newest first).

Status legend: `A` Added · `M` Modified · `D` Deleted · `R` Renamed

## Contents

- [2026-12-08 — Readable chart dates on phones and coin cursor](#2026-12-08-readable-chart-dates-on-phones-and-coin-cursor)
- [`948350f` · 2026-12-07 — Standardize circular theme toggle in control pill and expand changelogs](#948350f-2026-12-07-standardize-circular-theme-toggle-in-control-pill-and-expand-changelogs)
- [`1e93d16` · 2026-12-06 — Add bilingual per-commit changelogs and link from READMEs](#1e93d16-2026-12-06-add-bilingual-per-commit-changelogs-and-link-from-readmes)
- [`347b2e1` · 2026-12-06 — Update XE exchange rates](#347b2e1-2026-12-06-update-xe-exchange-rates)
- [`5b4086b` · 2026-12-05 — Update XE exchange rates](#5b4086b-2026-12-05-update-xe-exchange-rates)
- [`639d613` · 2026-12-04 — Update XE exchange rates](#639d613-2026-12-04-update-xe-exchange-rates)
- [`eb2f31d` · 2026-12-03 — Update XE exchange rates](#eb2f31d-2026-12-03-update-xe-exchange-rates)
- [`cbb72fd` · 2026-12-02 — Update XE exchange rates](#cbb72fd-2026-12-02-update-xe-exchange-rates)
- [`52bfe2a` · 2026-12-01 — Update XE exchange rates](#52bfe2a-2026-12-01-update-xe-exchange-rates)
- [`2ddb954` · 2026-11-30 — Update XE exchange rates](#2ddb954-2026-11-30-update-xe-exchange-rates)
- [`e4556a5` · 2026-11-30 — Clean dead dashboard code and support Global Data workbooks](#e4556a5-2026-11-30-clean-dead-dashboard-code-and-support-global-data-workbooks)
- [`2841548` · 2026-11-29 — Update XE exchange rates](#2841548-2026-11-29-update-xe-exchange-rates)
- [`c568cf4` · 2026-11-28 — Update XE exchange rates](#c568cf4-2026-11-28-update-xe-exchange-rates)
- [`542f613` · 2026-11-27 — Update XE exchange rates](#542f613-2026-11-27-update-xe-exchange-rates)
- [`3169dc7` · 2026-11-26 — Add key findings and local run guide to bilingual README](#3169dc7-2026-11-26-add-key-findings-and-local-run-guide-to-bilingual-readme)
- [`143ea20` · 2026-11-26 — Update XE exchange rates](#143ea20-2026-11-26-update-xe-exchange-rates)
- [`5592ade` · 2026-11-25 — Update XE exchange rates](#5592ade-2026-11-25-update-xe-exchange-rates)
- [`4ad6e4c` · 2026-11-24 — Update XE exchange rates](#4ad6e4c-2026-11-24-update-xe-exchange-rates)
- [`376124a` · 2026-11-23 — Update XE exchange rates](#376124a-2026-11-23-update-xe-exchange-rates)
- [`2b9b264` · 2026-11-22 — Update XE exchange rates](#2b9b264-2026-11-22-update-xe-exchange-rates)
- [`daef8fd` · 2026-11-21 — Update XE exchange rates](#daef8fd-2026-11-21-update-xe-exchange-rates)
- [`53390ed` · 2026-11-21 — Add Indonesian README and cross-language switcher](#53390ed-2026-11-21-add-indonesian-readme-and-cross-language-switcher)
- [`821573e` · 2026-11-20 — Update XE exchange rates](#821573e-2026-11-20-update-xe-exchange-rates)
- [`0a7bf1b` · 2026-11-19 — Update XE exchange rates](#0a7bf1b-2026-11-19-update-xe-exchange-rates)
- [`ab2a203` · 2026-11-18 — Update XE exchange rates](#ab2a203-2026-11-18-update-xe-exchange-rates)
- [`cdd2503` · 2026-11-17 — Update XE exchange rates](#cdd2503-2026-11-17-update-xe-exchange-rates)
- [`2137f08` · 2026-11-16 — Update XE exchange rates](#2137f08-2026-11-16-update-xe-exchange-rates)
- [`a6b51a9` · 2026-11-15 — Add mobile currency picker bottom sheet](#a6b51a9-2026-11-15-add-mobile-currency-picker-bottom-sheet)
- [`986d800` · 2026-11-15 — Fix floating control panel behavior](#986d800-2026-11-15-fix-floating-control-panel-behavior)
- [`8361a5f` · 2026-11-15 — Fix status column layout and add site favicons](#8361a5f-2026-11-15-fix-status-column-layout-and-add-site-favicons)
- [`66a4c4e` · 2026-11-15 — Update dashboard control bar](#66a4c4e-2026-11-15-update-dashboard-control-bar)
- [`e1d4bc3` · 2026-11-15 — Update XE exchange rates](#e1d4bc3-2026-11-15-update-xe-exchange-rates)
- [`8242ac0` · 2026-11-14 — Update XE exchange rates](#8242ac0-2026-11-14-update-xe-exchange-rates)
- [`1c9f9de` · 2026-11-13 — Update XE exchange rates](#1c9f9de-2026-11-13-update-xe-exchange-rates)
- [`bf813d2` · 2026-11-13 — Redesign dashboard, rename to Currency Wars, and add live XE automation](#bf813d2-2026-11-13-redesign-dashboard-rename-to-currency-wars-and-add-live-xe-automation)
- [`610c6bf` · 2026-11-07 — Trim redundant file notes in README](#610c6bf-2026-11-07-trim-redundant-file-notes-in-readme)
- [`9842208` · 2026-11-07 — Update workbook wording in README](#9842208-2026-11-07-update-workbook-wording-in-readme)
- [`ac662d9` · 2026-11-07 — Update README links and workbook layout formatting](#ac662d9-2026-11-07-update-readme-links-and-workbook-layout-formatting)
- [`2c9cac8` · 2026-11-06 — Remove placeholder URL and update workbook path in README](#2c9cac8-2026-11-06-remove-placeholder-url-and-update-workbook-path-in-readme)
- [`6bdcfab` · 2026-11-06 — Upload fallback workbook, XE fetch notebook, and updated README](#6bdcfab-2026-11-06-upload-fallback-workbook-xe-fetch-notebook-and-updated-readme)
- [`d4d159c` · 2026-11-06 — Remove earlier data.xlsx file](#d4d159c-2026-11-06-remove-earlier-dataxlsx-file)
- [`8415167` · 2026-11-06 — Remove earlier README.md before upload](#8415167-2026-11-06-remove-earlier-readmemd-before-upload)
- [`0fe6902` · 2026-11-06 — Align README file references to data.xlsx](#0fe6902-2026-11-06-align-readme-file-references-to-dataxlsx)
- [`9482774` · 2026-11-06 — Upload Colab control-chart notebook and README](#9482774-2026-11-06-upload-colab-control-chart-notebook-and-readme)
- [`acd0473` · 2026-11-06 — Remove temporary README.md](#acd0473-2026-11-06-remove-temporary-readmemd)
- [`c842964` · 2026-11-06 — Upload initial dashboard, workbook, and README](#c842964-2026-11-06-upload-initial-dashboard-workbook-and-readme)
- [`7dfb676` · 2026-11-06 — Remove initial README.md draft](#7dfb676-2026-11-06-remove-initial-readmemd-draft)
- [`ec05432` · 2026-11-06 — Create initial README.md](#ec05432-2026-11-06-create-initial-readmemd)

## 2026-12-08: Readable chart dates on phones and coin cursor

Stopped the control-chart date labels from running into each other on narrow screens and added a coin cursor.

### What changed

- **X-axis labels (`index.html`):** at 390px the labels printed as `Apr 2021Oct 2022Apr 2024`; Chart.js now keeps 18px between labels and shows at most four under 560px.
- **Custom cursor (`index.html`):** SVG data-URI cursor with a hover variant for links and buttons; text fields keep the text cursor and touch screens never show it. The coin is amber like in-control points and turns red over clickable items like out-of-control points.

### Changed files (3)

- `M` `CHANGELOG.md` — Backfilled the previous commit hash and added this entry
- `M` `CHANGELOG.id.md` — Backfilled the previous commit hash and added this entry (Indonesian)
- `M` `index.html` — Axis label spacing on narrow screens, coin cursor

---

## `948350f` (2026-12-07): Standardize circular theme toggle in control pill and expand changelogs

Replaced the text-and-symbol theme toggle button with the minimalist circular animated moon/sun toggle inside a frosted `.control-pill`, and overhauled both changelogs with clickable Tables of Contents and detailed commit notes.

### What changed

- **Animated circular theme toggle (`index.html`):** Replaced `#themeBtn` (`.ico`, `#themeIco`, `#themeTxt`) inside `.top-end` with `.theme-btn` inside `.control-pill` (matching `ind-flood-vuln`), adding `.theme-icons` (`icon-moon`, `icon-sun`), `@keyframes theme-ripple`, `html.dark` styles, and `prefers-reduced-motion` guards.
- **Theme toggle handler (`index.html`):** Updated `setTheme()` and the `#themeBtn` click listener to synchronize `aria-pressed`, `aria-label`, and `.is-animating` without text labels.
- **Changelog overhaul (`CHANGELOG.md`, `CHANGELOG.id.md`):** Backfilled commit `1e93d16`, added clickable `## Contents` / `## Daftar Isi` sections, narrative overviews, `What changed` / `Ringkasan perubahan` bullets for substantive commits, and annotated file lists.

### Changed files (3)

- `M` `CHANGELOG.id.md` — Overhauled Indonesian changelog with ToC, backfilled hash, and annotated file history
- `M` `CHANGELOG.md` — Overhauled English changelog with ToC, backfilled hash, and annotated file history
- `M` `index.html` — Replaced text+symbol #themeBtn with circular animated moon/sun .theme-btn inside .control-pill

## `1e93d16` (2026-12-06): Add bilingual per-commit changelogs and link from READMEs

Introduced commit-by-commit bilingual changelogs covering all 45 prior commits and linked them from the repository structure tables in both READMEs.

### What changed

- **Bilingual changelogs (`CHANGELOG.md`, `CHANGELOG.id.md`):** Recorded commit history from `ec05432` through `e4556a5` with status codes and file lists.
- **README links (`README.md`, `README.id.md`):** Added changelog rows to the repository structure tables.

### Changed files (4)

- `A` `CHANGELOG.id.md` — Added Indonesian per-commit changelog
- `A` `CHANGELOG.md` — Added English per-commit changelog
- `M` `README.id.md` — Updated Indonesian README documentation
- `M` `README.md` — Added changelog link to English README

## `347b2e1` (2026-12-06): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-06.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `5b4086b` (2026-12-05): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-05.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `639d613` (2026-12-04): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-04.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `eb2f31d` (2026-12-03): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-03.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `cbb72fd` (2026-12-02): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-02.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `52bfe2a` (2026-12-01): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-12-01.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `2ddb954` (2026-11-30): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-30.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `e4556a5` (2026-11-30): Clean dead dashboard code and support Global Data workbooks

Removed dead sticky-toolbar CSS and unused JS helpers in `index.html`, removed unused parser state in `scripts/xe_scraper.py`, and updated `parseModel()` and the Colab notebook to support single-sheet `Global Data` workbooks consistently.

### What changed

- **Dead CSS/JS cleanup (`index.html`, `scripts/xe_scraper.py`):** Removed unused `.toolbar.stuck`, `.cv.s`, `.chip.off` styles, unused `rp()` currency formatter, and dead `_depth` tracking in `_Page`.
- **Global Data workbook support (`index.html`, `currency_control_chart.ipynb`, `scripts/update_data.py`):** Allowed `parseModel()` to derive IDR and ASEAN10 series directly from `Global Data` (or `Data Dunia`) when optional sheets are absent, and updated the Colab notebook accordingly.

### Changed files (4)

- `M` `currency_control_chart.ipynb` — Updated Colab notebook to prefer Global Data sheet with Data Dunia fallback
- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser
- `M` `scripts/update_data.py` — Cleaned up Global Data workbook handling in data updater
- `M` `scripts/xe_scraper.py` — Removed unused _depth counter from _Page HTML parser

## `2841548` (2026-11-29): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-29.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `c568cf4` (2026-11-28): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-28.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `542f613` (2026-11-27): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-27.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `3169dc7` (2026-11-26): Add key findings and local run guide to bilingual README

Updated both `README.md` and `README.id.md` to highlight IDR control-chart findings near the top and document local HTTP server and scraper test steps.

### What changed

- **Key findings summary (`README.md`, `README.id.md`):** Reported IDR's 67-month average (`21,296.51` per SDR), SD (`1,450.77`), control limits (`18,394.97` to `24,198.05`), and six consecutive 2026 out-of-control months.
- **Local run instructions (`README.md`, `README.id.md`):** Added `python -m http.server 8000` setup and scraper verification commands.

### Changed files (2)

- `M` `README.id.md` — Updated Indonesian README documentation
- `M` `README.md` — Updated English README documentation

## `143ea20` (2026-11-26): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-26.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `5592ade` (2026-11-25): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-25.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `4ad6e4c` (2026-11-24): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-24.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `376124a` (2026-11-23): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-23.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `2b9b264` (2026-11-22): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-22.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `daef8fd` (2026-11-21): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-21.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `53390ed` (2026-11-21): Add Indonesian README and cross-language switcher

Added a full Indonesian translation of the project documentation (`README.id.md`) and linked both READMEs via a top language switcher.

### What changed

- **Indonesian documentation (`README.id.md`):** Translated dashboard sections, control-chart reading guide, live XE automation notes, Excel workbook instructions, and repository structure.
- **Cross-language link (`README.md`):** Added `**English** · [Bahasa Indonesia](README.id.md)` header switcher.

### Changed files (2)

- `A` `README.id.md` — Added Indonesian README translation
- `M` `README.md` — Updated English README documentation

## `821573e` (2026-11-20): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-20.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `0a7bf1b` (2026-11-19): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-19.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `ab2a203` (2026-11-18): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-18.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `cdd2503` (2026-11-17): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-17.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `2137f08` (2026-11-16): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-16.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `a6b51a9` (2026-11-15): Add mobile currency picker bottom sheet

Added a native `<dialog class="sheet">` bottom-sheet currency and period picker for smaller screens in `index.html`, opened from the floating `.fab` button with instant search filtering.

### What changed

- **Mobile picker modal (`index.html`):** Built `#sheet` dialog with `#sheetPer` period pills, `#sheetQ` search input, and scrollable `#sheetList` currency options.
- **Keyboard & focus handling (`index.html`):** Auto-scrolls to the active currency on open and returns focus to `#fab` on close.

### Changed files (1)

- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser

## `986d800` (2026-11-15): Fix floating control panel behavior

Converted the toolbar into a sticky right-hand sidebar on wide screens (`>= 1180px`) and added a floating status jump button (`.fab`) when the toolbar scrolls out of view on narrower screens.

### What changed

- **Wide-screen sidebar (`index.html`):** Positioned `#toolbar` in column 2 on `min-width: 1180px` with stacked period pills and wrapped status badges.
- **Responsive `.fab` trigger (`index.html`):** Replaced `#tbSentinel` with an `IntersectionObserver` toggling `body.tb-away` to show `#fab` below `1180px`.

### Changed files (1)

- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser

## `8361a5f` (2026-11-15): Fix status column layout and add site favicons

Refactored `.toolbar` into a two-column grid pairing `.tb-ctl` controls with a vertical `.tb-status` column, and added SVG, 32px PNG, and Apple touch icon favicons.

### What changed

- **Toolbar status column (`index.html`):** Wrapped controls in `.tb-ctl` beside `.tb-status` with responsive horizontal stacking below `1000px`.
- **Site icons (`favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `index.html`):** Added control-chart brand icons and linked them in `<head>`.

### Changed files (4)

- `A` `apple-touch-icon.png` — Added Apple touch icon PNG
- `A` `favicon-32.png` — Added 32x32 PNG favicon
- `A` `favicon.svg` — Added vector SVG site favicon
- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser

## `66a4c4e` (2026-11-15): Update dashboard control bar

Made `#toolbar` sticky beneath the topbar and added live control-limit status chips (`#tbStatus`) showing the selected currency's latest rate and world z-score status.

### What changed

- **Sticky toolbar & observer (`index.html`):** Added `#tbSentinel` with `IntersectionObserver` toggling `.toolbar.stuck` and hiding secondary hints on scroll.
- **Live status pills (`index.html`):** Implemented `renderStatus()` displaying `Within limits`, `Above UCL`, or `Below LCL` badges with flash transitions on change.

### Changed files (1)

- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser

## `e1d4bc3` (2026-11-15): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-15.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `8242ac0` (2026-11-14): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-14.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `1c9f9de` (2026-11-13): Update XE exchange rates

Updated `data/rates.json` with the automated XE exchange rates reading for 2026-11-13.

### Changed files (1)

- `M` `data/rates.json` — Updated monthly/daily XE exchange rate snapshot against SDR

## `bf813d2` (2026-11-13): Redesign dashboard, rename to Currency Wars, and add live XE automation

Rebranded the project to Currency Wars, redesigned `index.html`, built a standard-library Python XE scraper and hourly GitHub Actions pipeline updating `data/rates.json`, and added unit tests.

### What changed

- **Live XE pipeline (`scripts/xe_scraper.py`, `scripts/update_data.py`, `scripts/embed_python.py`, `.github/workflows/update-data.yml`, `data/rates.json`):** Created stdlib HTML parser, month-end backfill + daily JSON updater, inline browser scraper syncer, and hourly Actions schedule.
- **Tests & hygiene (`tests/test_xe_scraper.py`, `.gitignore`):** Added unit test suite for XE table parsing and ignored `__pycache__` / `*.pyc`.
- **Dashboard & docs (`index.html`, `README.md`):** Redesigned the single-file dashboard with live XE status chip + Pyodide runner and updated `README.md` for Currency Wars.

<details>
<summary>Changed files (9)</summary>

- `A` `.github/workflows/update-data.yml` — Added hourly GitHub Actions workflow to refresh data/rates.json from XE
- `A` `.gitignore` — Added Python cache exclusions (__pycache__/, *.pyc)
- `M` `README.md` — Updated English README documentation
- `A` `data/rates.json` — Added live JSON snapshot of monthly and latest daily SDR exchange rates
- `M` `index.html` — Updated dashboard UI, styles, chart logic, or workbook parser
- `A` `scripts/embed_python.py` — Added helper script to sync scripts/xe_scraper.py into index.html
- `A` `scripts/update_data.py` — Added updater script to backfill month-ends and append daily XE rates to JSON
- `A` `scripts/xe_scraper.py` — Added stdlib-only XE HTML table parser
- `A` `tests/test_xe_scraper.py` — Added unit tests for XE HTML table parsing

</details>

## `610c6bf` (2026-11-07): Trim redundant file notes in README

Trimmed the `.nojekyll` line and simplified the `index.html` description inside the files list of `README.md`.

### Changed files (1)

- `M` `README.md` — Updated English README documentation

## `9842208` (2026-11-07): Update workbook wording in README

Updated `the paper` to `the dashboard` in the workbook reference line of `README.md`.

### Changed files (1)

- `M` `README.md` — Updated English README documentation

## `ac662d9` (2026-11-07): Update README links and workbook layout formatting

Updated the live GitHub Pages URL and removed redundant publish/paper notes in `README.md`.

### Changed files (1)

- `M` `README.md` — Updated English README documentation

## `2c9cac8` (2026-11-06): Remove placeholder URL and update workbook path in README

Removed the placeholder GitHub Pages URL and updated workbook path references from `data/QC_FIX.xlsx` to `data.xlsx` in `README.md`.

### Changed files (1)

- `M` `README.md` — Updated English README documentation

## `6bdcfab` (2026-11-06): Upload fallback workbook, XE fetch notebook, and updated README

Uploaded the updated `data.xlsx` fallback workbook, added `fetch_xe_data.ipynb` to download monthly XE rates from XDR tables, and refreshed `README.md`.

### What changed

- **XE data fetcher (`fetch_xe_data.ipynb`, `data.xlsx`):** Added the Colab notebook requesting month-end XE tables and uploaded the compiled `data.xlsx` workbook.
- **Documentation (`README.md`):** Documented `fetch_xe_data.ipynb` and the `Global Data` sheet layout.

### Changed files (3)

- `A` `README.md` — Uploaded English README documentation
- `A` `data.xlsx` — Uploaded fallback Excel workbook of monthly SDR exchange rates
- `A` `fetch_xe_data.ipynb` — Added Colab notebook for fetching monthly XE tables into Excel

## `d4d159c` (2026-11-06): Remove earlier data.xlsx file

Deleted the earlier `data.xlsx` workbook prior to uploading the updated file in `6bdcfab`.

### Changed files (1)

- `D` `data.xlsx` — Removed earlier data.xlsx workbook prior to replacement

## `8415167` (2026-11-06): Remove earlier README.md before upload

Deleted the earlier `README.md` prior to uploading the updated documentation bundle in `6bdcfab`.

### Changed files (1)

- `D` `README.md` — Removed earlier README.md prior to uploading updated documentation

## `0fe6902` (2026-11-06): Align README file references to data.xlsx

Updated `README.md` to reference `data.xlsx` and removed the stale `currency_control_chart.py` listing.

### Changed files (1)

- `M` `README.md` — Updated English README documentation

## `9482774` (2026-11-06): Upload Colab control-chart notebook and README

Added `currency_control_chart.ipynb` reproducing the z-score and x-bar control chart calculations in Python alongside an updated `README.md`.

### What changed

- **Analysis notebook (`currency_control_chart.ipynb`):** Added step-by-step Python cells computing control limits, z-scores, and yearly currency comparisons.
- **Documentation (`README.md`):** Added Google Colab usage instructions.

### Changed files (2)

- `A` `README.md` — Uploaded English README documentation
- `A` `currency_control_chart.ipynb` — Added Google Colab analysis notebook reproducing z-scores and control charts

## `acd0473` (2026-11-06): Remove temporary README.md

Deleted `README.md` prior to uploading the updated notebook documentation in `9482774`.

### Changed files (1)

- `D` `README.md` — Removed earlier README.md prior to uploading updated documentation

## `c842964` (2026-11-06): Upload initial dashboard, workbook, and README

Uploaded the initial self-contained Currency Control Chart web dashboard (`index.html`), source Excel workbook (`data.xlsx`), and `README.md`.

### What changed

- **Interactive dashboard (`index.html`, `data.xlsx`):** Published the single-file browser application with inlined Chart.js, SheetJS, Atkinson fonts, and built-in workbook data.
- **Documentation (`README.md`):** Documented dashboard sections, chart interpretation, and Excel workbook structure.

### Changed files (3)

- `A` `README.md` — Uploaded English README documentation
- `A` `data.xlsx` — Uploaded fallback Excel workbook of monthly SDR exchange rates
- `A` `index.html` — Uploaded initial self-contained Currency Control Chart HTML dashboard

## `7dfb676` (2026-11-06): Remove initial README.md draft

Deleted the first `README.md` draft prior to uploading the initial dashboard bundle in `c842964`.

### Changed files (1)

- `D` `README.md` — Removed earlier README.md prior to uploading updated documentation

## `ec05432` (2026-11-06): Create initial README.md

Created the initial `README.md` file in the repository.

### Changed files (1)

- `A` `README.md` — Uploaded English README documentation
