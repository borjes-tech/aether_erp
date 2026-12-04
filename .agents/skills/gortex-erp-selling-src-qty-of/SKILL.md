---
name: gortex-erp-selling-src-qty-of
description: "Work in the erp_selling/src · qty_of area — 198 symbols across 6 files (93% cohesion)"
---

# erp_selling/src · qty_of

198 symbols | 6 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- `erp_selling/src/audit.rs`
- `erp_selling/src/common.rs`
- `erp_selling/src/lists.rs`
- `erp_selling/src/orders.rs`
- `erp_selling/src/quotes.rs`
- `erp_selling/src/returns.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_selling/src/audit.rs` | Id, id |
| `erp_selling/src/common.rs` | doc, resolve_sell_price, require_admin, date, prefix, ... |
| `erp_selling/src/lists.rs` | do_dashboard, id, name_of |
| `erp_selling/src/orders.rs` | emit_credit_note, editable_invoice, do_confirm_so, CreateInvoice, lot_views_all, ... |
| `erp_selling/src/quotes.rs` | so, so, id, company, old, ... |
| `erp_selling/src/returns.rs` | do_create_credit_note, input, delivered_unit_cost, do_return_from_customer, input, ... |

## Entry Points

- `erp_selling/src/returns.rs::do_create_credit_note`
- `erp_selling/src/returns.rs::do_return_from_customer`
- `erp_selling/src/orders.rs::do_deliver_so`
- `erp_selling/src/lists.rs::do_dashboard`
- `erp_selling/src/quotes.rs::do_create_quotation`

## Connected Communities

- **erp_selling/src · lot_views** (4 cross-edges)
- **erp_selling/src · require_reader** (4 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-77")
explore(operation:"context", task:"understand erp_selling/src · qty_of", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_selling/src/returns.rs::do_create_credit_note"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
