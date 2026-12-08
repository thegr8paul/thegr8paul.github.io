# thegr8paul.github.io

Paul Schlegel's personal website + CV. Static HTML/CSS/JS, no build step,
bilingual (German/English) with a header toggle.

## Local preview

```
cd portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

A static server is required (not opening the files directly) because the
header/footer are loaded via `fetch()` from `partials/`.

## Deploy

Push to `main` on `github.com/thegr8paul/thegr8paul.github.io` – GitHub Pages
(Settings → Pages: "Deploy from branch: main / (root)") publishes it
automatically at https://thegr8paul.github.io/.

```
git add -A && git commit -m "…" && git push
```

## Structure

```
index.html          Home
career.html          Full CV / timeline
projects.html        Project cards grouped by category, with tags
project-*.html       One detail page per project
tags.html            Tag overview
contact.html         Contact details + links
partials/            Shared header.html / footer.html, loaded via fetch()
assets/css/style.css Design system
assets/js/main.js    Partial includes, language switcher, nav toggle
assets/img/          Portrait + gallery/<project-slug>/ images
assets/fonts/, assets/video/
assets/files/        Downloadable CV PDFs (de/en)
```

## Editing translations

Every translatable element carries `data-de` / `data-en` attributes (can
contain inline HTML like `<strong>`). `assets/js/main.js` swaps the visible
content based on the toggle state and remembers the choice in
`localStorage`. To add a new translatable element, give it matching
`data-de="..."` and `data-en="..."` attributes.
