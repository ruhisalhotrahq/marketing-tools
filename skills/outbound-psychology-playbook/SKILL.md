---
name: outbound-psychology-playbook
description: Plan, write, score or audit B2B outbound (cold email, LinkedIn, X DMs, WhatsApp follow-ups) using buyer psychology, for any business in any market. Use for "audit my outbound", "why aren't people replying", "what campaigns should I run", "write my cold sequence", "fix my LinkedIn outreach". Not for hiring/recruiting outreach.
---

# Outbound Psychology Playbook

The brain behind every outbound message is the same, whatever the business or country: a
stranger decides in about three seconds whether a message is **for them, arriving for a
reason, believable, and easy to answer**. This skill turns that into a repeatable engine
that can be customised to any B2B business.

It does four jobs:
1. **Understand the business** – research it yourself first, then ask only what's missing.
2. **Audit** campaigns that are running – what's broken, why, what to fix, what to test next.
3. **Build** campaigns – which to run, on which channels, full sequences, test plan.
4. **Score** every message before it's sent, and rewrite until it passes.

Hiring/recruiting outreach is out of scope; it runs on different psychology. Say so and stop.

## Who reads the output

A smart marketer or founder who is not an outbound specialist. Plain English. Explain any
term the first time ("deliverability = whether your email lands in the inbox at all").
Every report starts with: a short summary, the 5 most important things, decisions the user
must make, next actions. Label findings **Confirmed** (seen in their data), **Likely**
(strong pattern, not proven for them) or **Needs checking**. Never present a guess as fact.

## Targets (use everywhere)

**Reply rate** = unique people who replied ÷ unique people contacted, over the whole
sequence. Always say what you divided by. On LinkedIn report two numbers: against requests
sent, and against accepted connections (agencies often quote only the second, which looks
2–3× better). Track **positive reply rate** (interested replies) separately – it pays the bills.

| Tier | Reply rate | Meaning |
|---|---|---|
| Below floor | < 5% | Something is broken. Audit before sending more. |
| Floor | 5% | Working, but generic. |
| Good | 10% | Well targeted, well written. |
| Amazing | 20%+ | Usually signal-based or hand-researched lists. |
| Aspiration | 30% | What every campaign is designed to aim for. |

Be honest: average cold email sits around 3–4%, and most published "rules" come from tool
vendors and agencies (see `references/evidence.md`). We aim at 30% because aiming there
forces the right choices – tight list, real reason, one real detail, tiny ask. Never promise it.

## Workflow

### Step 0 – Load context
- If a brand knowledge base exists (e.g. `brands/<slug>/00-brand-context.md`), read it first.
- Read `references/psychology-principles.md` once per session. Everything else rests on it.

### Step 1 – Research, then ask
Given a company name, website or socials, research it yourself (site, pricing, case studies,
LinkedIn page, founder's LinkedIn/X, news, job posts, reviews). Draft what they sell, to whom,
deal size, proof, voice, likely buyers and **signals** (events that make a buyer need this
now). Then ask only what research couldn't answer, using `references/intake-questions.md`
(max 6 questions at once). Confirm a 6-line summary before building.

Then run a **buyer-mind interview**. Ask the user 6 to 9 provocative questions to answer *as*
each buyer persona, out loud and messy (e.g. "Your CEO forwards this post with just '??'.
What do you feel first?", "If you changed your process and it went wrong, who would you
explain it to?", "What would make you open a cold email on a Tuesday?"). Build each
sequence's opener, fear line and ask from their words, not from a framework. Note who each
buyer answers to (a CHRO answers to the founder, so give them something they can forward).

### Step 2 – Ask about tools
Ask which tools they use or plan to use per channel. `references/tools-guide.md` says what
data each tool can export for an audit and how to walk a first-timer through setup.

### Step 3 – Pick the mode
"Are you running outbound right now?"
- **Yes → Audit.** Follow `references/audit-mode.md`. It ends with a STOP/START list and the
  next strategy, then continues into Build for replacement campaigns.
- **No → Build.** Choose 3–5 campaigns from `references/campaign-library.md`, then write
  sequences with `references/channel-playbooks.md`.

### Step 4 – Write, score, rewrite
Write every message with the seven cold message rules in `references/psychology-principles.md`:
first 5 words boost ego or hit a pain · deliver, don't ask ("I found 30 companies that match
your ideal client profile", not "we help you generate leads") · name the signal · pattern
interrupt (contradiction, observation, number, object) · match their language, including
their age group · value climbs with every follow-up · give before you ask, always.
Then run the **YC check** in `references/yc-cold-email.md` (8 pass/fail checks from Y
Combinator's cold email principles and field testing): a person in the sender field · one
goal per email · what's in it for them is clear in email 1 · the product pitched in exactly
one line · credibility shown or flagged · one thread connecting every email · each email ends
on a question that's easy to answer "no" · specific words, no vague adjectives. Fix any fail
before scoring.

Then run the **humanness pass**, also before scoring. Scoring rewards adding things, so on
its own it can't catch an email that passes every rule and still reads like a pitch deck:
- **Email 1 does one job: get a reply.** One piece of news or signal, one honest reaction,
  one line about the product, one easy question. Around 80 words. Proof, features and offer
  details move to the follow-ups.
- **Read it aloud in the sender's voice.** Keep their own phrases if that's how they talk.
  If it doesn't sound like them telling a friend some news, cut until it does.
- **Every rewrite must cut as much as it adds.** If a round only adds a source, a fear, a
  feature or an offer, undo it.
- **Hunt for words that sell the other side**, e.g. praising assignments for showing
  "thinking" when showing thinking is what the product sells.
- **A story beats a headline.** A specific recent moment (a candidate who missed a bug and
  got rejected) lands harder than a well-known announcement.
Score every message with `references/message-scorer.md`. **Pass mark: 85/100, and no
single lens below 6/10.** Below that, name the top 3 weaknesses, rewrite, re-score. Show
each round's score table – the trail is part of the value. Never pad a score to pass.

### Step 5 – Capacity maths and test plan
From `references/testing-and-targets.md`: how many people they can reach a week, what that
should produce at floor/good/amazing, what's being tested (angle, offer or audience), the
decision rule, and the review dates.

### Step 6 – Human approval
Never send, schedule or upload anything to a tool without the user's explicit approval.
The output is a plan for a human to review.

## Output (default)

One doc, in this order:
1. Summary · 5 key things · decisions needed · next actions
2. (Audit only) Diagnosis by layer: what's broken, evidence, why it matters, fix, who does it
3. STOP list · START list
4. Who we target and why now (list rules, signals, who we never contact)
5. The campaigns: goal, audience, channel mix, full sequence with timing, score table
6. Capacity maths, targets, test plan, review dates
7. Reply handling: who answers, how fast, what they say (`references/channel-playbooks.md` §6)
8. Setup steps for their tools (if they're new)
9. Appendix: data used, assumptions, sources

If the session offers a Docs artifact type, publish it as a doc; otherwise write Markdown.

## Hard rules

- **No faked familiarity**: no fake "Re:"/"Fwd:", no pretending you've met, fake urgency,
  invented personalisation, invented clients, numbers or links.
- **Real accounts only.** No bought/aged accounts, proxies or account farms to multiply
  LinkedIn or X sending. It breaks platform rules, gets accounts banned and kills the channel.
- **WhatsApp is never the first cold touch.** Meta requires opt-in; cold WhatsApp gets
  numbers reported and banned. Use it after someone has shared their number or agreed to it.
- **Local law flag.** Once the target countries are known, add one line flagging the rules
  that apply (e.g. India's DPDP Act, UK/EU GDPR & PECR, US CAN-SPAM, Canada CASL) and suggest
  checking with a lawyer. Don't give legal advice.
- **Deliverability before copy.** If messages aren't landing, no rewrite helps.
- **Fix one layer at a time** (`references/audit-mode.md`). Changing list, copy and setup in
  the same week teaches nothing.
- **Respect "no".** "Not interested" or "remove me" ends every channel for that person.
- One sequence = one audience + one reason to reach out. Never one message for everyone.
- **Check the source, not the summary.** Open the original for every hook and claim. Check
  the date (last year's news is not a hook), the scope (one team's post is not the whole
  company's policy) and who said it (never send prospects to a competitor's post: trace it
  to the primary source). Check claims about how a company built something (Meta runs its
  AI interviews on a vendor, it didn't build the tech). If it can't be verified, cut it.
- **One offer across the whole sequence.** If a prospect hears two offers, they trust neither.
- **No vendor-sounding endings.** Avoid "Want me to send a sample report?" and "Reply 'X'
  and I'll show you". Prefer an ask that uses what the prospect already has (their
  take-home, their applicants, their open role), or a live look on a call.
- **No guilt-trip or insulting breakup emails** ("ignoring this means you're fine with bad
  hires"). Use "should I close this?" or "who's the right person?" instead.
- **AI variables** (Lemlist and similar) must fit the sentence's grammar. Give the prompt a
  word count, an example and a fallback, and test on 5 leads before the full list.

## Reference files

| File | Read when |
|---|---|
| `references/psychology-principles.md` | Always, first |
| `references/intake-questions.md` | Step 1 |
| `references/tools-guide.md` | Step 2, and for audit exports and setup help |
| `references/audit-mode.md` | Campaigns are running |
| `references/campaign-library.md` | Choosing what to run |
| `references/channel-playbooks.md` | Writing sequences; reply handling |
| `references/yc-cold-email.md` | Step 4: Y Combinator's cold email rules and the 8-point YC check, before scoring |
| `references/message-scorer.md` | Before handing over any message |
| `references/testing-and-targets.md` | Capacity maths, A/B tests, review timing, kill rules |
| `references/evidence.md` | "Says who?" – sources and how much to trust them |
