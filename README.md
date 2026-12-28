# Sri Utami: Online CV

Online CV for **Sri Utami**, Quality Assurance and Product Operations professional with experience in banking, multifinance, and insurance.

**Live site:** <https://utamisri10.github.io/>
**Portfolio:** <https://utamisri10.github.io/portfolio/#overview>

## About this project

A single-page CV built with plain HTML and CSS, with no framework and no build step. It is hosted on GitHub Pages and can be downloaded as a print-ready A4 PDF from the page itself.

## Features

- Responsive layout for desktop and mobile
- **Download PDF** button that uses the browser's print function (`window.print()`)
- Print stylesheet tuned for A4:
  - The four highlight stats stay on one row
  - Section headings are never left alone at the bottom of a page
  - Tools group labels stay together with their items
  - Timeline dots are not clipped at the page edge
  - Long experience entries can continue onto the next page
- Company logos in the experience and expertise sections
- External links open in a new tab

## Project structure

```
.
├── index.html     # The whole CV: content, styles, and print rules
├── foto.jpg       # Profile photo
├── logo-*.png     # Company logos (Moladin, AXA, Docotel, Anabatic, banks, ...)
└── README.md
```

## Run locally

No installation is needed.

1. Clone or download this repository.
2. Open `index.html` in Chrome or Edge.

Keep an internet connection on, because fonts are loaded from Google Fonts (Fraunces and Plus Jakarta Sans).

## Export the PDF

1. Open `index.html` in Chrome or Edge.
2. Click **Download PDF**, or press `Ctrl+P` (`Cmd+P` on Mac).
3. Use these settings:
   - Destination: **Save as PDF**
   - Paper size: **A4**
   - Margins: **Default**
   - Scale: **Default**
   - Background graphics: **checked**
4. Check the preview, then save.

Tip: export from the repository folder so the logos and photo load. Without them the page breaks may land in slightly different places.

## Updating the content

All content lives in `index.html`:

- **Experience:** add or edit a `<div class="job">` block. Projects under a company use `<div class="project">`.
- **Projects & Publications:** edit the last `<section>` of the main column.
- **Skills:** edit the `<ul class="skills">` lists in the sidebar.
- **Print layout:** adjust the rules inside `@media print` near the top of the file.

After any content change, re-check the PDF preview to confirm the page breaks still look right.

## Tech

- HTML5 and CSS3 (flexbox, grid, `@media print`)
- Google Fonts: Fraunces, Plus Jakarta Sans
- GitHub Pages for hosting
