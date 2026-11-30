# Brand system

**Tool 2 of 10.** A Claude skill that builds a whole brand system from just a company name and website. It researches the company the way a strategist would on day one, checks what it found with you, then builds the brand one layer at a time. You get one workbook with every layer in it, plus a summary.

## What it does

You name a company. It asks you a few things first:

1. What the brand system is for (more demos, more signups, a relaunch, a pitch)
2. Who you most need to win: buyers, users, or both sides
3. Your market
4. Any internal docs, and a screen recording of any social channel that blocks it
5. Excel, Google Sheet or CSVs

Then it works through 17 steps in five parts:

| Part | Steps | What you get |
|---|---|---|
| A. Intelligence | 0 to 5 | Research of the website, every social channel, press, founder interviews, funding, reviews and competitors. An intelligence report with an evidence ledger and a draft company context. Then it **stops** and asks only the 3 to 6 questions it couldn't answer, each with a recommended answer |
| B. Voice | 6 to 8 | A voice audit of real lines from each channel, the anchor voice, "X, not Y" traits, naming and claims rules, and how the voice adapts for product, each social platform, sales and support, with sample lines and before/after rewrites. Plus a copy-paste system prompt, tested and scored |
| C. Strategy | 9 to 14 | Positioning canvas, personas, message architecture, content pillars, formats and 30 to 60 angles, customer journey by lead state, touchpoints with tone per channel, and 30 to 40 content ideas, each mapped to a persona, lead state, pillar and format |
| D. Distribution | 15 | Verified lists of PR outlets, creators, podcasts, partners, communities, events and directories, each with a link, plus where to start |
| E. Delivery | 16 to 17 | `brand-system.xlsx` with one tab per layer and matching dropdowns, a `brand-system.md` summary, and a final quality check |

Every finding is labelled **STATED**, **OBSERVED**, **INFERRED** or **UNKNOWN**, and nothing is invented.

## How it talks to you

- It asks all its questions in one message, numbered, each with a recommended answer, so you can reply "yes to all except 3".
- It only asks what it couldn't find and what would change the work.
- You can answer by voice or out of order. A vague "sure" is treated as not answered, and it says what it assumed.
- It stops for your confirmation after the research, and checks in again after the voice and the strategy.

## When LinkedIn (or any platform) won't let it in

LinkedIn, X and Instagram often block automated reading. If that happens:

1. Open the company's page yourself.
2. **Screen-record yourself scrolling** through the page and its recent posts. A few minutes is enough.
3. Drop the recording into the chat.

Claude pulls frames from the video and reads the posts, captions and visible engagement as is. Screenshots, an analytics export or a logged-in browser work too.

## Cost

Free. It needs no paid data tools or API keys. It uses web search, page reads, a browser if you have one, and Python to build the workbook. Reading a screen recording needs `ffmpeg`.

## Install

**Claude (claude.ai or the desktop app):** download this folder, zip it, and upload it as a custom skill in Claude's settings.

**Claude Code:** copy this folder into `~/.claude/skills/brand-system/`.

Then ask: *"Build the brand system for [Company] ([website])."*

You can also run a single part: *"Just the brand voice for [Company]."* It will still research and confirm first.

## Prefer prompts?

There's a [full prompt](../../prompts/brand-system.md) that follows the same 17 steps, plus a [standalone prompt for each part](../../prompts/brand-system/): intelligence, voice, positioning, personas, message architecture, pillars and formats, journey and touchpoints, content ideas, distribution, and workbook. Each one asks the questions it needs, then gets to work.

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
