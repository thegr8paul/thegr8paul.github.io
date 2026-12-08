# AGENTS.md — thegr8paul.github.io

Context file for AI coding agents working on Paul Schlegel's personal
website + CV. Read fully before changing anything.

## Goal & hosting

Personal site on GitHub Pages: `https://thegr8paul.github.io/`. The repo
must be named exactly `thegr8paul.github.io` (GitHub username
`thegr8paul`); it goes live on push to `main`. It was originally
`paulschlegel.github.io` and renamed 2026-09-22 after a 404 — never
reintroduce the old name as repo/deploy name.

**No build step.** Plain HTML/CSS/JS, no framework, no bundler, no npm at
runtime. Must work from a static server and on GitHub Pages.

## Structure

```
index.html, career.html, projects.html, tags.html, contact.html
project-*.html          # one detail page per project
partials/header.html, footer.html   # fetched by main.js (needs a server, not file://)
assets/css/style.css, assets/js/main.js
assets/img/gallery/<project-slug>/  # ALL images of a project, one folder each
assets/img/ (site-wide only: portrait, noise.png unused-but-keep)
assets/fonts/, assets/video/, assets/files/Paul_Schlegel_Lebenslauf_{de,en}.pdf  # generated, see below
README.md
```

Pages: Home, Career, Projects (+ detail pages), Tags, Contact. A blog and
an activities page were removed on request — don't re-add unasked.

## Bilingual (DE default, EN switcher)

Every translatable element carries `data-de` / `data-en` (simple inline
HTML allowed); `main.js` swaps the content, choice persisted in
`localStorage`. Keep both languages populated on all pages. Translations
are Claude-made; Paul may still review them.

## Design

Technical, precise, surveying/point-cloud/architectural-drawing feel — not
a generic SaaS template. Avoid: cream+terracotta, dark+neon, soft-shadow
SaaS cards, tracked-out all-caps eyebrows, em-dash labels, arrows on every
link.

- Colors: `--paper` `#FFFFFF` (plain white, grain/wash removed 2026-09-20),
  `--ink` `#14181F` (links, nav, focus, icons), hairline `#C9CCC3`,
  `--mist` `#EEF1EC` (panels). **No blue accent.** Color accents are for
  tags only: 6 pastel categories `--tag-ai/collab/bim/impact/software/design`
  via a second class (`class="tag tag-bim"`). Every new tag needs a category.
- Fonts: self-hosted **Antique Legacy** (`--font-sans`, only Semibold 600 /
  Bold 700 exist, so body text renders heavy — known, accepted) +
  IBM Plex Mono (Google Fonts, `--font-mono`) for tags/labels/captions.
  Copy the existing `<link>` line when adding pages.
- Layout: left-aligned, hairlines, minimal radius. `--content-max: 1320px`.
  Light mode only. Motion sparing; respect `prefers-reduced-motion`;
  visible focus states; responsive down to mobile.
- Links underlined by default; hover feedback via shadow/translateY, not color.
- Global `[hidden]{display:none !important}` exists on purpose.

## Contact details (use exactly as given)

- Name: Paul Schlegel
- Email: paul-schlegel@online.de
- LinkedIn: https://www.linkedin.com/in/paul-schlegel-5593031a6
- GitHub: https://github.com/thegr8paul
- Location: Freiburg im Breisgau, Germany

Phone number and birth date are deliberately **not** on the site or in
this file — don't add them.

## CV content (career.html)

Freiberufliche Tätigkeiten — BIM-Dienstleistung, Freiburg, 2024–heute
- Ansprechpartner Software/Hardware; IFC-Modellierung & BIM-Koordination
  (Archicad); modellbasierte LV-Erstellung (NOVA AVA); Lidarscan-Leistungen
  (Leica Geosystems)

Freiwilligenarbeit — Robert-Dyckerhoff-Stiftung, Mae-Sariang, Nordthailand, 2023–2024
- Initiierung, Planung & Bau "Bamboo Study Hub" (Bibliothek); Sanierung von
  acht Schul-Badezimmern (Bauleitung); IT-Einführungskurse (HTML, Python,
  Three.js) und Englischunterricht

Studentischer Mitarbeiter — Eva Schwär Dipl.Ing. Freie Architektin, Kißlegg / Schwarzwald, 2021–heute
- Visualisierungen & BIMx-3D-Rundgänge; Genehmigungs-, Ausführungs- und
  Bauzeitenpläne; Abstimmung mit Gewerken / Protokollierung

Architektur & Stadtplanung — Bachelor, Universität Stuttgart, 2020–2023
- Bachelorarbeit "SolFibreHouse — parametrische Aufstockung"
- Planify — Grundriss-App als Einstiegsprojekt in Python, gemeinsam mit
  Magnus entwickelt (NOT the old "Algorithmic Floorplan Generator /
  ICD / Wortmann" framing — that was a misattribution, never reintroduce)

Praktikum Zimmerei — Wolf Holzbau GmbH, Bad Krozingen-Hausen, 2020
Abitur — Robert-Gerwig-Schule, Furtwangen, 2017–2020
Kaderathlet Nordische Kombination — DOSB Skiinternat, Furtwangen, 2015–2020

Skills: Python, Three.js, CAD/CAM
Expertise: Rhino, Grasshopper (Karamba), IFC-Modellierung, 3D-Laserscan-Registrierung, Archicad
Data & KI: Pandas, TensorFlow, Keras, Deep Learning, Reinforcement Learning, Cloud Computing, Agentic AI & RAG (MCP)
Sprachen: Englisch (fließend), Deutsch (Muttersprache)
Interessen: Serieller Holzbau, Robotik im Bauwesen
Hobbys: Architektur, Skifahren, Podcasts hören, 3D-Druck, PC-Bau

Removed on purpose, don't re-add without asking: "Living Timber Bridge",
soft-skill filler (Stressresistent, kooperativ), Klimawandel, Spanisch/Thai,
IFC.js, HTML and Computational Design as skills.

## Projects (projects.html)

`projects.html` has exactly 3 categories (Paul's explicit decision; when
adding a project, ask which one — don't guess from tags):
- **Data Science & AI**: testware.dev, Nextcloud für Architekturbüros
- **Architektur**: Sanierung | Aufstockung Mehrfamilienhaus
  (`project-wilhelmstrasse-5.html`, file/folder names unchanged),
  Schwarzwaldhaus, Bestandsaufstockung Einfamilienhaus, Bamboo Study Hub
- **Studien- & Forschungsprojekte**: SolFibreHouse, Planify

`index.html` has its own fixed 3-card teaser (testware, Sanierung|Aufstockung,
Bamboo Study Hub).

| Project | Tags | Notes |
|---|---|---|
| testware.dev | LLM, RAG, Team | LLM+RAG platform for digital-twin workflows; with Mitesh, Thais, Emanuel; Paul = RAG pipeline + domain knowledge. Links: testware.dev, github.com/thegr8paul/testware-frontend. Demo video. |
| Nextcloud für Architekturbüros | Nextcloud, Open Source, KI, Controlling | Self-hosted for Schwär Architektur, manageable by the owner; AI on the DB, German-hosted open-source models only; basis for cost controlling. |
| Sanierung \| Aufstockung Mehrfamilienhaus | Laserscanning, BIM, Bauleitung, Holzbau, Team | Scan, permit docs, site management, timber work with Schwär Architektur. Gallery contains real bid prices/vendor names — Paul approved. |
| Schwarzwaldhaus | Laserscanning, Punktwolke, BIM, Cloud-Computing | Solo. |
| Bestandsaufstockung Einfamilienhaus | BIM, Genehmigungsplanung, Elektroplanung, Holzbau, Team | Permit + electrical planning, full BIM model handed to the carpenter. |
| Bamboo Study Hub | Volunteering, Construction | See CV. |
| SolFibreHouse | Parametric Design, Grasshopper, Computational Design | Bachelor thesis. |
| Planify | Computational Design, Team | With Magnus; first Python project; backend hand-built without AI, frontend AI-generated; self-hosted; Three.js + Python. Demo video. |

Don't invent projects. ScanTag was removed (never built). The `Product`
tag was removed. The tag group "Team & Zusammenarbeit" is now
`Sonstiges`/`Other`.

## Components & conventions

- **Cards**: `<a class="card"><div class="card-thumb">…</div><h3
  class="card-title">…</h3></a>` — portrait 3:4 thumb, mini title below, no
  text/tags/overlay on the card (explicit request). Layered shadow at rest,
  border + lift on hover (applied to `.card-thumb`). Descriptions and tags
  live on the detail pages and `tags.html`.
- **`.detail-thumb`** shows the inline-SVG pictogram (`.detail-logo`) for
  every project; real photos stay in card thumbs and galleries only.
- **Gallery** (`.gallery > .gallery-stage > figure.gallery-slide >
  .slide-media`): one slide visible at a time, sliding via `translateX` in
  `initGalleries()`, wraps around, full-bleed, caption below the image,
  left-aligned to the image. No heading above it. Keep `.slide-image` height
  ≤ 48vw (3:2 box must fit the 11% padding). Portrait photos need a per-image
  inline `object-position`; line art/screenshots use `background-color:#FFF`
  + `object-fit: contain`. Unfinished slides use `.is-placeholder` ("Bild folgt").
- **Adding images** (no scanner/manifest, by design — Paul chose manual):
  1. Put files in `assets/img/gallery/<project-slug>/` with `01-`, `02-`
     prefixes in the intended order (deliberate narrative, not upload order).
  2. Process with Pillow: EXIF-transpose, flatten alpha to white, long edge
     ≤1600px, JPEG q82–84 for photos/renders, q90+ for line art/screenshots;
     delete the raw originals afterwards (no multi-MB files in `assets/`).
  3. Edit the project's `<figure>` blocks by hand in the same order.
  HEIC → `sips -s format jpeg`; PDF pages → `pdftoppm -jpeg -r 200`.
  Check new batches for duplicates of images already used. Ask before
  publishing a new kind of sensitive data. Card thumbnail may reuse gallery
  slide 1. Every project keeps exactly one gallery folder (also empty
  `planify/`); no loose project images in `assets/img/`.
- **Video** (`.video-block > .video-frame + .video-bar`): custom play/pause,
  scrub bar, time label; `autoplay muted loop playsinline`, **no native
  `controls`**, full container width, `<video>` is `position:absolute; inset:0`.
  Wired in `initVideoToggles()`. Compress with `ffmpeg -vf scale=1920:-2
  -crf 26 -preset slow -movflags +faststart` (`-an` if silent, else
  `-c:a aac -b:a 128k`). Originals archived in iCloud `Portfolio/Videos/`.
- **Tags**: tag chips on detail pages are `<a href="projects.html?tag=<slug>">`
  (slug = lowercase, spaces→hyphens). Each card has `data-tags="slug …"`;
  `initTagFilter()` filters by `?tag=` and hides empty sections. Counts on
  `tags.html` are hand-maintained — update when a tag is reused.
- **Noise texture** `assets/img/noise.png` is unreferenced now; keep it.
  If a grain is ever needed again, use a real PNG, not an SVG `feTurbulence`
  data URI (renders black in Chromium).

## CV PDFs

Source of truth lives **outside this repo**: `~/code/privat/cv/` (`data.json`
+ `build.py`). `python3 build.py --publish` writes the public PDFs (no
phone, street address or birth date) into `assets/files/`. The full
versions stay local in `cv/out/`. Never edit the PDFs here by hand and
never put the private variants in this repo. Links switch DE/EN via
`data-de-href` / `data-en-href` (handled in `main.js`).

## Local testing & deploy

```
python3 -m http.server 8000     # then open http://localhost:8000
```
Gotchas: `http.server` has no Range support, so video seeking resets
locally (fine on GitHub Pages) — use `npx serve .` for video tests, but
`serve` strips `?tag=` on its clean-URL redirect, so use `http.server` for
tag-filter tests. Headless Chromium needs
`--autoplay-policy=no-user-gesture-required` to autoplay muted videos that
have an audio track.

Deploy: push to `main` of `https://github.com/thegr8paul/thegr8paul.github.io.git`;
Settings → Pages → "Deploy from branch: main / (root)". Commits on this
repo are authored by Paul himself (his choice: no Claude co-author trailer).

## Open decisions

- Review the machine-translated DE↔EN copy on career.html / projects.html.
- Whether Schwarzwaldhaus and Nextcloud should also carry the `Team` tag
  (Paul tagged the other Architekturbüro projects as team work) — ask first.
- Whether body text should get a lighter font than Antique Legacy
  Semibold (needs a regular-weight file or a separate `--font-sans-body`).
- Custom domain later (needs `CNAME` + DNS) — out of scope.
