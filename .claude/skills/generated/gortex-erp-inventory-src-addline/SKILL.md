---
name: gortex-erp-inventory-src-addline
description: "Work in the erp_inventory/src · AddLine area — 57 symbols across 2 files (90% cohesion)"
---

# erp_inventory/src · AddLine

57 symbols | 2 files | 90% cohesion

## When to Use

Use this skill when working on files in:
- `erp_inventory/src/moves.rs`
- `erp_inventory/src/opening.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_inventory/src/moves.rs` | idem_key, currency, warehouse, source_kind, item, ... |
| `erp_inventory/src/opening.rs` | posting_date, cache, company, parse_csv, code, ... |

## Entry Points

- `erp_inventory/src/opening.rs::check`

## Connected Communities

- **erp_inventory/src · do_post_manufacture_pair** (4 cross-edges)
- **erp_inventory/src · do_report** (1 cross-edges)
- **erp_inventory/src +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-11")
explore(operation:"context", task:"understand erp_inventory/src · AddLine", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_inventory/src/opening.rs::check"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
