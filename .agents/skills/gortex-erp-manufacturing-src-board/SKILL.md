---
name: gortex-erp-manufacturing-src-board
description: "Work in the erp_manufacturing/src · board area — 108 symbols across 2 files (95% cohesion)"
---

# erp_manufacturing/src · board

108 symbols | 2 files | 95% cohesion

## When to Use

Use this skill when working on files in:
- `erp_manufacturing/src/board.rs`
- `erp_manufacturing/src/board_kit.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_manufacturing/src/board.rs` | from, orders, today_date, currency, company_filter, ... |
| `erp_manufacturing/src/board_kit.rs` | title, id, columns, width, day, ... |

## Entry Points

- `erp_manufacturing/src/board.rs::board`
- `erp_manufacturing/src/board.rs::drill`

## Connected Communities

- **erp_manufacturing/src · dec** (9 cross-edges)
- **erp_manufacturing/src · months_in** (1 cross-edges)
- **erp_inventory/src +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-24")
explore(operation:"context", task:"understand erp_manufacturing/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_manufacturing/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
