---
name: gortex-erp-pos-src-board
description: "Work in the erp_pos/src · board area — 118 symbols across 5 files (93% cohesion)"
---

# erp_pos/src · board

118 symbols | 5 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- `erp_pos/src/board.rs`
- `erp_pos/src/board_kit.rs`
- `erp_pos/src/common.rs`
- `erp_pos/src/sale.rs`
- `erp_pos/src/session.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_pos/src/board.rs` | today_date, d, sale_row, s, sale_ids, ... |
| `erp_pos/src/board_kit.rs` | label, width, day, label_of, dimension, ... |
| `erp_pos/src/common.rs` | field, record, dec, scale, field, ... |
| `erp_pos/src/sale.rs` | sale_id, lot, unit_price, AddLine, tax, ... |
| `erp_pos/src/session.rs` | input, do_close_session |

## Entry Points

- `erp_pos/src/board.rs::board`
- `erp_pos/src/board.rs::drill`

## Connected Communities

- **erp_pos/src · require_reader** (6 cross-edges)
- **erp_pos/src · Data** (4 cross-edges)
- **erp_pos/src · months_in** (1 cross-edges)
- **erp_inventory/src +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-30")
explore(operation:"context", task:"understand erp_pos/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_pos/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
