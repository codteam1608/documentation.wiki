# PICKING MODULE — MVP  
# DESKTOP TEXT WIREFRAME

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOPBAR                                                                      │
│ Picking Module                             Search...          User Menu     │
└──────────────────────────────────────────────────────────────────────────────┘


┌────────────── SIDEBAR ──────────────┐ ┌────────────────────────────────────┐
│ Dashboard                           │ │ PAGE HEADER                        │
│ Dealers                             │ │ Picking Execution                  │
│ Debt                                │ │ Warehouse picking operations       │
│ Inventory                           │ └────────────────────────────────────┘
│ Orders                              │
│ Picking ← ACTIVE                    │ ┌────────────────────────────────────┐
│ Delivery                            │ │ QUICK ACTIONS                      │
│ Settings                            │ │                                    │
│                                     │ │ [My Picking Queue]                 │
│                                     │ │ [Ready For Picking]                │
│                                     │ │ [Shortage Issues]                  │
│                                     │ │ [Partial Picks]                    │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ OPERATIONAL ALERTS                │
│                                     │ │                                    │
│                                     │ │ ⚠ 12 orders waiting pick          │
│                                     │ │ ⚠ 3 shortage reports              │
│                                     │ │ ⚠ 5 partial picks pending         │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ FILTERS & SEARCH                  │
│                                     │ │                                    │
│                                     │ │ Search order/dealer...            │
│                                     │ │ [Picking Status ▼]                │
│                                     │ │ [Picker ▼]                        │
│                                     │ │ [Warehouse ▼]                     │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ PICKING QUEUE                     │
│                                     │ │                                    │
│                                     │ │ ORD001 | ABC Store | READY PICK   │
│                                     │ │ 12 items | High Priority          │
│                                     │ │                                    │
│                                     │ │ [Assign To Me] [View]             │
│                                     │ │------------------------------------│
│                                     │ │ ORD002 | Minh Phat | PICKING      │
│                                     │ │ Picker: Nam                       │
│                                     │ │                                    │
│                                     │ │ [Continue Picking]                │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ PICKING DETAIL PANEL              │
│                                     │ │                                    │
│                                     │ │ Order: ORD001                     │
│                                     │ │ Dealer: ABC Store                 │
│                                     │ │                                    │
│                                     │ │ ITEMS TO PICK                     │
│                                     │ │                                    │
│                                     │ │ Glyphosate                        │
│                                     │ │ Qty Required: 20                  │
│                                     │ │ Suggested Batch: GLY-20260501     │
│                                     │ │ Expiry: 2026-08-01                │
│                                     │ │ Location: R12-S03                 │
│                                     │ │                                    │
│                                     │ │ Actual Qty: [ 20 ]                │
│                                     │ │ Batch Used: [ GLY-20260501 ▼ ]    │
│                                     │ │                                    │
│                                     │ │ [Report Shortage]                 │
│                                     │ │ [Damaged]                         │
│                                     │ │                                    │
│                                     │ │──────────────────────────────────│
│                                     │ │ Picking Progress                  │
│                                     │ │ 8 / 12 items completed            │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ RIGHT DRAWER / MODAL              │
│                                     │ │ (dynamic area)                    │
│                                     │ │                                    │
│                                     │ │ - Picking Detail                  │
│                                     │ │ - Exception Report                │
│                                     │ │ - Batch Override                  │
│                                     │ │ - Partial Pick Review             │
│                                     │ │ - Picking Timeline                │
│                                     │ └────────────────────────────────────┘
└─────────────────────────────────────┘ └────────────────────────────────────┘
```

---

# QUICK ACTIONS

## [My Picking Queue]

```text
Apply filter:
Picker = Current User
```

---

## [Ready For Picking]

```text
Apply filter:
Status = READY FOR PICKING
```

---

## [Shortage Issues]

```text
Apply filter:
Orders with shortage reports
```

---

## [Partial Picks]

```text
Apply filter:
Orders partially picked
```

---

# OPERATIONAL ALERTS

## ⚠ 12 orders waiting pick

```text
Click
→ Filter READY FOR PICKING orders
```

---

## ⚠ 3 shortage reports

```text
Click
→ Show shortage exception orders
```

---

## ⚠ 5 partial picks pending

```text
Click
→ Show partial pick review queue
```

---

# PICKING EXECUTION FLOW

```text
READY FOR PICKING
↓
Assign To Me
↓
Start Picking
↓
Confirm Batch + Quantity
↓
Handle Exceptions (if any)
↓
Complete Picking
↓
Handoff To Delivery Module
```

---

# PICKING DETAIL WORKFLOW

```text
System receives:
- reserved inventory
- FEFO allocation suggestion
- warehouse locations

from Inventory Module

--------------------------------

Picker executes:
- confirm actual batch
- confirm actual quantity
- report issues

--------------------------------

Inventory Module updates:
- stock movement ledger
- inventory snapshot

AFTER picking completion
```

---

# EXCEPTION REPORT MODAL

```text
┌────────────────────────────────────┐
│ REPORT PICKING ISSUE               │
├────────────────────────────────────┤
│ Issue Type                         │
│ [ Shortage ▼ ]                     │
│                                    │
│ Product                            │
│ Glyphosate                         │
│                                    │
│ Suggested Batch                    │
│ GLY-20260501                       │
│                                    │
│ Actual Quantity Found              │
│ [ 12 ]                             │
│                                    │
│ Notes                              │
│ [ __________________________ ]     │
│                                    │
│──────────────────────────────────│
│ Result                             │
│ Remaining Qty → Partial Pick       │
│ Manager Review Required            │
│                                    │
│──────────────────────────────────│
│           [Cancel] [Submit]        │
└────────────────────────────────────┘
```

---

# PICKING HISTORY PANEL

```text
┌────────────────────────────────────┐
│ PICKING HISTORY                    │
├────────────────────────────────────┤
│ Picker: Nguyen Van Nam             │
│ Started: 08:15                     │
│ Completed: 08:42                   │
│                                    │
│ Batch Used: GLY-20260501           │
│ Qty Picked: 20                     │
│                                    │
│ Exception: None                    │
│                                    │
│ Timeline                           │
│ Assigned → Picking → Completed     │
└────────────────────────────────────┘
```

---

# MODULE BOUNDARY (IMPORTANT)

```text
Picking Module DOES:
- warehouse execution
- batch confirmation
- picker workflow
- exception reporting

--------------------------------

Picking Module DOES NOT:
- calculate FEFO
- validate debt
- create orders
- manage inventory truth
- manage delivery workflow

--------------------------------

Inventory Module OWNS:
- stock truth
- FEFO engine
- stock movement ledger

--------------------------------

Delivery Module OWNS:
- shipping execution
- delivery tracking
- delivery confirmation
```