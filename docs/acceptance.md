# Acceptance criteria

Each item is checked by a script against the running site; numbers are recomputed
independently from the JSON dataset, not read back from the rendered HTML.

| # | Criterion | How it is checked |
|---|---|---|
| 1 | The invoices section contains no series derived from document-description categories | DOM |
| 2 | The invoice grid exposes `q`, `type`, `from`, `to`, `sort` | controls present + result changes |
| 3 | Filtering by `type=sale` returns only sales; `purchase` only purchases | row count + type column |
| 4 | Monthly totals equal the period total | independent recomputation |
| 5 | The decision page opens at most three cards | count of open elements |
| 6 | No decision tab opens in a modal | click + `#bkSheet.on` |
| 7 | Every link and button carries an icon | icon-bearing vs total |
| 8 | Every link carries a destination hint (`title`) | ratio |
| 9 | Tabs open without a full page reload | document-survival marker |
| 10 | Every grid has a filter bar and a totals row | count |
| 11 | The income statement has ≥ 7 standard lines | row count |
| 12 | The `payroll`, `cogs` and `custom` tabs no longer exist | `?tab=` → redirect / 404 |
| 13 | Chart bars carry their value | count of value labels in SVG |
| 14 | No numeric month label (`01`…`12`) remains | regex over every chart |
| 15 | No horizontal overflow at 390 / 768 / 1440 | five widths via CDP |

## Checks behind the "honest data" rule

- Trial balance: `Σ debit turnover = Σ credit turnover` and
  `Σ debit balance = Σ credit balance`.
- Cash calendar: windows computed from the actual cheque due date
  (`offset = JDN(due) − JDN(anchor)`), overdue reported separately.
- Missing lines: marked *missing*; never rendered as zero.
