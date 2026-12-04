---
name: gortex-erp-inventory-src-1-dirs
description: "Work in the erp_inventory/src +1 dirs area — 230 symbols across 11 files (87% cohesion)"
---

# erp_inventory/src +1 dirs

230 symbols | 11 files | 87% cohesion

## When to Use

Use this skill when working on files in:
- `erp_inventory/src/board_kit.rs`
- `erp_inventory/src/common.rs`
- `erp_inventory/src/counts.rs`
- `erp_inventory/src/landed.rs`
- `erp_inventory/src/lots.rs`
- `erp_inventory/src/moves.rs`
- `erp_inventory/src/reports.rs`
- `erp_inventory/src/reserve.rs`
- `erp_inventory/src/rules.rs`
- `erp_inventory/src/warehouses.rs`
- `erp_replenishment/src/board_kit.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_inventory/src/board_kit.rs` | currency_filter, chosen, counts |
| `erp_inventory/src/common.rs` | qty_of, company, require_admin, item, field, ... |
| `erp_inventory/src/counts.rs` | item, company, warehouse, gain_cost, date, ... |
| `erp_inventory/src/landed.rs` | landed_id, total_of, layer_for, input, charges_of, ... |
| `erp_inventory/src/lots.rs` | do_warehouse_stock, input, do_expiring_lots, input |
| `erp_inventory/src/moves.rs` | layer_expectations, do_on_hand, warehouse, kind, line_ids, ... |
| `erp_inventory/src/reports.rs` | Filter, input, f, ParentId, do_count_lines, ... |
| `erp_inventory/src/reserve.rs` | ReserveInput, input, company, warehouse, item, ... |
| `erp_inventory/src/rules.rs` | Layer, receive, charges_share_by_weight, text, unit_cost, ... |
| `erp_inventory/src/warehouses.rs` | input, do_set_warehouse, do_list_warehouses, input, input, ... |
| `erp_replenishment/src/board_kit.rs` | num, d |

## Entry Points

- `erp_inventory/src/moves.rs::do_void_move`
- `erp_inventory/src/rules.rs::charges_share_exactly`
- `erp_inventory/src/landed.rs::do_post`
- `erp_inventory/src/reserve.rs::do_reserve`
- `erp_inventory/src/board_kit.rs::currency_filter`

## Connected Communities

- **erp_inventory/src · do_post_manufacture_pair** (7 cross-edges)
- **erp_inventory/src · d** (2 cross-edges)
- **erp_inventory/src · stock_event_amounts** (2 cross-edges)
- **erp_inventory/src · LotStock** (1 cross-edges)
- **erp_inventory/src · issue_fifo** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-8")
explore(operation:"context", task:"understand erp_inventory/src +1 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_inventory/src/moves.rs::do_void_move"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
