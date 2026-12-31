# Maa Bhawani Construction & Contractor Website

A responsive, single-page business website for Maa Bhawani Construction & Contractor, a construction and flooring service provider based in Ujjain, Madhya Pradesh.

The site presents the business, its services and project imagery, and provides direct contact paths for prospective customers.

## Website sections

- **Home:** introductory hero section, service highlights and business statistics.
- **About:** business introduction and proprietor profile.
- **Services:** house construction, tiles work, marble work, Kota stone, floor polishing and renovation.
- **Gallery:** project and service imagery.
- **Contact:** enquiry and contact links.
- **Navigation:** desktop navigation and a mobile menu.

The page content is primarily written in Hindi/Hinglish with English service labels.

## Technology

This is a static HTML, CSS and JavaScript website:

- `index.html` — page structure, content and interactive markup.
- `index.css` — responsive layout, typography and visual styling.
- `images/` — service, owner and supporting images.
- `logo.jpg` — site logo and favicon.
- Google Fonts — DM Sans, Noto Sans Devanagari and Playfair Display.
- GSAP 3.12.5 and ScrollTrigger — animation libraries loaded from a CDN.

There is no package manifest or build tool in the repository root.

## Run locally

No dependency installation or compilation is required. From the repository root, start any static file server, for example:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

You can also open `index.html` directly in a browser, although a local HTTP server is preferable for consistent asset loading.

## Deployment

Deploy the repository's static files to any static web host or conventional web server. Preserve the relative paths to `index.css`, `logo.jpg` and the `images/` directory.

The page loads fonts and GSAP assets from external services, so those features require network access. If you change CDN dependencies, update the corresponding script and stylesheet references in `index.html`.

## Content and brand reference

The [Maa Bhawani brand document](maa_bhawani_brand_document.md) contains the broader brand positioning, service descriptions, visual identity and communication guidance. The website's page content and styling are maintained in `index.html` and `index.css`.

## Notes

- This repository contains the website source, not a server-side booking or customer-management application.
- Contact actions are links embedded in the page; no backend form-processing service is documented in the inspected source.
- Business claims and project statistics are displayed as site content and have not been independently verified.
- Browser, accessibility and deployment testing have not been performed as part of this README update.
