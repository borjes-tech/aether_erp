---
name: gortex-erp-inventory-src-do-post-manufacture-pair
description: "Work in the erp_inventory/src · do_post_manufacture_pair area — 114 symbols across 7 files (84% cohesion)"
---

# erp_inventory/src · do_post_manufacture_pair

114 symbols | 7 files | 84% cohesion

## When to Use

Use this skill when working on files in:
- `erp_inventory/src/common.rs`
- `erp_inventory/src/counts.rs`
- `erp_inventory/src/landed.rs`
- `erp_inventory/src/lots.rs`
- `erp_inventory/src/moves.rs`
- `erp_inventory/src/opening.rs`
- `erp_inventory/src/scrap.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_inventory/src/common.rs` | require_user, company_currency_code, company_id |
| `erp_inventory/src/counts.rs` | do_cancel_count, count_date, unit_cost, item, input, ... |
| `erp_inventory/src/landed.rs` | Create, move_id, company, do_create, reference, ... |
| `erp_inventory/src/lots.rs` | company, assert_serial_new, serial, item |
| `erp_inventory/src/moves.rs` | counter_id, input, allocate_number, holding_warehouse, input, ... |
| `erp_inventory/src/opening.rs` | do_template |
| `erp_inventory/src/scrap.rs` | item, do_scrap, reason, idem_key, lot, ... |

## Entry Points

- `erp_inventory/src/moves.rs::do_post_manufacture_pair`
- `erp_inventory/src/counts.rs::do_post_count`

## Connected Communities

- **erp_inventory/src +1 dirs** (16 cross-edges)
- **erp_inventory/src · lot_row** (2 cross-edges)
- **erp_inventory/src · stock_event_amounts** (2 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-7")
explore(operation:"context", task:"understand erp_inventory/src · do_post_manufacture_pair", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_inventory/src/moves.rs::do_post_manufacture_pair"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
