# CLAUDE.md: vocivista-beta (the marketing site)

The public beta site at **https://vocivista.com**, served by GitHub Pages from `main` (root). **Pushing `main`
publishes it live within about a minute.** Push only when the owner asks. This repo is public: never put private
notes, emails or secrets here.

## Files
- `index.html`: the whole site (HTML, CSS and JS inline, no build step)
- `favicon.svg`: the Rising V on a dark tile
- `img/inside-*.jpg`: the "Look inside" product screenshots
- `img/og.jpg`: the 1200×630 social preview (a screenshot of the hero; re-shoot it when the hero changes)
- `robots.txt`, `sitemap.xml`: for search engines; bump `<lastmod>` in the sitemap when the page changes
- `CNAME`: `vocivista.com`
- `.nojekyll`
- `SPEC.md`, `BACKLOG.md`

## How to work
- **Preview:** `python3 -m http.server 5180 --bind 127.0.0.1`, then open http://127.0.0.1:5180/. Stop the server
  afterwards.
- **Test before pushing:**
  - desktop 1440×900, a mid-size window (~850×800), 1280×720 and phone 390–402 px wide, with **Reduce Motion on
    and off**
  - no page errors and no horizontal overflow
  - the owner checks on an iPhone with Reduce Motion on
- **Headless browser:** playwright-core with Microsoft Edge
  (`/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge`).
- After pushing, check the Pages build: `gh api repos/Madhusudhan910/vocivista-beta/pages/builds/latest`.

## Rules
- **SEO:** the FAQ, the mentor list and the default route's cards are written in the HTML, not built by JS, so
  crawlers that don't run JS see them. The FAQ's JSON-LD (`FAQPage`) must match the visible FAQ word for word.
- **Honest marketing:** label unbuilt features *Soon*, *Planned* or *In development*; say so when screenshots show
  demo data. No "built by top engineers" claim until named reviewers exist. **No pricing on the site** during
  the free beta.
- **Reduced motion:** the scroll climb stays (it follows the visitor's scroll); only decorative motion stops (snow,
  confetti, the flag wave, pulsing, chip pop-in, roadmap loops, Look-inside auto-play).
- **The waitlist** posts to `WAITLIST_ENDPOINT` (Formspree-compatible). While it's empty the form says sign-ups
  open soon, and it never pretends to save an address.
- **Keep the hero calm:** the headline, one line of description, 3 core chips, 2 buttons. "Soon" features belong
  in the roadmap section.
- **Never fake product screens** that don't exist yet (e.g. leaderboards, multiplayer). Keep them as "Soon" in the
  roadmap. Screenshots come from the real game (a throwaway copy with demo progress is fine if labelled).
- **DNS lives at Hostinger.** Never touch the Zoho mail records.
