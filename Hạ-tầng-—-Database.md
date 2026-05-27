
# DISTRIBUTION ERP SYSTEM — DATABASE ARCHITECTURE
# (WooCommerce + Distribution Operational Engine)

---

# 1. MỤC TIÊU HỆ THỐNG

Hệ thống này KHÔNG còn là:

```text
WooCommerce website thông thường
```

---

# MÀ là:

```text
Distribution ERP Platform
```

---

# Hệ thống phục vụ:

```text
✓ Quản lý Đại lý (Dealer Management)
✓ Quản lý Công nợ (Debt Management)
✓ Quản lý Kho (Warehouse Management)
✓ Quản lý Batch / Expiry
✓ FEFO Allocation
✓ Inventory Reservation
✓ Picking Workflow
✓ Delivery Workflow
✓ Return Workflow
✓ Inventory Ledger
✓ Operational Audit
```

---

# 2. KIẾN TRÚC TỔNG THỂ

```text
                    ┌────────────────────┐
                    │    WooCommerce     │
                    │  Commerce Engine   │
                    └─────────┬──────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼

 ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
 │ Dealer Layer   │  │ Inventory Layer│  │ Workflow Layer │
 └────────────────┘  └────────────────┘  └────────────────┘

         │                    │                    │
         └────────────────────┼────────────────────┘
                              ▼

                 ┌────────────────────┐
                 │ Distribution DB    │
                 │ Operational Layer  │
                 └────────────────────┘
```

---

# 3. KIẾN TRÚC PHÂN LỚP

| Layer | Vai trò |
|---|---|
| WooCommerce Layer | Orders / Products / Checkout |
| Distribution Layer | Business Operations |
| Inventory Layer | Warehouse & Stock |
| Workflow Layer | Picking / Delivery / Returns |
| Projection Layer | Dashboard / Reporting |
| Ledger Layer | Audit / Financial Trace |

---

# 4. NGUYÊN TẮC KIẾN TRÚC

---

# PRINCIPLE #1 — REUSE WOOCORE

## Không duplicate dữ liệu WooCommerce

---

# KHÔNG tạo lại:

```text
❌ orders
❌ products
❌ customers
```

---

# WooCommerce phụ trách:

```text
✓ Orders
✓ Products
✓ Customers
✓ Checkout
✓ Payment
✓ Taxes
```

---

# Distribution Plugin phụ trách:

```text
✓ Dealers
✓ Debt
✓ Inventory
✓ FEFO
✓ Reserve
✓ Picking
✓ Delivery
✓ Returns
```

---

# PRINCIPLE #2 — LEDGER ARCHITECTURE

## Inventory & Debt phải có lịch sử

---

# KHÔNG:

```text
stock = 100
```

---

# MÀ:

```text
inventory_movements
debt_ledger
```

---

# Ý nghĩa

Mọi thay đổi đều trace được:

```text
✓ ai làm
✓ khi nào
✓ lý do gì
✓ tồn kho trước/sau
✓ công nợ trước/sau
```

---

# PRINCIPLE #3 — INVENTORY SAFETY

## Chống oversell

---

# Cần:

```text
✓ transactions
✓ row locking
✓ reservation
✓ retry logic
✓ timeout cleanup
```

---

# PRINCIPLE #4 — SCALE-FRIENDLY

## Không query Woo meta trực tiếp khi scale lớn

---

# KHÔNG:

```text
wp_postmeta joins everywhere
```

---

# MÀ:

```text
projection tables
summary tables
```

---

# 5. DATABASE GROUPS

| Group | Vai trò |
|---|---|
| Woo Tables | Orders / Products / Customers |
| Dealer Tables | Quản lý đại lý |
| Pricing Tables | Bảng giá |
| Debt Tables | Công nợ |
| Inventory Tables | Tồn kho |
| Reservation Tables | Reserve inventory |
| Allocation Tables | FEFO allocation |
| Picking Tables | Kho lấy hàng |
| Delivery Tables | Giao hàng |
| Return Tables | Hàng trả |
| Ledger Tables | Audit history |
| Projection Tables | Dashboard/reporting |
| System Tables | Logs/validation |

---

# 6. WOO TABLES (REUSE)

---

# wp_users

## Vai trò

Lưu:

```text
✓ Dealers
✓ Admins
✓ Sales
✓ Warehouse Staff
```

---

# Giải thích

Dealer thực chất là:

```text
Woo Customer
+
Distribution Entity
```

---

# Nghĩa là:

Dealer:

```text
✓ có tài khoản login
✓ có order history
✓ dùng portal Woo
✓ có quyền customer
```

---

# NHƯNG plugin bổ sung:

```text
✓ debt
✓ pricing
✓ warehouse
✓ workflow
```

---

# wp_posts

## Vai trò

Woo lưu:

```text
shop_order
product
```

---

# Woo Order vẫn là:

```text
source of truth
```

---

# Nghĩa là:

```text
order thật vẫn là Woo Order
```

---

# 7. DEALER TABLES

# dealer_profiles

## Vai trò

Thông tin business của Dealer.

---

# Giải thích

Dealer login bằng:

```text
wp_users
```

---

# Nhưng vận hành sẽ đọc:

```text
dealer_profiles
```

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Dealer internal ID |
| user_id | bigint | FK | Link tới wp_users.ID |
| dealer_code | varchar(50) | UNIQUE | Mã đại lý |
| dealer_name | varchar(255) | INDEX | Tên đại lý |
| contact_name | varchar(255) | | Người đặt hàng |
| phone | varchar(20) | INDEX | Số điện thoại |
| province | varchar(100) | INDEX | Tỉnh/thành |
| address | text | | Địa chỉ |
| pricing_group_id | bigint | FK | Bảng giá |
| sales_user_id | bigint | FK | Sales phụ trách |
| warehouse_id | bigint | FK | Kho mặc định |
| credit_enabled | tinyint(1) | | Cho phép công nợ |
| status | enum | INDEX | active/suspended |
| created_at | datetime | | Ngày tạo |
| updated_at | datetime | | Ngày cập nhật |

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

# INDEX STRATEGY

```sql
INDEX idx_dealer_name (dealer_name)
INDEX idx_phone (phone)
INDEX idx_province (province)
INDEX idx_status (status)
```

---

# BUSINESS RULES

```text
✓ dealer phải map tới wp_user
✓ dealer phải có pricing group
✓ suspended dealer không được tạo order
```

---

# dealer_debt

## Vai trò

Snapshot công nợ hiện tại.

---

# Giải thích

Đây là:

```text
current state table
```

---

# Không phải ledger lịch sử.

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Internal ID |
| dealer_id | bigint | FK | Dealer |
| current_debt | decimal(18,2) | | Công nợ hiện tại |
| credit_limit | decimal(18,2) | | Hạn mức |
| payment_terms_days | int | | Số ngày thanh toán |
| allow_over_limit | tinyint(1) | | Cho vượt hạn mức |
| updated_at | datetime | | Last update |

---

# debt_ledger

## Vai trò

Lưu lịch sử tăng giảm công nợ.

---

# Giải thích

Ledger = sổ cái.

---

# KHÔNG overwrite debt.

---

# MÀ append transaction history.

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Ledger ID |
| dealer_id | bigint | FK | Dealer |
| order_id | bigint | FK | Woo Order |
| ledger_type | enum | INDEX | debit/payment/etc |
| amount | decimal(18,2) | | Giá trị |
| balance_after | decimal(18,2) | | Công nợ sau giao dịch |
| note | text | | Ghi chú |
| created_by | bigint | FK | User thao tác |
| created_at | datetime | INDEX | Thời gian |

---

# ledger_type

| Type | Ý nghĩa |
|---|---|
| debit | Tăng công nợ |
| payment | Dealer thanh toán |
| adjustment | Điều chỉnh |
| refund | Hoàn tiền |

---

# 8. PRICING TABLES

# pricing_groups

## Vai trò

Danh sách bảng giá.

---

# Ví dụ

```text
✓ Giá lẻ
✓ Giá đại lý
✓ Giá VIP
✓ Giá nhà thuốc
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

## Vai trò

Giá sản phẩm theo bảng giá.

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

# 9. INVENTORY TABLES

# warehouses

## Vai trò

Danh sách kho.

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

## Vai trò

Tồn kho theo batch.

---

# Giải thích

Batch = lô hàng.

---

# Vì distribution cần:

```text
✓ expiry tracking
✓ FEFO
✓ cost tracking
✓ batch traceability
```

---

# FEFO là gì?

```text
First Expired First Out
```

---

# Nghĩa là:

```text
batch gần hết hạn xuất trước
```

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Batch ID |
| warehouse_id | bigint | FK | Kho |
| product_id | bigint | FK | Product |
| supplier_id | bigint | FK | Nhà cung cấp |
| batch_code | varchar(100) | INDEX | Mã batch |
| expiry_date | date | INDEX | Hạn sử dụng |
| received_at | datetime | INDEX | Ngày nhập |
| cost_price | decimal(18,2) | | Giá vốn |
| currency | varchar(3) | | Tiền tệ |
| qty | decimal(18,2) | | Tổng tồn |
| reserved_qty | decimal(18,2) | | Đã reserve |
| available_qty | decimal(18,2) | | Có thể bán |
| location_code | varchar(100) | INDEX | Vị trí kho |
| batch_status | enum | INDEX | active/expired |
| created_at | datetime | | Created |

---

# INVENTORY FORMULA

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

## Vai trò

Reserve inventory cho orders.

---

# Giải thích

Reserve = giữ hàng.

---

# Ví dụ

Kho có:

```text
100 sản phẩm
```

---

# Order reserve:

```text
70
```

---

# Available stock còn:

```text
30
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

| Type | Ý nghĩa |
|---|---|
| temporary | Giữ tạm |
| confirmed | Giữ chính thức |

---

# reservation_status

| Status | Ý nghĩa |
|---|---|
| active | Đang giữ |
| released | Đã release |
| expired | Hết hạn |
| completed | Đã xuất hàng |

---

# inventory_movements

## Vai trò

Inventory Ledger.

---

# Đây là bảng QUAN TRỌNG NHẤT của inventory system.

---

# Mọi thay đổi inventory đều đi qua đây.

---

# TABLE STRUCTURE

| Column | Type | Key | Description |
|---|---|---|---|
| id | bigint | PK | Movement ID |
| movement_group_id | varchar(100) | INDEX | Group business event |
| reservation_id | bigint | FK | Reservation |
| allocation_id | bigint | FK | Allocation |
| warehouse_id | bigint | FK | Warehouse |
| product_id | bigint | FK | Product |
| batch_id | bigint | FK | Batch |
| source_batch_id | bigint | FK | Batch nguồn |
| destination_batch_id | bigint | FK | Batch đích |
| movement_type | enum | INDEX | in/out/reserve |
| movement_reason | enum | INDEX | sale/return/etc |
| qty | decimal(18,2) | | Quantity |
| balance_after | decimal(18,2) | | Tồn sau thay đổi |
| reference_type | varchar(50) | | Order/Return |
| reference_id | bigint | | ID tham chiếu |
| created_by | bigint | FK | User thao tác |
| created_at | datetime | INDEX | Created |

---

# movement_type

| Type | Ý nghĩa |
|---|---|
| in | Nhập kho |
| out | Xuất kho |
| reserve | Giữ hàng |
| release | Release reserve |
| adjustment | Điều chỉnh |
| transfer | Chuyển kho |
| return | Hàng trả |

---

# movement_reason

| Reason | Ý nghĩa |
|---|---|
| sale | Bán hàng |
| return | Hàng trả |
| expired | Hết hạn |
| damaged | Hỏng |
| adjustment | Điều chỉnh |
| reserve | Reserve |
| release | Release |

---

# 10. ALLOCATION TABLES

# order_allocations

## Vai trò

Kết quả FEFO allocation.

---

# Giải thích

System xác định:

```text
order nào lấy batch nào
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

| Status | Ý nghĩa |
|---|---|
| allocated | Đã allocate |
| released | Đã release |
| picked | Đã pick |
| completed | Hoàn tất |

---

# 11. PICKING TABLES

# picking_tasks

## Vai trò

Phiếu lấy hàng.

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

## Vai trò

Chi tiết từng dòng lấy hàng.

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

# 12. DELIVERY TABLES

# delivery_tasks

## Vai trò

Phiếu giao hàng.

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

## Vai trò

Lịch sử giao hàng.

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

# 13. RETURN TABLES

# return_transactions

## Vai trò

Quản lý hàng trả.

---

# Reverse logistics = quy trình xử lý hàng trả.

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

| Action | Ý nghĩa |
|---|---|
| restock | Nhập lại kho |
| discard | Hủy |
| quarantine | Cách ly |
| supplier_return | Trả NCC |

---

# 14. PROJECTION TABLES

# distribution_order_summary

## Vai trò

Tăng tốc dashboard/reporting.

---

# KHÔNG phải source of truth.

---

# MÀ là:

```text
read-optimized table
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

## Vai trò

Snapshot inventory realtime.

---

# dealer_summary

## Vai trò

Dashboard dealer KPIs.

---

# warehouse_summary

## Vai trò

Dashboard warehouse KPIs.

---

# 15. SYSTEM TABLES

# activity_logs

## Vai trò

Audit logs.

---

# validation_logs

## Vai trò

Validation history.

---

# Ví dụ

```text
dealer vượt hạn mức
reserve failed
expired batch
```

---

# 16. CONCURRENCY STRATEGY

## Cực kỳ quan trọng

---

# Vì inventory system dễ bị:

```text
race conditions
```

---

# Ví dụ

2 orders cùng reserve batch cuối.

---

# Nếu không lock:

```text
oversell
```

---

# FLOW CHUẨN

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

# 17. STATE MACHINE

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

# Đây là:

```text
business workflow states
```

---

# KHÔNG còn là:

```text
simple Woo statuses
```

---

# 18. KẾT LUẬN

Đây KHÔNG còn là:

```text
WooCommerce plugin
```

---

# MÀ là:

```text
Production-grade Distribution ERP Architecture
```

---

# WooCommerce

```text
Commerce Foundation Layer
```

---

# Distribution Plugin

```text
Business Operational Engine
```

---

# Kiến trúc này phù hợp để scale:

```text
10k–100k orders/month
```

trước khi cần:

```text
microservices
```
