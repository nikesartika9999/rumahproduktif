# Rumah Produktif Website

A responsive, bilingual (Bahasa Indonesia / English) static website for the Rumah Produktif standalone brand.

## Preview locally
No build step or package installation is required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.

For a local server (recommended), run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Deploy to Netlify
1. Extract the ZIP.
2. Open Netlify and choose **Add new site → Deploy manually**.
3. Drag the extracted `rumah-produktif-website` folder (the folder containing `index.html`) into the deploy area.

The included `netlify.toml` sets the publish directory and basic security headers.

## Deploy to GitHub Pages
1. Create a GitHub repository and upload the contents of this folder.
2. In repository Settings → Pages, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`.

This is a plain static site, so no Vite base path or build command is needed.

## Before public launch
- Replace `partnerships@rumahproduktif.id` with the confirmed business email.
- Connect the intended domain and configure DNS.
- Replace illustrative project imagery and concept descriptions with approved project assets when available.
- Add a privacy notice and a real form/CRM endpoint if collecting personal data. Current contact links open the visitor's email app.
- Review the brand name and domain availability before committing to the domain.

## Notes
- Images and Google Fonts are loaded from external services and require an internet connection.
- Project cards are explicitly marked as development concepts, not completed or committed projects.
