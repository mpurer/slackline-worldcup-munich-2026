# Slackline World Cup Munich 2026 – Landing Page

## Project Overview
Landing page for the **Slackline World Cup Munich 2026**, organized by Moritz Purer.
The event is a **Trickline** competition (not longline/highline) held at Königsplatz, Munich.

---

## Event Details
- **Date:** Sunday, July 5, 2026
- **Time:** Starting 9:30 AM / Athletes on-site by 8:30 AM
- **Location:** Königsplatz, Munich (part of the Munich Sports Festival — sportfestival.de)
- **Discipline:** Trickline (Men + Women)
- **Prize money:** €3,500 total — 1st €1,000 / 2nd €500 / 3rd €250 per category
- **Judging:** International jury from TJS (Trickline Judging System) under ISA standards
- **YouTube highlight video:** https://www.youtube.com/watch?v=dUcmKBRScsc&t=10s (embedding disabled by owner — displayed as clickable thumbnail)

---

## Tech Stack
- **Single file:** `index.html` — plain HTML + Tailwind CSS (CDN) + vanilla JS. No build step.
- **Deployment:** Vercel + GitHub
- **Form backend:** Web3Forms (free tier, 250 submissions/month)
  - Account email: slacksensation@gmail.com
  - API key: `90bc5341-64c9-4b10-a7b7-1e3ec493b310`
  - Submissions go to slacksensation@gmail.com
- **Fonts:** Inter via Google Fonts CDN
- **No framework, no npm, no build process** — open index.html directly in browser to preview

---

## File Structure
```
landing page/
├── index.html                              ← entire site (HTML + CSS + JS)
├── CLAUDE.md                               ← this file
├── Gibbon_Logo_yellow_slateblack.webp      ← Gibbon logo (also used as favicon)
├── Slackline_Worldcup_Munich_overview.webp ← hero background photo
├── Trickline_Worldcup_Munich_2026_logo.png ← event logo (used in navbar)
├── SLACK_SENSATTION-02.webp               ← Slack Sensation logo (partners section)
└── images.png                              ← Munich Sports Festival logo (partners section)
```

---

## Design
- **Color palette:** Light/white background overall (not dark mode)
- **Brand accent:** `#E8FC66` (lime yellow, rgb ≈ 232, 252, 102) — Gibbon/ID Sports brand color
- **Accent dark (for text links):** `#5C7A00`
- **Hero:** Stays dark (background photo with overlay) even though rest of site is light
- **Navbar:** Transparent over hero → switches to white background with dark text on scroll
- **Font:** Inter
- **Cards:** White with light border + subtle hover lift effect
- **Section alternating:** white ↔ slate-50

---

## Page Sections (in order)
1. **Hero** — event photo background, title, date/location, two CTA buttons
2. **About the Event** — description text + YouTube thumbnail (clickable, opens YouTube)
3. **Competition** — jury info (TJS/ISA links) + Morning/Afternoon format cards
4. **Prize Money** — €3,500 table (Men + Women)
5. **Gibbon Slackline Experience World** — 3 workshop cards (Beginner, Back Training, SLACKBOARD Trick Workshop)
6. **Athlete Registration Form** — Web3Forms AJAX submission
7. **Partners & Sponsors** — Gibbon, Slack Sensation, Munich Sports Festival logos
8. **Footer** — date, press contacts

---

## Language Switcher (EN / DE)
- Toggle in navbar (desktop + mobile)
- All content translated via JS `data-i18n` / `data-i18n-html` / `data-i18n-placeholder` attributes
- Translations object `T` in the `<script>` block at the bottom of index.html
- Form submission always goes to same Web3Forms endpoint regardless of language
- Form field *names* (sent to Web3Forms) stay in English; only *labels* change
- To add/edit translations: find the `const T = { en: {...}, de: {...} }` object in the JS

---

## Registration Form Fields
1. First Name / Last Name
2. Email / Phone Number
3. Date of Birth
4. Street Address
5. City / Country
6. Competition (radio): Trickline World Cup Women / Trickline World Cup Men
7. Stuttgart Shuttle Bus (radio Yes/No) → conditional group size dropdown (1–5 persons)
8. Liability Disclaimer checkbox (required)
9. Marketing Communications checkbox (required)
10. Data Processing checkbox (required)

> **Note:** State/Region field was intentionally removed — not needed.

---

## Key Links & Branding
- **SLACKBOARD** — always link to: https://www.gibbon-slacklines.com/collections/slackboard-set
- **TJS** — link to: https://www.slackline-tjs.com/rules
- **ISA** — link to: https://www.slacklineinternational.org/
- **Munich Sports Festival** — link to: https://www.sportfestival.de/
- **Slack Sensation** — link to: https://slacksensation.com/
- **Gibbon** — link to: https://www.gibbon-slacklines.com

---

## Partners Section
Three logos, all `h-24`, clickable:
- `Gibbon_Logo_yellow_slateblack.webp` → gibbon-slacklines.com
- `SLACK_SENSATTION-02.webp` → slacksensation.com
- `images.png` (Munich Sports Festival) → sportfestival.de

---

## Footer
- Press & Media: **Moritz Purer** (moritzpurer.com) & **Filip Oleksik** (instagram.com/filipoleksik_slackline/)
- Links have no `rel="nofollow"` intentionally (for SEO benefit)
- No social media icons in footer

---

## Content Decisions & Preferences
- **Date is July 5 (Sunday), not July 6** — easy to get wrong, double-check any date changes
- **"Tricklining"** is the discipline — not longline or highline
- **SLACKBOARD** (not GIBOARD) — the product was renamed, always use SLACKBOARD
- YouTube embed is disabled by the video owner — use the thumbnail + link approach, never an iframe
- The hero section stays dark even in the light-mode design (background photo)
- Do not add a State/Region field to the form
- Keep the single-file approach — do not split into multiple files or introduce a build system
- Basin was considered but rejected (only a free trial, no free tier)
- Web3Forms chosen over Basin/Formspree — 250/month free, separate account (slacksensation@gmail.com) to avoid hitting limits on the main account

---

## German Translation Notes (key corrections already applied)
- "dieses Event verspricht Adrenalin pur!" (not "puren Adrenalinstoß")
- "Neben dem Contest" (not "Neben dem Spitzenwettkampf")
- "das Slacklinen auszuprobieren" (not "das Slacklining auszuprobieren")
- "die Möglichkeiten die das Slacklinen bietet" (not "die Möglichkeiten des Balancespiels")

---

## Deployment (Vercel + GitHub)
1. Create a GitHub repo and push the `landing page` folder contents
2. Connect the repo to Vercel (vercel.com → New Project → import repo)
3. Vercel auto-deploys on every push to main
4. No build settings needed — Vercel serves `index.html` as a static site
