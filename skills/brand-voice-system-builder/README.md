# Brand voice system builder

**Tool 3 of 10.** A Claude skill that builds a brand voice system from what a brand actually publishes. You get one core voice, rules for adapting it to each context, and a system prompt you can paste into any AI tool.

## What it does

It reads the brand's real channels and works out which voice to keep. Then it writes the rules. If you've already run [company-intelligence-gatherer](../company-intelligence-gatherer/), it builds on that research.

| Part | What you get |
|---|---|
| Voice audit | Real lines from each channel, scored on formality, energy, humour and technical depth. It also flags conflicts: different names, personalities and category frames. |
| Anchor | Which existing voice to build on, and why. A keep / retire table for every other channel. |
| Core voice | 4–5 "X, not Y" traits, the beliefs the brand always argues for, naming rules, words to use and avoid, style mechanics, and claims rules. |
| Context guide | Product, each social platform, sales and support. Each comes with dial settings, rules, new sample lines and a before/after rewrite of a real post. |
| System prompt V1 | One copy-paste block, under 900 words. |
| Test | One test piece per context, written with only the prompt and scored. Weak spots get fixed. |
| Decisions | Open questions, each with a recommended answer. Your answers are recorded in the doc. |

Support doesn't sound like a LinkedIn post, and product copy doesn't sound like an ad. If the brand has two very different audiences, each gets its own register. For example, it can be credible for buyers and loud and funny for users, while keeping the same beliefs and names.

## When LinkedIn won't let it in

Screen-record yourself scrolling the brand's LinkedIn page and drop the video in the chat. Claude reads the posts from the video frames.

## Cost

Free. It needs no paid tools or API keys.

## Install

**Claude (claude.ai or the desktop app):** download this folder, zip it, and upload it as a custom skill in Claude's settings.

**Claude Code:** copy this folder into `~/.claude/skills/brand-voice-system-builder/`.

Then ask: *"Build a brand voice system for [Company]."*

## Example

The first run was on an Indian hiring platform whose website, X and LinkedIn each sounded like a different company.

- **Anchor:** the blunt, evidence-led website voice.
- **Kept:** the wit from X and the event videos from LinkedIn.
- **Retired:** three legacy names.
- **Context rules:** sales copy stays peer-to-peer and under 90 words. Candidate-facing social gets to be badass and funny. Product and support stay calm.

## Limits

- It is only as good as what it can observe. Feed it guidelines, sales emails and support replies if you have them.
- V1 is a starting point. Run it on real work for a few weeks, then revise.

Built by [Ruhi Salhotra](https://ruhisalhotra.com). Story behind it on [Substack](https://substack.com/@sheknowsbrands).
