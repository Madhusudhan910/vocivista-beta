# vocivista.com: beta site

> **Vocivista** · *Hear the engineers. See your future.*

The public beta site for Vocivista: AI engineering as a game you climb, where every level is real code in your
own repo. It takes no payments; it shows what's being built, in public, and collects beta sign-ups.

- **Live:** https://vocivista.com (GitHub Pages from `main`, root; custom domain via `CNAME`)
- **What's on the page and why:** [SPEC.md](SPEC.md) · **How to work on it:** [CLAUDE.md](CLAUDE.md) ·
  **What's left:** [BACKLOG.md](BACKLOG.md)

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site, in one file (HTML, CSS, JS); no build step. Fonts: Archivo + Inter (Google Fonts). Dark theme. |
| `favicon.svg` | The Rising V logo on a dark tile |
| `img/inside-*.jpg` | "Look inside" screenshots (early beta, demo progress) |
| `CNAME` | `vocivista.com` |
| `.nojekyll` | Serve files as they are |

## Run it locally
```bash
python3 -m http.server 5180 --bind 127.0.0.1    # then open http://127.0.0.1:5180/
```
Test at desktop, mid-size and phone widths, with Reduce Motion on and off, before pushing.
**Pushing `main` publishes the site live** within about a minute.

## Beta sign-ups
The form posts `{"email": "...", "track": "systems|agents|both"}` as JSON to `WAITLIST_ENDPOINT` (near the top of
the script in `index.html`), with `Accept: application/json`, which works with Formspree and similar. While it's
empty, the form says "Beta sign-ups open in a few days. Please check back soon." and never pretends to have saved
an address. To connect it: create a Formspree form, paste its URL into `WAITLIST_ENDPOINT`, test, push.

## Domain and DNS (Hostinger)
| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | madhusudhan910.github.io |

HTTPS: a Let's Encrypt certificate through GitHub Pages, with **Enforce HTTPS** on. Leave the Zoho mail records
(MX/TXT) untouched. Recommended: add GitHub's verified-domain TXT record (Settings → Pages).

## Honesty
Everything not built yet is labelled *Soon*, *Planned* or *In development*; screenshots with demo data say so;
there's no pricing during the free beta.
