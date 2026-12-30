# Techno Company

A static, self-contained company-specific interview preparation web app featuring curated question banks, complexity comparisons, and an interactive Coding Studio.

## Features

- **Company Interview Hub (`company-interview.html`)** — Explore company-specific interview sets and problem tracks.
- **Complexity Matrix** — Compare `O(n)` vs `O(1)` solutions and trade-offs with loadable implementations.
- **Coding Studio** — Practice solutions across Java 8/17/21, Python 3, C++20, Go, JavaScript, and SQLite.
- **Light / Dark theme & skins** persisted in `localStorage`.

## Project Structure

```text
Techno-company/
├── index.html                  # Redirects to company-interview.html
├── company-interview.html      # Main Company Interview app
├── css/                        # Stylesheets (techno, company-interview, skins)
├── js/                         # Client-side scripts (techno, sprite, company-interview)
├── data/
│   └── company-interview-data.js
├── images/                     # Brand favicon.svg (#f59e0b Amber), icons, site.webmanifest
└── .github/workflows/deploy.yml
```

## Run Locally

Serve the folder with any static HTTP server:

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then open `http://localhost:8000` (automatically redirects to `company-interview.html`).

## Deployment (GitHub Pages)

This repository includes `.github/workflows/deploy.yml` configured to deploy on every push to `main` or `master`:

1. Push this folder as its own GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to **GitHub Actions**.
4. Push to `main` or `master` to trigger the deployment and get the live URL.
