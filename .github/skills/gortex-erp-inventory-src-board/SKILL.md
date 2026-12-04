---
name: gortex-erp-inventory-src-board
description: "Work in the erp_inventory/src · board area — 116 symbols across 3 files (93% cohesion)"
---

# erp_inventory/src · board

116 symbols | 3 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- `erp_inventory/src/analytics.rs`
- `erp_inventory/src/board.rs`
- `erp_inventory/src/board_kit.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_inventory/src/analytics.rs` | Analysis, drill, d, facts, class_days, ... |
| `erp_inventory/src/board.rs` | id, d, item_name, held, Data, ... |
| `erp_inventory/src/board_kit.rs` | series, now, plain_series_card, more_is_good, date_of, ... |

## Entry Points

- `erp_inventory/src/board.rs::board`
- `erp_inventory/src/analytics.rs::board`

## Connected Communities

- **erp_inventory/src +1 dirs** (19 cross-edges)
- **erp_inventory/src · months_in** (1 cross-edges)
- **erp_inventory/src · do_post_manufacture_pair** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-2")
explore(operation:"context", task:"understand erp_inventory/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_inventory/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
