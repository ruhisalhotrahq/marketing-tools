# Stage 5: The brand system workbook

Package the whole system into one spreadsheet that a marketer can work from every day, plus a readable summary document.

## Workbook tabs (in this order)

| # | Tab | Comes from | Columns |
|---|---|---|---|
| 1 | Read me | n/a | Company, date, status, how to use the workbook, key decisions, open assumptions |
| 2 | Positioning | 3.1 | Dimension, question, answer, evidence |
| 3 | Personas | 3.2 | Name, position, pain points, goals, challenges, objections, solution, places they hang out, content they need, journey role, priority, confidence |
| 4 | Message architecture | 3.3 | Layer / pillar, message, proof points, personas, tone of voice |
| 5 | Brand voice | Stage 2 | Trait, means, do, don't. Then context, formality, energy, humour, tech depth, rules, sample line |
| 6 | Touchpoints | 3.7 | Channel, tone of voice, formality, language, audience, role, status, notes |
| 7 | Content pillars | 3.4 | Name, key idea, personas, pillar message, status, notes |
| 8 | Formats | 3.5 | Format, characteristics, example, best platforms, notes |
| 9 | Format angles | 3.5 | Angle, description, use it?, notes |
| 10 | User journey | 3.6 | Lead state, description, properties, metrics, journey stage, what moves them on |
| 11 | Content ideas | 3.8 | Title, description, outline, persona, lead state, content pillar, format, longevity, keywords, resources, status |
| 12 to 19 | PR & media, Macro creators, Micro creators, Podcasts, Partners, Communities, Events, Directories | Stage 4 | As listed in `04-distribution.md` |
| 20 | Evidence ledger | Stage 1 | #, finding, label, source, URL, evidence, confidence |

## How to build it

- **Default:** create an `.xlsx` with Python and `openpyxl`:
  - Bold, frozen header rows.
  - Wrapped text and sensible column widths.
  - Data validation dropdowns where a column has fixed values: Persona, Lead state, Content pillar, Format, Longevity, Use it?, Status.
- If the user has a Google Drive or Sheets connector and asks for it, create a Google Sheet with the same tabs instead.
- If neither is possible, write one CSV per tab.

Persona names, pillar names and lead states must match exactly across tabs, so the dropdowns and filters work.

## Summary document

Save `deliverables/brand-system.md`, a readable version for people who won't open the sheet:

1. The brand in one page: one-liner, core message, voice in one sentence, primary personas, pillars.
2. Positioning canvas.
3. Personas (short).
4. Message architecture.
5. Voice summary, with a link to `brand-voice-v1.md` for the full system prompt.
6. Content pillars and the 10 strongest ideas.
7. Journey and touchpoints, as a short table.
8. Distribution plan.
9. Decisions, assumptions and open questions.

## Final quality check

Before delivering, check and fix:
- [ ] Every persona appears in at least 3 content ideas, and every pillar in at least 2.
- [ ] Every content idea's persona, lead state, pillar and format exist in their own tabs.
- [ ] Voice tones in Touchpoints match Stage 2.
- [ ] No invented numbers, customers or contacts, and every distribution entry has a link.
- [ ] The competitor test passes on the positioning, the pillars and the top 10 ideas.
- [ ] Assumptions are listed in the Read me tab.
