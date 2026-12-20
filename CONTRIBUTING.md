# Contributing to ARA 2746 — Field Biologist · Bees

Thank you for improving this local-first, trilingual (EN/PT/ES) bee Field Biologist agent. Contributions should make surveys more repeatable, identifications more honest and conclusions better supported.

## Before you change anything
- Open `index.html` and try English, Portuguese and Spanish.
- Read `docs/guide.md` and `examples/scenarios.md`: standardised effort, covariates, photo vouchers, morphogroups for uncertain bees, and separation of observation from inference are the core workflow.
- Keep it local-first: no accounts, trackers, analytics, external fonts or network calls for core features. Field data stays on the user's device unless deliberately exported.

## Making a change
1. One focused change per commit/pull request: a fix, a translation, a survey template or a scenario.
2. **i18n parity is mandatory.** Any user-visible string changed in one language must change in all three (EN, PT-BR, ES) in the same change, including the three READMEs.
3. Prefer the plain HTML/CSS/JavaScript already used; no new dependencies or build steps.
4. Scientific honesty: label illustrative counts as examples, state identification uncertainty, never present invented records as observations, and include effort/weather context in example results.
5. Safe guidance only: permits, sting-allergy planning, no opening wild nests, no lethal trapping for questions observation can answer, no exact locations of vulnerable nests.

## Tests
Run before submitting:

```bash
node tests/run.mjs
```

All checks must pass; they verify required files (including `docs/banner.svg`, `tests/run.mjs`), trilingual content and page structure. Extend `tests/run.mjs` in the same change if you add required files or language strings.

## Commit messages and issues
Short imperative summaries, e.g. `Add paired-watch template for flower strips`. For content corrections, cite the identification trait or method involved. For bugs, give browser, language, steps, expected and actual behaviour.
