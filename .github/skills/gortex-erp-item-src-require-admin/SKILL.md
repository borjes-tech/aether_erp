---
name: gortex-erp-item-src-require-admin
description: "Work in the erp_item/src · require_admin area — 68 symbols across 3 files (91% cohesion)"
---

# erp_item/src · require_admin

68 symbols | 3 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `erp_item/src/common.rs`
- `erp_item/src/data_io.rs`
- `erp_item/src/items.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_item/src/common.rs` | require_admin |
| `erp_item/src/data_io.rs` | do_undo, input, Job, input, input, ... |
| `erp_item/src/items.rs` | effective_date, input, ItemInput, do_create_item, company, ... |

## How to Explore

```
analyze(operation:"communities", id:"community-17")
explore(operation:"context", task:"understand erp_item/src · require_admin", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
