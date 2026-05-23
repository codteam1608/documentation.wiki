# DELIVERY MODULE — MVP  
# DESKTOP TEXT WIREFRAME

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOPBAR                                                                      │
│ Delivery Module                            Search...         User Menu      │
└──────────────────────────────────────────────────────────────────────────────┘


┌────────────── SIDEBAR ──────────────┐ ┌────────────────────────────────────┐
│ Dashboard                           │ │ PAGE HEADER                        │
│ Dealers                             │ │ Delivery Execution                 │
│ Debt                                │ │ Shipping & delivery operations     │
│ Inventory                           │ └────────────────────────────────────┘
│ Orders                              │
│ Picking                             │ ┌────────────────────────────────────┐
│ Delivery ← ACTIVE                   │ │ QUICK ACTIONS                      │
│ Settings                            │ │                                    │
│                                     │ │ [My Deliveries]                    │
│                                     │ │ [Ready For Delivery]               │
│                                     │ │ [Failed Deliveries]                │
│                                     │ │ [Partial Deliveries]               │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ OPERATIONAL ALERTS                │
│                                     │ │                                    │
│                                     │ │ ⚠ 15 deliveries waiting dispatch  │
│                                     │ │ ⚠ 3 failed deliveries             │
│                                     │ │ ⚠ 5 partial deliveries            │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ FILTERS & SEARCH                  │
│                                     │ │                                    │
│                                     │ │ Search order/dealer...            │
│                                     │ │ [Delivery Status ▼]               │
│                                     │ │ [Shipper ▼]                       │
│                                     │ │ [Area ▼]                          │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ DELIVERY QUEUE                    │
│                                     │ │                                    │
│                                     │ │ ORD001 | ABC Store                │
│                                     │ │ Area: Hai Phong                   │
│                                     │ │ Status: READY DELIVERY            │
│                                     │ │                                    │
│                                     │ │ [Assign To Me] [View]             │
│                                     │ │------------------------------------│
│                                     │ │ ORD002 | Minh Phat                │
│                                     │ │ Status: OUT FOR DELIVERY          │
│                                     │ │ Shipper: Tuan                     │
│                                     │ │                                    │
│                                     │ │ [Continue Delivery]               │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ DELIVERY DETAIL PANEL             │
│                                     │ │                                    │
│                                     │ │ Order: ORD001                     │
│                                     │ │ Dealer: ABC Store                 │
│                                     │ │ Address: Hai Phong                │
│                                     │ │                                    │
│                                     │ │ DELIVERY ITEMS                    │
│                                     │ │                                    │
│                                     │ │ Glyphosate x20                    │
│                                     │ │ NPK 20-20 x10                     │
│                                     │ │                                    │
│                                     │ │ Delivery Status:                  │
│                                     │ │ READY FOR DELIVERY                │
│                                     │ │                                    │
│                                     │ │ Delivery Notes                    │
│                                     │ │ [ __________________ ]            │
│                                     │ │                                    │
│                                     │ │ POD Photo:                        │
│                                     │ │ [ Upload Image ]                  │
│                                     │ │                                    │
│                                     │ │ [Start Delivery]                  │
│                                     │ │ [Confirm Delivered]               │
│                                     │ │ [Partial Delivery]                │
│                                     │ │ [Failed Delivery]                 │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ RIGHT DRAWER / MODAL              │
│                                     │ │ (dynamic area)                    │
│                                     │ │                                    │
│                                     │ │ - Delivery Detail                 │
│                                     │ │ - POD Upload                      │
│                                     │ │ - Failed Delivery Form            │
│                                     │ │ - Partial Delivery Review         │
│                                     │ │ - Delivery Timeline               │
│                                     │ └────────────────────────────────────┘
└─────────────────────────────────────┘ └────────────────────────────────────┘
```

---

# QUICK ACTIONS

## [My Deliveries]

```text
Apply filter:
Shipper = Current User
```

---

## [Ready For Delivery]

```text
Apply filter:
Status = READY FOR DELIVERY
```

---

## [Failed Deliveries]

```text
Apply filter:
Status = FAILED DELIVERY
```

---

## [Partial Deliveries]

```text
Apply filter:
Status = PARTIAL DELIVERED
```

---

# OPERATIONAL ALERTS

## ⚠ 15 deliveries waiting dispatch

```text
Click
→ Filter READY FOR DELIVERY orders
```

---

## ⚠ 3 failed deliveries

```text
Click
→ Filter failed delivery orders
```

---

## ⚠ 5 partial deliveries

```text
Click
→ Filter partial delivery orders
```

---

# DELIVERY EXECUTION FLOW

```text
PICKED
↓
READY FOR DELIVERY
↓
Assign Shipper
↓
OUT FOR DELIVERY
↓
Delivered / Partial / Failed
↓
Delivery Completion Event
```

---

# DELIVERY CONFIRMATION FLOW

```text
Confirm Delivered
↓
Upload POD Image
↓
Input Delivery Notes
↓
Confirm Actual Delivered Quantity
↓
Delivery Module emits:
- delivery completed event

--------------------------------

Debt Module:
create receivable entry

--------------------------------

Inventory Module:
finalize OUT movement

--------------------------------

Order Module:
update workflow status
```

---

# PARTIAL DELIVERY FLOW

```text
Delivered Qty < Planned Qty
↓
Create Partial Delivery Record
↓
Remaining Qty flagged
↓
Manager Review / Reschedule
```

---

# FAILED DELIVERY MODAL

```text
┌────────────────────────────────────┐
│ FAILED DELIVERY                    │
├────────────────────────────────────┤
│ Failure Reason                     │
│ [ Customer Rejected ▼ ]            │
│                                    │
│ Notes                              │
│ [ __________________________ ]     │
│                                    │
│ Remaining Goods                    │
│ [ Return To Warehouse ▼ ]          │
│                                    │
│ Reschedule Delivery?               │
│ [ Yes / No ]                       │
│                                    │
│──────────────────────────────────│
│ Result                             │
│ Delivery Status: FAILED            │
│ Manager Notification Sent          │
│                                    │
│──────────────────────────────────│
│           [Cancel] [Submit]        │
└────────────────────────────────────┘
```

---

# PROOF OF DELIVERY (POD)

```text
┌────────────────────────────────────┐
│ PROOF OF DELIVERY                  │
├────────────────────────────────────┤
│ Receiver Name                      │
│ [ Nguyen Van A ]                   │
│                                    │
│ Signature Image                    │
│ [ Upload ]                         │
│                                    │
│ Delivery Photo                     │
│ [ Upload ]                         │
│                                    │
│ Notes                              │
│ [ __________________________ ]     │
│                                    │
│──────────────────────────────────│
│        [Cancel] [Confirm]          │
└────────────────────────────────────┘
```

---

# DELIVERY HISTORY PANEL

```text
┌────────────────────────────────────┐
│ DELIVERY HISTORY                   │
├────────────────────────────────────┤
│ Shipper: Tran Van Tuan             │
│ Started: 09:15                     │
│ Delivered: 10:42                   │
│                                    │
│ Result: DELIVERED                  │
│                                    │
│ POD Image: Uploaded                │
│ Signature: Uploaded                │
│                                    │
│ Timeline                           │
│ Assigned → Out Delivery → Done     │
└────────────────────────────────────┘
```

---

# MODULE BOUNDARY (IMPORTANT)

```text
Delivery Module DOES:
- shipping execution
- delivery confirmation
- POD collection
- delivery exception handling
- shipper workflow

--------------------------------

Delivery Module DOES NOT:
- create orders
- manage inventory truth
- calculate FEFO
- validate debt
- manage warehouse picking

--------------------------------

Inventory Module OWNS:
- stock movement ledger
- inventory truth

--------------------------------

Debt Module OWNS:
- receivable creation
- debt calculation

--------------------------------

Order Module OWNS:
- workflow orchestration
- order lifecycle visibility
```