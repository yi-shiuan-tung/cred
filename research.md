# Codebase Research Report: `cred`

## Overview

`cred` is a **static academic project page** built from the [Academic-project-page-template](https://github.com/eliahuhorwitz/Academic-project-page-template) by Eliahuhorwitz (modernized September 2025 version). It is a single-page website designed to showcase an academic research paper with multimedia content, author information, and citation tools. The repository is currently in its **template state** — all content is placeholder (TODO comments throughout) and has not yet been customized with actual research.

- **Repository:** https://github.com/yi-shiuan-tung/cred.git
- **Branch:** master (single commit: `e420c5b "Initial commit"`)
- **License:** Creative Commons Attribution-ShareAlike 4.0 International

---

## Project Structure

```
cred/
├── .nojekyll                          # Disables Jekyll on GitHub Pages
├── README.md                          # Template usage instructions
├── index.html                         # Main page (520 lines)
└── static/
    ├── css/
    │   ├── bulma.min.css              # Bulma CSS framework (v0.9+)
    │   ├── bulma.css.map.txt          # Source map
    │   ├── bulma-carousel.min.css     # Carousel plugin styles
    │   ├── bulma-slider.min.css       # Slider plugin styles
    │   ├── fontawesome.all.min.css    # FontAwesome icons
    │   └── index.css                  # Custom styles (753 lines)
    ├── js/
    │   ├── bulma-carousel.js / .min.js
    │   ├── bulma-slider.js / .min.js
    │   ├── fontawesome.all.min.js     # ~1.2 MB
    │   └── index.js                   # Custom logic (142 lines)
    ├── images/
    │   ├── carousel1-4.jpg            # Placeholder carousel images
    │   └── favicon.ico
    ├── pdfs/
    │   └── sample.pdf                 # Placeholder poster
    └── videos/
        ├── banner_video.mp4           # Teaser video
        └── carousel1-3.mp4           # Video carousel clips
```

Total size: ~11 MB (dominated by media assets). No build system, no package manager, no backend.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Markup** | Plain HTML5, semantic elements |
| **Styling** | Bulma CSS framework + custom CSS (CSS variables, flexbox, grid) |
| **JavaScript** | Vanilla JS + jQuery 3.5.1 (for carousel init only) |
| **Icons** | FontAwesome 6 + Academicons (via CDN) |
| **Fonts** | Google Fonts — Inter (400, 500, 600, 700, 800) |
| **PDF Viewer** | Adobe Document Cloud SDK (loaded but poster uses iframe fallback) |
| **Deployment** | GitHub Pages (static hosting, no build step) |

All dependencies are vendored locally in `static/` except Academicons, jQuery, Adobe SDK, and Google Fonts which load from CDNs.

---

## How the Page Works

### HTML Structure (`index.html`)

The page is a single HTML document with these sequential sections:

1. **`<head>` (lines 1-179)** — Extensive metadata:
   - Primary meta tags (title, description, keywords, author)
   - Open Graph tags for Facebook/LinkedIn sharing
   - Twitter Card tags for Twitter previews
   - Academic citation meta tags (`citation_title`, `citation_author`, `citation_pdf_url`) for Google Scholar indexing
   - Two JSON-LD structured data blocks: one `ScholarlyArticle` schema and one `Organization` schema
   - Performance hints: `preconnect` to 5 external domains, async CSS loading via `preload`/`onload` pattern, `defer` on all scripts, `noscript` fallback for CSS

2. **Scroll-to-top button (line 185)** — Fixed position, appears after 300px scroll

3. **More Works dropdown (lines 190-235)** — Fixed top-right button that opens a panel listing 3 related papers (links to arXiv)

4. **Hero section (lines 238-314)** — Paper title, author list with personal links, institution, conference, and action buttons (Paper PDF, Supplementary, Code, arXiv)

5. **Teaser video (lines 318-333)** — Autoplay/muted/looped banner video with subtitle

6. **Abstract (lines 336-351)** — Light background section with justified text

7. **Image carousel (lines 354-392)** — 4-item Bulma carousel with lazy-loaded images

8. **YouTube embed (lines 397-415)** — Responsive 16:9 iframe

9. **Video carousel (lines 418-449)** — 3-item carousel with HTML5 video elements

10. **PDF poster (lines 456-469)** — Embedded PDF via iframe

11. **BibTeX citation (lines 474-492)** — Code block with copy-to-clipboard button

12. **Footer (lines 495-511)** — Attribution and license

### JavaScript Logic (`static/js/index.js`)

142 lines of vanilla JS + jQuery, providing 5 features:

1. **More Works Dropdown** (lines 4-37): `toggleMoreWorks()` toggles `.show` class. Click-outside and Escape key listeners close it.

2. **BibTeX Copy** (lines 40-73): `copyBibTeX()` uses `navigator.clipboard.writeText()` with a fallback creating a temporary `<textarea>` for older browsers. Shows "Copied!" feedback for 2 seconds via CSS trick (text set to "Cop" + CSS `::after` appends "ied!").

3. **Scroll-to-top** (lines 76-91): `scrollToTop()` uses `window.scrollTo({ behavior: 'smooth' })`. Scroll listener toggles `.visible` class at 300px threshold.

4. **Video autoplay on visibility** (lines 94-120): `setupVideoCarouselAutoplay()` uses `IntersectionObserver` with 0.5 threshold — plays videos when 50% visible, pauses when out of view. Catches autoplay rejection errors gracefully.

5. **Carousel initialization** (lines 122-142): jQuery `$(document).ready` initializes Bulma carousel (1 slide, infinite loop, 5-second autoplay) and Bulma slider, then calls `setupVideoCarouselAutoplay()`.

### CSS Architecture (`static/css/index.css`)

753 lines of modern CSS with:

- **CSS Custom Properties** (lines 1-24): 20+ variables for colors, shadows, gradients, border-radius, and transitions. Uses a Tailwind-inspired color palette (slate, blue, sky tones).
- **Transition standard**: `all 0.3s cubic-bezier(0.4, 0, 0.2, 1)` — a Material Design easing curve used consistently.
- **Hover effects**: Consistent `translateY(-2px)` lifts with shadow escalation on interactive elements.
- **Author link underlines**: Animated gradient underline using `::after` pseudo-element (lines 184-197).
- **Section title accents**: Gradient underline via `::after` on `.title.is-3` (lines 321-331).
- **Responsive breakpoints**: Three tiers:
  - `max-width: 480px` — phones (stacked full-width buttons, smaller text)
  - `max-width: 768px` — small tablets (reduced padding, repositioned dropdown to bottom)
  - `769px-1024px` — tablets (moderate padding adjustments)
- **Print styles** (lines 736-750): Hides dropdown, disables animations, removes button styling.
- **Accessibility** (lines 726-732): Focus outlines with `2px solid` primary color and `2px offset`.
- **Page load animation** (lines 711-724): `fadeInUp` keyframe (opacity 0 + translateY 30px to normal) on all sections.

---

## Performance Optimizations

1. **Critical vs. non-critical CSS split**: `bulma.min.css` and `index.css` load synchronously. Carousel, slider, and icon CSS load asynchronously via `<link rel="preload" as="style" onload="...">`.
2. **Deferred JavaScript**: All 6 `<script>` tags use `defer` attribute.
3. **DNS prefetch**: `<link rel="preconnect">` for 5 external domains (Google Fonts, gstatic, Google AJAX, Adobe, jsDelivr).
4. **Lazy image loading**: Carousel images use `loading="lazy"`.
5. **Video `preload="metadata"`**: Videos only load metadata until played.
6. **Minified assets**: All vendor CSS/JS shipped as `.min` versions.
7. **Font display swap**: Google Fonts loaded with `display=swap` for FOIT prevention.

---

## SEO and Social Sharing

The template includes comprehensive metadata for discoverability:

- **Google Scholar**: `citation_title`, `citation_author`, `citation_publication_date`, `citation_conference_title`, `citation_pdf_url` meta tags.
- **Social preview**: Open Graph (Facebook/LinkedIn) and Twitter Card meta tags with 1200x630 image specification.
- **Structured data**: JSON-LD `ScholarlyArticle` schema with authors, affiliations, keywords, abstract, and `isAccessibleForFree: true`. Separate `Organization` schema for the lab/institution.
- **Robots**: `index, follow` directive.

---

## Notable Details and Quirks

1. **BibTeX copy feedback bug**: In `index.js` line 49 and 66, the button text is set to `'Cop'` (not `'Copied!'`). The full word is achieved through a CSS `::after` pseudo-element on `.copy-text` that appends `"ied!"` when the `.copied` class is active (see `index.css` line 417-418). This is a clever but fragile approach — changing the button markup would break the feedback text.

2. **`window.HELP_IMPROVE_VIDEOJS = false`** (line 1 of `index.js`): Suppresses VideoJS analytics/improvement requests. This is a legacy artifact — VideoJS is not actually used in the project.

3. **Duplicate carousel IDs**: Both the image carousel (line 358) and video carousel (line 423) use `id="results-carousel"`. This is invalid HTML (IDs must be unique) but works because Bulma carousel targets the `.carousel` class, not the ID.

4. **Adobe SDK loaded but unused**: `documentcloud.adobe.com/view-sdk/main.js` is loaded (line 106) but the poster section uses a plain `<iframe>` instead. The SDK is dead weight (~additional network request).

5. **jQuery used minimally**: jQuery 3.5.1 is loaded solely for `$(document).ready()` and the carousel/slider initialization (3 lines of actual use). The rest of the JS is vanilla. This is a prime candidate for removal — `DOMContentLoaded` would suffice.

6. **No service worker or offline support**: The site is purely online with no caching strategy beyond browser defaults.

7. **No analytics out of the box**: Statcounter integration exists as a commented-out placeholder (line 513-517).

8. **Mobile dropdown repositioning**: On screens ≤768px, the "More Works" button moves from top-right to bottom-right (`top: auto; bottom: 2rem`), and its dropdown opens upward instead of downward.

---

## What Needs Customization (TODO Summary)

The template has ~50 TODO comments. Key areas to fill in:

- Paper title, author names, and institution (appears in 6+ places including meta tags)
- arXiv paper ID (used in 3 links)
- GitHub repository URL
- Social media handles (Twitter)
- Domain URL (used in meta tags and structured data)
- Abstract text
- Teaser video and description
- Carousel images and descriptions
- YouTube video ID
- Video carousel content
- Poster PDF
- BibTeX citation entry
- Related works in the dropdown (3 placeholder entries)
- Social preview image (1200x630px)
- Favicon (currently the template author's Dreambooth image, per README)
- Conference name and year
- Publication date

---

## Summary

This is a well-crafted, performance-conscious static template for academic paper pages. It requires zero build tooling — just edit `index.html`, replace assets, and deploy to GitHub Pages. The CSS is modern (custom properties, smooth animations, responsive design) and the JS is minimal but functional. The main gaps are the duplicate HTML ID, the unused Adobe SDK and jQuery dependency overhead, and the fragile BibTeX copy text approach. The repository is in its initial template state with no customization applied yet.
