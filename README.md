# Veridian MindCare — GitHub Pages export

## Upload
1. Create a repository (e.g. `veridian-mindcare`).
2. Upload everything in this folder to the repository root (keep the folders `services/`, `providers/` … intact).
3. Settings → Pages → Source: Deploy from branch → main → / (root) → Save.
4. Wait 1–2 minutes. Site appears at `https://<username>.github.io/veridian-mindcare/`.

## Why the other pages were 404 before
GitHub Pages does not map `/services` to `services.html`.
Each page now lives in its own folder as `index.html`, so `/services/`, `/providers/`, `/contact/` etc. all work.

## What is in here
- index.html — home
- services/index.html, adhd-evaluation/index.html, providers/index.html,
  contact/index.html, resources/index.html, privacy/index.html, book/index.html
- provider.jpg, provider-gracie.jpg, og-image.jpg, favicon.ico, favicon-64.png
- .nojekyll — tells GitHub Pages to serve the files as they are (do not remove; it is a hidden file)
- 404.html — custom not-found page

## Notes
- All links are relative, so the site works both at `username.github.io/repo/` and at a custom domain.
- There is no Blog page in this export — the rebuilt site never had one.
