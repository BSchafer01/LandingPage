# Landing Page

Company landing page for AEC-focused software development business.

## Structure

```
src/
  ├── index.html       # Main HTML file
  ├── styles/
  │   └── main.css     # Styles
  ├── scripts/
  │   └── main.js      # Client-side JavaScript
  └── assets/          # Images and static assets
```

## Development

```bash
# Install dependencies
npm install

# Start local development server
npm run dev
```

Visit http://localhost:3000

## Build

```bash
# Build for production (copies src/ to dist/)
npm run build

# Preview production build
npm run preview
```

## GitHub Pages Deployment

The site is static and ready for GitHub Pages, with workflow automation included at `.github/workflows/deploy-pages.yml`:

1. Build: `npm run build`
2. The `dist/` folder contains the production-ready site
3. In repository settings, set **Pages > Source** to **GitHub Actions**

## Tech Stack

- Pure HTML, CSS, JavaScript (no framework dependencies)
- Static site compatible with GitHub Pages
- Minimal dependencies (serve for local dev only)
