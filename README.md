# CIN Checker — Manav Jain

Paste a Corporate Identity Number (CIN) and instantly see what each part
means, explained for someone who has never seen one.

**Live page:** _(add GitHub Pages / Vercel / Netlify URL after deploying)_
**GitHub:** [https://github.com/Pro-ManavJain](https://pro-manavjain.github.io/cin-checker/)

## What it does

- Instant breakdown as you type — no submit button, works when typing slowly.
- Whole page turns green when the CIN is valid and red when it is not, with
  specific position-by-position errors (too short/long, listing letter, NIC
  digits, state code, year, ownership type, registration number).
- Visual split of the CIN into its 6 labelled parts, plus an explanatory
  breakdown table. Invalid CINs are still decoded wherever a part can be read.
- Full lookup tables for every possible value — listing status, NIC industry
  sectors, all state/UT codes, and ownership types — with the entered CIN's
  value highlighted.
- One-click examples: two valid CINs, a too-short CIN, an invalid state code
  (`XX`), and an invalid listing letter (`X`).
- Mobile-friendly; empty input, spaces, lowercase, and random text are handled
  without breaking.

## Try it

- `U74999MH2015PTC273459` — valid: unlisted, Maharashtra, 2015, private limited
- `L17110MH1973PLC019786` — valid: listed, Maharashtra, 1973, public limited
- `U74999XX2015PTC273459` — invalid: `XX` is not a state code

## Tech

Single self-contained `index.html` — no backend, no API keys, no build step.
Open the file directly or deploy via GitHub Pages.

## AI use

AI tools were used for this project, as the brief allows. See
[`ai-chats/`](ai-chats/) for the chat export: what was asked, what was
produced, what was wrong (a clipped final digit on mobile) and how it was
fixed and tested.
