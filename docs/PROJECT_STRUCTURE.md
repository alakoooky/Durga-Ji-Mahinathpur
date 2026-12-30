# Project Structure

This document describes the current source layout. It is deliberately documentation-first: the deployed website uses relative paths, so files are not moved simply for cosmetic folder organisation.

## Root-level HTML files

| File | Responsibility |
| --- | --- |
| `index.html` | Main landing page |
| `family.html` | Family and lineage page |
| `memory.html` | History and memories page |
| `gallery.html` | Image gallery |
| `finance.html` | Donation and finance page |
| `contact.html` | Contact page |
| `nav.html` | Shared navigation markup |
| `footer.html` | Shared footer markup |
| `navigation-cards.html` | Shared navigation-card section |
| `ads-right.html` | Right-side advertisement section |
| `ads-bottom.html` | Bottom advertisement section |

## Assets

- `assets/css/main.css` — primary stylesheet, including the compiled Tailwind utility CSS and project styles.
- `assets/css/ads.css` — advertisement-related styles.
- `assets/js/common.js` — shared UI initialisation, component loading, and gallery lightbox behaviour.
- `assets/images/` — images and visual assets used by the website.

## Shared component loading

The main page sections are maintained as separate HTML files. `assets/js/common.js` loads the navigation, footer, navigation cards, and advertisement sections into their corresponding page containers.

The gallery lightbox is also initialised through the shared JavaScript file.

## Why the HTML files remain in the root

The current website relies on relative paths for page navigation, stylesheets, images, and JavaScript fetch requests. Moving pages or shared component files into folders would require coordinated changes to those references.

For this maintenance pass, preserving the working paths is safer than introducing a directory restructure that could break the deployed website.
