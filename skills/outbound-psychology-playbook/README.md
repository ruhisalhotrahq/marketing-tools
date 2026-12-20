# Outbound psychology playbook

**Tool 3 of 10.** A Claude skill that plans, writes, scores and audits B2B outbound (cold email, LinkedIn, X DMs and WhatsApp follow-ups) using buyer psychology. It works for any business in any market.

## Why

Most outbound advice is a list of templates. Templates stop working the moment everyone copies them. What doesn't change is how a stranger decides, in about three seconds on their phone, whether to reply:

1. Is this for me?
2. Why now?
3. Can I believe this person?
4. How much effort is replying?

The playbook is built on those four questions, so the same thinking can be applied to any business.

## What it does

It starts by researching the business itself: website, socials, case studies and job posts. Then it asks only what it couldn't find: who you sell to, who is *not* a fit, which countries, which channels and which tools.

Then it runs in one of two modes.

| Mode | What you get |
|---|---|
| **Audit** (campaigns already running) | It checks seven layers in order and stops at the weakest: audience, qualification, contact data, delivery, message, sequence, reply handling. You get the evidence, why it matters, the fix, a STOP list, a START list and the next strategy |
| **Build** (starting from zero) | 3–5 campaigns picked from a library of 10 (signal-triggered, problem question, peer proof, give-first teardown and more), full sequences for each channel, capacity maths and a test plan |

Every message is scored through 10 psychology lenses and rewritten until it scores 85/100 or more, with no lens below 6. Nothing gets sent without your approval.

## The seven cold message rules

Every message the skill writes follows these:

1. **The first 5 words boost their ego or hit a pain.** Never "Hi, hope you're well".
2. **Deliver, don't ask.** Not "we help you generate leads", but "I found 30 companies that match your ideal client profile".
3. **Use a signal**, proof they're ready now: hiring for a role, a new product, new funding, a new market, running ads, a new sales hire, a new client, posting more content.
4. **Pattern interrupt.** A contradiction ("you probably don't need more leads"), an observation ("your last 10 posts never mention what you sell"), a number ("you're hiring 4 salespeople") or an object (a screenshot, Loom, audit, customer list, redesigned page or competitor example).
5. **Match their language**: their words, their role, their industry and their age group.
6. **Follow-up ladder.** Value climbs with every follow-up: a sample, then proof, then a bigger gift.
7. **Give before you ask, always.**

## The YC check

Before a message is scored, it has to pass eight checks built on Y Combinator's cold email principles (Aaron Epstein, Startup School) and real campaign feedback:

1. A person's name in the sender field, not the company's.
2. One goal per email.
3. What's in it for them is clear from email 1.
4. The product pitched in exactly one line.
5. Credibility shown, or flagged as missing. Never invented.
6. One thread connecting every email, so the sequence reads like one conversation.
7. Each email ends on a question that's easy to answer "no" ("Would it be a bad idea to…?").
8. Specific words. No "polished", "seamless" or "powerful".

## The humanness pass

Scoring rewards adding things, so an email can pass every rule and still read like a pitch deck. Before scoring, every message also goes through this:

1. **Write from the buyer's answers.** Claude asks you a few questions to answer as the buyer (what would you feel, who would you answer to) and writes from your words.
2. **Email 1 has one job: get a reply.** One piece of news, one honest reaction, one line on the product, one easy question. Proof and offer details move to the follow-ups.
3. **Read it aloud in your voice.** Every rewrite must cut as much as it adds.
4. **Check the source, not the summary.** The date, the scope and who said it. Never send prospects to a competitor's post.
5. **One offer, and an ask that uses what they already have**, like their take-home or their applicants, instead of "Want a sample report?".

## Targets

| Tier | Reply rate |
|---|---|
| Floor | 5% |
| Good | 10% |
| Amazing | 20%+ |
| Aspiration | 30% |

Reply rate means people who replied ÷ people contacted, across the whole sequence. On LinkedIn it reports two numbers: replies against requests sent, and against accepted connections. Most agencies quote only the second, which flatters the result.

## When to judge a campaign

- **Days 2–3:** check delivery only.
- **Week 1:** look, but don't change the copy. Most replies come from follow-ups.
- **Weeks 2–3:** decide once ~100 people have finished the sequence:
  - Under 5%: change the angle or the audience, not the wording.
  - 5–10%: test one thing.
  - 10%+: scale.

## What it won't do

- Fake "Re:" subject lines, fake familiarity, made-up stats or clients.
- Guilt-trip breakup emails ("ignoring this means you're fine with bad hires").
- Bought or aged accounts, proxies or account farms on LinkedIn or X.
- Cold WhatsApp. WhatsApp's policy needs opt-in first, so here it's a follow-up channel only.
- Legal advice. It flags the rules for your target countries and tells you to check them.

## Install

**Claude (claude.ai or the desktop app):** download this folder, zip it, and upload it as a custom skill in Claude's settings ([how custom skills work](https://support.claude.com)).

**Claude Code:** copy this folder into `~/.claude/skills/outbound-psychology-playbook/`.

Then ask: *"Audit my outbound for [company]"* or *"Plan outbound campaigns for [company website]."*

## What's inside

| File | What it covers |
|---|---|
| `SKILL.md` | The workflow and the rules |
| `references/psychology-principles.md` | The 12 principles behind every reply |
| `references/audit-mode.md` | The 7 layers, what data to ask for, when to change what |
| `references/campaign-library.md` | 10 campaign types and the offer ladder |
| `references/channel-playbooks.md` | Email, LinkedIn, X and WhatsApp sequences, the close-the-loop message, reply handling |
| `references/yc-cold-email.md` | Y Combinator's cold email rules, five rules added from field testing, and the 8-point YC check |
| `references/message-scorer.md` | The 10-lens scorecard |
| `references/testing-and-targets.md` | Capacity maths, testing small lists, review calendar, kill rules |
| `references/tools-guide.md` | What to export from each tool, plus a path for first-timers |
| `references/evidence.md` | Every number used, where it comes from, and how much to trust it |

## Where the thinking comes from

Gong Labs data on cold email asks, the 2026 benchmark reports from Instantly, Belkins and Smartlead, Google's email sender guidelines and WhatsApp's business policy. Practitioner work from [@coldemailchris](https://x.com/coldemailchris) (the weakest layer sets your ceiling), [Hyperke](https://x.com/atishayhyperke) (test angle, offer and audience, not words), and Eric Siu's [outbound-engine](https://github.com/ericosiu/ai-marketing-skills/tree/main/outbound-engine) (score, rewrite, human approval). Y Combinator's Startup School talk on cold email by Aaron Epstein, and the "no"-oriented question from Chris Voss's negotiation work. Plus the LinkedIn pattern I've seen work in my own outreach, and feedback from my own campaigns. Every source is rated in `references/evidence.md`, because most outbound numbers come from companies selling outbound tools.

## Limits

- Most published reply-rate data comes from tool vendors and agencies, so treat the benchmarks as guides, not laws.
- Platform limits (LinkedIn, X, Gmail) change often. The skill tells Claude to check the current rules.
- v1. The first real-campaign test is next, and the write-up will cover what broke.

Built by [Ruhi Salhotra](https://ruhisalhotra.com). Story behind it on [Substack](https://substack.com/@sheknowsbrands).
