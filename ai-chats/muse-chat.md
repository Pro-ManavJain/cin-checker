# AI chat export — FileSure CIN Checker (Manav Jain)

This is an honest summary export of how AI was used for this project, as
requested in the brief. The application answers themselves were written by
Manav without AI, as instructed; AI tools were used only for the project,
which the brief explicitly allows.

## What I asked the AI to do

1. Read the full project brief first, including the CIN structure
   (21 characters, 6 parts), the lookup tables, and the test cases, before
   writing any code.
2. Build a single public web page where a visitor pastes a Corporate
   Identity Number (CIN) and immediately sees what each part means,
   explained for someone who has never seen one.
3. Requirements I specified from the brief:
   - Instant breakdown as you type, no submit button, works when typing slowly.
   - A clear valid/invalid verdict, with specific errors (which positions
     are wrong and why), not just "invalid".
   - A visual split of the CIN into its 6 labelled parts, plus a table
     explaining every part.
   - Invalid CINs still decoded wherever a part can be read.
   - Full lookup tables for every possible value (listing status, NIC
     industry codes, all state/UT codes, ownership types), with the entered
     CIN's value highlighted.
   - One-click examples, including at least one valid and one invalid CIN.
   - Mobile-friendly, my name on the page, footer linking to my GitHub
     (github.com/Pro-ManavJain).
   - Simple and correct over fancy: the brief said a simple page that works
     beats a fancy one with bugs.

## What the AI produced

- A single self-contained `index.html` (no backend, no API keys, no build
  step) implementing the validator, visual split, breakdown table, lookup
  tables, examples, and green/red page verdict.
- Handling for edge cases: empty input, spaces, lowercase input, random
  text, too-short/too-long input.

## What was wrong, and how it was fixed

- On mobile, the final (21st) digit of the CIN was clipped in the input
  box. This was caught during testing with mobile screenshots, fixed, and
  re-tested until all 21 characters were visible.
- A tone/validation check was re-run after the fix to confirm no other
  layout broke.

## How it was tested

Each of the brief's cases was driven live on the page before calling it done:
- `U74999MH2015PTC273459` — valid, page green (unlisted, Maharashtra, 2015,
  private limited).
- `L17110MH1973PLC019786` — valid (listed, Maharashtra, 1973, public limited).
- `U74999MH2015PTC27345` — too short (20 characters), page red, readable
  parts still decoded.
- `U74999XX2015PTC273459` — `XX` is not a state code; positions 7–8 flagged,
  other parts still decoded.
- `X74999MH2015PTC273459` — first letter must be `U` or `L`; flagged.
- Empty box, spaces, random text, and lowercase with spaces — page does not
  break and validates correctly where applicable.
- Mobile view checked for overflow and clipped text.

## My role

I wrote the application answers myself, chose the product angle
(interactive, plain-language company reports), reviewed the brief and the
test cases, and I will verify the live page, the public repo, and every
submitted link myself (including in incognito) before sending, since the
submission form sends only once.

## With more time

Search by company name, a shareable link for a specific CIN, and Hindi
explanations.
