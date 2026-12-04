---
name: gortex-erp-manufacturing-src-d
description: "Work in the erp_manufacturing/src · d area — 46 symbols across 2 files (83% cohesion)"
---

# erp_manufacturing/src · d

46 symbols | 2 files | 83% cohesion

## When to Use

Use this skill when working on files in:
- `erp_manufacturing/src/multilevel.rs`
- `erp_manufacturing/src/rules.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_manufacturing/src/multilevel.rs` | do_explode_bom, needs_for, Explode, bom, bom_id, ... |
| `erp_manufacturing/src/rules.rs` | lines, sub, needs, Need, item_id, ... |

## Entry Points

- `erp_manufacturing/src/rules.rs::multi_level_scales_sub_assemblies`

## Connected Communities

- **erp_manufacturing/src · dec** (6 cross-edges)
- **erp_manufacturing/src · q** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-25")
explore(operation:"context", task:"understand erp_manufacturing/src · d", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_manufacturing/src/rules.rs::multi_level_scales_sub_assemblies"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
