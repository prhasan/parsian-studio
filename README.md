# Parsian Studio

**Live demo:** https://parsianstudio.nexadev.ir/ (sample data)
**Work in progress:** https://www.nexadev.ir/demo/parsianstudio/

A management decision-support studio built on top of a real accounting ledger.
It is not a reporting widget: the whole thing is organised around one rule.

## The rule: every number must prove which section owns it

If a figure appears in a section that does not own it, that is a bug — not a feature.
The rule forced concrete decisions:

- the **invoices** section talks only about invoices — revenue, purchases, returns,
  monthly totals — and nothing else is allowed in;
- the **cash calendar** is built on real cheque due dates, not on an average
  days-sales figure;
- the **trial balance** actually closes: total debit turnover equals total credit
  turnover, and total debit balances equal total credit balances;
- the **income statement** follows the standard multi-step form — gross profit,
  operating profit, pre-tax, net — and lines whose source account has no movement
  are labelled *missing*, never quietly shown as zero;
- sections with no data (payroll breakdown, cost of goods sold) are **removed from
  the menu** rather than filled with a plausible number.

## What is inside

| Area | What it answers |
|---|---|
| Ledger | 26 control accounts, 82 sub-accounts, 6,395 detail accounts; 2,910 documents, 14,108 rows |
| Trial balance | four columns, level *control* and *sub*, with a closing check |
| Cash calendar | 10/30/60/90-day windows on actual cheque due dates, overdue shown separately |
| Decision centre | ranked alerts, each with cause, consequence, recommended action and confidence |
| Invoice register | sale / purchase / return split, filters, monthly totals, drill to document |
| Drill-down | every KPI, row and chart point links to the document, party or goods record behind it |

## Design constraints

- **Server-rendered.** Charts are SVG built in C#; there is no charting library in the
  browser and no client-side data fetching for the first paint.
- **Honest by construction.** The dataset records what exists. Where a figure cannot be
  computed from the data, the UI says so and explains what is needed.
- **Navigation is operation-based.** The menu is grouped by the work (sales, purchase &
  warehouse, treasury, accounting & ledgers, payroll & tax, analysis), not by data type.
- **Modal for detail, tabs for pages.** Opening a number shows its detail in an in-page
  sheet; opening a menu item opens a tab. The two never mix.
- **One main chart per section**, the rest folded behind a disclosure.

## Data

The demo runs on a generated dataset that mirrors the structure of the source system
(Persian accounting chart, cheque register, invoice kinds). A `state.json` switch selects
between the sample dataset and a real ledger extract; the public host always serves the
sample.

## Stack

ASP.NET Core 8 · MVC views · SVG generated server-side · JSON dataset · RTL Persian UI
· Vazirmatn typeface.

## Status

- **Stage:** in active development. The design rules and acceptance criteria are stable ([`docs/acceptance.md`](docs/acceptance.md)); the application keeps evolving.
- **Public demo:** runs on generated sample data only.
- **Source:** private. This repository holds the design documentation.

## Repository

This repository documents the design and the model. The application source, the
production dataset and its credentials stay private — the client ledger is real
accounting data.
