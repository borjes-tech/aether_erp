---
name: gortex-erp-replenishment-src-board
description: "Work in the erp_replenishment/src · board area — 77 symbols across 4 files (95% cohesion)"
---

# erp_replenishment/src · board

77 symbols | 4 files | 95% cohesion

## When to Use

Use this skill when working on files in:
- `erp_replenishment/src/board.rs`
- `erp_replenishment/src/board_kit.rs`
- `erp_replenishment/src/common.rs`
- `erp_replenishment/src/replenish.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_replenishment/src/board.rs` | id, d, input, requests, filters, ... |
| `erp_replenishment/src/board_kit.rs` | series, keys, info, title, id, ... |
| `erp_replenishment/src/common.rs` | require_reader |
| `erp_replenishment/src/replenish.rs` | do_list_rules, input, do_list_requests |

## Entry Points

- `erp_replenishment/src/board.rs::board`

## Connected Communities

- **erp_replenishment/src · qty_of** (4 cross-edges)
- **erp_replenishment/src · in_range** (1 cross-edges)
- **erp_replenishment/src · d** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-55")
explore(operation:"context", task:"understand erp_replenishment/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_replenishment/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
