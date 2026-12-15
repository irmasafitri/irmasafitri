# Irma Safitri — Portfolio

Static portfolio site (no build step). Hash-based routing, so it works on GitHub Pages without extra config.

## Deploy on GitHub Pages
1. Create a new repository and push these files to the `main` branch (keep `index.html` in the root).
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<username>.github.io/<repository>/`.

## Structure
- `index.html` — the whole site (styles and scripts inline)
- `assets/images/` — project and profile images
- `assets/Irma-Safitri-Resume.pdf` — resume linked from the home page
- `.nojekyll` — tells GitHub Pages to serve files as they are

Fonts load from Google Fonts, so the site needs an internet connection to show them.
