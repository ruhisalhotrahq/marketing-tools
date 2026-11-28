---
name: brand-marketing-teardown
description: Reverse-engineer any brand's marketing over a chosen period (any campaign, not just festivals) from free public sources, then turn it into a visual report with an action playbook. Use when someone asks to tear down, reverse-engineer, audit or analyse a brand's marketing, ads, campaigns, content or growth.
---

# Brand marketing teardown

Work out what a brand's marketing team did over a period, why it was built that way, whether it worked, and what the reader should do about it. Everything comes from free public sources, and every claim links to where it can be checked.

The report has to answer three questions for the reader:

1. **What did they do?** Channel by channel, with links to every ad, post and page.
2. **Did it work?** Signals, estimated spend, estimated results, a verdict.
3. **What should I do?** A playbook written for the reader's goal, not a generic list.

## Step 0: Ask before researching

Do not search anything until these are answered. The answers decide what to look for and how to read it. Ask them together, in one message, with short options where you can.

| Ask | Why it matters | Default if unanswered |
|---|---|---|
| **Brand** to analyse (name and website) | Avoids same-name confusion (there are often several) | None, must be given |
| **Period** | Sets the window for every channel | Last 6 months |
| **Goal**: what is this analysis for? (e.g. copy what works for my brand, prepare a pitch to them, beat them as a competitor, learn for content, investor diligence) | Shapes the interpretation and the whole playbook | "Learn what works and what to copy" |
| **Compare against**: one brand, either a direct competitor (same product or same USP) or a brand targeting the same audience | A teardown with no benchmark can't say "good" or "bad" | Suggest 2–3 direct competitors and ask the user to pick one |
| **The reader's own brand or situation** (optional) | Lets the playbook say "you" and mean it | Write for "a brand in the same category" |
| **Market/country** | Ad libraries and search trends are country-specific | The brand's home market |

If the user is not there to answer, take the defaults, write the choices at the top of the report under **Brief**, and carry on.

Restate the brief in one line before starting, e.g. *"Analysing Launchpoint, Jun–Nov 2026, to find what a creator-marketing platform should copy, compared against SideShift."*

## Evidence rules

- **Label every fact SEEN or INFERRED.** SEEN = observed directly (ad copy, dates, counts, a company's own published numbers). INFERRED = estimated or interpreted (spend, sales, targeting, intent).
- **Link everything.** Every ad, post, page, listing and article named in the report gets its own link, so the reader can open it. For ads, link the ad itself, not just the library.
- **Self-reported is not verified.** A company's own stats are SEEN as claims. Say so, and flag where its own pages disagree with each other.
- **Public information only.** No logging in to anything, no forms, no purchases, no contacting anyone. If a page needs a login to see, note it as a gap.
- **Check names.** Many brands share a name with unrelated pages (a dropshipper, a church, a crypto app). Exclude them, and say how many you excluded.
- **Do the maths in code** (Python or similar), not in your head. Keep raw counts unscaled.
- **No invented numbers.** If a figure can't be found, say what's missing in one line.

## Step 1: Brand map

List every asset, with a link and a one-line note:

- website headline and positioning, product pages, pricing (or the lack of it)
- apps and marketplace listings (App Store, Google Play, Shopify, Chrome Web Store) with ratings and review counts
- social accounts with follower counts (Instagram, LinkedIn, X, TikTok, YouTube)
- review sites (G2, Capterra, Trustpilot)
- newsroom, careers page (careers pages often publish live operating stats), team size

Note any claim that appears with different numbers on different pages.

## Step 2: Paid ads

Check each library, and record every ad's link.

| Library | URL pattern | What it shows |
|---|---|---|
| Meta (Facebook, Instagram) | `https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=ALL&q=<brand>&search_type=keyword_unordered` | Live ads for any country; stopped ads only for political ads or ads shown in the EU. Sorted by impressions by default, so list order is a free reach ranking. Find the brand's page ID and use `view_all_page_id=<id>` for a clean list. Single ad: `?id=<library id>` |
| Google (Search, YouTube, Display) | `https://adstransparency.google.com/?region=anywhere&domain=<domain>` | Ads with "last shown" dates, format, verified advertiser name |
| LinkedIn | `https://www.linkedin.com/ad-library/search?accountOwner=<brand>` | Company ads and founder "thought leader" ads (shown as "Promoted by <brand>") |
| TikTok | `https://library.tiktok.com/` | Only ads shown in Europe |

Most of these pages need a real browser (they load with JavaScript). Use a browser tool if you have one; a plain page fetch often returns nothing.

For **every ad or group of ads with the same message**, record:

| Field | How to get it |
|---|---|
| Reach rank | Position in Meta's impression-sorted list (SEEN) |
| Start date / last shown | From the library (SEEN) |
| Message | The headline and first line, quoted short |
| What it really says | The promise in plain words |
| Who it targets | Read from the copy, the button, and where it leads (app install = consumers or creators; "Book demo" = businesses). Targeting itself is not public outside the EU, so label it INFERRED |
| Format | Single image, video (with length), carousel, multiple versions; brand page vs a creator's own account (partnership/whitelisted ads); founder video on LinkedIn |
| Creative style | What the visual looks like (e.g. 9:16 story-style still with a number on a sticky note; person talking to camera) |
| Psychology | The principle at work (see the list below) |
| Link | The ad's own URL |

Then say what the pattern means: which audience gets the budget, which messages get the most reach, which formats do which job, and any mistakes (expired dates in live copy, old positioning still running).

## Step 3: Creator and influencer collaborations

- Search the ad library and social platforms for the brand's handle in other people's posts, partnership tags and hashtags.
- Note clients' or partners' creators who mention the brand. That is free distribution.
- Label creators by tier if follower counts are visible (nano under 10K, micro 10K–100K, mid 100K–500K, macro 500K–1M, mega 1M+).

## Step 4: Owned social

Posts and engagement on the brand's own accounts during the period. Note the founder's personal posts too: they often outperform the company page.

## Step 5: Website, offers and tools

Offers, discounts, free trials, matches, deadlines, pricing pages, lead magnets (free tools), and which email, SMS, chat or tracking tools the site uses (visible in the page code). The Wayback Machine (`web.archive.org`) shows older versions of pages where available.

## Step 6: Content and SEO, by funnel stage

List every blog post or guide in the period, then classify each one:

- **TOFU (top of funnel):** teaches a broad topic to people who don't know the brand yet.
- **MOFU (middle):** helps someone who already has the problem do it better, with the brand as the natural tool.
- **BOFU (bottom):** for someone choosing a vendor: "X vs us", "X alternatives", "X reviews", "best tools for Y", pricing pages.

Then report:

1. Posts per month, split by stage (a stacked bar chart).
2. Topic clusters: stage, cluster name, count, 2–3 linked examples, and why the brand is writing it.
3. Who the content speaks to (buyers, users, partners) compared with who the ads speak to.
4. **How it's performing:** spot-check 5–8 of the searches the content targets and note whether the brand's page shows up and what ranks instead. Say plainly that a web search is a proxy, not exact Google rankings.
5. Signs of AI-search optimisation (an `llms.txt` file, "best of" lists ranking itself first) and whether the brand owns its category term.

## Step 7: PR, partnerships and search interest

- Press coverage, press releases, partnerships, awards, with dates and links.
- Google Trends for the brand name over the period, plus the rising related searches (they show who is looking and why, e.g. "is <brand> legit").
- Traffic estimates (Similarweb free page): month-on-month change, top countries, top channel.

## Step 8: Results signals

Whatever public evidence of results exists: published revenue or payout figures, app ranks and review growth, marketplace sales ranks, hiring growth (LinkedIn employee count vs earlier claims), customer counts. Record each with its source and label it self-reported where it is.

## Step 9: Estimated spend

Estimate paid media per channel from counts and current benchmark rates. Look up current CPMs for the market and channel before estimating; don't use remembered rates.

- Meta: number of ads × active days × a daily budget range (smaller where the library marks ads "low impression count").
- LinkedIn and Google: the same method, with each platform's own CPM range.
- Offers: the cost of a discount or match if it is fully claimed.

Show a low–high range, the method in one line, and label it INFERRED. Compare it with any revenue proxy (for example payouts × the published fee).

## Step 10: Psychological principles

For each principle, say what it means in one line, where the brand uses it (with the ad or page), and how strong the use is. Also note principles the brand could use and doesn't.

| Principle | Typical signs |
|---|---|
| Proof with exact numbers | "$579K paid in October", "9M views at $1.32 CPM" |
| Social proof from peers | Ads run from users' or creators' own accounts; testimonials |
| Authority | Known client logos, press mentions, founder credentials |
| Risk reversal | Pay on results, free trial, money-back, "only pay for verified X" |
| Reciprocity | A gift first: free credits, matches, free tools |
| Loss aversion | "You've been doing X for free", "stop losing Y" |
| Urgency and scarcity | Deadlines, "right now", seasonal hooks, limited spots |
| Identity and aspiration | "Join the people who…", "go full-time" |
| Effort reduction | "3 steps", "no posting needed", low minimums |
| Anchoring | A specific price or rate shown first |
| Common enemy | Naming the old way, a rival model, or an industry problem |
| Bandwagon | "The fastest-growing companies use…" |
| Category creation | "The first…", a new category name |

## Step 11: Comparison with the chosen brand

Put the two brands side by side on the same rows: headline, model, price shown, main buyer, results claims, paid ads seen per channel, SEO angle, trust signals, weak spot. Then one paragraph on what the comparison tells the reader, through the lens of their goal.

## Step 12: Verdict and the six tests

Score each test Pass / Likely / Fail / Too early, with the evidence:

1. **Did demand go up?** (search interest, rising branded searches, traffic)
2. **Was reach cheap?** (earned and borrowed attention vs paid spend)
3. **Did results move?** (sales, sign-ups, payouts, ranks)
4. **Did it pay back?** (estimated revenue vs estimated spend)
5. **Did price hold?** (or did growth rely on discounts and giveaways)
6. **Was demand kept?** (did interest hold after the push ended)

Verdict: **worked, mixed (leaning which way), didn't work, or too early to call.**

## Step 13: Action playbook

This is the most important section. Write it for the reader's goal from Step 0.

- 8–12 numbered actions, grouped **This week / This month / This quarter**.
- Each action has: what to do, **how** to do it (format, channel, copy angle, who does it), **why** (the evidence from this report), and **the number to watch**.
- End with a short **Don't copy** list of the brand's mistakes.
- Every action must trace back to something in the report. No generic advice.

## Report format

Make it visual; a reader should get the story from the pictures before reading a word. Use the best document or page format available (an editable doc if your environment has one, otherwise a self-contained HTML page with inline SVG charts). Structure:

1. Title, date, author
2. **Brief** (goal, period, comparison brand)
3. **Verdict** in one paragraph, plus the period's story in 3–5 moves
4. **At a glance:** one diagram of the marketing engine (which channels feed which audience, and how results loop back into ads)
5. **Part 1: What they did:** brand map, paid ads (with an ad-mix chart and the per-ad table), collaborations, content by funnel stage (with a stacked chart), PR, offers, psychological principles
6. **Part 2: Did it work:** search-interest chart, results signals, spend vs revenue estimate, the six tests
7. **Comparison** with the chosen brand
8. **Action playbook**
9. **Method, gaps and sources**

Chart rules: the title states the finding with its number; one accent colour on what the title is about, everything else grey; bars start at zero; a source line under each chart.

## Known gaps to state in every report

- Meta keeps stopped commercial ads only for the EU, so earlier non-EU ads may be invisible. Suggest snapshotting a brand's ads monthly for future teardowns.
- Ad targeting isn't public outside the EU; audiences are inferred.
- Private companies' results are self-reported.
- Web-search ranking checks are a proxy for real rankings.

## Final check before handing over

- Every ad, post and page in the report has a working link.
- Every number is labelled SEEN or INFERRED, and the maths was run in code.
- The brief, comparison and playbook all point at the same goal.
- Each chart's title matches its data.
- No claim rests on a single unlinked source.
