# ORDER MODULE — MVP  
# DESKTOP TEXT WIREFRAME

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOPBAR                                                                      │
│ Order Module                               Search...           User Menu    │
└──────────────────────────────────────────────────────────────────────────────┘


┌────────────── SIDEBAR ──────────────┐ ┌────────────────────────────────────┐
│ Dashboard                           │ │ PAGE HEADER                        │
│ Dealers                             │ │ Order Management                   │
│ Debt                                │ │ Create & validate dealer orders    │
│ Inventory                           │ └────────────────────────────────────┘
│ Orders ← ACTIVE                     │
│ Picking                             │ ┌────────────────────────────────────┐
│ Delivery                            │ │ QUICK ACTIONS                      │
│ Settings                            │ │                                    │
│                                     │ │ [+ Create Order]                   │
│                                     │ │ [Pending Approval]                 │
│                                     │ │ [Ready For Picking]                │
│                                     │ │ [Clone Previous Order]             │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ OPERATIONAL ALERTS                │
│                                     │ │                                    │
│                                     │ │ ⚠ 8 orders pending approval       │
│                                     │ │ ⚠ 5 orders exceed credit limit    │
│                                     │ │ ⚠ 3 orders low stock risk         │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ FILTERS & SEARCH                  │
│                                     │ │                                    │
│                                     │ │ Search order/dealer...            │
│                                     │ │ [Order Status ▼]                  │
│                                     │ │ [Sales Staff ▼]                   │
│                                     │ │ [Date Range ▼]                    │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ ORDER TABLE                       │
│                                     │ │                                    │
│                                     │ │ Order | Dealer | Total | Status   │
│                                     │ │------------------------------------│
│                                     │ │ ORD001 | ABC | 24M | Pending      │
│                                     │ │ ORD002 | Minh| 12M | Approved     │
│                                     │ │ ORD003 | Farm| 35M | Ready Pick   │
│                                     │ │                                    │
│                                     │ │ [View] [Approve] [Clone]          │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ ORDER DETAIL PANEL                │
│                                     │ │                                    │
│                                     │ │ Order: ORD003                     │
│                                     │ │ Dealer: Green Farm                │
│                                     │ │                                    │
│                                     │ │ Debt Status: OK                   │
│                                     │ │ Credit Available: 65M             │
│                                     │ │                                    │
│                                     │ │ Inventory Status: RESERVED        │
│                                     │ │ FEFO Allocation: READY            │
│                                     │ │                                    │
│                                     │ │ Workflow Status:                  │
│                                     │ │ READY FOR PICKING                 │
│                                     │ │                                    │
│                                     │ │ Timeline:                         │
│                                     │ │ Draft → Approved → Reserved       │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ RIGHT DRAWER / MODAL              │
│                                     │ │ (dynamic area)                    │
│                                     │ │                                    │
│                                     │ │ - Create Order                    │
│                                     │ │ - Order Detail                    │
│                                     │ │ - Approval Modal                  │
│                                     │ │ - Validation Result               │
│                                     │ │ - Allocation Preview              │
│                                     │ └────────────────────────────────────┘
└─────────────────────────────────────┘ └────────────────────────────────────┘
```

---

# QUICK ACTIONS

## [+ Create Order]

**Open**

```text
Create Order Drawer
```

---

**Workflow**

```text
Select Dealer
↓
Add Products
↓
Inventory Validation
↓
Debt Validation
↓
Pricing Calculation
↓
Reserve Inventory
↓
Save Draft / Submit Approval
```

---

## [Pending Approval]

```text
Apply filter:
Status = Pending Approval
```

---

## [Ready For Picking]

```text
Apply filter:
Status = READY FOR PICKING
```

---

## [Clone Previous Order]

**Open**

```text
Quick Order Clone Modal
```

---

**Workflow**

```text
Select previous order
↓
Copy products + quantities
↓
Revalidate inventory
↓
Recalculate pricing
↓
Create new order
```

---

# OPERATIONAL ALERTS

## ⚠ 8 orders pending approval

```text
Click
→ Filter pending approval orders
```

---

## ⚠ 5 orders exceed credit limit

```text
Click
→ Filter debt warning orders
```

---

## ⚠ 3 orders low stock risk

```text
Click
→ Filter insufficient stock orders
```

---

# CREATE ORDER DRAWER

```text
┌────────────────────────────────────┐
│ CREATE ORDER                       │
├────────────────────────────────────┤
│ Dealer                             │
│ [ ABC Store ▼ ]                    │
│                                    │
│ Debt Status: OK                    │
│ Available Credit: 65M              │
│                                    │
│──────────────────────────────────│
│ Products                           │
│                                    │
│ Glyphosate                         │
│ Qty: [ 20 ]                        │
│ Available: 120                     │
│                                    │
│ NPK 20-20                          │
│ Qty: [ 10 ]                        │
│ Available: 300                     │
│                                    │
│ [+ Add Product]                    │
│                                    │
│──────────────────────────────────│
│ VALIDATION RESULT                  │
│                                    │
│ ✓ Debt Validation Passed           │
│ ✓ Inventory Available              │
│ ✓ FEFO Allocation Ready            │
│                                    │
│──────────────────────────────────│
│ ORDER SUMMARY                      │
│                                    │
│ Total Items: 30                    │
│ Order Total: 24,000,000            │
│                                    │
│──────────────────────────────────│
│ [Save Draft] [Submit Approval]     │
└────────────────────────────────────┘
```

---

# ORDER DOMAIN FLOW

```text
Create Order
↓
Debt Validation (Debt Module)
↓
Inventory Validation (Inventory Module)
↓
Pricing Calculation
↓
Reserve Inventory
↓
Status = READY FOR PICKING

--------------------------------

Pending Approval
↓
Approve / Reject
↓
Revalidate Inventory
↓
Reserve Inventory
↓
READY FOR PICKING

--------------------------------

READY FOR PICKING
↓
Handoff To Picking Module

--------------------------------

Picking Module owns:
- Picking
- Picked
- Packing

--------------------------------

Delivery Module owns:
- Delivering
- Delivered
- Failed Delivery
```