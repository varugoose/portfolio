# Portfolio

Static site. No build step.

- `index.html` — all content. Copy the `<article class="project">` block to add a project.
- `styles.css` — tokens at the top (`:root`).
- `assets/` — demo media, favicon, resume PDF.

Placeholder files in `assets/` (`qftp-demo.gif`, `privacy-figure.png`) are stand-ins. Replace them, keeping the filenames, or update the `src` in `index.html`.

Local preview: `python3 -m http.server` then open http://localhost:8000
