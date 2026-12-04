---
name: gortex-erp-replenishment-src-qty-of
description: "Work in the erp_replenishment/src · qty_of area — 57 symbols across 2 files (92% cohesion)"
---

# erp_replenishment/src · qty_of

57 symbols | 2 files | 92% cohesion

## When to Use

Use this skill when working on files in:
- `erp_replenishment/src/common.rs`
- `erp_replenishment/src/replenish.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_replenishment/src/common.rs` | record, require_admin, field, qty_of |
| `erp_replenishment/src/replenish.rs` | warehouse, company, Convert, bom, do_request_for_so, ... |

## Entry Points

- `erp_replenishment/src/replenish.rs::do_convert`

## Connected Communities

- **erp_replenishment/src · d** (2 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-57")
explore(operation:"context", task:"understand erp_replenishment/src · qty_of", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_replenishment/src/replenish.rs::do_convert"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
