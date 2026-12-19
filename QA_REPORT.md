# Portfolio QA Audit Report

**Project:** Aman Kumar — Creative Strategist & Product Designer Portfolio  
**Repo / Folder:** `c:\Users\ZENDRO\Desktop\claude portfolio\myportfolio-main`  
**Hosting Target:** GitHub Pages (static) + optional Node/Express backend (`server.js`)

---

## Summary
Overall the portfolio has strong visual hierarchy, working local assets, clean single-`<h1>` structure per page, and zero broken internal links or missing files. However, several **High** and **Medium** issues affect GitHub Pages reliability (image filenames with spaces/parentheses), mobile ergonomics (sub-44px tap targets and 14.5px body size), accessibility (`prefers-reduced-motion`, `:focus-visible`), SEO/sharing completeness (missing `404.html` and Open Graph/Twitter tags on subpages), and cross-page visual uniformity (`inquiries.html` styling and `case-study-editorial.css` alignment with `index.html`).

**Issue Counts by Severity:**
- **Critical:** 0
- **High:** 3
- **Medium:** 6
- **Low:** 3

---

## Issue List

### QA-01 · High · Category D (Images & GitHub Pages Paths)
- **Page / File:** `assets/works/urbancart/` + `index.html:247`, `projects.html:86,133`, `urban-cart.html:133,522,541,565,619,637,655,814`, `js/urban-cart.js:69-101`
- **What is wrong:** 11 image filenames inside `assets/works/urbancart/` contain spaces, parentheses, or typos (`Success Payment.png`, `order histroy.png`, `Checkout (1).png`, `FIRST PAGE.png`, `product lists.png`, etc.). Spaces and parentheses break or require URL-encoding on GitHub Pages and static servers.
- **How found:** Listed all files in `assets/` via PowerShell (`Where-Object { $_.Name -match '[\s\(\)]' }`).
- **Suggested fix:** Rename `Success Payment.png`, `order histroy.png`, etc. to clean lowercase kebab-case filenames (`success-payment.png`, `order-history.png`, etc.) and update every reference in HTML and JS.

### QA-02 · High · Category B (Responsive Tap Targets & Mobile Readability)
- **Page / File:** `css/editorial.css:44,121,214,225,589,700,1180` and `css/case-study.css:136-149,2043-2055`
- **What is wrong:** Base body font size is `14.5px` (below the 16px mobile readability target), and interactive controls (`.ed-nav-cta`, `.ed-burger`, `.ed-top-btn` at `36x36px`, `.g-tab`, `.ed-pill-btn`, `.cs-qlink`) are under `44x44px` minimum tap target height on touchscreens.
- **How found:** Inspected `css/editorial.css` and `css/case-study.css`.
- **Suggested fix:** Set readable mobile body font sizing (`15px–16px`), increase `.ed-top-btn` to `44x44px`, and add `min-height: 44px` on mobile/touch interactive buttons, tabs, and nav controls.

### QA-03 · High · Category I (Cross-Page Visual & Typography Uniformity)
- **Page / File:** `inquiries.html:10-49` and `css/case-study-editorial.css`
- **What is wrong:** `inquiries.html` uses a completely different dark `#07070a` / `#ff5722` theme instead of the home page's Oxblood (`#5A1311`), Crimson (`#A9271F`), Cream (`#F6F0E8`), and Peach (`#F7D9B8`) editorial system; also `nexus.html` and `urban-cart.html` should match `index.html`'s exact `Anton` / `Yellowtail` / `Poppins` typography, spacing, and lining.
- **How found:** Inspected `inquiries.html`, `nexus.html`, `urban-cart.html`, and `css/case-study-editorial.css`.
- **Suggested fix:** Align `inquiries.html` palette and header/footer styling with `css/editorial.css` tokens, and ensure `case-study-editorial.css` matches `index.html` spacing and lining consistently.

### QA-04 · Medium · Category F (Accessibility — `prefers-reduced-motion` & `:focus-visible`)
- **Page / File:** `css/editorial.css`, `css/case-study.css`
- **What is wrong:** Neither `css/editorial.css` nor `css/case-study.css` includes a `@media (prefers-reduced-motion: reduce)` rule to disable scroll-reveal/hover transitions, and explicit `:focus-visible` outlines are missing on `.ed-pill-btn`, `.ed-nav-links a`, `.g-tab`, and `.cs-qlink`.
- **How found:** Searched `css/editorial.css` and `css/case-study.css` for `prefers-reduced-motion` and `:focus-visible`.
- **Suggested fix:** Add `@media (prefers-reduced-motion: reduce)` and crisp `:focus-visible` outlines (`2px solid var(--peach)` / `var(--crimson)`).

### QA-05 · Medium · Category G (SEO, Open Graph, Twitter Tags & `404.html`)
- **Page / File:** `services.html`, `about.html`, `projects.html`, `contact.html`, `nexus.html`, `urban-cart.html`, `inquiries.html`, and missing `404.html`
- **What is wrong:** Only `index.html` has Open Graph and Twitter meta tags (`og:title`, `og:description`, `og:image`, `twitter:card`); subpages lack OG/Twitter tags, and there is no custom `404.html` for GitHub Pages.
- **How found:** Checked `Test-Path 404.html` (`False`) and searched all `.html` files for `property="og:title"`.
- **Suggested fix:** Add `404.html` styled with `css/editorial.css`, and add Open Graph + Twitter meta tags to all public subpages.

### QA-06 · Medium · Category A (External Link Security `rel="noopener noreferrer"`)
- **Page / File:** `index.html:65,338,340`, `contact.html:213,215`, `inquiries.html:667`
- **What is wrong:** External links to LinkedIn and GitHub use `rel="noopener"` without `noreferrer`, and the mobile Resume link (`index.html:65`) uses `target="_blank"` without `rel="noopener noreferrer"`.
- **How found:** Searched all `.html` files for `target="_blank"` and `rel="noopener"`.
- **Suggested fix:** Update all external `target="_blank"` links to `rel="noopener noreferrer"`.

### QA-07 · Medium · Category D & E (Heavy Image Assets > 500 KB & Missing `width`/`height`)
- **Page / File:** `assets/works/*.png`, `assets/images/*.png`, and `<img>` tags in `index.html`, `projects.html`, `services.html`, `about.html`, `contact.html`
- **What is wrong:** Several PNG assets exceed 500 KB (top 5: `newseasongameplay.png` 2449 KB, `secretquartsseasongameplay.png` 2409 KB, `bgmilivestreamthumbnail.png` 2350 KB, `animethumbnail.png` 2156 KB, `ozogaming.png` 1716 KB). Also `<img>` tags lack explicit `width`/`height` attributes to prevent layout shift (CLS).
- **How found:** Measured file sizes in `assets/` via PowerShell.
- **Suggested fix:** Note heavy assets in `FIX_LOG.md` (needs lossless/WebP compression if desired without quality loss), and add `decoding="async"` + explicit aspect-ratio containers / `loading="lazy"` below the fold.

### QA-08 · Medium · Category E & H (Unused Legacy JS/CSS Files)
- **Page / File:** `js/app.js`, `js/canvas.js`, `js/panels.js`, `js/world.js`, `js/theme.js`, `js/cursor.js`, `css/3d.css`, `css/portavia.css`
- **What is wrong:** Legacy Portavia/3D JS & CSS files remain in `js/` and `css/` even though the redesigned pages no longer load them, and `app.js`/`canvas.js` contain `console.log`/`console.warn` statements.
- **How found:** Checked `<script>` and `<link>` references across all `.html` files.
- **Suggested fix:** Remove `console.log` leftovers in active scripts (`contact.js` warnings can be cleaned or kept silent in production) and document/remove unused legacy scripts if no longer needed.

### QA-09 · Medium · Category D (Image `alt` & Mobile `100vh` Safari Support)
- **Page / File:** `css/editorial.css:248` (`min-height: 92vh`), `css/editorial.css:168,266` (`backdrop-filter`)
- **What is wrong:** `css/editorial.css` uses `vh` without `dvh` fallback on iOS Safari, and `-webkit-backdrop-filter` is present on `.ed-nav` and should also be paired on `.lightbox`.
- **How found:** Inspected `css/editorial.css`.
- **Suggested fix:** Add `min-height: 92dvh` fallback and `-webkit-backdrop-filter` on `.lightbox`.

### QA-10 · Low · Category H (`README.md` Outdated Architecture)
- **Page / File:** `README.md`
- **What is wrong:** `README.md` still describes the old single-page Portavia/Three.js architecture (`js/canvas.js`, `css/portavia.css`) instead of the current multi-page editorial portfolio (`index.html`, `services.html`, `about.html`, `projects.html`, `contact.html`, `nexus.html`, `urban-cart.html`, `404.html`) and GitHub Pages deployment.
- **How found:** Read `README.md`.
- **Suggested fix:** Update `README.md` to reflect the current file structure and GitHub Pages + Express instructions.

### QA-11 · Low · Category C (Hero/Section Capitalization Consistency)
- **Page / File:** `index.html`, `services.html`, `about.html`, `projects.html`, `contact.html`, `nexus.html`, `urban-cart.html`
- **What is wrong:** Minor spacing/lining differences between the home page and case study pages (`cs-wrap` padding/max-width vs `.wrap` `1120px`).
- **How found:** Compared `css/editorial.css` (`.wrap { max-width: 1120px; }`) with `css/case-study.css`.
- **Suggested fix:** Align `.cs-wrap` max-width/padding and section rhythm with `.wrap` in `css/case-study-editorial.css`.

### QA-12 · Low · Category G (Relative Asset Paths for GitHub Pages Sub-Path)
- **Page / File:** `index.html:20` (`og:url`), `inquiries.html`
- **What is wrong:** `index.html` has all relative asset paths (good), and `server.js` routes work on Express, while on GitHub Pages links must use `.html` extensions (already done in navbars!).
- **How found:** Inspected all `href` and `src` attributes across `.html` files.
- **Suggested fix:** Ensure `404.html` also uses relative paths (`css/editorial.css`, `index.html`).

---

## Passed Checks
- **A (Internal Links & Resume):** Every internal `href` and `src` across all HTML files resolves to an existing file on disk; `assets/docs/Aman_Kumar_Resume.pdf` exists.
- **C (Content & CV Accuracy):** Zero `lorem ipsum`, `TODO`, or `coming soon` placeholders; `Aman Kumar`, `Career Plan B / Uentree Services Pvt. Ltd.`, `Callience / Uentree Services Pvt. Ltd.`, and `Lovely Professional University (2022 - 2026)` match accurately.
- **F (Heading Hierarchy):** Every HTML page has exactly `H1 = 1`.
- **H (Secrets):** No API keys, tokens, or private credentials committed in the repository (`data/inquiries.json` is gitignored).

---

## Not Testable
- **E (Lighthouse Mobile Scores):** Lighthouse CLI / Chrome DevTools remote debugging is not enabled on this machine (`DevToolsActivePort` not found), so live mobile Lighthouse scores could not be measured.
- **I (Real-Device Safari / iOS / Firefox / Edge Rendering):** Only Windows local files and Express server checks were available; real-phone and cross-browser visual checks are marked NOT TESTABLE from this environment.
