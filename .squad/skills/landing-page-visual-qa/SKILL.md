---
name: "landing-page-visual-qa"
description: "Lightweight acceptance pass for static landing page updates"
domain: "testing"
confidence: "high"
source: "vasquez"
---

## Patterns

### Visual pass gate

For static landing pages, run `npm run build` and reject acceptance if any primary nav anchor (`href="#..."`) lacks a matching section ID or if referenced hero assets are missing from `src/assets/`.

### Verification notes format

Report: (1) checklist item, (2) evidence observed, (3) pass/fail, (4) actionable fix owner-ready wording.

### First-pass visual rhythm

For production-safe static landing pages, use a dark hero and footer with a light content middle, keep a shared max content width (~1120px), and prefer CSS gradients/tokens over external hero images to avoid missing-asset regressions in GitHub Pages deploys.
