# Karthick Raja R — Portfolio

A responsive, accessible personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Files

- `index.html` — portfolio content and page structure
- `style.css` — responsive styling and visual design
- `main.js` — mobile navigation, reveal-on-scroll and footer year
- `profile.jpg` — portrait extracted from page 1 of the supplied resume PDF
- `resume.pdf` — the original supplied resume PDF

All local asset references are relative to the project root. There are no build tools, packages or dependency folders.

## Run locally

Open `index.html` directly in a modern browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

For Vercel, import this folder as a static site. Set the framework preset to **Other**, leave the build command empty, and set the output directory to `.` (the project root). The resume is served at `/resume.pdf`.

## Content note

Portfolio content is based on the supplied resume. No extra qualifications, project dates or contact details have been added.
