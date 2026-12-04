---
name: gortex-erp-selling-src-board
description: "Work in the erp_selling/src · board area — 104 symbols across 3 files (95% cohesion)"
---

# erp_selling/src · board

104 symbols | 3 files | 95% cohesion

## When to Use

Use this skill when working on files in:
- `erp_selling/src/board.rs`
- `erp_selling/src/board_kit.rs`
- `erp_selling/src/common.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_selling/src/board.rs` | currency, so, d, id, d, ... |
| `erp_selling/src/board_kit.rs` | d, title, value, format, from, ... |
| `erp_selling/src/common.rs` | today_date |

## Entry Points

- `erp_selling/src/board.rs::board`

## Connected Communities

- **erp_selling/src · qty_of** (8 cross-edges)
- **erp_selling/src · require_reader** (2 cross-edges)
- **erp_inventory/src +1 dirs** (1 cross-edges)
- **erp_selling/src · months_in** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-64")
explore(operation:"context", task:"understand erp_selling/src · board", format:"gcx")
relations(operation:"usages", target:{symbol:"erp_selling/src/board.rs::board"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
