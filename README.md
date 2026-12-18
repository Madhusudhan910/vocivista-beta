# vocivista.com: beta landing page

A single static file (`index.html`): no build step, no dependencies except Google Fonts (Sora + Inter).
It supports light and dark mode (follows the OS) and works from 360 px wide upwards.

## Before going live
1. **Connect the waitlist.** Set `WAITLIST_ENDPOINT` at the top of the script in `index.html` to an endpoint that
   accepts `POST {"email": "..."}` (a form service, a newsletter tool's API or your own small function). Until then,
   the form says "Sign-ups open soon. The waitlist is not connected yet." It never pretends to save an address.
2. **Privacy.** If you collect emails from EU visitors, add a privacy notice link next to the form (GDPR).
3. **Check every claim at launch time** (see BACKLOG.md, "Honest marketing"): the cloud workspace, AI mentor,
   human mentors and freshness updates must exist when the page goes public, or be marked "coming soon". The
   code review and the verification panel are labelled as examples.
4. **Prices** are the launch hypothesis from the backlog (Pro $49, Pro Plus $79, Teams custom). Update them in the
   `plans` array.

## Deploy (GitHub Pages)
This repo is served by GitHub Pages from `main` (root), with the custom domain in `CNAME`.
**Update the site:** edit `index.html`, commit, `git push`. It's live in about a minute.

DNS at the registrar (Hostinger):
| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | madhusudhan910.github.io |

Remove the old parking records first. Then turn on "Enforce HTTPS" in the repo's Settings → Pages once the
certificate is issued.

## Edit
Content lives in small arrays in the script (`steps`, `worlds`, `mentor`, `stakes`, `plans`, `faq`). The hero
illustration is inline SVG in the `.vista` block.
