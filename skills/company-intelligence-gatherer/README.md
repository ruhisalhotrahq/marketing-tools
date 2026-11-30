# Company intelligence gatherer

**Tool 2 of 10.** This is a Claude skill that acts like a strategist joining a new account. You give it a company name. It researches the company on its own and builds an evidence-backed brief. Then it asks you only the questions it couldn't answer.

## What it does

You name a company and its website. It works in this order:

| Step | What happens |
|---|---|
| 0. Access | It asks once for anything it can't reach on its own: a screen recording of LinkedIn, screenshots, exports or internal docs. It doesn't wait for them. |
| 1–4. Research | It covers your docs first, then the website, every social channel and purposeful public sources (press, founder interviews, funding, reviews, competitors). It stops when it has enough. |
| 5. Report | It writes a 10-section intelligence report with a source log and an evidence ledger. It also writes a draft company context: positioning, personas, message pillars, journey, touchpoints and tone. |
| 6. Confirm | It gives a short "here's what I believe" summary and 3 to 6 questions, each with a recommended answer. It doesn't move on until you confirm. |

Every finding is labelled **STATED**, **OBSERVED**, **INFERRED** or **UNKNOWN**. Every claim links to its source.

The confirmed context file is reusable. Other skills read it, including [brand-voice-system-builder](../brand-voice-system-builder/). Next time you work on the same company, you skip discovery.

## When LinkedIn (or any platform) won't let it in

LinkedIn, X and Instagram often block automated reading. If that happens:

1. Open the company's LinkedIn page yourself.
2. **Screen-record yourself scrolling** through the page and its recent posts. A few minutes is enough.
3. Drop the recording into the chat.

Claude pulls frames from the video and reads the posts, captions and visible engagement. It treats the recording as is: an observed source, labelled as such. Screenshots, an analytics export or a logged-in browser also work.

## Cost

Free. It uses no paid data tools and no API keys. It needs web search and page reads. A browser helps. Reading a screen recording needs `ffmpeg`, which Claude Code environments usually have.

## Install

**Claude (claude.ai or the desktop app):** download this folder, zip it, and upload it as a custom skill in Claude's settings.

**Claude Code:** copy this folder into `~/.claude/skills/company-intelligence-gatherer/`.

Then ask: *"Research [Company] ([website]) before we do any marketing work."*

## Example

The first run was on an Indian hiring platform. Here's what it found:
- Five channels, each with a different job.
- Four names in use for the brand and its products.
- Three different voices: the website, X and LinkedIn.
- A buyer (TA leads) different from the audience most of its social talks to.

The user's answers on offer, company size and geography went straight into the context file. The same file then fed the brand voice system.

## Limits

- Public social data only shows what's on screen. Impressions and analytics need an export.
- Private companies' numbers are self-reported. The report labels them as stated, not verified.
- The research is a working hypothesis until you confirm it.

Built by [Ruhi Salhotra](https://ruhisalhotra.com). Story behind it on [Substack](https://substack.com/@sheknowsbrands).
