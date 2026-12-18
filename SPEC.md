# SPEC: vocivista.com (beta marketing site)

## Goal
Showcase what is being built, in public, and collect beta sign-ups. It takes no payments.

## Brand
- **Name and meaning:** Vocivista, from *voci* (voice) + *vista* (vision).
- **Tagline:** "Hear the engineers. See your future."
- **Logo: Rising V.** A V that dips and climbs higher than it started, ending in an orange sun dot.
  - **Gradient:** `#6aa8ff` → `#ffc14d` → `#ff6b3d`
  - **Favicon:** the V on a `#0b1230` tile
- **Wordmark: "Snow + sunrise".** **VOCI** in `#f5f8ff` (navy on light backgrounds) and **VISTA** in a
  `#ffc14d` → `#ff6b3d` gradient; Archivo 900, wide, uppercase.
- **Palette:** background `#070b1c`, panels `#0f1733` / `#141f45`, text `#eaf0fb`, muted `#a3afcf`, ice
  `#a8d4ff`, flag `#ff6b3d`, gold `#ffcf73`, ok `#5fe0a8`.
- **Fonts:** Archivo (display) and Inter (body), from Google Fonts.

## Page structure (top to bottom)
1. **Nav:** the logo and wordmark, a BETA pill, links (Look inside · Routes · Mentor · Roadmap · FAQ), and "Join
   the beta list".
2. **The summit climb (a pinned scroll scene):**
   - **Night intro:**
     - label "Early beta · built in public"
     - headline "Hear the engineers. See your future."
     - the line "Not another course. A game you climb, where every level is real code in your own repo."
     - chips: Level map and boss fights · Three lives, real stakes · Proof by commit
     - buttons: Join the beta list / See the routes
   - **The climb:** a zoom into **Base Camp at 5,364 m** (Pick your route) → **Camp I** 6,065 m, Learn →
     **Camp II** 6,400 m, Build (Python or TypeScript, Java on its way) → **Camp III** 7,162 m, Prove →
     **Camp IV** 7,950 m, Face the boss (three lives) → **Summit** 8,849 m, Plant your flag
   - **The scenery:** an altitude counter and camp tracker; a cloud layer; snow that gets windier with altitude;
     the sky moving from night to dawn with alpenglow
   - **The summit:** the flag is planted with a confetti burst
3. **Look inside:** 5 real beta screens in a browser frame (map, quiz, boss, proof, profile).
   - The address bar changes to match each screen; it auto-advances every 6 seconds and pauses on hover.
   - The caption says "Early beta with demo progress". **The proof screen is an example Python task.**
4. **Routes:** tabs for AI Systems Engineer (24 weeks, 6 worlds) and AI Agent Developer (16 weeks, 4 worlds), with
   elevation-profile charts and world cards.
5. **Mentor** ("In development"): a Python code-review example and its capabilities.
6. **The rules of the mountain:** an example of verified evidence; three lives and Redemption.
7. **Route conditions:** a weekly review of versions, links and practices.
8. **The expedition ahead:** 6 animated highlights (co-op boss raids, leagues, spaced repetition, code katas,
   interview mode, Socratic boss prep), each marked *Planned* or *Next up*, plus the line "Plus streak freezes,
   duels, boss rushes and more on the way."
9. **FAQ:** availability, who it's for, free beta, laptop, AI mentor, tracks and languages, switching tracks,
   content freshness, duration, teams.
10. **Sign-up:** "Every summit starts at base camp": email + track select, a privacy line, and a ridge with a
    waving flag.
11. **Footer.**

## Behaviour
- **The climb** is driven by scroll; the climb section is about `1 + 17.6 × 0.6` screen heights tall.
- **Reduced motion:** see CLAUDE.md.
- **Phone:** the panels move to the bottom, the tracker becomes bars, Look-inside tabs swipe, form fields go full
  width, and code comments are hidden in the review.
- **The waitlist** POSTs `{email, track}` as JSON to `WAITLIST_ENDPOINT`.

## Hosting
- **GitHub Pages:** `main` at the root, custom domain vocivista.com, a Let's Encrypt certificate (expires
  2027-03-18), Enforce HTTPS on, `www` redirects to the apex domain.
- **DNS at Hostinger:** `A` records for `@` pointing to 185.199.108.153, .109.153, .110.153 and .111.153; a
  `CNAME` for `www` pointing to `madhusudhan910.github.io`; the Zoho MX/TXT records stay untouched.
