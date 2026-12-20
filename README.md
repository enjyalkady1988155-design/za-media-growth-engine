![ZA Media Growth Engine](banner.svg)

# ZA Media — AI Growth Engine (service kit)

**A productised enquiry-to-booking setup kit for aesthetic clinics: a one-page social audit, bilingual (EN/AR) reply scripts, bio & highlights order, a free-native auto-reply setup, and a 7-day content plan — delivered as a fixed 7-day service, with bilingual landing pages.**

![ZA Media demo preview](docs/screenshot.svg)

*Demo preview built from the kit's fictional sample audit ("Glow Example Clinic" is not a real business); counts are from the actual kit contents.*

## What it does

- Gives a clinic owner a free one-page social audit first — verified observations from their public pages only, three named gaps, and the first fix — with no price in the first message.
- Installs, over 7 days: EN/AR reply scripts for the whole enquiry journey, a reordered bio and highlights so a visitor can book in under a minute, simple auto-replies using only free native Instagram/WhatsApp Business features, and a 7-day content plan built around the clinic's strongest treatments.
- Includes the operator side too: closing scripts (interest → deposit, objections, polite follow-ups) and a day-by-day delivery checklist with quality gates.
- Ships with English and Arabic landing pages for the offer.

## The problem

Aesthetic clinics in the Gulf get Instagram and WhatsApp enquiries that never become bookings: the bio never says how to book, offer posts end without a call to action, price questions get answered with no consultation invitation, and nobody follows up the enquiries that go quiet. Agencies sell content and ads; the leak is usually in the first five minutes after someone messages — replies, booking path, and follow-up discipline. Clinics do not need another subscription platform to fix that; they need the setup installed once, in both languages their patients actually use.

## How it works

1. **Free audit** (`01-audit-template.md`, worked fictional example in `02-sample-audit-example.md`) — what is already working, three gaps costing enquiries (first reply / booking path / follow-up), the first fix, one next step. Rule: every observation verifiable from public pages; never invent a weakness.
2. **Reply scripts** (`03-reply-scripts-en-ar.md`) — 11 copy-paste scripts in English and Arabic: first reply, price question, booking proposal, confirmation, reminders, no-show, day 1/3/7 follow-ups, and a safe human-handover script for sensitive/clinical messages. No medical advice by script, ever.
3. **Bio & highlights order** (`04-bio-highlights-checklist.md`) — 4-line bio formula and an 8-highlight booking journey (Book → Offers → Results → Treatments → Doctors → Reviews → FAQ → Clinic), plus a weekly 10-minute hygiene check.
4. **Auto-reply setup** (`05-auto-reply-setup-guide.md`) — Instagram saved replies + WhatsApp Business greeting/away messages, quick replies and follow-up labels. Free native tools only: no paid API, no chatbot platform, staff keep control.
5. **7-day content plan** (`06-7-day-content-plan.md`) — one post per day (doctor intro, education, result, myth vs fact, offer, behind the scenes, FAQ), fixed caption structure, same CTA every day, daily stories rhythm.
6. **Close and deliver** (`07-closing-scripts.md`, `08-delivery-checklist-7-days.md`) — fixed-scope offer scripts and a 7-day delivery checklist: deposit confirmed → audit/bio → scripts → auto-replies tested → content plan → handover pack with a "run this without me" summary. Quality gates: no invented facts, no medical advice, prices always "from", clinic approves before anything goes live.
7. **Landing pages** (`landing/index.html`, `landing/ar.html`) — static, dependency-free EN/AR pages for the free-audit offer.

## Quick start

This is a service kit (playbooks + landing pages), not an installable app. To review or reuse it:

```bash
# read the kit in order
ls 01-audit-template.md 02-sample-audit-example.md 03-reply-scripts-en-ar.md

# serve the landing pages locally
cd landing && python3 -m http.server 8765
# open http://127.0.0.1:8765/index.html  (English)
# open http://127.0.0.1:8765/ar.html     (Arabic, RTL)
```

Before using the landing pages for a real clinic, replace the `contact@example.com` placeholder with a real contact address.

## Example output

From the fictional sample audit (`02-sample-audit-example.md`) — the shape every real audit follows:

```text
Clinic: Glow Example Clinic (fictional example) · Dubai, UAE

What is already working
1. Treatment range is easy to understand — laser, skin and injectables
   each have their own highlight.
2. Offers are posted regularly, giving people a reason to message now.

Three gaps costing enquiries
1. First reply: bio lists treatments but never says how to book.
2. Booking path: offer posts end without a call to action.
3. Follow-up: is anyone following up price enquiries that go quiet?

Next step: I can set all of the above up over 7 days.
Reply "send details" and I will send the exact scope and start date.
```

## Features

- Complete 8-document playbook: audit template + fictional worked example, 11 EN/AR reply scripts, bio/highlights checklist, native auto-reply guide, 7-day content plan, 8 closing scripts, 7-day delivery checklist with quality gates.
- Bilingual throughout (English/Arabic), matching how Gulf clinic patients actually message.
- Zero monthly cost for the clinic: only free native Instagram/WhatsApp Business features; explicitly not a chatbot and not the WhatsApp Business API.
- Honesty rules baked in: verified observations only, no invented results or client claims, no guaranteed bookings, no medical advice, prices shown as "from" with assessment wording.
- Static EN/AR landing pages, no external dependencies.

## Tech stack

Markdown playbooks (service design), hand-written HTML/CSS landing pages (EN + Arabic RTL), free native Instagram/WhatsApp Business features for delivery. No build step, no paid tools.

## Tests / verification

This kit is documents and static pages, so verification is structural rather than unit tests — checked by actually running it:

```bash
cd landing && python3 -m http.server 8765
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8765/index.html  # 200
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8765/ar.html     # 200
```

Both pages serve correctly, reference zero external resources, and the Arabic page is `lang="ar" dir="rtl"`. Kit contents counted from the files: 8 playbook documents, 11 numbered reply scripts, 8 closing scripts, 7 content-plan days, 31 delivery-checklist items. The full playbook was reviewed end-to-end for consistency (offer scope, handover rule, and quality gates agree across documents).

## Original vs ready-made

The audit framework, scripts, checklists, content plan, closing/delivery system, and landing pages are original service design. Ready-made alternatives exist on two sides: marketing-agency retainers (content/ads, monthly cost, and they usually leave the enquiry-handling leak untouched) and automation platforms such as ManyChat or WhatsApp Business API providers (powerful, but paid, and a bot answering clinical questions is a safety and trust risk for a clinic). This kit deliberately installs the lightweight layer — human-sent saved replies in seconds, native greeting/away messages, follow-up labels as the daily to-do list — because that is what a small clinic team will actually keep using after day 7, at zero monthly cost. True automation can be layered on later as a separate project.

## Where it sits in the portfolio

ZA Media is the **clinic-facing end of the leads pipeline**: GCC prospect qualification → ReachPilot list cleaning → LeadPro pipeline management → **ZA Media / JARVIS clinic follow-up**. This kit is the offer and delivery playbook; the JARVIS AI COO pilot is the offline engine that qualifies the enquiries and produces the daily brief behind it, and LeadPro tracks the resulting leads. They are stages of one system, not duplicates.

## Status (honest)

Active service offer with real prospects contacted; first sale pending. No revenue, bookings, or client results are claimed anywhere in this kit — the sample audit is explicitly fictional, and real client audits and prospect lists are deliberately not published. Landing-page contact address is still a placeholder (`contact@example.com`).

## Privacy note

This repository contains no client data, no prospect lists, no credentials and no personal contact details. Demo/sample data is synthetic (the sample clinic is fictional). Payment details are placeholders by design and are only ever shared privately with a clinic that has agreed.

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
