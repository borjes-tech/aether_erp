---
name: gortex-erp-procurement-src-qty-of
description: "Work in the erp_procurement/src · qty_of area — 207 symbols across 8 files (94% cohesion)"
---

# erp_procurement/src · qty_of

207 symbols | 8 files | 94% cohesion

## When to Use

Use this skill when working on files in:
- `erp_procurement/src/audit.rs`
- `erp_procurement/src/common.rs`
- `erp_procurement/src/lists.rs`
- `erp_procurement/src/match_status.rs`
- `erp_procurement/src/orders.rs`
- `erp_procurement/src/requests.rs`
- `erp_procurement/src/returns.rs`
- `erp_procurement/src/rfq.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_procurement/src/audit.rs` | id, Id |
| `erp_procurement/src/common.rs` | record, record, unit_price, qty, allocate_number, ... |
| `erp_procurement/src/lists.rs` | name_of, model, id, do_dashboard, parent_field, ... |
| `erp_procurement/src/match_status.rs` | line_amount, unit_price, qty, as_str |
| `erp_procurement/src/orders.rs` | bill_match_on, match_on_ordered, do_receive_po, recompute_po, po_id, ... |
| `erp_procurement/src/requests.rs` | do_create, move_to, do_list, state, input, ... |
| `erp_procurement/src/returns.rs` | do_create_debit_note, input, po_line_id, returned, qty, ... |
| `erp_procurement/src/rfq.rs` | input, input, do_compare_rfqs, input, input, ... |

## Entry Points

- `erp_procurement/src/returns.rs::do_create_debit_note`
- `erp_procurement/src/returns.rs::do_return_to_supplier`
- `erp_procurement/src/orders.rs::do_receive_po`

## Connected Communities

- **erp_procurement/src · Release** (2 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-42")
explore(operation:"context", task:"understand erp_procurement/src · qty_of", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_procurement/src/returns.rs::do_create_debit_note"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
