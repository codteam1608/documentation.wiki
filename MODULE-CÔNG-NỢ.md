
# MODULE CÔNG NỢ — UX/UI DESIGN

> Mục tiêu UX/UI:
>
> ```text
> Admin vào là hiểu ngay:
>
> ✓ Ai đang nợ
> ✓ Nợ bao nhiêu
> ✓ Ai sắp quá hạn
> ✓ Ai nguy hiểm
> ✓ Ai bị khóa
> ✓ Hôm nay cần thu tiền ai
> ✓ Có đơn nào bị block vì công nợ
> ```
>
> chứ KHÔNG phải:
>
> ```text
> một đống bảng số liệu khó hiểu
> ```

---

# 1. TRIẾT LÝ UX/UI ĐÚNG

Module Công Nợ KHÔNG phải:

```text
Accounting software
```

---

# MÀ là:

```text
Operational Credit Control Center
```

---

# Nghĩa là:

Admin mở module lên phải thấy ngay:

```text
✓ rủi ro
✓ dòng tiền
✓ dealer nguy hiểm
✓ việc cần xử lý
```

---

# 2. MENU MODULE

```text
Distribution System
└── Debt Management
    ├── Dashboard
    ├── Dealer Debts
    ├── Payments
    ├── Overdue
    ├── Approvals
    ├── Aging Report
    ├── Transactions
    ├── Credit Settings
    └── Audit Logs
```

---

# 3. ADMIN VÀO MODULE THÌ THẤY GÌ?

# MÀN HÌNH ĐẦU TIÊN

```text
Debt Dashboard
```

---

# 4. DEBT DASHBOARD (QUAN TRỌNG NHẤT)

# UI OVERVIEW

```text
┌─────────────────────────────────────┐
│ Debt Dashboard                      │
├─────────────────────────────────────┤
│ Total Receivable     2.5 tỷ         │
│ Overdue Debt         450 triệu      │
│ Dealers Over Limit   12             │
│ Locked Dealers       3              │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Debt Aging                          │
├─────────────────────────────────────┤
│ Current            1.8 tỷ           │
│ 1-30 days          300 triệu        │
│ 31-60 days         200 triệu        │
│ 61-90 days         100 triệu        │
│ 90+ days           100 triệu        │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ High Risk Dealers                   │
├─────────────────────────────────────┤
│ Chú Sĩ         95% limit            │
│ Minh Châu      overdue 45 days      │
│ Đức Tâm        locked               │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Pending Debt Approvals              │
├─────────────────────────────────────┤
│ Order #1001 vượt hạn mức            │
│ Order #1005 overdue risk            │
└─────────────────────────────────────┘
```

---

# Dashboard phải trả lời được ngay:

| Câu hỏi | UI phải trả lời |
|---|---|
| Công ty đang bị chiếm dụng bao nhiêu tiền? | Total receivable |
| Bao nhiêu tiền quá hạn? | Overdue debt |
| Dealer nào nguy hiểm? | High risk dealers |
| Hôm nay cần xử lý gì? | Pending approvals |
| Dòng tiền có ổn không? | Aging dashboard |

---

# 5. DEALER DEBT LIST

# Đây là màn hình dùng nhiều nhất.

---

# UI

```text
┌─────────────────────────────────────────────────────────────┐
│ Dealer Debts                                                │
├─────────────────────────────────────────────────────────────┤
│ Search [_____________]   Status [All ▼]                    │
├─────────────────────────────────────────────────────────────┤
│ Dealer     Debt      Limit     Available     Status         │
├─────────────────────────────────────────────────────────────┤
│ Chú Sĩ      45tr      50tr       5tr         Warning        │
│ Minh Châu   80tr      80tr       0           Locked         │
│ Đức Tâm     20tr      100tr      80tr        Normal         │
└─────────────────────────────────────────────────────────────┘
```

---

# CLICK DEALER → OPEN DETAIL PANEL

---

# 6. DEALER DEBT DETAIL

```text
Dealer: Nhà thuốc Chú Sĩ

------------------------------------------------

Current Debt:
45,000,000

Credit Limit:
50,000,000

Available Credit:
5,000,000

Payment Terms:
30 days

Overdue:
12 days

Debt Status:
WARNING

------------------------------------------------

Recent Transactions

+5,000,000   Order #1001
-2,000,000   Payment
+3,000,000   Order #1005

------------------------------------------------

Aging Breakdown

0-30 days     30 triệu
31-60 days    15 triệu

------------------------------------------------

Actions

[ Add Payment ]
[ Increase Limit ]
[ Lock Dealer ]
[ Debt Adjustment ]
[ View Ledger ]
```

---

# Đây là nơi admin xử lý chính.

---

# 7. PAYMENT SCREEN

# UI

```text
┌─────────────────────────────────────┐
│ Add Dealer Payment                  │
├─────────────────────────────────────┤
│ Dealer          [ Chú Sĩ ▼ ]        │
│ Payment Amount  [ 5,000,000 ]       │
│ Payment Method  [ Bank ▼ ]          │
│ Reference No    [ UNC123 ]          │
│ Payment Date    [ 20/05/2026 ]      │
│ Notes            [______________]   │
└─────────────────────────────────────┘

[ Save Payment ]
```

---

# SYSTEM TỰ ĐỘNG

```text
✓ create payment transaction
✓ update debt ledger
✓ reduce current debt
✓ update available credit
✓ allocate invoices
```

---

# 8. OVERDUE SCREEN

# Màn hình cực kỳ quan trọng

---

# UI

```text
┌──────────────────────────────────────────────────────┐
│ Overdue Dealers                                      │
├──────────────────────────────────────────────────────┤
│ Dealer      Overdue    Days     Action               │
├──────────────────────────────────────────────────────┤
│ Chú Sĩ       5tr        12      Warning              │
│ Minh Châu    15tr       45      Lock Suggested       │
│ Đức Tâm      30tr       90      Critical             │
└──────────────────────────────────────────────────────┘
```

---

# Đây là:

```text
risk control screen
```

---

# 9. DEBT APPROVAL SCREEN

# Khi order vượt hạn mức

---

# UI

```text
┌─────────────────────────────────────────────┐
│ Pending Debt Approvals                      │
├─────────────────────────────────────────────┤
│ Order #1001                                 │
│ Dealer: Chú Sĩ                              │
│ Current Debt: 48 triệu                      │
│ Order Amount: 5 triệu                       │
│ Credit Limit: 50 triệu                      │
│ Result: OVER LIMIT                          │
└─────────────────────────────────────────────┘

[ Approve ]
[ Reject ]
[ Increase Limit ]
```

---

# Đây là:

```text
credit approval workflow
```

---

# 10. AGING REPORT SCREEN

# Dành cho Finance/Admin

---

# UI

```text
┌──────────────────────────────────────────────┐
│ Aging Debt Report                            │
├──────────────────────────────────────────────┤
│ Dealer     Current   30+   60+   90+         │
├──────────────────────────────────────────────┤
│ Chú Sĩ      10tr     5tr    0      0         │
│ Minh Châu   20tr     10tr   5tr    2tr       │
└──────────────────────────────────────────────┘
```

---

# Mục tiêu:

```text
nhìn phát biết công ty đang bị nợ xấu bao nhiêu
```

---

# 11. QUICK ACTIONS (RẤT QUAN TRỌNG)

# Trong list Dealer Debt

Mỗi row nên có:

```text
[ + Payment ]
[ View Ledger ]
[ Create Order ]
[ Lock ]
```

---

# Vì admin thao tác cực nhiều.

---

# 12. MÀU SẮC UI RẤT QUAN TRỌNG

| Status | Color |
|---|---|
| Normal | Green |
| Warning | Orange |
| Overdue | Red |
| Locked | Dark Red |

---

# Vì module này là:

```text
risk management UI
```

---

# 13. UX FLOW CHUẨN

# CASE 1 — Admin kiểm tra công nợ

```text
Open Dashboard
↓
See high risk dealers
↓
Open dealer detail
↓
Review ledger
↓
Call dealer
```

---

# CASE 2 — Dealer thanh toán

```text
Open dealer debt
↓
Add payment
↓
Allocate invoices
↓
Debt updated
```

---

# CASE 3 — Order bị block

```text
Create order
↓
Debt validation failed
↓
Approval required
↓
Manager approves
↓
Continue workflow
```

---

# 14. MODULE NÀY THỰC CHẤT LÀ GÌ?

Nó KHÔNG phải:

```text
payment tracking
```

---

# MÀ là:

```text
Credit Risk Management System
```

---

# Và UX/UI phải ưu tiên:

```text
✓ visibility
✓ risk alerts
✓ fast actions
✓ operational clarity
```

---

# KHÔNG phải:

```text
kế toán phức tạp kiểu ERP cổ điển
```

---

# 15. KẾT LUẬN

Admin vào module Công Nợ cần thấy ngay:

```text
✓ ai đang nợ
✓ ai nguy hiểm
✓ ai sắp quá hạn
✓ ai cần gọi thu tiền
✓ order nào bị block
✓ công ty đang bị chiếm dụng bao nhiêu vốn
```

---

# Và phải thao tác cực nhanh:

```text
✓ thu tiền
✓ approve
✓ khóa dealer
✓ tăng limit
✓ xem ledger
```

---

# Đây là:

```text
Operational Finance Dashboard
```

chứ không chỉ là:

```text
WooCommerce payment screen
```


Bulk Actions

Admin cần:

Chọn 10 dealer → Gửi SMS nhắc nợ hàng loạt

Chọn 5 dealer → Tăng limit hàng loạt (đợt sale)

Chọn 3 dealer → Khóa hàng loạt

Thêm checkbox ở đầu mỗi row + thanh công cụ:

[ ] Chú Sĩ   45tr   Warning
[ ] Minh Châu 80tr   Locked
[ ] Đức Tâm   20tr   Normal

[Bulk Actions ▼]  [Send SMS] [Export] [Adjust Limit] [Lock Dealers]