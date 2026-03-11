# Rise Up Band Website

Static single-page website for **Rise Up**, Seattle's Hamilton and Broadway tribute band.

**Production URL:** https://riseup.band

## Project Structure

```
index.html              — Single page with all content
assets/
  css/
    main.css            — Primary custom styles
    about.css           — Photo gallery section styles
    one-page-style.css  — Navigation overrides
    bootstrap.min.css   — Bootstrap 3
    owl.carousel.css    — Carousel plugin styles
  js/
    script.js           — Smooth scrolling
    jquery-1.11.2.min.js
    bootstrap.min.js
    owl.carousel.min.js
  images/
    season1/            — Photos from 2017-2020
    season2/            — Photos from 2022
robots.txt              — Search engine crawler rules
sitemap.xml             — Sitemap for search engines
```

## Setup

```bash
npm install
```

## Linting & Validation

Run all linters:

```bash
npm test
# or
npm run lint
```

Run individually:

```bash
npm run lint:html    # HTML validation (html-validate)
npm run lint:css     # CSS linting (stylelint)
npm run lint:css:fix # CSS linting with auto-fix
```

## Local Development

No build step required. Serve the files with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

> **Note:** YouTube embeds require HTTP/HTTPS and will not work when opening `index.html` directly via `file://`.

## Tech Stack

- HTML5 / CSS3 / JavaScript
- Bootstrap 3
- jQuery 1.11.2
- Owl Carousel

## SEO

The site includes:
- Meta description and keywords
- Open Graph and Twitter Card tags
- JSON-LD structured data (MusicGroup schema)
- Canonical URL, robots.txt, and sitemap.xml
- Descriptive image alt text
