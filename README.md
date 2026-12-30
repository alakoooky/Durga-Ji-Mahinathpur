# Shri Durga Ji Mahinathpur

Official website for Shri Durga Ji Mahinathpur, built as a responsive, multi-page website to present the temple's information, heritage, gallery, family history, contact details, and donation information.

**Live website:** https://durgajimahinathpur.com

## Overview

This repository contains the source code for the deployed website. It is a static front-end project built with HTML, CSS, and JavaScript.

The shared JavaScript file loads reusable page sections (navigation, footer, navigation cards, and advertisement areas) and provides the gallery lightbox interaction.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home page and main website entry point |
| `family.html` | Family and lineage information |
| `memory.html` | Temple history and memories |
| `gallery.html` | Photo gallery |
| `finance.html` | Donation and financial information |
| `contact.html` | Contact information |

## Technology

- **HTML5** — page structure and content
- **CSS3** — styling, layout, and responsive presentation
- **JavaScript** — shared components and interactive behaviour
- **Tailwind CSS** — precompiled utility styles included in the main stylesheet
- **Google Fonts** — typography loaded through CSS imports

No front-end build step is required for the current source structure.

## Project structure

```text
Durga-Ji-Mahinathpur/
├── index.html
├── family.html
├── memory.html
├── gallery.html
├── finance.html
├── contact.html
├── nav.html
├── footer.html
├── navigation-cards.html
├── ads-right.html
├── ads-bottom.html
├── assets/
│   ├── css/
│   │   ├── main.css
│   │   └── ads.css
│   ├── js/
│   │   └── common.js
│   └── images/
├── docs/
│   ├── DEPLOYMENT.md
│   └── PROJECT_STRUCTURE.md
├── .gitignore
└── README.md
```

The HTML pages and shared component files currently remain at the repository root because the deployed site uses relative paths and JavaScript fetch requests. Keeping these paths unchanged avoids breaking existing page navigation and component loading.

## Run locally

You can preview the website using any static HTTP server. From the repository root, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Use a local HTTP server rather than opening the HTML files directly, because shared sections are loaded using JavaScript `fetch()` requests.

## Deployment

The site is deployed at [durgajimahinathpur.com](https://durgajimahinathpur.com). For deployment and maintenance notes, see [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Maintenance notes

- Preserve the existing root-level HTML paths unless all navigation links and component-loading paths are updated together.
- Keep shared UI changes in `nav.html`, `footer.html`, and `assets/js/common.js` where applicable.
- Store website images and other static media under `assets/images/`.
- Do not commit operating-system metadata, editor settings, generated files, credentials, or local logs.

## Status

The website is deployed. This repository is maintained as the source-code repository for the live website.
