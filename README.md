# BOOKVERSE – Interactive Book Discovery & Personal Library

Official submission for the **TECHLURA Web Development Internship Programme 2026 – Task 02: Interactive Web App with API Integration**.

**BOOKVERSE** is a modern, responsive, framework-free digital book discovery and personal library web application powered by the **Open Library REST API** and browser **LocalStorage**.

---

## 1. Project Overview

BookVerse lets readers search millions of real books, authors, and subjects in real time, explore extended book details from the Open Library Works API, save favourites, track reading progress across statuses, and persist their personal reading collection directly inside the browser.

---

## 2. Problem Statement

Many beginner API projects hardcode mock JSON, ignore race conditions on rapid typing, break when cover images or metadata are missing, or lose saved data on page refresh. BookVerse solves these problems with live Open Library API integration, `AbortController` request cancellation, debounced search, graceful empty/loading/error/offline states, bespoke SVG cover fallbacks, and safe LocalStorage persistence.

---

## 3. Project Objectives

1. Integrate real-time book search and extended metadata from the **Open Library REST API**.
2. Provide search by general keyword, title, author, and subject with debouncing and request cancellation.
3. Implement functional API-backed category filtering and client-side sorting.
4. Build a persistent personal library supporting **Favourites**, **Want to Read**, **Currently Reading**, and **Completed** statuses.
5. Handle loading, empty, error, offline, and missing-cover states cleanly.
6. Deliver a responsive, accessible, dark/light-theme-capable application ready for **GitHub Pages**.

---

## 4. Technology Stack

- **Frontend:** HTML5 (semantic landmarks, accessible modals/forms), CSS3 (Variables, Flexbox, Grid, mobile-first), Vanilla JavaScript ES6+ (`<script type="module">`)
- **API:** Open Library Search API & Open Library Works API (JSON)
- **Persistence:** Browser `localStorage`
- **Typography:** Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`) with system fallbacks
- **Icons & Visuals:** Local inline stroke SVGs and bespoke SVG editorial/fallback artwork
- **Deployment Target:** GitHub Pages

> **No frontend frameworks** (React, Angular, Vue, Next.js) are used.

---

## 5. API Information & Endpoints Used

Base documentation: [https://openlibrary.org/developers/api](https://openlibrary.org/developers/api)

| Purpose | Endpoint Pattern |
| --- | --- |
| General Keyword Search | `https://openlibrary.org/search.json?q={query}&limit=24&fields=...` |
| Search by Title | `https://openlibrary.org/search.json?title={query}&limit=24&fields=...` |
| Search by Author | `https://openlibrary.org/search.json?author={query}&limit=24&fields=...` |
| Search by Subject | `https://openlibrary.org/search.json?subject={query}&limit=24&fields=...` |
| Filtered Sort Parameter | `&sort=new` (`Recently Published`) / `&sort=old` (`Classic Books`) |
| Extended Work Details | `https://openlibrary.org/works/{workId}.json` *(work ID extracted from live search results)* |
| Cover Images | `https://covers.openlibrary.org/b/id/{cover_i}-M.jpg?default=false` *(upgrades to `-L.jpg` in modal)* |

**Key Resilience Features:**
- `400ms` debounced search input to avoid excessive API calls.
- `AbortController` cancels outdated in-flight search & work requests so stale responses never overwrite current results.
- Session-scoped `Map` cache prevents redundant calls when toggling back to recent queries.
- Offline banner driven by `navigator.onLine`, plus retry button on API errors.
- Missing covers automatically display `assets/images/cover-fallback.svg` (never broken image icons).

---

## 6. Features

- **Sticky Responsive Navigation** with live library count badge, `/` search shortcut, dark/light theme switcher, active scroll spy, and slide-over mobile menu (`Escape` support).
- **Hero Search System** supporting `All`, `Title`, `Author`, and `Subject` modes, Enter-key search, Clear button, and recent search history chips (persisted only for queries returning real matches).
- **Explore Books Grid** with live API results, shimmer skeleton cards, empty/error states, retry control, and heart favourite toggles.
- **Filtering & Sorting:** 9 real API-backed category pills (`All Books`, `Recently Published`, `Classic Books`, `Fiction`, `Science`, `Technology`, `History`, `Education`, `Biography`) and 4 sort options (`Relevance`, `Newest First`, `Oldest First`, `Title A–Z`).
- **Accessible Book Details Modal:** Live Works API description fetching, metadata grid (year, edition count, publisher, ISBN, Open Library ID), subject tags, favourite toggle, reading status selector, safe external link (`rel="noopener noreferrer"`), and `Escape` close with focus restoration.
- **My Personal Library:** 4 tabs (`Favourites`, `Want to Read`, `Currently Reading`, `Completed`) with live counts, in-library search, inline status updates, remove button, duplicate prevention, and **Clear Library** confirmation modal.
- **About & Validated Feedback Form:** Honest frontend-demo validation (no fake backend transmission claims).

---

## 7. Folder Structure

```text
TECHLURA_BookVerse/
├── index.html
├── assets/
│   ├── icons/
│   │   └── favicon.svg
│   └── images/
│       ├── cover-fallback.svg
│       ├── hero-library.svg
│       └── og-cover.svg
├── css/
│   ├── animations.css
│   ├── responsive.css
│   └── style.css
├── js/
│   ├── api.js
│   ├── books.js
│   ├── filters.js
│   ├── library.js
│   ├── main.js
│   ├── search.js
│   ├── storage.js
│   └── ui.js
├── docs/
│   ├── DEMO_VIDEO_SCRIPT.md
│   ├── TESTING_AND_QUALITY.md
│   └── screenshots/
├── .gitignore
├── LICENSE
├── README.md
├── robots.txt
└── sitemap.xml
```

---

## 8. Installation & Running Locally

Because BookVerse uses native **ES6 Modules** (`<script type="module">`), serve it over HTTP rather than double-clicking `index.html` via `file://`:

```bash
# Option A: Using Node.js
npx serve TECHLURA_BookVerse

# Option B: Using Python
cd TECHLURA_BookVerse
py -m http.server 8000
```
Open `http://localhost:8000` (or the URL printed by `npx serve`) in Chrome or Edge.

---

## 9. LocalStorage Implementation

Three namespaced keys are stored safely with `try/catch` and JSON validation:

| Key | Contents |
| --- | --- |
| `bookverse_library_v1` | Normalized compact book records (`id`, `workKey`, `title`, `author`, `cover`, `year`, `editionCount`, `publisher`, `isbn`, `subjects`, `status`, `isFavourite`, `savedAt`) |
| `bookverse_recent_searches_v1` | Up to 6 unique recent queries that returned results |
| `bookverse_theme_v1` | Selected theme (`"dark"` or `"light"`) |

Duplicate records are prevented by normalizing and keying by Open Library work ID, and records with neither `isFavourite` nor an active reading status are automatically pruned.

---

## 10. Screenshots

| Desktop Hero (Dark) | Desktop Hero (Light Theme) |
| --- | --- |
| ![Desktop Hero](docs/screenshots/desktop-home.png) | ![Desktop Light](docs/screenshots/desktop-light.png) |

| Explore Books (Live Open Library API) | Book Details Modal (Live Works API) |
| --- | --- |
| ![Explore Grid](docs/screenshots/desktop-explore.png) | ![Book Modal](docs/screenshots/desktop-modal.png) |

| My Personal Library | Tablet (`768px`) | Mobile (`390px`) | Mobile Menu |
| --- | --- | --- | --- |
| ![Personal Library](docs/screenshots/desktop-library.png) | ![Tablet](docs/screenshots/tablet-view.png) | ![Mobile](docs/screenshots/mobile-home.png) | ![Mobile Menu](docs/screenshots/mobile-menu.png) |

---

## 11. Testing Details

Full live API, functional, cross-browser, and responsive report: **[`docs/TESTING_AND_QUALITY.md`](docs/TESTING_AND_QUALITY.md)**.

Tested live against Open Library in **both Google Chrome and Microsoft Edge** across `360px`–`1920px` viewports with `0` console errors, `0` local failed requests, verified reload persistence via `localStorage`, and verified keyboard navigation (`Escape` close, `/` search shortcut).

---

## 12. Known Limitations

- Open Library is a public API with variable response latency and occasional missing covers, descriptions, publishers, or ISBNs (handled gracefully with `"Information not available."` and `assets/images/cover-fallback.svg`).
- Sorting operates over the currently fetched batch of up to 24 results returned by the API rather than the entire multi-million-book index.
- The feedback form is a validated frontend demonstration with no backend service attached.
- Because `git` CLI is not installed in the build environment, GitHub upload and live Pages verification must be completed manually.

---

## 13. Live Demo Link

> **Pending Deployment:** Replace with your verified GitHub Pages URL after publishing (e.g. `https://<YOUR-USERNAME>.github.io/TECHLURA_BookVerse/`).

---

## 14. Future Improvements

- Pagination / "Load More" offset queries against Open Library.
- Export / import personal library as a JSON backup file.
- Reading notes and personal star ratings per saved book.
- Service Worker offline caching of saved library views.

---

## 15. Author Information

- **Name:** Sanjayan K M
- **Education:** B.Tech – Information Technology, Panimalar Engineering College (2025–2029)
- **Programme:** TECHLURA Web Development Internship Programme 2026 – Task 02
- **License:** MIT (see `LICENSE`)
