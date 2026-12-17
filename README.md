# AQUORA — Watching Pakistan's Water from Space
Applications of ICT end-term static website · Institute of Space Technology

## Important design note
The brief says this project must continue the group's previous Website Planning
design. That approved design (topic, sitemap, wireframes, colours, fonts) has
not been provided yet, so this build documents its own design below. If the
approved design differs, the pages/colours must be matched to it before
submission — do not submit this as the approved design without checking.

## Design used here
- Colours: navy #0B3556, teal #0E9A8B, light blue #EFF7F9, amber #F4B942
- Font: Arial / Helvetica (system font, works offline)
- Layout: same sticky header + navigation and same footer on every page,
  one shared stylesheet (css/style.css), cards, mobile one-column layout
- Images: 4 original illustrative SVG diagrams in images/ (labelled
  illustrative — no live satellite data is claimed anywhere)

## Sitemap (home + 7 pages)
1. index.html — Home: idea, why water needs watching, shoreline idea
2. about.html — What AQUORA is and its principles
3. how-it-works.html — 4 steps: image, water mask, compare, message
4. water-bodies.html — Tarbela, Mangla, Rawal, Hanna, Keenjhar, Attabad
5. technology.html — Sentinel-2, Landsat, NDWI, HTML, CSS, GitHub Pages + limits table
6. gallery.html — the 4 diagrams with captions
7. team.html — 3 group members (2 placeholders to fill)
8. contact.html — project details + simple mailto form (no server/database)

## Contribution record (fill real names before submission)
- Muhammad Hamza (CS-06-A, 250201037): topic, home/about, shared structure
- Member 2 (name/reg: ______): content pages, images/assets
- Member 3 (name/reg: ______): contact, testing, publishing

## Viva — explain it in simple words
- HTML = structure (header, nav, main, section, footer, a, img, table, form)
- CSS = look. One file, so changing one colour changes all 8 pages.
- class = a name given to elements that should look the same (.card, .button)
- Navigation links are relative (about.html), so the site works offline and online.
- @media (max-width: 800px) makes cards one column on phones.
- No JavaScript, no server, no database — exactly as the brief requires.
- NDWI highlights water because water absorbs near-infrared light.
- Honest limit: satellite area is not exact volume; clouds can block the view.

## Run it
Open index.html in any browser. For GitHub Pages: push this folder to a
public repository, then Settings → Pages → Deploy from branch (main, / root).
