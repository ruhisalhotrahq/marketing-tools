# Brand system

**Tool 2 of 10.** A Claude skill that builds a whole brand system from just a company name and website. It researches the company the way a strategist would on day one, checks its understanding with you, then builds the brand one layer at a time. You get one workbook with every layer in it, plus a summary doc.

## What it does

| Stage | What you get |
|---|---|
| **1. Intelligence** | Claude researches the website, every social channel, press, founder interviews, funding, reviews and competitors. You get an intelligence report with an evidence ledger and a draft company context. Every finding is labelled **STATED**, **OBSERVED**, **INFERRED** or **UNKNOWN**. Then it stops and asks you only the 3 to 6 questions it couldn't answer, each with a recommended answer. |
| **2. Voice** | A voice audit of real lines from each channel, the voice to anchor on, "X, not Y" traits, naming and claims rules, and how the voice adapts for product, each social platform, sales and support. Each context has sample lines and a before/after rewrite of a real post. You also get a copy-paste system prompt, tested and scored. |
| **3. Strategy** | Positioning canvas (alternatives, unique attributes, value, who cares, market you win, one-liners). Personas with pains, goals, objections and where they hang out. Message architecture with a tone for each pillar. Content pillars. Formats, plus a long list of angles tagged Yes, Maybe, Not now or Never. Customer journey by lead state, with metrics. Touchpoints with tone per channel. 30 to 40 content ideas, each mapped to a persona, lead state, pillar and format. |
| **4. Distribution** | Verified lists of PR outlets, macro and micro creators, podcasts, partners, communities, events and directories, each with a link. Plus a short plan for where to start. |
| **5. Workbook** | `brand-system.xlsx` with one tab per layer, matching names and dropdowns across tabs, and a `brand-system.md` summary. It gets a final quality check before delivery. |

## When LinkedIn (or any platform) won't let it in

LinkedIn, X and Instagram often block automated reading. If that happens:

1. Open the brand's page yourself.
2. **Screen-record yourself scrolling** through the page and its recent posts. A few minutes is enough.
3. Drop the recording into the chat.

Claude pulls frames from the video and reads the posts, captions and visible engagement as is. Screenshots, an analytics export or a logged-in browser work too.

## Cost

Free. It needs no paid data tools or API keys. It uses web search, page reads, a browser if you have one, and Python to build the workbook. Reading a screen recording needs `ffmpeg`.

## Install

**Claude (claude.ai or the desktop app):** download the `brand-system` folder, including `references/`, zip it, and upload it as a custom skill in Claude's settings.

**Claude Code:** copy the folder into `~/.claude/skills/brand-system/`.

Then ask: *"Build the brand system for [Company] ([website])."*

You can also run a single layer: *"Just the brand voice for [Company]."* It will still research and confirm first.

## Prefer prompts?

There's a [full prompt](../../prompts/brand-system.md), plus a [standalone prompt for each part](../../prompts/brand-system/):

1. Intelligence
2. Voice
3. Positioning
4. Personas
5. Message architecture
6. Pillars and formats
7. Journey and touchpoints
8. Content ideas
9. Distribution
10. Workbook

Paste any one into Claude. It asks the questions it needs, then gets to work. Paste earlier outputs in and it skips what's already covered.

## Example

The first run was on an Indian hiring platform.

**What the research found:**
- Five channels, each doing a different job.
- Four names in use for the brand and its products.
- Three voices that sounded like three different companies.
- A paying buyer (TA leads) who wasn't the audience most of its social was talking to.

**What the confirmation round settled:** the offer to lead with, the company size, the roles to target and the market.

**The voice that came out of it:**
- Blunt and evidence-led for buyers.
- Badass and funny for candidates.
- Calm in the product and in support.

## Limits

- Public social data only shows what's on screen. Impressions and analytics need an export.
- Private companies' numbers are self-reported, and the report labels them that way.
- Distribution lists are a starting map. Check fit and terms before reaching out.
- It's V1. Run it on real work for a few weeks, then revise.

Built by [Ruhi Salhotra](https://ruhisalhotra.com). Story behind it on [Substack](https://substack.com/@sheknowsbrands).
