# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Scope, priorities, architecture | Ripley | Project direction, trade-offs, design review |
| Frontend UI and content layout | Parker | Hero section, component styling, responsive behavior |
| Build setup and deployment wiring | Hicks | npm scripts, static build setup, GitHub Pages readiness |
| Testing and quality checks | Vasquez | Test plans, acceptance checks, edge-case validation |
| CI/CD and hosting automation | Bishop | GitHub Actions workflows, Pages deployment, release checks |
| Code review | Ripley | Review PRs, check quality, suggest improvements |
| Testing | Vasquez | Write tests, find edge cases, verify fixes |
| Scope & priorities | Ripley | What to build next, trade-offs, decisions |
| Async issue work (bugs, tests, small features) | @copilot 🤖 | Well-defined tasks matching capability profile |
| Session logging | Scribe | Automatic — never needs routing |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, evaluate @copilot fit, assign `squad:{member}` label | Ripley |
| `squad:ripley` | Pick up issue and complete the work | Ripley |
| `squad:parker` | Pick up issue and complete the work | Parker |
| `squad:hicks` | Pick up issue and complete the work | Hicks |
| `squad:vasquez` | Pick up issue and complete the work | Vasquez |
| `squad:bishop` | Pick up issue and complete the work | Bishop |
| `squad:copilot` | Assign to @copilot for autonomous work (if enabled) | @copilot 🤖 |

## Rules

1. **Eager by default** — spawn all agents who could usefully start work, including anticipatory downstream work.
2. **Scribe always runs** after substantial work, always as `mode: "background"`. Never blocks.
3. **Quick facts → coordinator answers directly.**
4. **When two agents could handle it**, pick the one whose domain is the primary concern.
5. **"Team, ..." → fan-out.** Spawn all relevant agents in parallel as `mode: "background"`.
6. **Anticipate downstream work.** If a feature is being built, spawn tester and docs work in parallel when possible.
