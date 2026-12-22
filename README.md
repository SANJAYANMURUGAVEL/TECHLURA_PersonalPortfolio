# Sanjayan K M – Personal Portfolio Website

Official submission for the **TECHLURA Web Development Internship Programme 2026 – Task 01: Responsive Personal Portfolio Website**.

A modern, minimal, accessible, dark-themed personal portfolio built strictly with **HTML5, CSS3, and modular vanilla JavaScript (ES6+)** — no frontend frameworks, zero unnecessary dependencies, and ready for GitHub Pages deployment.

---

## 1. Project Overview

This portfolio establishes a clean, professional digital presence for **Sanjayan K M**, an aspiring software developer and B.Tech Information Technology student (2025–2029) at **Panimalar Engineering College**. All personal content, links, projects, experience entries, certifications, and editable placeholders are centralized inside a single configuration file (`data/portfolio-data.js`) for effortless long-term maintenance.

---

## 2. Problem Statement

Many entry-level portfolios rely on generic templates, bloated frontend frameworks, fabricated statistics, non-functional contact forms, or hardcoded personal details that are difficult to update. This project solves those issues with a fast, honest, framework-free, accessible, and centrally configurable portfolio architecture.

---

## 3. Objectives

1. Establish a refined personal brand for Sanjayan K M.
2. Present verified education, technical skills, projects, internship exposure, volunteering, certifications, and achievements honestly.
3. Provide interactive project and skill filtering, an accessible project detail modal, and real client-side contact form validation.
4. Deliver a genuinely responsive mobile-first experience from `360px` phones to `1920px` desktops.
5. Demonstrate clean, semantic HTML5, modern CSS (Variables, Flexbox, Grid), and modular ES6+ JavaScript.
6. Ensure full compatibility with **GitHub Pages** using relative asset paths.

---

## 4. Technology Stack

- **Markup:** HTML5 (semantic landmarks, accessible forms, SEO metadata, JSON-LD `Person` schema)
- **Styling:** CSS3 (custom properties, Flexbox, CSS Grid, mobile-first media queries, reduced-motion rules)
- **Interactivity:** Vanilla JavaScript ES6+ (modular `defer` scripts under clean namespaces, DOM manipulation, `IntersectionObserver`, Fetch API for Formspree)
- **Typography:** Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`) with system fallbacks and non-blocking preload
- **Assets & Icons:** Bespoke local SVG graphics and inline Lucide-style stroke icons (no external icon CDN dependency)
- **Hosting Target:** GitHub Pages

> **No frontend frameworks** (React, Angular, Vue, Next.js) are used in this project.

---

## 5. Website Features

1. **Sticky Responsive Navigation Bar** – Smooth scrolling, `IntersectionObserver` active-section indicator, animated slide-over mobile drawer, Escape key support, close-on-select, and skip-to-content link.
2. **Hero Section** – Clear personal introduction, headline, availability badge, primary/secondary CTAs, replaceable profile portrait placeholder (`assets/images/profile-placeholder.svg`), and smart Resume download button (activates automatically once a PDF path is provided in `data/portfolio-data.js`).
3. **About Me** – Bio, professional focus chips, secondary abstract architecture visual, and three structured highlight cards (`Education`, `Development`, `Innovation`).
4. **Technical Skills** – Category filter bar (`All`, `Programming Languages`, `Frontend`, `Database`, `Tools & Concepts`), live count announcement, clean cards with honest descriptions (no arbitrary percentage bars).
5. **Project Showcase** – Four verified projects (`BovID`, `SentinelExam`, `PRAMAN`, `Online Car Purchase Management System`) with category filtering (`All`, `AI/ML`, `Web Development`, `Software Applications`), bespoke abstract concept visuals, editable GitHub placeholders, and an accessible **Project Details Modal**.
6. **Experience & Leadership Timeline** – Vertical timeline featuring InternPe (HR Internship), Youth United Council of India (Volunteer), Youth Red Cross (Volunteer), and Panimalar Engineering College technical activities & hackathons.
7. **Achievements & Certifications** – Six learning certifications (with verification link placeholders) and four achievement cards covering short-film prizes, speech prizes, innovation/hackathons, and volunteering.
8. **Beyond the Screen** – Concise cards for Leadership, Creative Editing, Cycling, Business Management, Exploring Technology, and Continuous Learning.
9. **Validated Contact Section** – Accessible form (`Name`, `Email`, `Subject`, `Message`) with inline error handling and **honest submission modes**: Formspree endpoint (`fetch` POST), `mailto:` fallback when an email is configured, or a transparent warning with a working **Copy Formatted Message** button when neither is connected yet.
10. **Footer & Utilities** – Dynamic copyright year, navigation shortcuts, social links (with placeholder notices until configured), floating and footer **Back to Top** buttons, and accessible toast feedback.

---

## 6. Folder Structure

```text
TECHLURA_PersonalPortfolio/
├── index.html
├── assets/
│   ├── icons/
│   │   └── favicon.svg
│   ├── images/
│   │   ├── about-visual.svg
│   │   ├── og-cover.svg
│   │   ├── profile-placeholder.svg
│   │   ├── project-bovid.svg
│   │   ├── project-car-system.svg
│   │   ├── project-praman.svg
│   │   └── project-sentinelexam.svg
│   └── fonts/
├── css/
│   ├── style.css
│   ├── responsive.css
│   └── animations.css
├── js/
│   ├── animations.js
│   ├── contact.js
│   ├── main.js
│   ├── navigation.js
│   └── projects.js
├── data/
│   └── portfolio-data.js
├── docs/
│   └── screenshots/
│       ├── desktop-contact.png
│       ├── desktop-experience.png
│       ├── desktop-home.png
│       ├── desktop-projects.png
│       ├── mobile-home.png
│       ├── mobile-menu.png
│       ├── project-modal.png
│       └── tablet-view.png
├── .gitignore
├── LICENSE
├── README.md
├── robots.txt
└── sitemap.xml
```

---

## 7. Installation & Running Locally

No build step or package installation is required.

### Option A: Open directly
Double-click `index.html` in Chrome or Edge. Scripts use deferred classic modules so local `file://` viewing works cleanly.

### Option B: Serve via local HTTP server (recommended for testing)
```bash
# Using Node.js (npx)
npx serve TECHLURA_PersonalPortfolio

# OR using Python
cd TECHLURA_PersonalPortfolio
py -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

---

## 8. Customization (Centralized Data File)

Edit **`data/portfolio-data.js`** to update placeholders before publishing:

- `profile.resumeUrl` – Path to your PDF resume (e.g. `"assets/docs/Sanjayan_KM_Resume.pdf"`).
- `profile.profileImage` – Replace `assets/images/profile-placeholder.svg` with your headshot.
- `contact.email`, `contact.linkedinUrl`, `contact.githubUrl` – Add your verified contact details and profile links.
- `contact.formspreeEndpoint` – Add your Formspree endpoint (`https://formspree.io/f/...`) to enable real email submissions.
- `projects.items[].repoUrl` / `demoUrl` – Add verified GitHub repository and live preview links.
- `experience[].duration` – Add exact internship/volunteering dates.
- `certifications[].issuer` / `verificationUrl` – Add issuing organizations and verification links.
- Also update `YOUR-USERNAME` in `robots.txt`, `sitemap.xml`, and the commented canonical link in `index.html`.

---

## 9. Screenshots

| Desktop Hero (`1440px`) | Desktop Projects (`1440px`) |
| --- | --- |
| ![Desktop Hero](docs/screenshots/desktop-home.png) | ![Desktop Projects](docs/screenshots/desktop-projects.png) |

| Desktop Experience Timeline | Desktop Contact Section |
| --- | --- |
| ![Desktop Experience](docs/screenshots/desktop-experience.png) | ![Desktop Contact](docs/screenshots/desktop-contact.png) |

| Tablet (`768px`) | Mobile (`390px`) | Mobile Menu Open | Project Modal |
| --- | --- | --- | --- |
| ![Tablet View](docs/screenshots/tablet-view.png) | ![Mobile Home](docs/screenshots/mobile-home.png) | ![Mobile Menu](docs/screenshots/mobile-menu.png) | ![Project Modal](docs/screenshots/project-modal.png) |

---

## 10. Live Demo Link

> **Pending Deployment:** Replace this line with your verified GitHub Pages URL after pushing the repository (e.g. `https://<YOUR-USERNAME>.github.io/TECHLURA_PersonalPortfolio/`).

---

## 11. Testing Details

Automated headless browser testing was executed over a local HTTP server in **both Google Chrome and Microsoft Edge** using Chrome DevTools Protocol:

- **Console & Network:** `0` JavaScript errors, `0` failed HTTP requests (`4xx`/`5xx`).
- **Responsive Overflow Matrix:** Verified `scrollWidth <= innerWidth` across `360x740`, `375x812`, `390x844`, `768x1024`, `1024x768`, `1440x900`, and `1920x1080` in both browsers.
- **Interactive Flows Verified:**
  - Mobile drawer open, close, and `Escape` dismissal.
  - Skill category filtering (`All`: 12, `Programming Languages`: 4).
  - Project category filtering (`All`: 4, `AI/ML`: 3, `Software Applications`: 2).
  - Project details modal open (`BovID`) and `Escape` dismissal.
  - Resume download button honest placeholder notification.
  - Contact form empty submission error, invalid email error, and valid submission honest unconfigured notice with `Copy Formatted Message` reveal.
  - Footer dynamic year (`2026`).
- **Asset & Markup Checks:** `1` `<h1>`, all semantic landmarks present (`header`, `nav`, `main`, `footer`), `0` broken images, `0` missing `alt` attributes, `0` unlabeled form inputs, `0` stuck hidden scroll-reveal elements.

---

## 12. Lighthouse Results

Audited locally against `http://127.0.0.1` via Google Lighthouse (headless Chrome with `--disable-gpu`):

| Preset | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Desktop (Run 2) | **100** | **100** | **100** | **100** |
| Desktop (Run 3 – after minor CSS tweak) | **83** | **100** | **100** | **100** |
| Mobile (Run 1 → Run 3) | **66 → 71** | **100** | **100** | **100** |

**Key Mobile Core Web Vitals (measured):**
- **First Contentful Paint (FCP):** `1.4 s`
- **Largest Contentful Paint (LCP):** `1.4 s`
- **Cumulative Layout Shift (CLS):** `0.022`
- **Script Evaluation:** `~61 ms` | **HTML/CSS Parse:** `~37 ms`

**Optimizations Applied After Initial Audit:**
- Replaced `filter: blur(78px)` on hero background orbs with zero-cost pure CSS `radial-gradient()` layers (reduced mobile TBT from `5,290 ms` to `2,470 ms` and TTI from `7.2 s` to `4.0 s`).
- Switched Google Fonts to non-blocking `rel="preload"` with `<noscript>` fallback.
- Replaced continuous `box-shadow` animation with GPU-composited `opacity`/`transform` animation.
- Removed mobile `backdrop-filter` overhead on the sticky header while keeping subtle blur on desktop.
- Throttled scroll header state updates with `requestAnimationFrame`.
- Fixed the `label-content-name-mismatch` warning on the header brand link (`aria-label` replaced with semantic `<span class="sr-only">`).

*Note: Residual mobile TBT variance is dominated by headless Chrome software rasterization (`--disable-gpu`) and local dev server limitations (no gzip/Brotli compression or `Cache-Control` headers). Unminified source CSS/JS is kept readable for maintainability and internship evaluation; GitHub Pages automatically serves compressed static assets with caching headers. Re-run Lighthouse against the live GitHub Pages URL after deployment for final production scores.*

---

## 13. Accessibility Considerations

- Semantic HTML5 landmarks (`header`, `nav`, `main`, `section`, `article`, `footer`).
- Skip-to-content link and clear `:focus-visible` outlines.
- WCAG AA+ contrast pairs (e.g., `#080B12` ink on `#8B7CFF` primary buttons and `#A4ADBC` secondary text on dark surfaces).
- Keyboard-accessible mobile drawer and project details modal (`Escape` close, focus restoration).
- Associated `<label for="...">` elements, `aria-invalid`, and `role="alert"` / `aria-live="polite"` validation feedback.
- Full `@media (prefers-reduced-motion: reduce)` support.
- No arbitrary hover-only controls or mouse-dependent navigation.

---

## 14. Limitations

- Personal contact email, LinkedIn/GitHub URLs, Formspree endpoint, resume PDF, internship/volunteering dates, project repository URLs, and certificate verification links are left as editable placeholders because verified values were not provided.
- Real project screenshots are replaced by bespoke abstract SVG concept visuals until actual application screenshots are available.
- `git` CLI is not installed in the build environment, so repository creation, push, and live GitHub Pages verification must be completed manually.

---

## 15. Future Improvements

- Attach verified GitHub repository links, live demos, and real screenshots for all four projects.
- Upload resume PDF and enable instant resume download.
- Connect Formspree or a custom contact backend endpoint.
- Add optional light/dark theme toggle while preserving the signature dark palette.
- Generate a raster PNG Open Graph preview image (`og-cover.png`) for broader social platform compatibility.

---

## 16. GitHub Pages Deployment

1. Create a public GitHub repository named **`TECHLURA_PersonalPortfolio`**.
2. Push all files inside `TECHLURA_PersonalPortfolio/` to the `main` branch (or upload via GitHub web UI).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, and click **Save**.
5. Wait 1–2 minutes for GitHub Pages to publish, then verify the live URL and update `sitemap.xml`, `robots.txt`, `index.html` canonical tag, and Section 10 of this README.

---

## 17. Author Information

- **Name:** Sanjayan K M
- **Role:** Aspiring Software Developer
- **Education:** B.Tech – Information Technology, Panimalar Engineering College (2025–2029)
- **School:** Senthil Public School
- **Programme:** TECHLURA Web Development Internship Programme 2026 – Task 01
- **License:** MIT (see `LICENSE`)
