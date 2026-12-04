---
name: gortex-erp-pricing-src-require-admin
description: "Work in the erp_pricing/src · require_admin area — 56 symbols across 3 files (92% cohesion)"
---

# erp_pricing/src · require_admin

56 symbols | 3 files | 92% cohesion

## When to Use

Use this skill when working on files in:
- `erp_pricing/src/common.rs`
- `erp_pricing/src/data_io.rs`
- `erp_pricing/src/pricing.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_pricing/src/common.rs` | require_admin |
| `erp_pricing/src/data_io.rs` | input, do_undo, do_status, do_report, input, ... |
| `erp_pricing/src/pricing.rs` | id, name, do_set_tax, item, unit_price, ... |

## How to Explore

```
analyze(operation:"communities", id:"community-35")
explore(operation:"context", task:"understand erp_pricing/src · require_admin", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
