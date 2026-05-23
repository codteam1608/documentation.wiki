# INVENTORY MODULE — MVP  
# DESKTOP TEXT WIREFRAME

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOPBAR                                                                      │
│ Inventory Module                           Search...            User Menu   │
└──────────────────────────────────────────────────────────────────────────────┘


┌────────────── SIDEBAR ──────────────┐ ┌────────────────────────────────────┐
│ Dashboard                           │ │ PAGE HEADER                        │
│ Dealers                             │ │ Inventory Management               │
│ Debt                                │ │ Stock, batches & expiry control    │
│ Inventory ← ACTIVE                  │ └────────────────────────────────────┘
│ Orders                              │
│ Picking                             │ ┌────────────────────────────────────┐
│ Delivery                            │ │ QUICK ACTIONS                      │
│ Settings                            │ │                                    │
│                                     │ │ [+ Receive Stock]                  │
│                                     │ │ [Near Expiry]                      │
│                                     │ │ [Quick Stock Take]                 │
│                                     │ │ [Report Damaged Goods]             │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ OPERATIONAL ALERTS                │
│                                     │ │                                    │
│                                     │ │ ⚠ 8 batches near expiry           │
│                                     │ │ ⚠ 3 products low stock            │
│                                     │ │ ⚠ 2 quarantined batches           │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ FILTERS & SEARCH                  │
│                                     │ │                                    │
│                                     │ │ Search product/batch...           │
│                                     │ │ [Warehouse ▼]                     │
│                                     │ │ [Batch Status ▼]                  │
│                                     │ │ [Expiry Status ▼]                 │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ INVENTORY SNAPSHOT TABLE          │
│                                     │ │                                    │
│                                     │ │ Product | Available | Allocated   │
│                                     │ │------------------------------------│
│                                     │ │ Glyphosate | 240 | 60             │
│                                     │ │ Paraquat   | 120 | 40             │
│                                     │ │ NPK 20-20  | 500 | 120            │
│                                     │ │                                    │
│                                     │ │ [Batches] [Movements] [Adjust]    │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ BATCH DETAIL PANEL                │
│                                     │ │                                    │
│                                     │ │ Product: Glyphosate               │
│                                     │ │ Batch: GLY-20260501               │
│                                     │ │ Expiry: 2026-08-01                │
│                                     │ │ Warehouse: HCM-A1                 │
│                                     │ │ Rack: R12-S03                     │
│                                     │ │                                    │
│                                     │ │ On Hand: 100                      │
│                                     │ │ Allocated: 40                     │
│                                     │ │ Available: 60                     │
│                                     │ │                                    │
│                                     │ │ Status: ACTIVE                    │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ RIGHT DRAWER / MODAL              │
│                                     │ │ (dynamic area)                    │
│                                     │ │                                    │
│                                     │ │ - Receive Stock                   │
│                                     │ │ - Batch Detail                    │
│                                     │ │ - Stock Movements                 │
│                                     │ │ - Stock Adjustment                │
│                                     │ │ - Expiry Detail                   │
│                                     │ └────────────────────────────────────┘
└─────────────────────────────────────┘ └────────────────────────────────────┘
```

---

# QUICK ACTIONS

## [+ Receive Stock]

**Open**

```text
Receive Stock Modal
```

---

**Workflow**

```text
Click
→ Input supplier
→ Select product
→ Create batch
→ Input quantity
→ Input expiry date
→ Assign warehouse location
→ Save
→ Stock snapshot updated
→ Movement ledger append IN transaction
```

---

## [Near Expiry]

**Behavior**

```text
Apply filter:
Expiry < 90 days
```

---

**Result**

```text
Table chỉ hiển thị batch cận date
```

---

## [Quick Stock Take]

**Open**

```text
Quick Adjustment Modal
```

---

**Workflow**

```text
Select product/batch
→ Input actual quantity
→ System calculate difference
→ Create adjustment entry
→ Inventory snapshot recalculated
```

---

## [Report Damaged Goods]

**Open**

```text
Damage Report Modal
```

---

**Workflow**

```text
Select batch
→ Input damaged quantity
→ Reason
→ Save
→ Batch moved to quarantine/depleted
→ Adjustment movement created
```

---

# OPERATIONAL ALERTS

## ⚠ 8 batches near expiry

```text
Click
→ Auto filter near expiry batches
```

---

## ⚠ 3 products low stock

```text
Click
→ Auto filter low stock products
```

---

## ⚠ 2 quarantined batches

```text
Click
→ Show quarantined batches only
```

---

# RECEIVE STOCK MODAL

```text
┌────────────────────────────────────┐
│ RECEIVE STOCK                      │
├────────────────────────────────────┤
│ Supplier                           │
│ [ Green Supplier ▼ ]               │
│                                    │
│ Product                            │
│ [ Glyphosate ▼ ]                   │
│                                    │
│ Batch Code                         │
│ [ GLY-20260501 ]                   │
│                                    │
│ Expiry Date                        │
│ [ 2026-08-01 ]                     │
│                                    │
│ Warehouse                          │
│ [ HCM Warehouse ▼ ]                │
│                                    │
│ Rack Location                      │
│ [ R12-S03 ]                        │
│                                    │
│ Quantity                           │
│ [ 100 ]                            │
│                                    │
│ Notes                              │
│ [ __________________ ]             │
│                                    │
│──────────────────────────────────│
│ Result                             │
│ On Hand: +100                      │
│ Available: +100                    │
│ Status: ACTIVE                     │
│                                    │
│──────────────────────────────────│
│            [Cancel] [Save]         │
└────────────────────────────────────┘
```

---

# INVENTORY DOMAIN FLOW

```text
Receive Stock
↓
Create Batch
↓
Append IN Movement
↓
Update Inventory Snapshot
↓
FEFO Engine Recalculate
↓
Available For Allocation

--------------------------------

Order Reserved
↓
Reservation Engine
↓
quantity_allocated increased
↓
quantity_available reduced

--------------------------------

Picking Completed
↓
Append OUT Movement
↓
Update Inventory Snapshot
↓
Batch Quantity Reduced

--------------------------------

Batch Expired
↓
Expiry Engine
↓
Batch Status = EXPIRED
↓
Blocked From Allocation
```