# Rulee Medical Christmas Card Studio

A self-contained HTML/CSS/SVG greeting-card project. No API key and no build step required.

## Files
- `index.html` — card preview and export controls
- `assets/rulee-logo.webp` — supplied Rulee Medical logo

## Run locally
Open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000

Do not open `index.html` directly with `file://` because the browser may block loading the logo asset.

## Export
- Landscape: 1600 × 900, PNG export at 3× = 4800 × 2700
- Portrait: 1080 × 1350, PNG export at 3× = 3240 × 4050
- SVG export remains scalable and editable in vector software.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and the entire `assets` folder.
3. Open repository Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Open the published Pages URL.
