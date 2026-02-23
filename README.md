# KP Manjunath – DevOps Engineer Portfolio

A modern, single-page portfolio with a professional dark theme.

## Quick start

1. **Add your photo**  
   Place your profile image as `assets/profile.jpg`. If it’s missing, a placeholder is shown.

2. **Open the site**  
   Open `index.html` in a browser, or run a local server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit http://localhost:8000

## Deployment (GitHub Pages)

The repo includes a GitHub Actions workflow that deploys the site on every push to `main`.

**One-time setup:**

1. Push this repo to GitHub (including the `.github/workflows/deploy.yml` file).
2. In the repo on GitHub: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push any commit to `main` (or run the workflow manually from the **Actions** tab).

After that, the site will be live at:

**https://kpmanjunath-hub.github.io/kpManjunath/**

Each push to `main` will trigger a new deployment automatically.

## Structure

- `index.html` – Single-page layout (hero, summary, skills, experience, education, contact)
- `css/styles.css` – Styling (typography, layout, responsive)
- `js/main.js` – Footer year, mobile nav toggle
- `assets/` – Profile image (`profile.jpg`) and placeholder
- `.github/workflows/deploy.yml` – GitHub Actions workflow for automatic deployment
