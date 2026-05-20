# Distribution System — Database Architecture

> Kiến trúc hệ thống phân phối sử dụng:
>
> ```text
> WooCommerce
> +
> Custom Distribution Plugin
> ```
>
> Mục tiêu:
>
> ```text
> Quản lý Đại lý
> Quản lý công nợ
> Quản lý tồn kho theo batch
> FEFO
> Reserve tồn kho
> Picking
> Delivery
> Reverse logistics
> ```
>
> theo hướng:
>
> ```text
> Production-grade Distribution ERP
> ```

---

# 1. TỔNG QUAN KIẾN TRÚC

```text
WooCommerce
=
Commerce Engine
(Xử lý thương mại điện tử)

Distribution Plugin
=
Operational ERP Layer
(Xử lý vận hành phân phối)
```

---

# Ý nghĩa

WooCommerce sẽ phụ trách:

```text
✓ Orders
✓ Products
✓ Customers
✓ Checkout
✓ Payment
✓ Totals
✓ Taxes
```

---

# Custom Distribution Plugin sẽ phụ trách:

```text
✓ Đại lý
✓ Công nợ
✓ Bảng giá
✓ Kho
✓ Batch
✓ FEFO
✓ Reserve inventory
✓ Picking
✓ Delivery
✓ Returns
✓ Validation
```

---

# Tư duy đúng

Hệ thống này KHÔNG còn là:

```text
website bán hàng WooCommerce
```

---

# MÀ là:

```text
hệ thống vận hành phân phối
```

---

# 2. NGUYÊN TẮC KIẾN TRÚC

---

# PRINCIPLE #1

## Không duplicate dữ liệu WooCommerce

---

# KHÔNG tạo lại:

```text
❌ orders
❌ products
❌ customers
```

---

# Vì Woo đã làm rất tốt phần này.

---

# Plugin chỉ bổ sung:

```text
business logic
```

---

# Ví dụ

Woo Order:

```text
Order #1001
```

---

# Distribution Plugin sẽ bổ sung:

```text
✓ dealer nào
✓ công nợ hợp lệ không
✓ batch nào được xuất
✓ reserve tồn kho
✓ picking
✓ delivery
```

---

# PRINCIPLE #2

## Ledger-based architecture

---

# KHÔNG update trực tiếp:

```text
stock = 100
```

---

# MÀ phải lưu lịch sử:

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

# Đây là tư duy:

```text
ERP / accounting system
```

---

# PRINCIPLE #3

## Inventory phải an toàn

---

# Vì distribution rất dễ gặp:

```text
2 orders cùng lấy batch cuối
```

---

# Nên hệ thống cần:

```text
✓ row locking
✓ transactional reserve
✓ reservation timeout
✓ retry logic
```

---

# Nếu không:

```text
oversell chắc chắn xảy ra
```

---

# PRINCIPLE #4

## Read-optimized architecture

---

# Không query trực tiếp quá nhiều từ:

```text
wp_posts
wp_postmeta
```

---

# Vì Woo tables sẽ rất lớn.

---

# Thay vào đó:

```text
summary tables
projection tables
```

---

# Ý nghĩa

Giúp:

```text
✓ dashboard nhanh
✓ dealer report nhanh
✓ inventory report nhanh
✓ delivery report nhanh
```

---

# 3. DATABASE GROUPS

| Nhóm bảng | Vai trò |
|---|---|
| Woo Tables | Orders / Products / Customers |
| Dealer Tables | Hồ sơ đại lý |
| Pricing Tables | Bảng giá |
| Debt Tables | Công nợ |
| Inventory Tables | Tồn kho |
| Reservation Tables | Giữ tồn kho |
| Allocation Tables | FEFO |
| Picking Tables | Kho lấy hàng |
| Delivery Tables | Giao hàng |
| Return Tables | Hàng trả |
| Ledger Tables | Lịch sử bất biến |
| Projection Tables | Tăng tốc query |
| System Tables | Logs / validations |

---

# 4. WOOCORE TABLES

> Reuse từ WooCommerce.

---

# wp_users

## Vai trò

Lưu:

```text
✓ Dealers
✓ Admins
✓ Sales
✓ Warehouse staff
```

---

# dealer thực chất là gì?

```text
Woo Customer
+
Business Entity
```

---

# Nghĩa là:

Dealer:

```text
✓ có thể login
✓ có thể tạo order
✓ có account Woo
✓ có order history
```

---

# NHƯNG plugin bổ sung thêm:

```text
✓ pricing group
✓ debt
✓ warehouse
✓ operational logic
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

# Ví dụ

| post_type | Ý nghĩa |
|---|---|
| shop_order | Đơn hàng |
| product | Sản phẩm |

---

# 5. DEALER TABLES

---

# dealer_profiles

## Vai trò

Thông tin business của Dealer.

---

# dealer_profiles KHÔNG thay thế wp_users

---

# MÀ là:

```text
business extension layer
```

---

# Ví dụ

| Field | Ý nghĩa |
|---|---|
| dealer_code | Mã đại lý |
| pricing_group_id | Dealer thuộc bảng giá nào |
| warehouse_id | Kho mặc định |
| sales_user_id | Sales phụ trách |
| credit_enabled | Có cho công nợ không |

---

# Ý nghĩa thực tế

Dealer login bằng:

```text
wp_users
```

---

# Nhưng khi vận hành:

Plugin sẽ đọc:

```text
dealer_profiles
```

---

# dealer_debt

## Vai trò

Snapshot công nợ hiện tại.

---

# Ví dụ

| Field | Value |
|---|---|
| current_debt | 4,000,000 |
| credit_limit | 10,000,000 |

---

# debt_ledger

## Vai trò

Lịch sử tăng giảm công nợ.

---

# KHÔNG overwrite debt trực tiếp.

---

# MÀ:

```text
ghi từng transaction
```

---

# Ví dụ

| Action | Amount |
|---|---|
| Order created | +2,000,000 |
| Payment received | -1,000,000 |

---

# Điều này giúp:

```text
✓ audit
✓ rollback
✓ accounting
✓ reconciliation
```

---

# 6. PRICING TABLES

---

# pricing_groups

## Vai trò

Danh sách bảng giá.

---

# Ví dụ

| Group |
|---|
| Giá lẻ |
| Giá nhà thuốc |
| Giá VIP |

---

# pricing_rules

## Vai trò

Giá từng sản phẩm theo nhóm giá.

---

# Ví dụ

| Product | Retail | Pharmacy |
|---|---|---|
| Factac | 120k | 100k |

---

# Khi tạo order

Plugin sẽ:

```text
dealer
↓
pricing group
↓
apply product pricing
```

---

# 7. INVENTORY TABLES

---

# warehouses

## Vai trò

Danh sách kho.

---

# inventory_batches

## Vai trò

Quản lý tồn kho theo batch.

---

# Vì distribution thực tế cần:

```text
✓ expiry date
✓ FEFO
✓ batch tracking
✓ cost price
```

---

# Ví dụ

| Batch | Expiry | Qty |
|---|---|---|
| LOT-001 | 06/2026 | 20 |
| LOT-002 | 12/2026 | 100 |

---

# FEFO

```text
First Expired First Out
```

---

# Nghĩa là:

```text
batch gần hết hạn xuất trước
```

---

# inventory_reservations

## Vai trò

Giữ tồn kho cho Order.

---

# Ví dụ

Kho có:

```text
100 sản phẩm
```

---

# Order A reserve:

```text
70
```

---

# Available stock:

```text
30
```

---

# Ý nghĩa

Tránh:

```text
2 orders bán cùng tồn kho
```

---

# expires_at

## Vai trò

Nếu reserve quá lâu:

```text
release stock lại
```

---

# Ví dụ

```text
reserve 30 phút
```

---

# Nếu không confirm:

```text
auto release
```

---

# inventory_movements

## Vai trò

Ledger tồn kho.

---

# Đây là bảng CỰC KỲ QUAN TRỌNG.

---

# Mọi movement inventory đều đi qua đây.

---

# Ví dụ

| Action | Qty |
|---|---|
| nhập kho | +100 |
| reserve | -20 available |
| xuất hàng | -20 |
| trả hàng | +10 |

---

# movement_reason

Giúp biết:

```text
tại sao inventory thay đổi
```

---

# Ví dụ

```text
sale
return
damaged
expired
adjustment
transfer
```

---

# movement_group_id

## Vai trò

Group nhiều inventory events thành 1 business event.

---

# Ví dụ

Delivery complete có thể tạo:

```text
✓ stock out
✓ reserve release
✓ debt update
✓ audit log
```

---

# movement_group_id giúp trace toàn bộ.

---

# 8. ALLOCATION TABLES

---

# order_allocations

## Vai trò

Lưu batch nào được allocate cho order nào.

---

# Ví dụ

| Order | Batch | Qty |
|---|---|---|
| #1001 | LOT-001 | 20 |
| #1001 | LOT-002 | 30 |

---

# Đây chính là:

```text
FEFO allocation result
```

---

# 9. PICKING TABLES

---

# picking_tasks

## Vai trò

Phiếu lấy hàng cho kho.

---

# Ví dụ

```text
Order #1001
↓
Kho lấy:
LOT-001 x20
LOT-002 x30
```

---

# picking_items

## Vai trò

Chi tiết từng dòng lấy hàng.

---

# Điều này giúp:

```text
✓ warehouse operations
✓ scanning
✓ verification
✓ partial picking
```

---

# 10. DELIVERY TABLES

---

# delivery_tasks

## Vai trò

Phiếu giao hàng.

---

# delivery_logs

## Vai trò

Log lịch sử giao hàng.

---

# Khi delivered

System sẽ tự:

```text
✓ deduct inventory
✓ update debt
✓ finalize order
✓ create ledgers
```

---

# 11. RETURN TABLES

---

# return_transactions

## Vai trò

Quản lý hàng trả.

---

# Vì return trong distribution rất phức tạp.

---

# Return ảnh hưởng:

```text
✓ inventory
✓ debt
✓ batch
✓ accounting
✓ warehouse
```

---

# Ví dụ

Dealer trả:

```text
10 hộp gần hết hạn
```

---

# System phải biết:

```text
✓ nhập lại kho?
✓ discard?
✓ quarantine?
✓ giảm công nợ?
```

---

# Đây là:

```text
reverse logistics
```

---

# 12. PROJECTION TABLES

---

# distribution_order_summary

## Vai trò

Tăng tốc query orders.

---

# Vì query trực tiếp Woo meta sẽ chậm khi scale lớn.

---

# Projection tables KHÔNG phải source of truth.

---

# MÀ là:

```text
read-optimized views
```

---

# Ví dụ

Dashboard cần:

```text
orders theo dealer
```

---

# Thay vì join:

```text
wp_posts
wp_postmeta
woocommerce_order_items
...
```

---

# Chỉ query:

```text
distribution_order_summary
```

---

# Điều này giúp:

```text
✓ dashboard nhanh
✓ reporting nhanh
✓ scale tốt
```

---

# 13. SYSTEM TABLES

---

# activity_logs

## Vai trò

Audit logs.

---

# validation_logs

## Vai trò

Lưu validation history.

---

# Ví dụ

```text
Dealer vượt hạn mức
```

---

# Hoặc:

```text
batch expired
```

---

# 14. CONCURRENCY STRATEGY

---

# Đây là phần rất quan trọng.

---

# Vì inventory systems rất dễ race condition.

---

# Ví dụ

2 orders cùng reserve:

```text
batch cuối cùng
```

---

# Nếu không lock:

```text
oversell
```

---

# Giải pháp

```sql
SELECT ... FOR UPDATE
```

---

# Và reserve phải chạy trong:

```text
database transaction
```

---

# Flow đúng

```text
BEGIN
↓
check stock
↓
lock rows
↓
reserve
↓
update available
↓
COMMIT
```

---

# 15. STATE MACHINE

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

# Đây là:

```text
business workflow states
```

---

# Không còn là:

```text
simple Woo order status
```

---

# 16. KẾT LUẬN

Hệ thống này:

```text
KHÔNG phải WooCommerce plugin thông thường
```

---

# MÀ là:

```text
Distribution ERP Platform
```

---

# WooCommerce chỉ là:

```text
commerce foundation layer
```

---

# Custom Distribution Plugin mới là:

```text
business operational engine
```

---

# Đây là kiến trúc phù hợp để scale:

```text
10k–100k orders/month
```

trước khi cần:

```text
microservices
```