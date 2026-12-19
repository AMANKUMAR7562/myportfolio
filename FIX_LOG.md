# Portfolio QA Fix Log

| ID | Status | File(s) Changed | Note |
|---|---|---|---|
| **QA-01** | **Fixed** | `assets/works/urbancart/*`, `urban-cart.html`, `js/urban-cart.js` | Renamed all Urban Cart mockups to clean lowercase kebab-case (`success-payment.png`, `order-history.png`, `cart.png`, `delivered.png`, etc.) and updated every reference. |
| **QA-02** | **Fixed** | `css/editorial.css`, `css/case-study-editorial.css` | Set mobile body font size to `16px`, enlarged `.ed-top-btn` to `44x44px`, and enforced `min-height: 44px` on mobile interactive buttons, tabs, and nav links. |
| **QA-03** | **Fixed** | `inquiries.html`, `css/case-study-editorial.css` | Aligned `inquiries.html` palette (`#5A1311` / `#A9271F` / `#F6F0E8`) and unified `Anton` / `Yellowtail` / `Poppins` typography across all pages, including preserving `Yellowtail` on `.ed-logo` (`Aman.`). |
| **QA-04** | **Fixed** | `css/editorial.css`, `css/case-study-editorial.css` | Added `@media (prefers-reduced-motion: reduce)` and `:focus-visible` keyboard focus outlines. |
| **QA-05** | **Fixed** | `404.html`, `services.html`, `about.html`, `projects.html`, `contact.html`, `nexus.html`, `urban-cart.html` | Created custom `404.html` and added Open Graph + Twitter meta tags to all public pages. |
| **QA-06** | **Fixed** | `index.html`, `about.html`, `contact.html`, `inquiries.html` | Added `rel="noopener noreferrer"` to all `target="_blank"` external and PDF links. |
| **QA-07** | **Needs owner** | `assets/works/*.png`, `assets/images/*.png` | High-res PNGs (>500 KB, e.g., `newseasongameplay.png`, `bgmilivestreamthumbnail.png`, `ozogaming.png`) were kept untouched to avoid quality loss; compress or convert to WebP if faster mobile load is desired. |
| **QA-08** | **Not fixed** | `js/app.js`, `js/canvas.js`, `js/panels.js`, `js/world.js`, `js/theme.js`, `js/cursor.js`, `css/3d.css`, `css/portavia.css` | Legacy Portavia/3D files are no longer loaded by the redesigned pages; kept in repo in case you want them as reference before deleting. |
| **QA-09** | **Fixed** | `css/editorial.css`, `css/case-study-editorial.css` | Added `min-height: 92dvh` Safari viewport fallback and `-webkit-backdrop-filter` on lightboxes. |
| **QA-10** | **Fixed** | `README.md` | Updated documentation to match the current multi-page architecture and GitHub Pages + Express setup. |
| **QA-11** | **Fixed** | `css/case-study-editorial.css` | Aligned `.cs-wrap` (`max-width: 1120px`, `24px` horizontal padding) with `.wrap` on `index.html`. |
| **QA-12** | **Fixed** | `404.html`, all `*.html` | Verified all internal asset and navigation paths are relative for GitHub Pages sub-path compatibility. |

---

## Needs Owner
1. **Image Compression (QA-07)**: Optionally compress/convert the 5+ large PNGs (>1 MB) in `assets/works/` to WebP for faster mobile loading.
2. **Real-Device & Lighthouse Verification**: Run mobile Lighthouse in Chrome DevTools and check Safari/iOS on a real phone once deployed to GitHub Pages.

**Site Status:** **Ready to publish** to GitHub Pages (all Critical and High issues are resolved, `0` broken paths, `0` bad filenames, and `node -c server.js` passed).
