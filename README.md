# InternLens KH (Web Design Final Project)

Static 3-page web app for exploring tech internships in Phnom Penh and checking personal skill gaps against each role. Built for CADT Year 2 Term 1 Front-End Fundamentals (Group 3).

Upstream team repository: https://github.com/vireakjame622-blip/WEBDESIGN

## Pages

- `index.html`: market overview with KPI summary cards and 4 internship tracks (`Data / BI`, `Frontend`, `Backend / Full-Stack`, `QA / IT Support`).
- `explorer.html`: filterable catalog of 13 curated postings across 16 Cambodian companies (`js/data.js`, `assets/logos/`).
- `checker.html`: stateless skill-gap checker where a student selects skills and scores readiness against a posting in memory (`js/checker.js`, `js/common.js`).

## Scoring logic

`calculateMatch()` in `js/common.js` weights each matched mandatory skill at `+2` points and each matched preferred skill at `+1` point, returning `0%` if a posting has no listed skills. Matched skills, missing mandatory skills, and missing preferred skills are listed separately.

## Tech stack and structure

Plain HTML5, CSS3 (`css/base.css`, `css/overview.css`, `css/explorer.css`, `css/checker.css`), and vanilla JavaScript (`js/data.js`, `js/common.js`, `js/overview.js`, `js/explorer.js`, `js/checker.js`). No frameworks, build step, or backend.

## Run locally

Clone or download the repository and open `index.html` in any modern browser (or serve the folder with VS Code Live Server).

## Team and my contribution

- Teramoto Ken (`Ken30000` / `kenteramoto-dev`): `checker.html`, `css/checker.css`, `js/checker.js`, and shared match-scoring helpers in `js/common.js` (merged from branch `ken`).
- Vireak Jame, Phin Sophanea, and Lam Chikheang: overview page, explorer page, dataset module (`js/data.js`), company assets, and layout styling.