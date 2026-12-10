# Architecture overview — rsvp-speed-reader

The annotated code walkthrough is [`ARCHITECTURE.md`](ARCHITECTURE.md); this is the short map. Note that `ARCHITECTURE.md` predates the 2026-05-16 fixes (see Known limitations).

## Purpose
Browser-based RSVP reader: shows one word at a time at 60-1,000 WPM with the ORP letter highlighted. Accepts pasted text, PDF, DOCX/DOC, TXT, MD. Personal/portfolio utility; no regulatory context.

## Module map
| Path | Role |
|---|---|
| `speed-reader.html` | The whole app. Inline sections: state, `escapeHtml`, `getFocalIndex`, `renderWord`, `renderContext`, `getDelay`, `showWord`/`startPlayback`/`stopPlayback`, `loadText`, `handleFile`, event wiring |
| `index.html` | Landing page with a looping hero demo and an "Open App" link |
| `.github/workflows/deploy.yml` | GitHub Pages deploy of the repo root on push to `main` |

## Data flow
```
file drop / picker / textarea
  -> handleFile: .pdf -> PDF.js text items | .docx/.doc -> Mammoth.extractRawText | .txt/.md -> File.text()
  -> loadText: collapse whitespace, split into words[], reset idx, enable controls, preview word 0
  -> showWord loop: renderWord (escaped spans, focal letter) + renderContext + updateProgress
     -> getDelay(word) -> setTimeout(showWord)
```
`getDelay` = `60000/wpm`, x1.8 when the word ends in punctuation (if enabled), plus 4% of the base delay per character beyond 8.

## Key decisions (reasoning in code and history)
- **Single file, no build** for zero-install sharing and `file://` use (accepted costs: no unit tests, no caching split).
- **Recursive `setTimeout`** so a slow render cannot stack timers; `idx` increments before scheduling so pause/resume continues at the next unshown word.
- **ORP on alphanumerics only** so attached punctuation does not shift the focal letter. Commit 8d0b5cc (2026-05-16) changed the first breakpoint from `len <= 1` to `len <= 2` so two-letter words match the documented table.
- **`escapeHtml` on every `innerHTML` write** (same commit) after source text containing `<`, `>`, `&`, `"` corrupted the display.
- **RTF dropped from accepted types** (same commit) because `File.text()` yields raw RTF markup, not prose.
- **Pages deploys the repo root**, so `index.html` is the site entry and `speed-reader.html` the app.

## Constraints
Browser only. PDF.js 3.11.174 and Mammoth 1.6.0 come from cdnjs; fonts from Google Fonts. Parsing runs on the main thread.

## Known limitations
- `ARCHITECTURE.md` still shows the pre-fix `len <= 1` ORP breakpoint and `renderWord` without `escapeHtml`.
- README says the parser libraries are "only loaded when needed" and the app is "fully offline"; the code loads both via `<script>` tags in `<head>` on every visit, and fonts come from a CDN. Plain-text reading still works if they fail to load (per README, not exercised here).
- `.doc` is accepted but routed to Mammoth, which targets DOCX; legacy `.doc` support was not verified.
- README keyboard table says arrow keys step one word; code only steps when not playing.
- No automated tests; README performance figures are not measured anywhere in the repo. `CONTRIBUTING.md` still has a `your-username` clone URL.
- Roadmap items in README (phrase highlighting, localStorage bookmarks, theming panel, sentence mode, browser extension) are planned, not built.
