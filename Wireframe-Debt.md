# DEBT MODULE — MVP  
# DESKTOP TEXT WIREFRAME

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOPBAR                                                                      │
│ Debt Module                                  Search...          User Menu   │
└──────────────────────────────────────────────────────────────────────────────┘


┌────────────── SIDEBAR ──────────────┐ ┌────────────────────────────────────┐
│ Dashboard                           │ │ PAGE HEADER                        │
│ Dealers                             │ │ Debt Management                    │
│ Debt  ← ACTIVE                      │ │ Manage dealer debt & payments      │
│ Inventory                           │ └────────────────────────────────────┘
│ Orders                              │
│ Picking                             │
│ Delivery                            │ ┌────────────────────────────────────┐
│ Settings                            │ │ QUICK ACTIONS                      │
│                                     │ │                                    │
│                                     │ │ [+ Record Payment]                 │
│                                     │ │ [Overdue Dealers]                 │
│                                     │ │ [Exceeded Limit]                  │
│                                     │ │ [Export Statement]                │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ OPERATIONAL ALERTS                │
│                                     │ │                                    │
│                                     │ │ ⚠ 12 Dealers overdue payment      │
│                                     │ │ ⚠ 3 Dealers exceeded limit        │
│                                     │ │ ⚠ 5 Dealers blocked ordering      │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ FILTERS & SEARCH                  │
│                                     │ │                                    │
│                                     │ │ Search dealer...                  │
│                                     │ │ [All Status ▼]                    │
│                                     │ │ [All Aging ▼]                     │
│                                     │ │ [All Sales ▼]                     │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ DEBT SNAPSHOT TABLE               │
│                                     │ │                                    │
│                                     │ │ Dealer | Debt | Limit | Aging     │
│                                     │ │------------------------------------│
│                                     │ │ ABC    | 85M   | 100M  | 31-60    │
│                                     │ │ Minh   | 22M   | 50M   | 0-30     │
│                                     │ │ Green  | 140M  | 120M  | 61-90    │
│                                     │ │                                    │
│                                     │ │ [View] [Payment] [Statement]      │
│                                     │ └────────────────────────────────────┘
│                                     │
│                                     │ ┌────────────────────────────────────┐
│                                     │ │ RIGHT DRAWER / MODAL              │
│                                     │ │ (dynamic area)                    │
│                                     │ │                                    │
│                                     │ │ - Record Payment                  │
│                                     │ │ - Dealer Statement                │
│                                     │ │ - Debt Ledger                     │
│                                     │ │ - Overdue Details                 │
│                                     │ └────────────────────────────────────┘
└─────────────────────────────────────┘ └────────────────────────────────────┘
```

---

# QUICK ACTION BEHAVIOR

## [+ Record Payment]

```text
Click
→ Open Payment Modal
→ Select Dealer
→ Input Amount
→ Save
→ Debt recalculated
```

---

## [Overdue Dealers]

```text
Click
→ Auto filter:
Debt Status = Overdue
```

---

## [Exceeded Limit]

```text
Click
→ Auto filter:
Credit Status = Exceeded
```

---

## [Export Statement]

```text
Click
→ Generate dealer debt statement
```

---

# ALERT INTERACTION

## ⚠ 12 Dealers overdue payment

```text
Click
→ Show overdue dealer list
```

---

## ⚠ 3 Dealers exceeded limit

```text
Click
→ Show exceeded credit dealers
```

---

## ⚠ 5 Dealers blocked ordering

```text
Click
→ Show blocked dealers
```

---

# PAYMENT MODAL WIREFRAME

```text
┌────────────────────────────────────┐
│ RECORD PAYMENT                     │
├────────────────────────────────────┤
│ Dealer                             │
│ [ ABC Store ▼ ]                    │
│                                    │
│ Current Debt: 85M                  │
│ Credit Limit: 100M                 │
│ Available Credit: 15M              │
│                                    │
│──────────────────────────────────│
│ Payment Amount                     │
│ [ 20,000,000 ]                     │
│                                    │
│ Payment Method                     │
│ [ Bank Transfer ▼ ]                │
│                                    │
│ Reference Code                     │
│ [ VCB20260523001 ]                 │
│                                    │
│ Notes                              │
│ [ __________________ ]             │
│                                    │
│──────────────────────────────────│
│ After Payment                      │
│ New Debt: 65M                      │
│ Available Credit: 35M              │
│ Ordering Status: ENABLED           │
│                                    │
│──────────────────────────────────│
│            [Cancel] [Save]         │
└────────────────────────────────────┘
```