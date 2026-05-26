# DEALER MODULE — SYSTEM MEMORY BOARD

> Dựa trên wireframe Dealer Master + tích hợp Công nợ / Đơn hàng  
> Tư duy: Operational ERP + AI-native architecture + Event-driven system

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Đại lý |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Quản lý đại lý, theo dõi công nợ, kiểm soát quyền đặt hàng |
| Người dùng chính | Kinh doanh / Kế toán / Quản trị |
| Mục tiêu UX | Thao tác nhanh, ít click, workflow-first |
| Triết lý | Operational-first ERP |
| Không phải | CRM marketing / Analytics dashboard |

---

# 2. PHẠM VI TRÁCH NHIỆM (BOUNDARY)

## Module Dealer chịu trách nhiệm

- Dữ liệu chủ đại lý
- Trạng thái đặt hàng
- Hạn mức tín dụng
- Quan hệ với NV kinh doanh
- Trạng thái hoạt động
- Điều phối tín dụng mức cao

---

## Module Dealer KHÔNG sở hữu

| Dữ liệu | Module sở hữu |
|---|---|
| Công nợ thực tế | Debt |
| Hoá đơn | Debt |
| Thanh toán | Debt |
| Đơn hàng | Orders |
| Giá sản phẩm | Pricing |
| Tồn kho | Inventory |
| Giao vận | Delivery |

---

# 3. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Đại lý | Khách hàng pháp nhân |
| Liên hệ đại lý | Người đại diện |
| Công nợ | Số dư chưa thanh toán |
| Hạn mức tín dụng | Số nợ tối đa |
| Hạn mức khả dụng | Hạn mức − Công nợ |
| Nhóm giá | Pricing tier |
| Điều khoản thanh toán | 30 ngày / 45 ngày... |
| Trạng thái đặt hàng | Cho phép / tạm ngưng / khoá |
| NV kinh doanh | Owner nội bộ |
| Khu vực | Phục vụ routing & delivery |

---

# 4. TRIẾT LÝ THIẾT KẾ

## Philosophy

```text
ERP vận hành
KHÔNG phải dashboard analytics
```

---

## UX Philosophy

| Nguyên tắc | Ý nghĩa |
|---|---|
| Workflow-first | Ưu tiên thao tác nghiệp vụ |
| Minimal clicks | Ít bước |
| High density | Mật độ thông tin cao |
| Drawer-first | Hạn chế điều hướng |
| Operational alerts | Cảnh báo là shortcut |
| Single-source-of-truth | Không duplicate dữ liệu |

---

# 5. MÁY TRẠNG THÁI ĐẠI LÝ

## 5.1 Trạng thái đại lý

| Trạng thái | Ý nghĩa |
|---|---|
| TIỀM_NĂNG | Mới tạo |
| HOẠT_ĐỘNG | Hoạt động bình thường |
| CẢNH_BÁO | Có vấn đề tín dụng |
| KHOÁ | Bị khoá cứng |
| NGƯNG_HOẠT_ĐỘNG | Không còn sử dụng |

---

## 5.2 Trạng thái đặt hàng

| Trạng thái | Ý nghĩa |
|---|---|
| ĐƯỢC_PHÉP | Có thể tạo đơn |
| TẠM_NGƯNG | Tạm thời không thể tạo đơn |
| BỊ_KHOÁ | Khoá cứng |

---

## 5.3 State Transition Rules

| Từ | Sang | Tác nhân | Điều kiện |
|---|---|---|---|
| TIỀM_NĂNG | HOẠT_ĐỘNG | Admin/System | Được duyệt |
| HOẠT_ĐỘNG | CẢNH_BÁO | System | overdue > 0 |
| CẢNH_BÁO | KHOÁ | System/Admin | overdue > 90 hoặc manual block |
| KHOÁ | HOẠT_ĐỘNG | Admin | debt resolved + approved |
| Bất kỳ | NGƯNG_HOẠT_ĐỘNG | Admin | deactivate |

---

# 6. QUY TẮC NGHIỆP VỤ

## 6.1 Quy tắc tín dụng

| ID | Luật | Hành động |
|---|---|---|
| DLR-001 | Công nợ = hoá đơn − thanh toán | Đồng bộ từ Debt |
| DLR-002 | Khả dụng = hạn mức − công nợ | Tính realtime |
| DLR-003 | Khả dụng ≤ 0 | Tạm ngưng hoặc khoá |
| DLR-004 | Hạn mức mặc định từ config | Khi tạo đại lý |

---

## 6.2 Quy tắc đặt hàng

| ID | Điều kiện | Kết quả |
|---|---|---|
| DLR-005 | khả dụng > 0 & overdue = 0 | ĐƯỢC_PHÉP |
| DLR-006 | overdue > 30 | Cảnh báo |
| DLR-007 | khả dụng ≤ 0 | TẠM_NGƯNG |
| DLR-008 | overdue > 90 | BỊ_KHOÁ |
| DLR-009 | admin manual block | override mọi luật |

---

## 6.3 Quy tắc validation

| ID | Validation | Error |
|---|---|---|
| DLR-010 | ordering_status phải hợp lệ | "Đại lý bị khoá" |
| DLR-011 | order_total ≤ available_credit | "Vượt hạn mức" |
| DLR-012 | phải có địa chỉ hợp lệ | "Thiếu địa chỉ" |

---

## 6.4 Quy tắc UX

| ID | Rule |
|---|---|
| DLR-013 | Action ≤ 3 clicks |
| DLR-014 | Alert click → apply filter |
| DLR-015 | Drawer thay cho page navigation |

---

# 7. EVENT REGISTRY

| Event | Publisher | Subscribers |
|---|---|---|
| dealer.created | Dealer | Debt |
| dealer.updated | Dealer | Orders, Delivery |
| dealer.blocked | Dealer | Orders |
| dealer.unblocked | Dealer | Orders |
| debt.updated | Debt | Dealer |
| payment.recorded | Debt | Dealer |
| order.created | Orders | Dealer |
| pricing.changed | Pricing | Orders |

---

# 8. EVENT CHAINS

## 8.1 Payment Recorded

```text
Payment Recorded
→ Debt Updated
→ Dealer listens event
→ Recalculate available credit
→ Recalculate ordering state
→ Refresh alerts
→ Refresh dealer list
```

---

## 8.2 Create Order

```text
Create Order Request
→ Validate ordering status
→ Validate available credit
→ Allow / Reject
→ Emit order.created
```

---

## 8.3 Dealer Blocked

```text
Admin blocks dealer
→ Update ordering status
→ Write audit log
→ Notify Orders
→ Orders reject future requests
→ Refresh alert counters
```

---

# 9. FLOW MEMORY

## FLOW-DLR-001 — Tạo đại lý

| Thành phần | Nội dung |
|---|---|
| Trigger | Click [+ Đại lý mới] |
| UI | Drawer |
| Validation | Phone unique |
| Actions | Create dealer + setup credit |
| Result | Dealer available immediately |

---

## FLOW-DLR-002 — Sửa đại lý

| Thành phần | Nội dung |
|---|---|
| Trigger | Click Edit |
| Constraints | Credit limit chỉ admin |
| Risks | Affect pending orders |
| Important | Audit log required |

---

## FLOW-DLR-003 — Xem chi tiết

| Thành phần | Nội dung |
|---|---|
| UI | Right Drawer |
| Data | Dealer + debt + orders |
| Goal | No page navigation |

---

## FLOW-DLR-004 — Khoá đại lý

| Thành phần | Nội dung |
|---|---|
| Input | Reason required |
| Actions | Block ordering |
| Dependencies | Orders |
| Open Question | Pending orders xử lý thế nào |

---

# 10. ACTION MATRIX

| Action | Sales | Accounting | Admin |
|---|---|---|---|
| View dealer | ✓ | ✓ | ✓ |
| View debt | Limited | ✓ | ✓ |
| Create dealer | ✗ | ✗ | ✓ |
| Edit dealer | Limited | ✗ | ✓ |
| Edit credit limit | ✗ | ✗ | ✓ |
| Record payment | ✗ | ✓ | ✓ |
| Block dealer | ✗ | ✗ | ✓ |
| Override block | ✗ | ✗ | ✓ |

---

# 11. EDGE CASE MEMORY

| Edge Case | Risk |
|---|---|
| Payment rollback | lệch công nợ |
| Multiple concurrent orders | vượt hạn mức |
| Dealer merged | orphan records |
| Woo order pending too long | reserved credit leak |
| Manual debt adjustment | inconsistent state |
| Partial payment | allocation ambiguity |

---

# 12. FAILURE STRATEGY

| Failure | Recovery |
|---|---|
| Debt module timeout | retry + queue |
| Woo unavailable | pending sync |
| Event processing failed | retry queue |
| Credit recalculation failed | mark stale state |
| Alert counter mismatch | background reconciliation |

---

# 13. UI LOGIC MEMORY

## 13.1 Computed Columns

| Column | Logic |
|---|---|
| Available Credit | limit - debt |
| Status | computed |
| Overdue Days | calculated |
| Pricing Badge | pricing_group |

---

## 13.2 Operational Alerts

| Alert | Action |
|---|---|
| Overdue Dealers | apply filter |
| Exceeded Credit | apply filter |
| Blocked Dealers | apply filter |

---

# 14. DATA OWNERSHIP

| Data | Owner |
|---|---|
| Dealer master | Dealer |
| Debt | Debt |
| Payments | Debt |
| Orders | Orders |
| Pricing rules | Pricing |
| Inventory | Inventory |

---

# 15. DATABASE MEMORY

## Core Tables

| Table | Purpose |
|---|---|
| dealers | dealer master |
| dealer_credit | credit state |
| dealer_ordering | ordering permissions |
| dealer_pricing | pricing mapping |
| dealer_status_log | audit trail |
| dealer_credit_log | credit changes |

---

## Important Fields

| Field | Type | Notes |
|---|---|---|
| dealer_id | UUID | primary key |
| dealer_code | string | human-readable |
| current_debt | decimal | sync from Debt |
| ordering_status | enum | computed/manual |
| pricing_group | enum | pricing engine |

---

# 16. AUDIT & RECOVERY

| Action | Audit Required |
|---|---|
| Create dealer | Yes |
| Edit dealer | Yes |
| Credit change | Critical |
| Block/unblock | Critical |
| Manual override | Critical |

---

## Recovery Rules

| Situation | Recovery |
|---|---|
| Wrong payment | reverse payment |
| Wrong limit | restore old value |
| Wrong block | unblock with note |
| Duplicate dealer | merge records |

---

# 17. OPEN QUESTIONS

| ID | Question | Priority |
|---|---|---|
| Q-017 | Dealer code manual hay auto? | 🔴 |
| Q-018 | Block dealer → pending orders xử lý sao? | 🔴 |
| Q-019 | Auto unblock after payment? | 🔴 |
| Q-020 | Increase limit → auto restore? | 🟡 |
| Q-021 | Pricing change → repricing pending orders? | 🟡 |
| Q-022 | Multiple contacts? | 🟢 |
| Q-023 | Auto inactive after inactivity? | 🟢 |
| Q-024 | Soft delete hay hard delete? | 🟡 |

---

# 18. RISK MEMORY

| Risk | Severity | Mitigation |
|---|---|---|
| Debt inconsistency | 🔴 | single source of truth |
| Woo bypass | 🔴 | validate at Orders entry |
| Race conditions | 🟡 | optimistic locking |
| Manual abuse | 🟡 | audit logs |
| Address changes | 🟡 | block during pending delivery |

---

# 19. PROCESS CRITICALITY

| Process | Level |
|---|---|
| Create Order | CRITICAL |
| Record Payment | CRITICAL |
| Debt Recalculation | CRITICAL |
| Dealer Edit | NORMAL |
| Bulk Import | LOW |

---

# 20. MVP PRIORITY

## P0

- Dealer list
- Create/Edit dealer
- Dealer drawer
- Credit sync
- Ordering status
- Debt integration

---

## P1

- Manual block/unblock
- Advanced filters
- Sales owner
- Search improvements

---

## P2

- Bulk import
- Dealer activity log
- Email notifications
- Dealer portal
- Dealer hierarchy

---

# 21. KIẾN TRÚC TƯ DUY CUỐI CÙNG

```text
Dealer Module
KHÔNG phải CRUD screen

Dealer Module LÀ:
- operational control center
- credit gateway
- order permission engine
- debt-aware business entity
- integration bridge giữa Orders / Debt / Delivery
```

---

# 22. MỨC ĐỘ TRƯỞNG THÀNH KIẾN TRÚC

| Level | Status |
|---|---|
| UI Mockup | ✓ |
| Product Spec | ✓ |
| Operational Spec | ✓ |
| State Machine | ✓ |
| Event-driven Thinking | ✓ |
| Audit Thinking | ✓ |
| Enterprise ERP Thinking | ✓ |
| Distributed System Thinking | partial |