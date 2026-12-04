---
name: gortex-erp-inventory-src-2-dirs
description: "Work in the erp_inventory/src +2 dirs area — 121 symbols across 5 files (91% cohesion)"
---

# erp_inventory/src +2 dirs

121 symbols | 5 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `erp_inventory/src/analytics.rs`
- `erp_inventory/src/rules.rs`
- `erp_manufacturing/src/rules.rs`
- `erp_pricing/src/pricing.rs`
- `erp_pricing/src/rules.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_inventory/src/analytics.rs` | usage, ItemFacts, class, last_count, value, ... |
| `erp_inventory/src/rules.rs` | PartialEq, Copy, qty, value, Debug, ... |
| `erp_manufacturing/src/rules.rs` | sub_bom, item_id, is_byproduct, is_byproduct, qty, ... |
| `erp_pricing/src/pricing.rs` | do_create_tax_group, input, tax_spec, qty, ComputeLine, ... |
| `erp_pricing/src/rules.rs` | t, id, a_fixed_tax_is_per_unit_and_discount_applies_first, one_tax_is_what_the_single_tax_path_gives, tax, ... |

## Entry Points

- `erp_pricing/src/rules.rs::included_taxes_are_split_out_in_proportion`
- `erp_pricing/src/rules.rs::discount_applies_before_tax`
- `erp_pricing/src/rules.rs::mixing_included_with_added_or_compounding_included_is_refused`
- `erp_pricing/src/rules.rs::validity_window_and_party_priority`
- `erp_pricing/src/rules.rs::net_unit_is_tax_exclusive_after_discount`

## Connected Communities

- **erp_pricing/src · dec** (2 cross-edges)
- **erp_pricing/src · require_admin** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-36")
explore(operation:"context", task:"understand erp_inventory/src +2 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_pricing/src/rules.rs::included_taxes_are_split_out_in_proportion"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
