# Distribution System — Database Architecture

> Kiến trúc:
> WooCommerce Core + Distribution Business Engine

---

# DATABASE ARCHITECTURE OVERVIEW

```text
WordPress
└── Users & Authentication

WooCommerce
├── Orders
├── Products
├── Customers
└── Order Items

Distribution Plugin
├── Dealers
├── Pricing
├── Debt
├── Inventory
├── Batch
├── Reserve
├── Picking
├── Delivery
├── Logs
└── Validations
```

---

# DATABASE DESIGN PRINCIPLES

## Hệ thống sử dụng:

```text
WooCommerce làm Core Commerce Engine
```

---

# KHÔNG duplicate:

```text
❌ Orders
❌ Products
❌ Customers
```

---

# Plugin chỉ bổ sung:

```text
✓ Operational Logic
✓ Inventory Logic
✓ Debt Logic
✓ Warehouse Logic
✓ Distribution Workflow
```

---

# CORE TABLE GROUPS

| Group | Purpose |
|---|---|
| WooCommerce Core | Orders / Products / Customers |
| Dealer Tables | Dealer business information |
| Pricing Tables | Dealer pricing |
| Debt Tables | Credit & debt |
| Inventory Tables | Warehouse inventory |
| Allocation Tables | FEFO allocation |
| Reserve Tables | Reserved stock |
| Picking Tables | Warehouse picking |
| Delivery Tables | Delivery workflow |
| Ledger Tables | Audit & history |
| System Tables | Logs & validations |

---

# 1. WOOCORE TABLES (REUSE)

> Không tạo lại.

---

# wp_users

## Purpose

```text
Lưu:
- Dealers
- Admins
- Sales
- Warehouse Users
```

---

# PRIMARY KEY

```sql
PRIMARY KEY (ID)
```

---

# wp_usermeta

## Purpose

```text
Lưu:
- Roles
- Permissions
- Woo metadata
```

---

# RELATIONSHIP

```text
wp_users.ID
↓
wp_usermeta.user_id
```

---

# wp_posts

## Purpose

```text
Woo Orders
Woo Products
```

---

# IMPORTANT

| post_type | Meaning |
|---|---|
| shop_order | Woo Order |
| product | Woo Product |

---

# PRIMARY KEY

```sql
PRIMARY KEY (ID)
```

---

# woocommerce_order_items

## Purpose

```text
Danh sách sản phẩm trong Order
```

---

# RELATIONSHIP

```text
Woo Order
↓
Order Items
```

---

# PRIMARY KEY

```sql
PRIMARY KEY (order_item_id)
```

---

# 2. DEALER TABLES

---

# dealer_profiles

## Purpose

```text
Business profile của Dealer
```

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Dealer ID |
| user_id | bigint | FK | wp_users.ID |
| dealer_code | varchar(50) | UNIQUE | Mã đại lý |
| dealer_name | varchar(255) | INDEX | Tên đại lý |
| contact_name | varchar(255) | | Người đặt hàng |
| phone | varchar(20) | INDEX | SĐT |
| province | varchar(100) | INDEX | Tỉnh |
| address | text | | Địa chỉ |
| pricing_group_id | bigint | FK | pricing_groups.id |
| sales_user_id | bigint | FK | wp_users.ID |
| warehouse_id | bigint | FK | warehouses.id |
| credit_enabled | tinyint(1) | | Cho công nợ |
| status | enum | INDEX | active/suspended |
| created_at | datetime | | Created |
| updated_at | datetime | | Updated |

---

# PRIMARY KEY

```sql
PRIMARY KEY (id)
```

---

# FOREIGN KEYS

```sql
FOREIGN KEY (user_id)
REFERENCES wp_users(ID)

FOREIGN KEY (pricing_group_id)
REFERENCES pricing_groups(id)

FOREIGN KEY (warehouse_id)
REFERENCES warehouses(id)
```

---

# INDEXES

```sql
INDEX idx_dealer_phone (phone)
INDEX idx_dealer_status (status)
INDEX idx_dealer_province (province)
```

---

# dealer_debt

## Purpose

```text
Thông tin công nợ hiện tại
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| dealer_id | bigint | FK |
| current_debt | decimal(18,2) | |
| credit_limit | decimal(18,2) | |
| payment_terms_days | int | |
| allow_over_limit | tinyint(1) | |
| updated_at | datetime | |

---

# FOREIGN KEYS

```sql
FOREIGN KEY (dealer_id)
REFERENCES dealer_profiles(id)
```

---

# INDEXES

```sql
INDEX idx_debt_dealer (dealer_id)
```

---

# debt_ledger

## Purpose

```text
Immutable debt history
```

---

# IMPORTANT

```text
KHÔNG update công nợ trực tiếp
```

---

# MÀ PHẢI

```text
ghi ledger
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| dealer_id | bigint | FK |
| order_id | bigint | FK |
| ledger_type | enum | INDEX |
| amount | decimal(18,2) | |
| balance_after | decimal(18,2) | |
| note | text | |
| created_by | bigint | FK |
| created_at | datetime | INDEX |

---

# ledger_type

```text
debit
credit
payment
adjustment
```

---

# 3. PRICING TABLES

---

# pricing_groups

## Purpose

```text
Danh sách bảng giá
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| group_name | varchar(255) | UNIQUE |
| status | enum | INDEX |
| created_at | datetime | |

---

# pricing_rules

## Purpose

```text
Giá sản phẩm theo nhóm giá
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| pricing_group_id | bigint | FK |
| product_id | bigint | FK |
| price | decimal(18,2) | |
| start_date | datetime | |
| end_date | datetime | |
| status | enum | INDEX |

---

# FOREIGN KEYS

```sql
FOREIGN KEY (pricing_group_id)
REFERENCES pricing_groups(id)

FOREIGN KEY (product_id)
REFERENCES wp_posts(ID)
```

---

# UNIQUE CONSTRAINT

```sql
UNIQUE(pricing_group_id, product_id)
```

---

# 4. INVENTORY TABLES

---

# warehouses

## Purpose

```text
Danh sách kho
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| warehouse_code | varchar(50) | UNIQUE |
| warehouse_name | varchar(255) | |
| address | text | |
| status | enum | INDEX |

---

# inventory_batches

## Purpose

```text
Quản lý batch tồn kho
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| warehouse_id | bigint | FK |
| product_id | bigint | FK |
| batch_code | varchar(100) | INDEX |
| expiry_date | date | INDEX |
| qty | decimal(18,2) | |
| reserved_qty | decimal(18,2) | |
| available_qty | decimal(18,2) | |
| location_code | varchar(100) | INDEX |
| status | enum | INDEX |
| created_at | datetime | |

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

# FOREIGN KEYS

```sql
FOREIGN KEY (warehouse_id)
REFERENCES warehouses(id)

FOREIGN KEY (product_id)
REFERENCES wp_posts(ID)
```

---

# FEFO INDEX

```sql
INDEX idx_fefo
(product_id, expiry_date, available_qty)
```

---

# inventory_reservations

## Purpose

```text
Stock đã reserve
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| order_id | bigint | FK |
| order_item_id | bigint | FK |
| batch_id | bigint | FK |
| reserved_qty | decimal(18,2) | |
| reservation_status | enum | INDEX |
| created_at | datetime | |

---

# RELATIONSHIPS

```sql
FOREIGN KEY (order_id)
REFERENCES wp_posts(ID)

FOREIGN KEY (batch_id)
REFERENCES inventory_batches(id)
```

---

# inventory_movements

## Purpose

```text
Inventory Ledger
```

---

# IMPORTANT

```text
KHÔNG update stock trực tiếp
```

---

# MÀ PHẢI

```text
ghi movement logs
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| warehouse_id | bigint | FK |
| product_id | bigint | FK |
| batch_id | bigint | FK |
| movement_type | enum | INDEX |
| qty | decimal(18,2) | |
| balance_after | decimal(18,2) | |
| reference_type | varchar(50) | |
| reference_id | bigint | |
| created_by | bigint | FK |
| created_at | datetime | INDEX |

---

# movement_type

```text
in
out
reserve
release
adjustment
return
```

---

# 5. ALLOCATION TABLES

---

# order_allocations

## Purpose

```text
FEFO allocations
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| order_id | bigint | FK |
| order_item_id | bigint | FK |
| batch_id | bigint | FK |
| allocated_qty | decimal(18,2) | |
| allocation_status | enum | INDEX |

---

# 6. PICKING TABLES

---

# picking_tasks

## Purpose

```text
Phiếu Picking
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| order_id | bigint | FK |
| warehouse_id | bigint | FK |
| picker_user_id | bigint | FK |
| picking_status | enum | INDEX |
| picked_at | datetime | |
| created_at | datetime | |

---

# picking_items

## Purpose

```text
Chi tiết Picking
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| picking_task_id | bigint | FK |
| order_item_id | bigint | FK |
| batch_id | bigint | FK |
| requested_qty | decimal(18,2) | |
| picked_qty | decimal(18,2) | |
| picking_item_status | enum | INDEX |

---

# 7. DELIVERY TABLES

---

# delivery_tasks

## Purpose

```text
Phiếu giao hàng
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| order_id | bigint | FK |
| dealer_id | bigint | FK |
| delivery_user_id | bigint | FK |
| delivery_status | enum | INDEX |
| shipped_at | datetime | |
| delivered_at | datetime | |

---

# delivery_logs

## Purpose

```text
Delivery activity logs
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| delivery_task_id | bigint | FK |
| delivery_status | enum | INDEX |
| note | text | |
| created_by | bigint | FK |
| created_at | datetime | INDEX |

---

# 8. SYSTEM TABLES

---

# activity_logs

## Purpose

```text
Audit logs
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| entity_type | varchar(50) | INDEX |
| entity_id | bigint | INDEX |
| action | varchar(100) | |
| old_value | longtext | |
| new_value | longtext | |
| user_id | bigint | FK |
| created_at | datetime | INDEX |

---

# validation_logs

## Purpose

```text
Validation history
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| order_id | bigint | FK |
| validation_code | varchar(50) | INDEX |
| validation_level | enum | INDEX |
| validation_message | text | |
| created_at | datetime | |

---

# VALIDATION LEVELS

```text
info
warning
error
```

---

# CORE RELATIONSHIP FLOW

```text
wp_users
↓
dealer_profiles
↓
dealer_debt
↓
Woo Orders
↓
order_allocations
↓
inventory_reservations
↓
picking_tasks
↓
delivery_tasks
↓
inventory_movements
↓
debt_ledger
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
| Audit Engine | activity_logs |
| Validation Engine | validation_logs |

---

# PRODUCTION DESIGN PRINCIPLES

## Ledger-based architecture

```text
✓ debt_ledger
✓ inventory_movements
```

---

# KHÔNG dùng

```text
direct overwrite
```

---

# MÀ dùng

```text
immutable history
```

---

# BENEFITS

```text
✓ Auditability
✓ Traceability
✓ Rollback
✓ Debugging
✓ Financial Integrity
✓ Inventory Integrity
```

---

# ĐÂY LÀ

```text
Production-grade Distribution Database Architecture
```