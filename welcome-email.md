# Buttondown — first email (the Welcome automation)

Do **not** start with a Broadcast: a broadcast only goes to people already on
the list, and you have none yet. Create the **Welcome / Automations** email
that fires when someone subscribes from the landing page.

## Settings

| Field | Value |
|---|---|
| Type | Automation (welcome email) — trigger: new subscriber, or the tag `grc-90day-checklist` |
| Timing | Immediately (0 delay) |
| From name | Thomas Hendriksen |
| Reply-to | your inbox (thomas.hendriksen75+grcnews@gmail.com is fine to start) |
| Subject | Your 90-day governance checklist |
| Preview text | Checklist 3 from The GRC Architect, Second Edition — the PDF is inside. |
| Format | Plain text (no template needed; deliverability is better) |
| Double opt-in | ON — the confirmation click protects deliverability and filters bots |

If the dashboard offers "Welcome email" under list settings instead of
Automations, use that; same copy, same trigger. If neither is on the free tier,
create an Automation with "Subscriber subscribes" → "Send email" (Buttondown
labels change; look for Automation/Welcome/Sequence).

## The email — copy-paste (plain text)

Subject:
```
Your 90-day governance checklist
```

Body:
```
Hi — thanks for asking for the checklist.

Here it is, straight from the Second Edition:
https://YOUR-SITE/files/grc-architect-sample-90day.pdf

It is Checklist 3: First 90 Days of Governance — the first twelve weeks of
building a governance function: charter and sponsorship, ISMS scope, the ISSC,
policy lifecycle, rollout, operations.

The full book is The GRC Architect, Second Edition (614 pages, December
2026): risk, internal audit, operational resilience, third-party risk, AI
governance, and the DORA, NIS2, CRA and EU AI Act clocks.
https://www.amazon.com/dp/B0G44BCZ4P

The attack side — prompt injection, MCP tool poisoning, agentic blast radius —
is the companion volume:
https://www.amazon.com/dp/B0HF872LM1

If you want a specific template (risk register, Statement of Applicability,
audit report), reply to this email and tell me which one. I read every reply.

— Thomas Hendriksen, CISSP
The GRC Architect — Second Edition
Evidence, not theater.
```

Replace `https://YOUR-SITE/` with the deployed landing page URL (GitHub Pages:
`https://xenprotocol.github.io/grc-links/` or your Netlify URL).

## Confirmation email (double opt-in)

If you enable double opt-in, Buttondown sends its own confirmation. Set its
subject to `Confirm your 90-day governance checklist` if the field is editable;
the default text is fine if not.

## Test before you post

1. Submit your own address on the landing page.
2. Click the confirmation link.
3. Confirm the Welcome email arrives and the PDF link opens on a phone.
4. Check the Amazon links resolve to the Second Edition listings.
5. Only then replace the TikTok bio link.

## What comes after (write later, one CTA per email)

- **Day 3 — "The three fields auditors find missing":** owner, evidence date,
   residual score. One link: the full book.
- **Day 7 — second sampler:** the risk register or SoA page from the book. One
  link: the book.
- **Day 14 — the ask:** "If this helped, a two-line Amazon review is the single
  best way to help" + the review link.
- **Day 30 — OmniFuzz waitlist:** the framework behind both books; first dibs.

Keep every follow-up plain text, one link that matters, no daily blasts.
