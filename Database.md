# Distribution System — Database Architecture

> Architecture:
>
> ```text
> WooCommerce Core
> +
> Distribution Operational Engine
> ```

---

# 1. ARCHITECTURE OVERVIEW

```text
                    ┌────────────────────┐
                    │    WooCommerce     │
                    │  Commerce Engine   │
                    └─────────┬──────────┘
                              │
      ┌───────────────────────┼────────────────────────┐
      │                       │                        │
      ▼                       ▼                        ▼

┌──────────────┐     ┌────────────────┐      ┌────────────────┐
│ Dealer Layer │     │ Inventory Layer│      │ Workflow Layer │
└──────────────┘     └────────────────┘      └────────────────┘

      │                       │                        │
      └───────────────────────┼────────────────────────┘
                              ▼

                 ┌────────────────────┐
                 │ Distribution DB    │
                 │ Operational Layer  │
                 └────────────────────┘
```

---

# 2. DESIGN PRINCIPLES

---

# PRINCIPLE #1

## Reuse WooCommerce Core

---

# KHÔNG duplicate:

```text
❌ Orders
❌ Products
❌ Customers
```

---

# WooCommerce xử lý:

```text
✓ Orders
✓ Products
✓ Checkout
✓ Totals
✓ Taxes
✓ Payments
✓ Customers
```

---

# Distribution Plugin xử lý:

```text
✓ Inventory
✓ FEFO
✓ Debt
✓ Reserve
✓ Picking
✓ Delivery
✓ Warehouse
✓ Reverse Logistics
✓ Operational Workflow
```

---

# PRINCIPLE #2

## Ledger-based architecture

---

# KHÔNG:

```text
UPDATE stock = 100
```

---

# MÀ:

```text
inventory_movements
debt_ledger
```

---

# VÌ CẦN:

```text
✓ auditability
✓ rollback
✓ traceability
✓ financial integrity
```

---

# PRINCIPLE #3

## Read-optimized operational queries

---

# KHÔNG query trực tiếp:

```text
wp_posts
wp_postmeta
```

---

# MÀ dùng:

```text
summary tables
projection tables
```

---

# ĐÂY LÀ:

```text
CQRS-lite architecture
```

---

# PRINCIPLE #4

## Inventory safety first

Inventory operations phải:

```text
✓ transactional
✓ lock-safe
✓ race-condition-safe
✓ batch-traceable
```

---

# 3. CORE DATABASE GROUPS

| Group | Purpose |
|---|---|
| WooCommerce Core | Orders / Products / Customers |
| Dealer Tables | Dealer business profiles |
| Pricing Tables | Pricing engine |
| Debt Tables | Credit management |
| Inventory Tables | Warehouse inventory |
| Reservation Tables | Reserved inventory |
| Allocation Tables | FEFO allocation |
| Picking Tables | Warehouse operations |
| Delivery Tables | Delivery workflow |
| Return Tables | Reverse logistics |
| Ledger Tables | Immutable history |
| Projection Tables | Fast operational queries |
| System Tables | Logs / validations |

---

# 4. WOOCORE TABLES (REUSE)

---

# wp_users

## Purpose

```text
Users:
- Dealers
- Admins
- Sales
- Warehouse staff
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
Roles
Permissions
Woo metadata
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

# woocommerce_order_items

## Purpose

```text
Products inside Orders
```

---

# woocommerce_order_itemmeta

## Purpose

```text
Qty
Price
Totals
```

---

# 5. DEALER TABLES

---

# dealer_profiles

## Purpose

```text
Dealer business profile
```

---

# IMPORTANT

Dealer:

```text
=
Woo Customer
+
Distribution Entity
```

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Dealer ID |
| user_id | bigint | FK | wp_users.ID |
| dealer_code | varchar(50) | UNIQUE | Dealer code |
| dealer_name | varchar(255) | INDEX | Dealer name |
| contact_name | varchar(255) | | Order contact |
| phone | varchar(20) | INDEX | Phone |
| province | varchar(100) | INDEX | Province |
| address | text | | Address |
| pricing_group_id | bigint | FK | Pricing group |
| sales_user_id | bigint | FK | Sales owner |
| warehouse_id | bigint | FK | Default warehouse |
| credit_enabled | tinyint(1) | | Allow debt |
| status | enum | INDEX | active/suspended |
| created_at | datetime | | Created |
| updated_at | datetime | | Updated |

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

# dealer_debt

## Purpose

```text
Current debt snapshot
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

# debt_ledger

## Purpose

```text
Immutable debt history
```

---

# IMPORTANT

```text
KHÔNG overwrite debt
```

---

# MÀ:

```text
append ledger entries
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

# 6. PRICING TABLES

---

# pricing_groups

## Purpose

```text
Pricing groups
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
Product pricing by pricing group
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

# UNIQUE CONSTRAINT

```sql
UNIQUE(pricing_group_id, product_id)
```

---

# 7. INVENTORY TABLES

---

# warehouses

## Purpose

```text
Warehouse list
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
Batch-level inventory
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| warehouse_id | bigint | FK |
| product_id | bigint | FK |
| supplier_id | bigint | FK |
| batch_code | varchar(100) | INDEX |
| expiry_date | date | INDEX |
| received_at | datetime | INDEX |
| cost_price | decimal(18,2) | |
| currency | varchar(3) | |
| qty | decimal(18,2) | |
| reserved_qty | decimal(18,2) | |
| available_qty | decimal(18,2) | |
| location_code | varchar(100) | INDEX |
| batch_status | enum | INDEX |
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

# FEFO INDEX

```sql
INDEX idx_fefo
(product_id, expiry_date, available_qty)
```

---

# inventory_reservations

## Purpose

```text
Reserved inventory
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
| reservation_type | enum | INDEX |
| reservation_status | enum | INDEX |
| expires_at | datetime | INDEX |
| created_at | datetime | |

---

# reservation_type

```text
temporary
confirmed
```

---

# reservation_status

```text
active
released
expired
completed
```

---

# inventory_movements

## Purpose

```text
Inventory ledger
```

---

# IMPORTANT

```text
Inventory không được overwrite trực tiếp
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| movement_group_id | varchar(100) | INDEX |
| reservation_id | bigint | FK |
| allocation_id | bigint | FK |
| warehouse_id | bigint | FK |
| product_id | bigint | FK |
| batch_id | bigint | FK |
| source_batch_id | bigint | FK |
| destination_batch_id | bigint | FK |
| movement_type | enum | INDEX |
| movement_reason | enum | INDEX |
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
transfer
return
```

---

# movement_reason

```text
sale
expired
damaged
transfer
return
adjustment
reserve
release
```

---

# 8. ALLOCATION TABLES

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

# allocation_status

```text
allocated
released
picked
completed
```

---

# 9. PICKING TABLES

---

# picking_tasks

## Purpose

```text
Picking tasks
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
Picking details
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

# 10. DELIVERY TABLES

---

# delivery_tasks

## Purpose

```text
Delivery workflow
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
Delivery history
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

# 11. RETURN TABLES

---

# return_transactions

## Purpose

```text
Reverse logistics
```

---

# TABLE STRUCTURE

| Column | Type | Key |
|---|---|---|
| id | bigint | PK |
| return_type | enum | INDEX |
| order_id | bigint | FK |
| dealer_id | bigint | FK |
| warehouse_id | bigint | FK |
| batch_id | bigint | FK |
| return_qty | decimal(18,2) | |
| reason | text | |
| inventory_action | enum | INDEX |
| debt_adjustment_amount | decimal(18,2) | |
| approval_status | enum | INDEX |
| approved_by | bigint | FK |
| created_at | datetime | INDEX |

---

# inventory_action

```text
restock
discard
quarantine
supplier_return
```

---

# 12. PROJECTION TABLES

---

# IMPORTANT

Projection tables:

```text
không phải source of truth
```

---

# MÀ LÀ:

```text
read-optimized operational views
```

---

# distribution_order_summary

## Purpose

```text
Fast order queries
```

---

# TABLE STRUCTURE

| Column |
|---|
| order_id |
| dealer_id |
| warehouse_id |
| order_status |
| payment_status |
| reserved_status |
| delivery_status |
| total_amount |
| debt_amount |
| created_at |

---

# inventory_snapshot

## Purpose

```text
Current inventory projection
```

---

# dealer_summary

## Purpose

```text
Dealer KPI projection
```

---

# warehouse_summary

## Purpose

```text
Warehouse KPI projection
```

---

# 13. SYSTEM TABLES

---

# activity_logs

## Purpose

```text
Audit logs
```

---

# validation_logs

## Purpose

```text
Validation history
```

---

# 14. CONCURRENCY STRATEGY

---

# REQUIRED

```text
✓ row-level locking
✓ transactional reserve
✓ optimistic locking
✓ retry mechanism
✓ reservation expiration worker
```

---

# INVENTORY RESERVE FLOW

```text
BEGIN TRANSACTION
↓
check inventory
↓
SELECT ... FOR UPDATE
↓
reserve inventory
↓
update batch
↓
COMMIT
```

---

# VÌ NẾU KHÔNG

```text
oversell sẽ xảy ra
```

---

# 15. STATE MACHINE DESIGN

---

# ORDER STATES

```text
draft
validated
approved
reserved
picking
packed
shipping
delivered
cancelled
returned
```

---

# RESERVATION STATES

```text
temporary
confirmed
released
expired
completed
```

---

# PICKING STATES

```text
pending
picking
picked
partial
failed
```

---

# DELIVERY STATES

```text
packed
shipping
delivered
failed
returned
```

---

# 16. CORE RELATIONSHIP FLOW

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

# 17. FINAL ARCHITECTURE SUMMARY

---

# WooCommerce

```text
Commerce Engine
```

---

# Distribution Plugin

```text
Operational ERP Layer
```

---

# Projection Tables

```text
High-performance reads
```

---

# Ledger Tables

```text
Immutable business history
```

---

# Workflow Engine

```text
Business state machine
```

---

# Return Engine

```text
Reverse logistics
```

---

# FINAL CONCLUSION

Đây KHÔNG còn là:

```text
WooCommerce customization
```

---

# MÀ LÀ

```text
Production-grade Distribution ERP Architecture
```