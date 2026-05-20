# Database Design — Distribution System

> Kiến trúc:
> WooCommerce Core + Distribution Business Engine

---

# KIẾN TRÚC TỔNG QUAN

```text
WordPress
└── Users

WooCommerce
├── Orders
├── Products
├── Customers
└── Order Items

Distribution Plugin
├── Dealers
├── Debt
├── Inventory
├── Batch
├── Reserve
├── Picking
├── Delivery
└── Pricing
```

---

# 1. WOOCORE TABLES (REUSE)

> KHÔNG tạo lại.

---

# wp_users

## Vai trò

```text
Lưu tài khoản Dealer / Admin / Sales
```

---

# wp_usermeta

## Vai trò

```text
Role
Capabilities
Woo customer metadata
```

---

# wp_posts

## Vai trò

```text
Woo Orders
Woo Products
```

---

# wp_postmeta

## Vai trò

```text
Order metadata
Product metadata
```

---

# woocommerce_order_items

## Vai trò

```text
Danh sách products trong order
```

---

# woocommerce_order_itemmeta

## Vai trò

```text
Qty
Price
Line totals
```

---

# 2. CUSTOM TABLES — DEALER

---

# dealer_profiles

## Vai trò

```text
Thông tin business của Dealer
```

---

# Columns

| Column | Type | Description |
|---|---|---|
| id | bigint | PK |
| user_id | bigint | wp_users.id |
| dealer_code | varchar | Mã đại lý |
| dealer_name | varchar | Tên đại lý |
| contact_name | varchar | Người đặt hàng |
| phone | varchar | SĐT |
| province | varchar | Tỉnh |
| address | text | Địa chỉ |
| pricing_group_id | bigint | Bảng giá |
| sales_user_id | bigint | Sales phụ trách |
| warehouse_id | bigint | Kho mặc định |
| credit_enabled | tinyint | Cho công nợ |
| status | varchar | active/suspended |
| created_at | datetime | Created time |

---

# dealer_debt

## Vai trò

```text
Thông tin công nợ hiện tại
```

---

# Columns

| Column | Type | Description |
|---|---|---|
| id | bigint | PK |
| dealer_id | bigint | dealer_profiles.id |
| current_debt | decimal | Công nợ hiện tại |
| credit_limit | decimal | Hạn mức |
| payment_terms_days | int | Số ngày công nợ |
| allow_over_limit | tinyint | Cho vượt hạn mức |
| updated_at | datetime | Updated |

---

# debt_ledger

## Vai trò

```text
Lịch sử tăng giảm công nợ
```

---

# Columns

| Column | Type | Description |
|---|---|---|
| id | bigint | PK |
| dealer_id | bigint | Dealer |
| order_id | bigint | Woo Order |
| type | varchar | debit/credit |
| amount | decimal | Số tiền |
| balance_after | decimal | Công nợ sau update |
| note | text | Ghi chú |
| created_by | bigint | User |
| created_at | datetime | Time |

---

# 3. PRICING TABLES

---

# pricing_groups

## Vai trò

```text
Danh sách bảng giá
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| name | varchar |
| status | varchar |
| created_at | datetime |

---

# pricing_rules

## Vai trò

```text
Giá của từng product theo pricing group
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| pricing_group_id | bigint |
| product_id | bigint |
| price | decimal |
| start_date | datetime |
| end_date | datetime |
| status | varchar |

---

# 4. INVENTORY TABLES

---

# warehouses

## Vai trò

```text
Danh sách kho
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| warehouse_name | varchar |
| code | varchar |
| address | text |
| status | varchar |

---

# inventory_batches

## Vai trò

```text
Quản lý batch tồn kho
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| warehouse_id | bigint |
| product_id | bigint |
| batch_code | varchar |
| expiry_date | date |
| qty | decimal |
| reserved_qty | decimal |
| available_qty | decimal |
| location_code | varchar |
| status | varchar |
| created_at | datetime |

---

# inventory_reservations

## Vai trò

```text
Stock đã reserve cho Orders
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| order_id | bigint |
| order_item_id | bigint |
| batch_id | bigint |
| reserved_qty | decimal |
| status | varchar |
| created_at | datetime |

---

# inventory_movements

## Vai trò

```text
Ledger movement tồn kho
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| product_id | bigint |
| warehouse_id | bigint |
| batch_id | bigint |
| movement_type | varchar |
| qty | decimal |
| reference_type | varchar |
| reference_id | bigint |
| balance_after | decimal |
| created_by | bigint |
| created_at | datetime |

---

# 5. ORDER OPERATION TABLES

---

# order_allocations

## Vai trò

```text
Batch allocation cho từng order item
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| order_id | bigint |
| order_item_id | bigint |
| batch_id | bigint |
| allocated_qty | decimal |
| status | varchar |

---

# picking_tasks

## Vai trò

```text
Phiếu picking
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| order_id | bigint |
| warehouse_id | bigint |
| picker_user_id | bigint |
| status | varchar |
| picked_at | datetime |
| created_at | datetime |

---

# picking_items

## Vai trò

```text
Chi tiết picking
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| picking_task_id | bigint |
| order_item_id | bigint |
| batch_id | bigint |
| requested_qty | decimal |
| picked_qty | decimal |
| status | varchar |

---

# delivery_tasks

## Vai trò

```text
Phiếu giao hàng
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| order_id | bigint |
| dealer_id | bigint |
| delivery_user_id | bigint |
| delivery_status | varchar |
| shipped_at | datetime |
| delivered_at | datetime |

---

# delivery_logs

## Vai trò

```text
Log giao hàng
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| delivery_task_id | bigint |
| status | varchar |
| note | text |
| created_by | bigint |
| created_at | datetime |

---

# 6. SYSTEM TABLES

---

# activity_logs

## Vai trò

```text
Audit logs
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| entity_type | varchar |
| entity_id | bigint |
| action | varchar |
| old_value | longtext |
| new_value | longtext |
| user_id | bigint |
| created_at | datetime |

---

# validation_logs

## Vai trò

```text
Lưu validation errors/warnings
```

---

# Columns

| Column | Type |
|---|---|
| id | bigint |
| order_id | bigint |
| validation_code | varchar |
| validation_type | varchar |
| message | text |
| created_at | datetime |

---

# DATABASE RELATIONSHIPS

```text
wp_users
└── dealer_profiles

dealer_profiles
├── dealer_debt
├── debt_ledger
├── delivery_tasks
└── Woo Orders

pricing_groups
└── pricing_rules

warehouses
└── inventory_batches

inventory_batches
├── inventory_reservations
├── inventory_movements
└── order_allocations

Woo Orders
├── order_allocations
├── picking_tasks
├── delivery_tasks
└── debt_ledger
```

---

# CORE INVENTORY FORMULA

```text
available_qty
=
qty
-
reserved_qty
```

---

# CORE BUSINESS ENGINES

| Engine | Tables |
|---|---|
| Pricing Engine | pricing_groups, pricing_rules |
| Debt Engine | dealer_debt, debt_ledger |
| Inventory Engine | inventory_batches, inventory_movements |
| Reserve Engine | inventory_reservations |
| FEFO Engine | inventory_batches, order_allocations |
| Picking Engine | picking_tasks, picking_items |
| Delivery Engine | delivery_tasks, delivery_logs |

---

# KIẾN TRÚC ĐÚNG

## WooCommerce xử lý

```text
✓ Orders
✓ Products
✓ Customers
✓ Totals
✓ Checkout
```

---

# Distribution Plugin xử lý

```text
✓ Debt
✓ Inventory
✓ FEFO
✓ Reserve
✓ Picking
✓ Delivery
✓ Operations
✓ Validation
```

---

# KẾT LUẬN

Đây là:

```text
Operational Distribution Database Architecture
```

---

# KHÔNG PHẢI

```text
WooCommerce CRUD Database
```