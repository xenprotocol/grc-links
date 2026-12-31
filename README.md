# Landing page — the link to put in the TikTok bio

This folder is a complete one-page link-in-bio + lead capture. It replaces the
GitHub-blob link that leaked 6,976 views into zero captured leads.

## What is in the folder

- `index.html` — the landing page (navy/gold, mobile-first, no external fonts or trackers).
  - Free-checklist email form
  - The GRC Architect, Second Edition → Amazon (B0G44BCZ4P)
  - LLM Penetration Testing & AI Security → Amazon (B0HF872LM1)
  - GitHub templates link
- `files/grc-architect-sample-90day.pdf` — the refreshed 4-page sampler
  (Second Edition cover, 614 pp / 40+ templates, no old byline). Host it on the
  same site and attach/link it in the Buttondown welcome email.

## Step 1 — Buttondown (email capture, 10 minutes)

1. Sign up at buttondown.com with `thomas.hendriksen75+grcnews@gmail.com`
   (plus-address, same inbox). Free tier is enough.
2. Create the newsletter; note your **username** (the part used in the embed URL).
3. In Buttondown: **Subscribers → Embed form** (or Settings → Embedding). Copy
   the form `action` URL. The form action is already wired to username `amiino` in `index.html`.
4. Create a **Welcome email** (automation: on subscribe → send immediately):
   - Subject: `Your 90-day governance checklist`
   - Body (plain text):
     ```
     Here is the checklist: https://YOUR-SITE/files/grc-architect-sample-90day.pdf

     It is Checklist 3 from The GRC Architect, Second Edition (614 pp).

     If you want the full system — risk register, Statement of Applicability,
     audit lifecycle, resilience, AI governance, the DORA/NIS2/CRA clocks:
     https://www.amazon.com/dp/B0G44BCZ4P

     The attack side is in the companion volume:
     https://www.amazon.com/dp/B0HF872LM1

     — Thomas Hendriksen, CISSP
     ```
   - Under "double opt-in": keep it ON (deliverability; the confirmation email
     can carry the same wording).
5. Test the whole path yourself with a personal email: submit → confirm →
   receive welcome email → open PDF on a phone.

## Step 2 — Host the page (pick one)

### Option A — GitHub Pages (free, CLI; you already use GitHub)

From this folder (local git only — nothing public until you run the last line):

```bash
cd ~/Documents/code/_book-marketing/landing
git init
git add index.html files/
git commit -m "GRC Architect landing page (Second Edition)"
git branch -M main
# creates a PUBLIC repo under your account; skip if you prefer another name
gh repo create xenprotocol/grc-links --public --source=. --push
# enable Pages: Settings → Pages → Source: main / (root)
```

URL: `https://xenprotocol.github.io/grc-links/`
(If `gh` is not logged in: `gh auth login`.)

### Option B — Netlify Drop (no account needed to start)

Go to app.netlify.com/drop, drag this `landing` folder onto the page, get a
`*.netlify.app` URL. Rename/deploy later when you want a custom domain.

### Option C — your own server

Copy `landing/` to a web root; `index.html` is static. HTTPS required for the
form (TikTok in-app browser).

## Step 3 — Wire it into TikTok

1. TikTok → Profile → Edit profile → Website: paste the landing page URL.
2. Bio:
   ```
   GRC architect. I read EU regulations so you don't have to.
   The GRC Architect — Second Edition (614 pp)
   Evidence, not theater. 40+ templates ↓
   ```
3. Pin the trailer (S0) and day-1 carousel. Pinned comment:
   `Free 90-day checklist + the full evidence file → link in bio`
4. On every caption keep the CTA `Link in bio` — the page is the only link.

## Why this fixes the leak

Old path: TikTok → GitHub blob → PDF sits inside GitHub chrome → ~55% of the
first mobile screen is GitHub UI → no email captured.

New path: TikTok → one mobile page → email form → PDF delivered by email →
book links (or later: Gumroad kit for GRC, $19.99 / $39.99). Every signup is a
lead; every future edition is a reason to email them.

## Notes

- Do **not** put the GitHub repo as the primary link; it is the third button.
- The GRC book is not in KDP Select → a Gumroad kit is allowed. The LLM book is
  in KDP Select → do not sell its ebook on Gumroad.
- No web fonts, no analytics scripts: the page loads fast in TikTok's in-app
  browser and captures nothing you did not ask for.
- After changing `YOUR_BUTTONDOWN_USERNAME`, grep it to be sure:
  `grep -n YOUR_BUTTONDOWN landing/index.html` must print nothing.
