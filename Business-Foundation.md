# 01-business

> Business Foundation  
> Tài liệu nền tảng giúp Founder + Dev + AI hiểu:
>
> - Business đang vận hành như thế nào
> - Hệ thống cần giải quyết vấn đề gì
> - Những luật nào KHÔNG được vi phạm
> - Các đối tượng chính của hệ thống

---

# 📁 Cấu trúc tài liệu

```text
01-business/
│
├── 01-system-overview.md
├── 02-business-rules.md
└── 03-business-entities.md
```

---

---

# 📄 01-system-overview.md

# HỆ THỐNG VẬN HÀNH PHÂN PHỐI THUỐC BVTV

---

# 1. Tổng quan

Đây KHÔNG phải website bán hàng thông thường.

Đây là:

```text
Distribution Operating System
(Hệ thống vận hành phân phối)
```

Mục tiêu chính:

- Số hóa toàn bộ vận hành
- Kiểm soát tồn kho realtime
- Kiểm soát công nợ realtime
- Quản lý batch & hạn sử dụng
- Chuẩn hóa workflow kho
- Giảm thất thoát hàng hóa
- Tăng tốc xử lý đơn hàng
- Mở rộng mạng lưới đại lý
- Xây nền tảng AI hỗ trợ vận hành

---

# 2. Thực trạng hiện tại

## Workflow hiện tại

```text
Đại lý gọi điện
↓
Ghi giấy tay
↓
Kho tự nhớ vị trí hàng
↓
Xuất giấy tay
↓
Giao hàng
↓
Tính công nợ bằng tay
```

---

# 3. Các vấn đề hiện tại

| Vấn đề | Hậu quả |
|---|---|
| Quản lý bằng giấy | Dễ sai sót |
| Không biết tồn kho realtime | Bán vượt tồn |
| Không quản lý batch | Xuất sai lô |
| Không kiểm soát hạn dùng | Hàng hết hạn |
| Công nợ tính thủ công | Sai công nợ |
| Kho nhớ bằng đầu | Khó scale |
| Không có dữ liệu | Không phân tích được |

---

# 4. Workflow mong muốn

## Sau khi có hệ thống

```text
Sale nhận order
↓
Nhập hệ thống
↓
Kiểm tra tồn kho
↓
Kiểm tra công nợ
↓
Hệ thống gợi ý batch xuất
↓
Generate picking task
↓
Kho đi lấy hàng
↓
Đóng gói
↓
Giao hàng
↓
Xác nhận giao hàng
↓
Tự cập nhật công nợ
```

---

# 5. Kiến trúc hệ thống

```text
WordPress
│
├── WooCommerce
│   ├── Products
│   ├── Orders
│   ├── Customers
│   ├── Pricing
│   └── APIs
│
├── Plugin quản lý phân phối
│   ├── Kho
│   ├── Batch
│   ├── FEFO
│   ├── Công nợ
│   ├── Picking
│   ├── Delivery
│   ├── Reports
│   └── AI Assistant
│
├── Website công khai
│
└── Dealer Portal
```

---

# 6. Vai trò từng thành phần

| Thành phần | Vai trò |
|---|---|
| WordPress | Framework hệ thống |
| WooCommerce | Quản lý sản phẩm & đơn hàng cơ bản |
| Plugin custom | Toàn bộ nghiệp vụ phân phối |
| Dealer Portal | Frontend dành cho đại lý |
| Admin | Khu vực vận hành nội bộ |

---

# 7. Các khu vực chính của hệ thống

---

## A. Website công khai

```text
- Danh mục sản phẩm
- Giới thiệu công ty
- Đăng ký đại lý
- Liên hệ
```

---

## B. Dealer Portal

```text
- Đăng nhập
- Dashboard
- Đặt hàng
- Xem công nợ
- Xem lịch sử đơn
- Đặt lại đơn cũ
- Khuyến mãi
- Hỗ trợ
```

---

## C. Internal Operations

```text
- Quản lý kho
- Duyệt đơn
- Picking
- Delivery
- Công nợ
- Báo cáo
```

---

# 8. Triết lý vận hành

Hệ thống phải:

- Workflow rõ ràng
- Dữ liệu rõ ràng
- Có lịch sử thay đổi
- Dễ kiểm tra
- Dễ đào tạo
- Dễ mở rộng
- AI-friendly

---

# 9. Mục tiêu dài hạn

```text
Founder
+
Dev
+
AI
↓
Xây hệ thống vận hành thông minh
↓
Mở rộng mạng lưới đại lý
↓
Scale business
```

---

---

# 📄 02-business-rules.md

# BUSINESS RULES

> Đây là các luật QUAN TRỌNG NHẤT của hệ thống.  
> Dev không được build logic vi phạm các rule này.

---

# 1. Inventory Rules

---

## BR-INV-001 — Không cho tồn kho âm

```text
Không đủ hàng
→ không được approve order
```

---

## BR-INV-002 — Mọi thay đổi tồn kho phải có lịch sử

```text
Không update stock trực tiếp
```

---

## BR-INV-003 — Ledger bất biến

```text
Không sửa movement cũ
Chỉ được tạo movement mới
```

---

## BR-INV-004 — Không cho xuất hàng hết hạn

```text
Expired batch
→ blocked
```

---

## BR-INV-005 — FEFO bắt buộc

```text
Lô gần hết hạn
→ phải xuất trước
```

---

# 2. Debt Rules

---

## BR-DEBT-001 — Mọi thay đổi công nợ phải có lịch sử

```text
Không sửa trực tiếp debt
```

---

## BR-DEBT-002 — Vượt hạn mức nợ

```text
Dealer vượt credit limit
→ không được approve order
```

---

## BR-DEBT-003 — Dealer blocked

```text
Dealer bị block
→ không được tạo đơn
```

---

# 3. Order Rules

---

## BR-ORDER-001 — Trước khi approve order phải check

```text
- dealer status
- debt
- inventory
- batch validity
```

---

## BR-ORDER-002 — Approve order

```text
Approve order
→ reserve inventory
→ generate picking task
```

---

# 4. Warehouse Rules

---

## BR-WH-001 — Picking phải đúng

```text
- đúng batch
- đúng số lượng
- đúng vị trí
```

---

## BR-WH-002 — Không pick expired batch

```text
Expired batch
→ blocked
```

---

# 5. Audit Rules

---

## BR-AUDIT-001 — Mọi hành động quan trọng phải có log

Ví dụ:

```text
- approve order
- inventory adjustment
- debt adjustment
- delete actions
```

---

## BR-AUDIT-002 — Không xóa lịch sử

```text
History must be immutable
```

---

---

# 📄 03-business-entities.md

# BUSINESS ENTITIES

> Các đối tượng chính của business.

---

# 1. Dealer (Đại lý)

---

## Ý nghĩa

Đại lý là khách hàng mua sỉ.

---

## Lifecycle

```text
Tiềm năng
↓
Đăng ký
↓
Active
↓
Inactive / Blocked
```

---

## Core Data

```text
- code
- name
- phone
- address
- province
- district
- credit limit
- payment terms
- current debt
- sales rep
- status
```

---

# 2. Product (Sản phẩm)

---

## Ý nghĩa

Thuốc BVTV được phân phối.

---

## Core Data

```text
- SKU
- name
- category
- unit
- pricing
- status
```

---

# 3. Batch (Lô hàng)

---

## Ý nghĩa

Mỗi lần nhập hàng tạo một batch riêng.

---

## Core Data

```text
- batch code
- product
- expiry date
- quantity
- warehouse location
- status
```

---

# 4. Inventory Movement

---

## Ý nghĩa

Lịch sử thay đổi tồn kho.

---

## Movement Types

```text
- import
- export
- return
- damaged
- adjustment
- transfer
```

---

# 5. Order

---

## Ý nghĩa

Đơn hàng từ đại lý.

---

## Lifecycle

```text
Draft
↓
Pending
↓
Approved
↓
Picking
↓
Packed
↓
Delivering
↓
Delivered
↓
Completed
```

---

## Core Data

```text
- dealer
- items
- quantities
- batch allocations
- delivery info
- debt impact
- statuses
```

---

# 6. Picking Task

---

## Ý nghĩa

Danh sách lấy hàng cho kho.

---

## Core Data

```text
- product
- batch
- quantity
- location
- picker
- status
```

---

# 7. Delivery

---

## Ý nghĩa

Thông tin giao hàng.

---

## Core Data

```text
- order
- driver
- delivery status
- delivery proof
- delivery time
```

---

# 8. Debt Entry

---

## Ý nghĩa

Lịch sử thay đổi công nợ.

---

## Types

```text
- invoice
- payment
- adjustment
```

---

# 9. Warehouse Location

---

## Ý nghĩa

Vị trí vật lý trong kho.

---

## Example

```text
Dãy 01
→ Kệ 02
→ Ô 03
```

---

# 10. AI Alert

---

## Ý nghĩa

Cảnh báo hỗ trợ vận hành.

---

## Examples

```text
- hàng sắp hết
- batch sắp hết hạn
- đại lý nợ quá hạn
- sản phẩm bán nhanh
```