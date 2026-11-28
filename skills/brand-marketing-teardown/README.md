# Brand marketing teardown

**Tool 1 of 10.** A Claude skill that reverse-engineers any brand's marketing over any period, using only free public sources, and hands you a visual report with an action playbook.

## What it does

You name a brand. It asks you four things first:

1. The period (default: last 6 months)
2. Your goal: copy what works, pitch them, beat them, learn for content
3. One brand to compare against: a direct competitor or a brand chasing the same audience
4. Your market

Then it works through 13 steps:

| Part | What you get |
|---|---|
| What they did | Every ad on Meta, Google and LinkedIn, linked, with the message, what it really means, who it targets, the format and the psychology behind it. Creator collabs, owned social, offers, PR. Blog content sorted into TOFU, MOFU and BOFU, with ranking checks |
| Did it work | Search interest, results signals, estimated spend vs estimated revenue, six tests and a verdict |
| Compared with | The brand you chose, side by side |
| Action playbook | 8–12 steps for this week, this month and this quarter, each with how to do it and the number to watch |

Every fact is labelled **SEEN** (observed) or **INFERRED** (estimated), and every ad, post and page has a link you can open.

## Cost

Free. No paid data tools or API keys. It uses web search, page reads, and a browser for the ad libraries.

## Install

**Claude (claude.ai or the desktop app):** download this folder, zip it, and upload it as a custom skill in Claude's settings ([how custom skills work](https://support.claude.com)).

**Claude Code:** copy this folder into `~/.claude/skills/brand-marketing-teardown/`.

Then ask: *"Tear down [brand]'s marketing for the last 6 months."*

Works best when Claude has a browser (the built-in browser or Claude in Chrome), because ad libraries need one.

## Example

The first run analysed **Launchpoint**, a creator-marketing platform, for June to November 2026, compared against SideShift. Finding: 37 of its 43 Meta ads recruit creators while 50 of its 61 blog posts speak to brands. Paid ads bring in supply; content brings in buyers.

## Limits

- Meta only keeps stopped commercial ads for the EU, so older non-EU ads can be invisible.
- Ad targeting isn't public outside the EU, so audiences are inferred from the copy and the button.
- Private companies' numbers are self-reported.

Built by [Ruhi Salhotra](https://ruhisalhotra.com). Story behind it on [Substack](https://substack.com/@sheknowsbrands).
