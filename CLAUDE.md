# CLAUDE.md — rsvp-speed-reader

Single-page RSVP (Rapid Serial Visual Presentation) speed reader: one word at a time with an Optimal Recognition Point (ORP) focal letter. Plain HTML/CSS/vanilla JS, no build step, deployed to GitHub Pages. See `README.md`, `ARCHITECTURE.md` (annotated walkthrough), `overview_architecture.md` (short map), `Changelog.md`.

## Claude role
**Maintainer.** No runtime Claude call, no backend, no data leaves the browser.
- NEVER claim measured reading-speed or comprehension gains; none are measured in the repo. The README's "Performance" figures (e.g. ~50,000 words/s, <200 ms startup) are unmeasured assertions: do not repeat them as fact.
- NEVER add a build step or framework without an explicit decision; the single-file design is deliberate (`ARCHITECTURE.md` section 1, `CONTRIBUTING.md`).

## Non-negotiable constraints
- `speed-reader.html` stays a single self-contained file; the core read/display loop must work offline for TXT/MD (PDF.js and Mammoth come from cdnjs, Google Fonts via `@import`).
- Any text from a document that is written with `innerHTML` must go through `escapeHtml()` (added in commit 8d0b5cc to fix display corruption on `<`, `>`, `&`, `"`).
- Keep the playback loop on recursive `setTimeout`, with `idx` incremented before scheduling the next word (documented in code and `ARCHITECTURE.md`).
- Keep `getFocalIndex` consistent with the README ORP table: 1-2 chars -> 0, 3-5 -> 1, 6-9 -> 2, 10-13 -> 3, 14+ -> 4 (letters/digits only; punctuation stripped).
- Repo-specific Python rules (Pydantic, `pathlib`, `os.getenv`) do not apply: there is no Python here.
- Use the real GitHub owner `LSaiko` in URLs, never the `your-username` placeholder.

## Layout
- `speed-reader.html` the application (CSS, HTML, JS inline)
- `index.html` portfolio landing page (hero demo animation, links to `speed-reader.html`)
- `.github/workflows/deploy.yml` uploads the repo root (`path: '.'`) to GitHub Pages on push to `main`
- `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, `LICENSE` (MIT)

## Commands
No package manager, tests, linter or CI test job exist in the repo.
```
open speed-reader.html          # macOS; `start speed-reader.html` on Windows
python -m http.server           # optional static server, then browse to it
```
Manual check per `CONTRIBUTING.md`: Chrome, Firefox and Safari; TXT works offline.

## Conventions
- Vanilla JS only for core logic; comment the *why* of non-obvious decisions.
- State is flat module-level variables (`words`, `idx`, `playing`, `timer`, `wpm`).
- Colours come from CSS custom properties on `:root`.
- Keyboard shortcuts are ignored while a TEXTAREA or INPUT has focus.
