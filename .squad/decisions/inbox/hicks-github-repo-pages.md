# Hicks Decision: GitHub repo bootstrap + Pages deploy path

- Date: 2026-03-06
- Owner: Hicks

## Decision

Use a GitHub Actions Pages workflow (`.github/workflows/deploy-pages.yml`) that runs `npm ci`, builds with `npm run build`, uploads `dist/`, and deploys on pushes to `main`.

## Why

- Matches existing static-site build behavior with no framework-specific assumptions.
- Keeps deployment reproducible and avoids manually committing built artifacts.
