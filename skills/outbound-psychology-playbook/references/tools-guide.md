# Tools guide

Always ask: **"Which tools do you use, or plan to use, for each of these?"** Then use the
table to (a) request the right audit export and (b) guide first-timers.

Tool screens change often. Before giving click-by-click steps, check the tool's current help
docs. Never ask the user to paste passwords or API keys into the chat; if an integration needs
a key, tell them where to enter it themselves.

| Job | Common tools | What to export for an audit |
|---|---|---|
| Finding companies/people | Apollo, Sales Navigator, Clay, Ocean.io, Google Maps/directories | List filters used + a 20-row sample |
| Finding/verifying emails | Apollo, Prospeo, Hunter, MillionVerifier, NeverBounce | Verification results, bounce % |
| Email sending (sequencer) | Instantly, Smartlead, lemlist, Apollo sequences, EmailBison, Woodpecker, Gmail (manual / mail-merge) | Campaign analytics (sent, replies, positive, bounces by step), sequence copy, inbox list with daily limits and warm-up status |
| Inboxes and domains | Google Workspace, Microsoft 365, ScaledMail-type providers | Domains, inboxes per domain, SPF/DKIM/DMARC status |
| LinkedIn | Manual, Sales Navigator, HeyReach, Expandi, lemlist, Waalaxy | Requests sent/accepted, messages, replies by step |
| X | Manual (X Premium) | DMs sent, accepted requests, replies |
| WhatsApp | WhatsApp Business app (small volume), WhatsApp Business Platform via a provider (templates) | Opt-in source, conversations, replies |
| CRM / replies | HubSpot (free tier works), Pipedrive, Close, Notion/Sheets | Replies, meetings booked/held, source campaign |
| Routing alerts | Slack, email alerts, n8n/Zapier | Time from reply to first response |

## First-timer path (no tools yet)
1. **Start manual** for the first 50–100 people: LinkedIn by hand + Gmail. You learn what
   works before paying for automation.
2. **CRM:** a simple sheet or HubSpot free – one row per person: source, campaign, channel,
   step reached, reply, outcome.
3. **Email at scale:** buy 2–3 secondary domains → set SPF/DKIM/DMARC → 2–3 inboxes per domain
   → warm up 2–3 weeks → connect to one sequencer → open tracking off → ~10–20/day per inbox.
4. **List:** pick one source (Apollo or Sales Navigator), keep filters loose, then qualify each
   company against the ideal-buyer and not-a-fit rules (AI can do the first pass; a human checks).
5. **Verify** every email before upload.
6. **Routing:** forward positive replies to one place with an alert; someone answers within the hour.
7. **Upgrade only when a diagnosis says that layer is the bottleneck.**

## Data fields to have per lead
First name (required – drop leads without it), company, role, the trigger/signal and its date,
one real personal detail (and where it came from), country, channel(s) available, opt-in for WhatsApp (yes/no + source).
