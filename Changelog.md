# Changelog — rsvp-speed-reader

Dates from git history. Newest first. No tags or versions exist.

## 2026-05-16
- CI: opt GitHub Actions into Node.js 24 runners (`FORCE_JAVASCRIPT_ACTIONS_TO_NODE24`).
- Added: GitHub Pages deploy workflow (`.github/workflows/deploy.yml`, on push to `main`).
- Fixed: ORP focal index for two-letter words (`len <= 2` -> position 0), matching the documented table.
- Fixed: HTML-escape words in the word display and context strip (`escapeHtml`), so `<`, `>`, `&`, `"` in source text no longer corrupt the display.
- Fixed: removed `.rtf` from accepted file types (plain-text read produced raw RTF markup).
- Fixed: replaced `your-username` placeholder URLs in `index.html` and `README.md` with `LSaiko`.
- Fixed: landing-page hero demo counter now wraps with modulo instead of growing unbounded.

## 2026-03-12
- Initial upload: `speed-reader.html`, landing page `index.html`, README, ARCHITECTURE, CONTRIBUTING, MIT license.
