# Hieu Hoang Portfolio

Static, no-build portfolio, live at **<https://hieuhoang1910.github.io/>**. Version 3 (December 2026): an AI-engineer
portfolio covering ATLAS, the research agents and review apps, NASA's M3 CubeSat and the M-SAT thrusters, and the
cold plate viewer. The July 2026 site is kept locally in `archive/site-v1-2026-07/` (its own README is there).

## Live pages and QR codes

- Portfolio: <https://hieuhoang1910.github.io/>
- Digital business card: <https://hieuhoang1910.github.io/card.html>
- Resume page: <https://hieuhoang1910.github.io/resume.html>
- Resume PDF: <https://hieuhoang1910.github.io/downloads/Hieu_Hoang_Resume.pdf>
- `assets/qr/` - QR codes for the homepage and the card page (high error correction; the SVGs scale for print)
- `assets/share/` - share images: `hieu-card.png` (1200x630), `hieu-card-vertical.png` (1080x1920),
  `portfolio-share.jpg` (the homepage's link preview)

The URLs of `index.html`, `card.html` and `resume.html` must stay stable: the QR codes point to them.

To update the site, edit files and push to `main`; GitHub Pages redeploys in about a minute.

## Folder structure

```text
index.html, card.html, resume.html   live pages (stable URLs)
favicon.svg                          shared favicon (arc mark)
assets/kit/                          design system for index.html: system.css/js, motion, layout,
                                     cards, the pinned-chapters moment, the diagram, tool icons
assets/images/portfolio/             photos and screenshots used by index.html (with 600/720 px phone copies)
assets/images/profile/               hieu-profile-avatar.jpg (card page and share images)
assets/css/card.css                  business card styles
assets/fonts/                        Resume Serif (Latin Modern Roman 10, TrueType copy) for resume.html
assets/qr/, assets/share/            QR codes and share images
downloads/                           Hieu_Hoang_Resume.pdf, Hieu_Hoang.vcf
tools/                               sources for regenerating the share images
hieu/, huyen/, huyen-preview/, us/   separate preview pages added on 2026-07-19 (not part of the main site)
archive/                             (gitignored, local only) July site, V2 concept, old resumes, removed
                                     site images (site-v3-removed/)
private/                             (gitignored, local only) personal source material
```

## Open locally

No build step. Serve the folder over HTTP, because the page loads ES modules (any free port except 8742):

```text
python -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

## Regenerating generated files

Resume PDF (after editing `resume.html`, which is the single resume source):

```text
msedge --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="downloads/Hieu_Hoang_Resume.pdf" "file:///C:/Vinnotek/portfolio/resume.html"
```

Share images (after editing `tools/card-image*.html`):

```text
msedge --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --screenshot="assets/share/hieu-card.png" "file:///C:/Vinnotek/portfolio/tools/card-image.html"
msedge --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1080,1920 --screenshot="assets/share/hieu-card-vertical.png" "file:///C:/Vinnotek/portfolio/tools/card-image-vertical.html"
```

QR codes were generated with Python `segno` (error level H) for `https://hieuhoang1910.github.io/` and
`https://hieuhoang1910.github.io/card.html`.

## Content rules

- No internal figures from Vinnotek reports (evaluation results, counts) on the site or the resume.
- Company screenshots: general views only, approved by Hieu on 2026-12-21.
- The drone frame project is left out of the portfolio.
- Sources and image credits: `SOURCES.md`.
- The SLM Printability Checker is left out of the site and both resumes (Hieu, 2026-12-22); its screenshot is kept
  locally in `archive/site-v3-removed/`.
- Odoo is not named on the site or the resumes, and "Early Signal Algorithm" is always spelled out (Hieu, 2026-12-22).

## Resume style

`resume.html` follows the layout of Hieu's earlier LaTeX resume (`private/ATS_resume_101.pdf`): Latin Modern serif,
centred name and contact lines, navy (#1f3864) section headings with a rule, organisation and place on one line, role
and dates in italics on the next, and plain bullets. For ATS parsers the bullets are inline text (no positioned
elements, so the PDF text stays in reading order) and ligatures are turned off, so words such as "identifies" are
extracted as plain letters. The fonts are TrueType copies because Edge embeds the original CFF fonts as Type 3.

A separate general engineering resume (aerospace, additive manufacturing and AI) uses the same style. It is not
published: its source is `private/resume-engineering/Hieu_Hoang_Resume_Engineering.html`, rendered with the same
Edge command to `Hieu_Hoang_Resume_Engineering.pdf`.

