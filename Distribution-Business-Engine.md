# Distribution Business Engine

> Mục tiêu:
> Giải thích chi tiết cách Plugin xử lý Order sau khi Admin tạo Order trong WooCommerce.

---

# Tổng quan Flow

```text
Admin tạo Order
↓
Plugin xử lý:
    ✓ Pricing
    ✓ Debt Validation
    ✓ Inventory Validation
    ✓ FEFO Allocation
    ✓ Reserve Inventory
    ✓ Picking Workflow
    ✓ Delivery Workflow
↓
Order hoàn tất
```

---

# 1. Pricing Engine

## Mục tiêu

Áp đúng giá cho từng Dealer.

---

# Plugin xử lý gì?

Khi Admin thêm sản phẩm vào Order:

```text
Plugin tự xác định:
Dealer này được áp bảng giá nào
```

---

# Ví dụ

## Dealer

| Field | Value |
|---|---|
| Dealer | Nhà thuốc Chú Sĩ |
| Pricing Group | Giá nhà thuốc |

---

## Product Pricing

| Product | Giá lẻ | Giá nhà thuốc | Giá VIP |
|---|---|---|---|
| Factac | 120,000 | 100,000 | 90,000 |

---

# Plugin tự động

```text
Factac
↓
Apply:
100,000 VNĐ
```

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| dealer_profile.pricing_group_id | Dealer thuộc bảng giá nào |
| pricing_groups | Danh sách bảng giá |
| pricing_rules | Giá của từng sản phẩm |

---

# Validation Cases

| Case | Action |
|---|---|
| Có giá Dealer | Apply giá |
| Không có giá | Fallback Woo price |
| Pricing expired | Remove pricing |
| Sales override giá | Check permission |

---

# Kết quả

```text
Order line items có giá đúng theo Dealer
```

---

# 2. Debt Validation Engine

## Mục tiêu

Kiểm tra Dealer còn được phép mua công nợ hay không.

---

# Formula

```text
Current Debt
+
Order Total
<=
Credit Limit
```

---

# Ví dụ

| Field | Value |
|---|---|
| Current Debt | 4,800,000 |
| Credit Limit | 5,000,000 |
| New Order | 500,000 |

---

# Plugin xử lý

```text
4,800,000 + 500,000
=
5,300,000
```

---

# Result

```text
❌ Vượt hạn mức công nợ
```

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| dealer_debt.current_debt | Công nợ hiện tại |
| dealer_debt.credit_limit | Hạn mức |
| dealer_debt.payment_terms | Số ngày thanh toán |

---

# Validation Cases

| Case | Action |
|---|---|
| Trong hạn mức | Pass |
| Vượt hạn mức | Block / Warning |
| Quá hạn thanh toán | Block |
| Allow over limit | Warning only |

---

# Kết quả

```text
Chỉ Dealer hợp lệ mới được Approve Order
```

---

# 3. Inventory Validation Engine

## Mục tiêu

Kiểm tra còn đủ tồn kho để bán hay không.

---

# Formula

```text
Available Stock
=
Physical Stock
- Reserved Stock
```

---

# Ví dụ

| Type | Qty |
|---|---|
| Physical Stock | 100 |
| Reserved Stock | 70 |
| Available Stock | 30 |

---

# Order

```text
Factac x50
```

---

# Result

```text
❌ Insufficient Stock
```

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| inventory_batches.qty | Tồn kho batch |
| inventory_reservations | Tồn đã reserve |
| Woo Product Stock | Tồn WooCommerce |

---

# Validation Cases

| Case | Action |
|---|---|
| Đủ tồn | Pass |
| Thiếu tồn | Block |
| Partial allocation | Optional |
| Concurrent orders | Inventory lock |

---

# Kết quả

```text
Không bị oversell inventory
```

---

# 4. FEFO Allocation Engine

## FEFO

```text
First Expired First Out
```

---

# Mục tiêu

Xuất batch gần hết hạn trước.

---

# Plugin xử lý gì?

Plugin tự chọn batch phù hợp để xuất kho.

---

# Ví dụ Batch

| Batch | Expiry | Qty |
|---|---|---|
| LOT-001 | 06/2026 | 20 |
| LOT-002 | 12/2026 | 100 |

---

# Order

```text
Factac x50
```

---

# Plugin tự allocate

| Batch | Qty |
|---|---|
| LOT-001 | 20 |
| LOT-002 | 30 |

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| inventory_batches.expiry_date | Hạn dùng |
| inventory_batches.qty | Số lượng batch |

---

# Validation Cases

| Case | Action |
|---|---|
| Batch expired | Skip |
| Batch locked | Skip |
| Multiple batches | Split allocation |
| Không đủ usable stock | Block |

---

# Kết quả

```text
Xuất kho đúng logic FEFO
```

---

# 5. Reserve Inventory Engine

## Mục tiêu

Giữ tồn kho cho Order đã Approve.

---

# Flow

```text
Approve Order
↓
Reserve Inventory
↓
Waiting Picking
```

---

# Ý nghĩa

Tránh:

```text
2 Orders bán cùng 1 tồn kho
```

---

# Ví dụ

| Type | Qty |
|---|---|
| Physical Stock | 100 |
| Reserved Stock | 0 |
| Available Stock | 100 |

---

# Order A

```text
Reserve 70
```

---

# Result

| Type | Qty |
|---|---|
| Physical Stock | 100 |
| Reserved Stock | 70 |
| Available Stock | 30 |

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| inventory_reservations | Tồn đã giữ |
| order_allocations | Batch allocations |

---

# Validation Cases

| Case | Action |
|---|---|
| Reserve success | Continue |
| Reserve failed | Rollback |
| Cancel order | Release reserve |
| Edit qty | Recalculate reserve |

---

# Kết quả

```text
Inventory luôn synchronized
```

---

# 6. Picking Workflow Engine

## Mục tiêu

Kho lấy đúng hàng đúng batch.

---

# Plugin xử lý gì?

Sau khi reserve inventory:

```text
Plugin tự tạo Picking Task
```

---

# Picking Task Example

| Field | Value |
|---|---|
| Order | #1001 |
| Product | Factac |
| Qty | 50 |
| Batch | LOT-001 |
| Location | Kệ A-01 |

---

# Workflow

```text
Reserved
↓
Picking
↓
Picked
```

---

# Nhân viên kho

```text
Đi lấy hàng
↓
Confirm Picked
```

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| picking_tasks | Phiếu picking |
| picking_items | Chi tiết picking |

---

# Validation Cases

| Case | Action |
|---|---|
| Pick thiếu | Partial pick |
| Wrong batch | Reject |
| Wrong qty | Reject |
| Pick complete | Continue |

---

# Kết quả

```text
Kho lấy đúng hàng đúng batch
```

---

# 7. Delivery Workflow Engine

## Mục tiêu

Hoàn tất giao hàng và finalize Order.

---

# Workflow

```text
Picked
↓
Packed
↓
Shipping
↓
Delivered
```

---

# Khi Delivered

Plugin tự động:

```text
✓ Deduct Inventory
✓ Update Debt
✓ Create Inventory Ledger
✓ Create Debt Ledger
✓ Complete Order
```

---

# Dữ liệu liên quan

| Data | Ý nghĩa |
|---|---|
| delivery_logs | Log giao hàng |
| inventory_movements | Ledger tồn kho |
| debt_ledger | Ledger công nợ |

---

# Validation Cases

| Case | Action |
|---|---|
| Delivery failed | Retry |
| Partial delivery | Partial update |
| Customer reject | Return flow |
| Delivered | Finalize |

---

# Kết quả

```text
Inventory + Debt luôn synchronized
```

---

# Tổng kết Business Engines

| Engine | Vai trò |
|---|---|
| Pricing Engine | Áp giá Dealer |
| Debt Validation Engine | Kiểm tra công nợ |
| Inventory Validation Engine | Kiểm tra tồn kho |
| FEFO Allocation Engine | Chọn batch xuất kho |
| Reserve Inventory Engine | Giữ tồn kho |
| Picking Workflow Engine | Kho lấy hàng |
| Delivery Workflow Engine | Giao hàng |

---

# Đây chính là

```text
Distribution Business Engine
```

---

# KHÔNG PHẢI

```text
WooCommerce CRUD Plugin
```

---

# WooCommerce xử lý

```text
✓ Orders
✓ Products
✓ Customers
✓ Totals
✓ Checkout
✓ Taxes
```

---

# Distribution Plugin xử lý

```text
✓ Pricing Logic
✓ Debt Logic
✓ Inventory Logic
✓ Batch Logic
✓ FEFO Allocation
✓ Reserve Inventory
✓ Picking Operations
✓ Delivery Operations
✓ Business Validation
✓ Operational Workflows
```