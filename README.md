# Aman Kumar — Creative Strategist & Product Designer Portfolio

A multi-page editorial portfolio built with **HTML5**, **CSS3**, **Vanilla JavaScript**, and an optional **Node.js / Express** backend for contact inquiry persistence. Works both as a **static site on GitHub Pages** and in **full-stack mode** locally.

---

## Project Structure

```text
myportfolio-main/
├── index.html                 # Home landing page (Hero, About preview, Experiences, Projects teaser, Contact)
├── services.html              # Services, process, pricing packages & FAQ
├── about.html                 # Story, metrics, tools & career journey
├── projects.html              # Case study showcase & 15-item filterable Graphic Archive + Lightbox
├── contact.html               # Dedicated contact form, next steps & FAQ
├── nexus.html                 # Nexus AI — Logistics Control Tower case study
├── urban-cart.html            # Urban Cart — E-Commerce App UI Redesign case study
├── inquiries.html             # Inquiries Hub dashboard (/inquiries)
├── 404.html                   # Custom 404 page for GitHub Pages
├── server.js                  # Optional Express server & /api/contact endpoint
├── css/
│   ├── editorial.css          # Editorial Oxblood/Crimson/Cream design system & layout
│   ├── case-study.css         # Base case study layout components
│   ├── case-study-editorial.css # Unified editorial theme & typography overrides for case studies
│   └── ...
├── js/
│   ├── gallery.js             # Graphic Archive filtering & keyboard lightbox
│   ├── contact.js             # Contact form validation & submission
│   ├── nexus-case-study.js    # Nexus AI interactive case study controls
│   └── urban-cart.js          # Urban Cart interactive journey loop & lightbox
└── assets/
    ├── docs/                  # Aman_Kumar_Resume.pdf
    ├── images/                # Portrait assets
    └── works/                 # Case study mockups & graphic design archive
```

---

## Running Locally

### Option 1: Node.js Server
```bash
npm install
npm start
```
Open **[http://localhost:3000](http://localhost:3000)**. Contact submissions are saved to `data/inquiries.json`.

### Option 2: Static / GitHub Pages
All navigation links use relative `.html` paths so the site works directly on **GitHub Pages** (`https://<username>.github.io/<repo>/`) with zero build steps.
