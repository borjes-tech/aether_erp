---
name: gortex-erp-reports-src-do-dashboard
description: "Work in the erp_reports/src · do_dashboard area — 45 symbols across 2 files (95% cohesion)"
---

# erp_reports/src · do_dashboard

45 symbols | 2 files | 95% cohesion

## When to Use

Use this skill when working on files in:
- `erp_reports/src/common.rs`
- `erp_reports/src/reports.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_reports/src/common.rs` | require_reader |
| `erp_reports/src/reports.rs` | do_dashboard, party_field, money_report, dimension, f, ... |

## How to Explore

```
analyze(operation:"communities", id:"community-61")
explore(operation:"context", task:"understand erp_reports/src · do_dashboard", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
