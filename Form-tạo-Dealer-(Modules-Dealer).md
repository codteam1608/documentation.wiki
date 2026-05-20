``# Tạo Đại Lý Mới

## Flow thực tế

```text
Distribution System
→ Dealers
→ Thêm đại lý
```

---

# Form tạo đại lý

## 1. Thông tin đại lý

| Field | Giá trị ví dụ |
|---|---|
| Tên đại lý (*) | Nhà thuốc Chú Sĩ |
| Người đặt hàng | Chú Sĩ |
| Số điện thoại đặt hàng (*) | 0123456789 |
| Địa chỉ giao hàng | Xã Nghĩa Lạc |
| Tỉnh / Thành phố | Nghệ An |

---

## 2. Đăng nhập hệ thống

| Field | Giá trị ví dụ |
|---|---|
| Tên đăng nhập | 0123456789 |
| Mật khẩu | Auto Generate |
| Trạng thái hoạt động | Hoạt động |

---

## 3. Công nợ & thanh toán

| Field | Giá trị ví dụ |
|---|---|
| Cho phép mua công nợ? | Có |
| Hạn mức công nợ | 5,000,000 VNĐ |
| Số ngày thanh toán | 30 ngày |
| Cho phép vượt hạn mức? | Không |

---

## 4. Giá & giao hàng

| Field | Giá trị ví dụ |
|---|---|
| Mức giá bán | Giá nhà thuốc |
| Ghi chú giao hàng | Giao giờ hành chính |

---

# Actions

```text
[ Lưu đại lý ]

[ Lưu & tạo đơn hàng ]

[ Hủy ]
```

---

# Sau khi click: "Lưu & tạo đơn hàng"

Hệ thống tự động:

```text
✓ Tạo WordPress User
✓ Gán role Customer
✓ Gán role Dealer
✓ Tạo Dealer Profile
✓ Khởi tạo công nợ
✓ Gán mức giá bán
✓ Chuyển sang màn hình tạo đơn WooCommerce
```

---

# Kết quả

WooCommerce Order Screen tự động:

```text
✓ Chọn Dealer
✓ Load thông tin công nợ
✓ Load mức giá bán
✓ Load lịch sử mua hàng
✓ Áp giá Dealer tự động
```

---

# Ví dụ thực tế

```text
"Alo em, anh Sĩ lấy 50 Factac nhé"
```

Admin chỉ cần:

```text
1. Tạo Dealer
2. Click "Lưu & tạo đơn hàng"
3. Add sản phẩm
4. Save Order
```

Plugin tự xử lý:

```text
✓ Pricing
✓ Debt validation
✓ Inventory validation
✓ FEFO allocation
✓ Reserve inventory
✓ Picking workflow
✓ Delivery workflow
```
