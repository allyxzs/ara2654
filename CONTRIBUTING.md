# Contributing to ARA 2654 — Landscape Guide · Plains

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of landscape-guiding knowledge — viewpoints, routes, wildlife and plant spotting, local history, light and season on plains — are especially welcome.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no accounts, trackers, analytics or network calls. Field notes stay in browser storage.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits text in one language must update the other two in the same pull request, keeping meaning equivalent. Place and species names should keep local forms with explanations.
- **Safety and respect:** guidance must keep lightning, heat and flash-flood advice conservative, and respect private land, livestock, nesting areas and cultural sites.
- **No build step:** plain HTML, CSS and JavaScript only.

## Running the tests
```bash
node tests/run.mjs
```
The suite checks that the page, the three READMEs, the banner and the workflows exist and stay consistent. It must pass before and after your change; CI runs the same command on every push and pull request.

## Making a change
1. Fork and branch from `main`, e.g. `fix/salt-pan-viewpoint-wording`.
2. Keep each commit focused, imperative messages: "Add dawn route sequencing".
3. Update `docs/guide.md` and `examples/scenarios.md` when advice changes.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Open a pull request in any of the three languages, describing what changed, why, and how you tested it.

## Style
- Slow looking: prompts that make visitors name what they see before moving on.
- Concrete signs over abstractions: "termite-mound shadows", "gallery forest ribbons".
- Metric units; state season and hour whenever light is described.

## Reporting problems
Open an issue with language, browser, the outing you described, the agent's route, and what the landscape actually offered. Region and season matter — include both.
