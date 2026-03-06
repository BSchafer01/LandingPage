# Squad Decisions

## Active Decisions

- 2026-03-06: Team cast uses the Alien universe for persistent naming.
- 2026-03-06: Initial squad is Ripley, Parker, Hicks, Vasquez, and Bishop with Scribe and Ralph.
- 2026-03-06: Project stack is HTML/CSS/JavaScript targeting GitHub Pages hosting.
- 2026-03-06: **Project Structure:** Minimal static site with vanilla HTML/CSS/JS, simple Node.js build script, `serve` for dev, GitHub Pages-compatible output to `dist/`. Trade-off: no asset optimization, but appropriate for single-page landing site. Future: can add Vite/Parcel/Tailwind if needed.
- 2026-03-06: **Visual Design (Parker Pass):** Standardize initial landing page around dark-to-light-to-dark section rhythm with amber accent CTAs and pill controls, implemented with pure HTML/CSS for GitHub Pages safety. Keeps design close to reference style while avoiding framework complexity and preserving maintainable static hosting.
- 2026-03-06: **Acceptance Criteria (Vasquez QA):** Visual-pass acceptance gates on three checks: (1) navigation anchors resolve to real section IDs, (2) hero background asset reference is valid (CSS gradient used, no missing files), (3) automated build (`npm run build`) succeeds. All criteria now satisfied and visually approved.

## Governance

- All meaningful changes require team consensus
- Document architectural decisions here
- Keep history focused on work, decisions focused on direction
