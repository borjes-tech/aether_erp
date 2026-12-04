---
name: gortex-erp-inventory-src-10-dirs
description: "Work in the erp_inventory/src +10 dirs area — 360 symbols across 43 files (82% cohesion)"
---

# erp_inventory/src +10 dirs

360 symbols | 43 files | 82% cohesion

## When to Use

Use this skill when working on files in:
- `erp_alerts/src/common.rs`
- `erp_alerts/src/digest.rs`
- `erp_inventory/src/analytics.rs`
- `erp_inventory/src/board.rs`
- `erp_inventory/src/landed.rs`
- `erp_inventory/src/lots.rs`
- `erp_inventory/src/moves.rs`
- `erp_inventory/src/opening.rs`
- `erp_inventory/src/reserve.rs`
- `erp_inventory/src/warehouses.rs`
- `erp_item/src/data_io.rs`
- `erp_item/src/items.rs`
- `erp_manufacturing/src/board.rs`
- `erp_manufacturing/src/document.rs`
- `erp_manufacturing/src/lists.rs`
- `erp_manufacturing/src/multilevel.rs`
- `erp_manufacturing/src/orders.rs`
- `erp_manufacturing/src/routing.rs`
- `erp_manufacturing/src/unbuild.rs`
- `erp_pos/src/board.rs`
- `erp_pos/src/session.rs`
- `erp_pricing/src/data_io.rs`
- `erp_pricing/src/lists.rs`
- `erp_pricing/src/pricing.rs`
- `erp_procurement/src/board.rs`
- `erp_procurement/src/lists.rs`
- `erp_procurement/src/orders.rs`
- `erp_procurement/src/print.rs`
- `erp_procurement/src/requests.rs`
- `erp_procurement/src/returns.rs`
- `erp_procurement/src/rfq.rs`
- `erp_quality/src/inspections.rs`
- `erp_replenishment/src/board.rs`
- `erp_replenishment/src/replenish.rs`
- `erp_selling/src/board.rs`
- `erp_selling/src/lists.rs`
- `erp_selling/src/orders.rs`
- `erp_selling/src/print.rs`
- `erp_selling/src/quotes.rs`
- `erp_selling/src/returns.rs`
- `erp_warehouse/src/bins.rs`
- `erp_warehouse/src/picking.rs`
- `erp_warehouse/src/shipping.rs`

## Key Files

| File | Symbols |
|------|---------|
| `erp_alerts/src/common.rs` | require_admin |
| `erp_alerts/src/digest.rs` | do_send_now, Nothing, Default, do_sweep, Deserialize |
| `erp_inventory/src/analytics.rs` | DrillInput, limit, chart, offset, filters, ... |
| `erp_inventory/src/board.rs` | filters, segment, chart, filters, DrillInput, ... |
| `erp_inventory/src/landed.rs` | landed, amount, Id, description, id, ... |
| `erp_inventory/src/lots.rs` | Expiring, within_days, company, WarehouseStock, warehouse, ... |
| `erp_inventory/src/moves.rs` | VoidInput, OnHandQuery, ManufacturePair, reason, id, ... |
| `erp_inventory/src/opening.rs` | report, ReportId, Nothing |
| `erp_inventory/src/reserve.rs` | demand_kind, company, ReservedQuery, lot, demand_id, ... |
| `erp_inventory/src/warehouses.rs` | active, parent, name, kind, name, ... |
| `erp_item/src/data_io.rs` | model, format, Model, model, ExportInput |
| `erp_item/src/items.rs` | Id, id |
| `erp_manufacturing/src/board.rs` | BoardInput, offset, filters, limit, DrillInput, ... |
| `erp_manufacturing/src/document.rs` | Id, id, qty, id, planned_date, ... |
| `erp_manufacturing/src/lists.rs` | id, state, q, ParentId, Filter |
| `erp_manufacturing/src/multilevel.rs` | id, Id |
| `erp_manufacturing/src/orders.rs` | id, Id |
| `erp_manufacturing/src/routing.rs` | id, Id |
| `erp_manufacturing/src/unbuild.rs` | mo, UnbuildInput, qty, reason |
| `erp_pos/src/board.rs` | DrillInput, segment, filters, chart, offset, ... |
| `erp_pos/src/session.rs` | Filter, CloseInput, state, id, counted_cash |
| `erp_pricing/src/data_io.rs` | Model, model |
| `erp_pricing/src/lists.rs` | id, kind, q, Filter, ParentId |
| `erp_pricing/src/pricing.rs` | compound, code, ComponentIn, id, TaxGroupInput, ... |
| `erp_procurement/src/board.rs` | offset, filters, limit, segment, chart, ... |
| `erp_procurement/src/lists.rs` | state, ParentId, id, q, kind, ... |
| `erp_procurement/src/orders.rs` | id, receipt_line, order_date, price_list, po_line, ... |
| `erp_procurement/src/print.rs` | id, Id |
| `erp_procurement/src/requests.rs` | qty, item, notes, unit_price, company, ... |
| `erp_procurement/src/returns.rs` | warehouse, bill, ReturnLine, ReturnToSupplier, bill_date, ... |
| `erp_procurement/src/rfq.rs` | Group, Id, line, warehouse, AddRfqLine, ... |
| `erp_quality/src/inspections.rs` | min, ListFilter, name, max, state, ... |
| `erp_replenishment/src/board.rs` | DrillInput, offset, chart, limit, BoardInput, ... |
| `erp_replenishment/src/replenish.rs` | so, Id, ForSo, ListRequests, id, ... |
| `erp_selling/src/board.rs` | BoardInput, filters, offset, DrillInput, chart, ... |
| `erp_selling/src/lists.rs` | Filter, q, ParentId, kind, id, ... |
| `erp_selling/src/orders.rs` | id, Id, so_line, qty, invoice, ... |
| `erp_selling/src/print.rs` | id, Id |
| `erp_selling/src/quotes.rs` | on_hold, company, amount, Id, customer, ... |
| `erp_selling/src/returns.rs` | lines, reason, warehouse, qty, invoice_date, ... |
| `erp_warehouse/src/bins.rs` | WarehouseFilter, warehouse |
| `erp_warehouse/src/picking.rs` | bin, PickedLine, qty_picked, lot, ManualLine, ... |
| `erp_warehouse/src/shipping.rs` | shipment, ListFilter, Id, state |

## How to Explore

```
analyze(operation:"communities", id:"community-10")
explore(operation:"context", task:"understand erp_inventory/src +10 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
