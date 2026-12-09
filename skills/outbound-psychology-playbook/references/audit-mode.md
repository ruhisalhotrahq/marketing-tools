# Audit mode: find the weakest layer, fix it, plan what's next

## The idea in one line
Outbound is a chain of layers. **The weakest layer sets the ceiling.** Better copy can't fix
a bad list; a better tool can't fix bad copy. Find the weakest layer, fix only that, give it a
full cycle, then move to the next.

| # | Layer | Plain question | Typical symptom when broken |
|---|---|---|---|
| 1 | **Audience** (sourcing) | Are these the right companies? | Replies say "not relevant", "we don't do that" |
| 2 | **Qualification** | Is each company actually a fit right now? | Big list, reply rate under 1% |
| 3 | **Contact data** (enrichment + verification) | Right person, working address/profile? | Bounces > 2–3%, "I'm not the right person" |
| 4 | **Delivery** (infrastructure) | Does it land in the inbox / get seen? | Almost no replies of any kind, not even out-of-office |
| 5 | **Message** (angle, offer, copy) | Does it earn a reply? | Lands fine, right people, few replies |
| 6 | **Sequence** (follow-ups, channels) | Do we keep showing up with new value? | All replies come from message 1; sequence stops at 1–2 touches |
| 7 | **Reply handling** (routing) | Do interested people become meetings? | Good positive replies, few meetings or no-shows |

## Step 1 – Ask for this data (per campaign)

Tell the user exactly what to export from their tool (see `tools-guide.md`). If they can't get
something, carry on and mark that part **Needs checking**.

**Numbers**
- People contacted (unique) · messages sent · bounces · all replies · positive replies ·
  negative/unsubscribe replies · meetings booked · meetings held
- Replies by step (which message they answered)
- LinkedIn: requests sent, accepted, replies · X: DMs sent, request accepted, replies
- Dates: when it started, how many days it has run

**The campaign itself**
- The full copy of every step, with delays between steps
- Subject lines · which variants ran
- The list: source, filters used, size, a 20-row sample (names, titles, companies)
- Personalisation fields used and how they were filled (manual, AI, enrichment)

**Setup (email)**
- Sending domains and inboxes; is it the main company domain?
- Emails per inbox per day · warm-up history (how long, score)
- SPF / DKIM / DMARC set? Open tracking on? Links/images in first email?
- Any spam-folder or placement test results

**Replies**
- 10–20 real replies (anonymised), including negatives – they're the best diagnostic data
- Who answers replies and how fast

## Step 2 – Diagnose in this order (stop at the first broken layer)

1. **Delivery first.** Bounce > 3% → contact data problem (layer 3). Near-zero replies of
   any kind including out-of-office → placement problem (layer 4): run a placement test, check
   SPF/DKIM/DMARC, volume per inbox (aim ≤ 20–30/day per inbox), main domain used for cold,
   open tracking on, links in email 1. Don't touch copy until this passes.
2. **Audience and qualification.** Read the 20-row sample and the negative replies. Are these
   people who could buy now? Competitors, wrong size, wrong role on the list → layers 1–2.
3. **Message.** Score each step with `message-scorer.md`. Lands fine, right people, reply rate
   under floor → layer 5. Check angle (why now?), offer (what do they get for saying yes?),
   ask size, length, "about them vs about us".
4. **Sequence.** Fewer than 3 touches, follow-ups that only "bump", single channel → layer 6.
5. **Reply handling.** Positive replies but few meetings → layer 7: speed (reply within the
   hour; calling or messaging back beats sending a calendar link), handoff, show-up reminders.

For each finding: **What we found · Example (a real message or row) · Why it matters ·
What to change · Who does it.** Label Confirmed / Likely / Needs checking.

## Step 3 – When to audit, and when to change what

| When | What to look at | What you may change |
|---|---|---|
| Day 2–3 after launch | Bounces, any replies at all, spam complaints | Delivery and contact data only. Pause if bounce > 3%. |
| End of week 1 | Early replies to message 1, reply quality | Nothing in the copy. Too early – most replies come from follow-ups. Fix obvious list mistakes. |
| Weeks 2–3 (once ~100 people have finished the whole sequence) | Reply rate, positive reply rate, replies by step | Decide using the rules below. |
| Monthly | Every live campaign vs. targets | Retire, scale, or recycle. |

**Decision rules at weeks 2–3** (per audience, on ~100 completed people):
- **Under 5%** → don't reword. Change the **angle** (a different reason to reach out) or the
  **audience**. Wording tweaks won't close that gap.
- **5–10%** → keep the angle; test **one** thing: the offer/ask or the opening line.
- **10–20%** → keep it; test the offer to lift positive replies; start scaling volume.
- **20%+** → scale carefully; protect deliverability; clone the approach to the next audience.
- **Positive replies under ~30% of all replies** → the angle attracts the wrong people, or
  the offer is unclear. Fix the offer before scaling.

**Change the whole campaign (not just a message) when:**
- Two genuinely different angles both fail below floor on the same audience → the audience
  or the offer is wrong.
- Replies keep saying "not relevant" / "we already have this" → audience or positioning.
- The market has been fully contacted → recycle: leave out everyone who replied, come back
  after ~6–8 weeks with a **different pain point** the product also solves.

**Never** change list, copy and setup in the same week – you won't know what worked.

## Step 4 – Output of the audit

1. Summary · 5 key things · decisions · next actions
2. Layer-by-layer scorecard: OK / Broken / Needs checking, with evidence
3. **STOP list** – what to kill or pause today (e.g. "stop sending from the main domain",
   "stop the 'quick call?' CTA", "remove competitors from list")
4. **START list** – what to launch first, in order
5. **Next strategy** – the replacement or next campaigns (go to Build: `campaign-library.md`),
   rewritten sequences that pass the scorer, test plan with review dates
6. Capacity maths (from `testing-and-targets.md`)
