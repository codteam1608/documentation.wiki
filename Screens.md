# 03-screens

> Tài liệu mô tả:
>
> - Các màn hình vận hành của hệ thống
> - Người dùng thao tác như thế nào
> - Mỗi màn hình có chức năng gì
> - Các hành động & trạng thái quan trọng
> - Giúp Dev hiểu UI/UX cần build

---

# 📁 Cấu trúc tài liệu

```text
03-screens/
│
├── 01-dashboard.md
├── 02-order-review-screen.md
├── 03-inventory-screen.md
├── 04-picking-screen.md
├── 05-delivery-screen.md
├── 06-smart-locator-screen.md
└── 07-dealer-portal.md
```

---

---

# 📄 01-dashboard.md

# DASHBOARD VẬN HÀNH

---

# 1. Mục tiêu

Cho admin nhìn nhanh toàn bộ tình trạng business.

---

# 2. Các khu vực chính

```text
- Tổng doanh thu
- Tổng công nợ
- Đơn chờ xử lý
- Hàng sắp hết
- Batch sắp hết hạn
- Đại lý overdue
- Hoạt động kho
- Cảnh báo hệ thống
```

---

# 3. Layout đề xuất

```text
------------------------------------------------
| Doanh thu | Công nợ | Đơn chờ | Tồn kho |
------------------------------------------------

------------------------------------------------
| Hàng sắp hết hạn                     |
------------------------------------------------

------------------------------------------------
| Đơn cần xử lý                        |
------------------------------------------------

------------------------------------------------
| AI cảnh báo vận hành                 |
------------------------------------------------
```

---

# 4. Widgets quan trọng

---

## A. Đơn chờ duyệt

Hiển thị:

```text
- mã đơn
- đại lý
- giá trị đơn
- trạng thái công nợ
```

---

## B. Batch sắp hết hạn

Hiển thị:

```text
- sản phẩm
- batch
- HSD
- số lượng còn
```

---

## C. AI cảnh báo

Ví dụ:

```text
- THUOC-A bán rất nhanh
- Dealer B overdue 45 ngày
- LOT-002 sắp hết hạn
```

---

# 5. Actions

```text
- Approve order
- View dealer
- View inventory
- View reports
```

---

---

# 📄 02-order-review-screen.md

# MÀN HÌNH DUYỆT ĐƠN HÀNG

---

# 1. Mục tiêu

Cho phép sale/admin:

```text
- kiểm tra đơn
- kiểm tra công nợ
- kiểm tra tồn kho
- approve order
```

---

# 2. Layout đề xuất

```text
------------------------------------------------
| Thông tin đại lý                            |
------------------------------------------------

------------------------------------------------
| Công nợ hiện tại                            |
------------------------------------------------

------------------------------------------------
| Danh sách sản phẩm                          |
------------------------------------------------

------------------------------------------------
| Batch gợi ý xuất hàng                       |
------------------------------------------------

------------------------------------------------
| Actions                                     |
------------------------------------------------
```

---

# 3. Các thông tin cần hiển thị

---

## A. Dealer Info

```text
- tên đại lý
- khu vực
- hạn mức nợ
- công nợ hiện tại
- trạng thái
```

---

## B. Order Items

```text
- sản phẩm
- số lượng
- tồn kho
- batch gợi ý
```

---

## C. Batch Allocation

Ví dụ:

```text
THUOC-A
↓
LOT-001
HSD: 01/06/2026
SL: 20
```

---

# 4. Actions

```text
- Approve
- Reject
- Hold
- Edit quantity
```

---

# 5. Validations

```text
- không vượt công nợ
- không xuất batch hết hạn
- không vượt tồn kho
```

---

# 6. Warnings

Ví dụ:

```text
⚠ Dealer overdue 45 ngày
⚠ Batch sắp hết hạn
⚠ Tồn kho thấp
```

---

---

# 📄 03-inventory-screen.md

# MÀN HÌNH QUẢN LÝ KHO

---

# 1. Mục tiêu

Cho phép quản lý:

```text
- tồn kho
- batch
- hạn dùng
- vị trí hàng
```

---

# 2. Layout đề xuất

```text
------------------------------------------------
| Search sản phẩm                              |
------------------------------------------------

------------------------------------------------
| Danh sách tồn kho                            |
------------------------------------------------

------------------------------------------------
| Batch details                                |
------------------------------------------------

------------------------------------------------
| Inventory movements                          |
------------------------------------------------
```

---

# 3. Inventory List

Hiển thị:

```text
- sản phẩm
- tổng tồn
- batch count
- hàng sắp hết
- hàng sắp hết hạn
```

---

# 4. Batch Details

Ví dụ:

```text
LOT-001
HSD: 30/06/2026
SL: 200
Vị trí:
Dãy 01 / Kệ 02 / Ô 03
```

---

# 5. Actions

```text
- nhập kho
- chuyển vị trí
- điều chỉnh
- xem lịch sử
```

---

# 6. Warnings

```text
⚠ Batch sắp hết hạn
⚠ Tồn kho thấp
⚠ Batch blocked
```

---

---

# 📄 04-picking-screen.md

# MÀN HÌNH LẤY HÀNG

---

# 1. Mục tiêu

Giúp nhân viên kho:

```text
- biết cần lấy gì
- lấy ở đâu
- lấy bao nhiêu
```

---

# 2. Layout đề xuất

```text
------------------------------------------------
| Picking Task                                 |
------------------------------------------------

------------------------------------------------
| Danh sách sản phẩm cần lấy                   |
------------------------------------------------

------------------------------------------------
| Trạng thái picking                           |
------------------------------------------------
```

---

# 3. Picking Item

Ví dụ:

```text
THUOC-A

LOT-001
SL: 20

Vị trí:
Dãy 01 / Kệ 02 / Ô 03
```

---

# 4. Actions

```text
- Confirm picked
- Partial pick
- Report issue
```

---

# 5. Workflow

```text
Nhận picking task
↓
Đi lấy hàng
↓
Confirm picking
↓
Update status
```

---

# 6. Warnings

```text
⚠ Không đúng batch
⚠ Không đủ số lượng
⚠ Batch expired
```

---

---

# 📄 05-delivery-screen.md

# MÀN HÌNH GIAO HÀNG

---

# 1. Mục tiêu

Quản lý:

```text
- giao hàng
- trạng thái giao
- xác nhận giao
```

---

# 2. Layout đề xuất

```text
------------------------------------------------
| Delivery Info                                |
------------------------------------------------

------------------------------------------------
| Danh sách đơn giao                           |
------------------------------------------------

------------------------------------------------
| Proof of delivery                            |
------------------------------------------------
```

---

# 3. Thông tin giao hàng

```text
- đơn hàng
- đại lý
- địa chỉ
- người giao
- trạng thái
```

---

# 4. Delivery Proof

```text
- ảnh giao hàng
- chữ ký
- ghi chú
```

---

# 5. Actions

```text
- Start delivery
- Mark delivered
- Failed delivery
```

---

# 6. Rules

```text
- Delivered mới tăng công nợ
- Failed delivery phải có lý do
```

---

---

# 📄 06-smart-locator-screen.md

# MÀN HÌNH TÌM VỊ TRÍ HÀNG

---

# 1. Mục tiêu

Cho phép tìm nhanh:

```text
- hàng ở đâu
- batch nào
- còn bao nhiêu
```

---

# 2. Layout đề xuất

```text
------------------------------------------------
| Search sản phẩm                              |
------------------------------------------------

------------------------------------------------
| Kết quả tìm kiếm                             |
------------------------------------------------
```

---

# 3. Ví dụ hiển thị

```text
THUOC-A

Tổng tồn: 450
```

---

## Batch 1

```text
LOT-001
HSD: 30/06/2026
SL: 200

📍 Dãy 01 / Kệ 02 / Ô 03
```

---

## Batch 2

```text
LOT-002
HSD: 31/12/2026
SL: 250

📍 Dãy 03 / Kệ 01 / Ô 01
```

---

# 4. Actions

```text
- Search
- View movements
- View batch details
```

---

# 5. Nâng cấp tương lai

```text
- Barcode scanner
- QR vị trí
- Mobile picking
- AI đề xuất vị trí hàng
```

---

---

# 📄 07-dealer-portal.md

# CỔNG THÔNG TIN ĐẠI LÝ

---

# 1. Mục tiêu

Cho phép đại lý:

```text
- xem sản phẩm
- đặt hàng
- xem công nợ
- theo dõi đơn hàng
```

---

# 2. Các màn hình chính

```text
- Login
- Dashboard
- Place Order
- Order History
- Debt Overview
- Reorder
- Promotions
- Support
```

---

# 3. Dealer Dashboard

Hiển thị:

```text
- công nợ hiện tại
- đơn gần đây
- khuyến mãi
- sản phẩm bán chạy
```

---

# 4. Place Order

Cho phép:

```text
- tìm sản phẩm
- thêm giỏ hàng
- đặt hàng
```

---

# 5. Debt Overview

Hiển thị:

```text
- tổng công nợ
- overdue
- lịch sử thanh toán
```

---

# 6. Reorder

```text
Đặt lại đơn cũ
→ nhanh hơn
```

---

# 7. Support

```text
- chat sale
- hotline
- yêu cầu hỗ trợ
```

---

# 8. UX Goals

Dealer phải cảm thấy:

```text
- dễ dùng
- nhanh
- rõ ràng
- không cần biết công nghệ
```