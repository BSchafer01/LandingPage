# Project Context

- **Owner:** Brandon Schafer
- **Project:** Simple company landing page for an AEC software development company
- **Stack:** HTML, CSS, JavaScript, GitHub Pages
- **Created:** 2026-03-06T03:38:22.715Z

## Learnings

- Initial team setup complete.
- **Project Structure (2026-03-06):** Established minimal static site architecture for GitHub Pages. Key paths: `src/index.html` (main page), `src/styles/main.css` (styles), `src/scripts/main.js` (client JS), `scripts/build.js` (build script). Build outputs to `dist/`. Uses `serve` for local dev, no framework dependencies.
- **Architecture Decision:** Chose vanilla HTML/CSS/JS over framework for simplicity and GitHub Pages compatibility. Trade-off: no bundler optimizations, but appropriate for single-page landing site.
- **Build Workflow:** `npm run dev` (local preview), `npm run build` (static copy to dist), `npm run preview` (preview built site).
- **Content Foundation:** Implemented complete landing page structure based on reference image: hero section, platform features, stats, CTA, footer. Ready for Parker (frontend) to refine styling and Bishop (DevOps) to configure deployment.
- **Decisions Merged (2026-03-05):** Project structure decision captured in squad decisions.md for team reference.
