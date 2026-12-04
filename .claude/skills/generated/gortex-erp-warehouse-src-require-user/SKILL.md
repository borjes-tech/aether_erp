---
name: gortex-erp-warehouse-src-require-user
description: "Work in the erp_warehouse/src · require_user area — 70 symbols across 4 files (92% cohesion)"
---

# erp_warehouse/src · require_user

70 symbols | 4 files | 92% cohesion

## When to Use

Use this skill when working on files in:
- `erp_warehouse/src/bins.rs`
- `erp_warehouse/src/common.rs`
- `erp_warehouse/src/picking.rs`
- `erp_warehouse/src/shipping.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_warehouse/src/bins.rs` | qty, data, Transfer, items, bin, ... |
| `erp_warehouse/src/common.rs` | require_user |
| `erp_warehouse/src/picking.rs` | ConfirmPick, do_confirm, pick, lines, state, ... |
| `erp_warehouse/src/shipping.rs` | input, do_add_package, shipment, note, p, ... |

## Connected Communities

- **erp_warehouse/src · suggested_bin** (1 cross-edges)
- **erp_warehouse/src · lines_for_so** (1 cross-edges)
- **erp_warehouse/src · bin_qty_of_lot** (1 cross-edges)
- **erp_warehouse/src · binned_by_lot** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-85")
explore(operation:"context", task:"understand erp_warehouse/src · require_user", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
