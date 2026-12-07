# github-pages-site
Gardner-Programs.github.io: the public Gardner Programs website (static HTML: landing page plus privacy and terms pages for CodeHound and the AI Assistant). Status: active.
Use when: changing the public website, the privacy policy or terms text, or the custom domain.

## Run
Static site, no build. Edit the `.html` files and commit to `master`.
GitHub Pages serves branch `master` (keep it; do not rename to `main`). Custom domain is in `CNAME` (gardner-programs.xyz).
Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.

## Verify
`./check` - gitleaks on the repo plus a check that every `.html` file has `<html lang`, `<title>` and a viewport meta. Pass = last line `check: PASS github-pages-site`. Offline.

## Rules
- Publish only: GitHub Pages deploys on push to `master`, so only push finished pages.
- Privacy and terms pages are public legal text; change them only when the owner asks.

## Layout
- `index.html` - landing page
- `codehound-privacy.html`, `codehound-tos.html` - CodeHound extension policies
- `assistant-privacy.html` - AI Assistant (personal Finances app, Google OAuth) privacy policy
- `CNAME` - custom domain, do not edit casually

## Gotchas
- Branch `master`, not `main`: the rest of the workspace uses `main`.
- The repo's remote is Gardner-Programs/Gardner-Programs.github.io (public).
