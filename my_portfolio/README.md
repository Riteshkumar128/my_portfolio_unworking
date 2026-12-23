# Riteshkumar Choudhari — Developer Portfolio

Single-page portfolio (HTML, CSS, JavaScript, Three.js) with a slowly rotating 3D developer orb,
four colour themes, an interactive terminal, project previews, internship details and certificates.

**Live site:** https://riteshkumar128.github.io/my_portfolio/

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Deploy (free) with GitHub Pages
1. Push this repo to GitHub (branch `main`).
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. After about a minute the site is live at `https://riteshkumar128.github.io/my_portfolio/`.

## Edit content
All profile, skills, projects and certificates live in the `CONFIG` object near the top of the script in `index.html`.
Project GitHub/live-demo links are `null` until verified; add them in `CONFIG.projects`.

## Files
- `index.html` — the whole site
- `assets/` — resume and certificate PDFs
- `.nojekyll` — tells GitHub Pages to serve files as-is
