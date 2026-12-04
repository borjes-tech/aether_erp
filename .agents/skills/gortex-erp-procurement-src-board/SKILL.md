---
name: gortex-erp-procurement-src-board
description: "Work in the erp_procurement/src · board area — 103 symbols across 3 files (93% cohesion)"
---

# erp_procurement/src · board

103 symbols | 3 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- `erp_procurement/src/board.rs`
- `erp_procurement/src/board_kit.rs`
- `erp_procurement/src/common.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_procurement/src/board.rs` | id, filters, bills, billed, d, ... |
| `erp_procurement/src/board_kit.rs` | width, series, v, currency, columns, ... |
| `erp_procurement/src/common.rs` | today_date |

## Entry Points

- `erp_procurement/src/board.rs::board`

## Connected Communities

- **erp_procurement/src · qty_of** (15 cross-edges)
- **erp_procurement/src · months_in** (1 cross-edges)
- **erp_inventory/src +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-39")
explore(operation:"context", task:"understand erp_procurement/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_procurement/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
