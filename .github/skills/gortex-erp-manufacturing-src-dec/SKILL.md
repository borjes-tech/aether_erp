---
name: gortex-erp-manufacturing-src-dec
description: "Work in the erp_manufacturing/src · dec area — 169 symbols across 9 files (91% cohesion)"
---

# erp_manufacturing/src · dec

169 symbols | 9 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `erp_manufacturing/src/audit.rs`
- `erp_manufacturing/src/common.rs`
- `erp_manufacturing/src/document.rs`
- `erp_manufacturing/src/lists.rs`
- `erp_manufacturing/src/multilevel.rs`
- `erp_manufacturing/src/orders.rs`
- `erp_manufacturing/src/routing.rs`
- `erp_manufacturing/src/rules.rs`
- `erp_manufacturing/src/unbuild.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_manufacturing/src/audit.rs` | Id, id |
| `erp_manufacturing/src/common.rs` | record, field, field, scale, dec, ... |
| `erp_manufacturing/src/document.rs` | id, do_log_operation_time, input, LogOperationTime, do_get_mo_doc, ... |
| `erp_manufacturing/src/lists.rs` | do_dashboard, children, id, order, model, ... |
| `erp_manufacturing/src/multilevel.rs` | from, reaches, as_of, input, target, ... |
| `erp_manufacturing/src/orders.rs` | item, AddBomLine, release_reservations, qty, qty, ... |
| `erp_manufacturing/src/routing.rs` | operation_of_active_mo, id, BomOperationInput, name, name, ... |
| `erp_manufacturing/src/rules.rs` | item_id, qty_per, operation_cost, minutes, scrap_pct, ... |
| `erp_manufacturing/src/unbuild.rs` | record, input, money, key, do_unbuild |

## Entry Points

- `erp_manufacturing/src/orders.rs::do_complete_mo`
- `erp_manufacturing/src/unbuild.rs::do_unbuild`

## Connected Communities

- **erp_manufacturing/src · d** (4 cross-edges)
- **erp_manufacturing/src · q** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-27")
explore(operation:"context", task:"understand erp_manufacturing/src · dec", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_manufacturing/src/orders.rs::do_complete_mo"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
