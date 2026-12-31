# Landing page — LIVE at https://xenprotocol.github.io/grc-links/

Repo: `xenprotocol/grc-links` (public, GitHub Pages, main / root).

## What is live

| Page | Job |
|---|---|
| `index.html` | The link-in-bio. Email form → Buttondown (`amiino`); both books; templates repo |
| `thanks.html` | Shown right after signup: "check your inbox, click the confirmation link" |
| `confirmed.html` | Shown after confirmation: PDF download + book links |
| `files/grc-architect-sample-90day.pdf` | Refreshed 4-page Second Edition sampler |
| `welcome-email.md` | Reference copy only — Buttondown custom welcome email is a paid add-on, so we use the redirect pages instead |

## Buttondown settings (free plan — no subscription needed)

Settings → Subscribing:

1. **Welcome email: OFF** (it is the paid custom feature; our confirmed page does its job)
2. **Double opt-in: ON**
3. **Redirects:**
   - After subscribing → `https://xenprotocol.github.io/grc-links/thanks.html`
   - After confirming → `https://xenprotocol.github.io/grc-links/confirmed.html`
4. Save.

Test on your phone: open the landing page → submit your email → confirm via the
email → you land on `confirmed.html` → Download the checklist → PDF opens →
Amazon links work.

## Editing later

```bash
cd ~/Documents/code/_book-marketing/landing
# edit files, then:
git add -A && git commit -m "update" && git push
```

Pages rebuilds in about a minute.

## Notes

- The form action is wired to Buttondown username `amiino`:
  `https://buttondown.com/api/emails/embed-subscribe/amiino`
- Do not make the GitHub templates repo the bio link; it is the third button on the page.
- GRC book is not in KDP Select (Gumroad kit allowed); LLM book is (no Gumroad).
- No external fonts, no analytics scripts.
- Never paste your Buttondown session cookie anywhere: log out to invalidate any
  session you think was exposed, then log back in.
