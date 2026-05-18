# 01-business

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
Hệ thống vận hành phân phối
```

Mục tiêu chính:

- Số hóa toàn bộ vận hành
- Kiểm soát tồn kho theo thời gian thực
- Kiểm soát công nợ theo thời gian thực
- Quản lý lô hàng & hạn sử dụng
- Chuẩn hóa quy trình kho
- Giảm thất thoát hàng hóa
- Tăng tốc xử lý đơn hàng
- Mở rộng mạng lưới đại lý
- Xây nền tảng AI hỗ trợ vận hành

---

# 2. Thực trạng hiện tại

## Quy trình hiện tại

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
| Không quản lý lô hàng | Xuất sai lô |
| Không kiểm soát hạn dùng | Hàng hết hạn |
| Công nợ tính thủ công | Sai công nợ |
| Kho nhớ bằng đầu | Khó mở rộng |
| Không có dữ liệu | Không phân tích được |

---

# 4. Quy trình mong muốn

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
Hệ thống gợi ý lô xuất
↓
Tạo danh sách lấy hàng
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
│   ├── Sản phẩm
│   ├── Đơn hàng
│   ├── Khách hàng
│   ├── Giá bán
│   └── API hệ thống
│
├── Plugin quản lý phân phối
│   ├── Quản lý kho
│   ├── Quản lý lô hàng
│   ├── FEFO (xuất lô gần hết hạn trước)
│   ├── Quản lý công nợ
│   ├── Quy trình lấy hàng
│   ├── Quy trình giao hàng
│   ├── Báo cáo
│   └── AI hỗ trợ vận hành
│
├── Website công khai
│
└── Cổng thông tin đại lý
```

---

# 6. Vai trò từng thành phần

| Thành phần | Vai trò |
|---|---|
| WordPress | Nền tảng hệ thống |
| WooCommerce | Quản lý sản phẩm & đơn hàng cơ bản |
| Plugin custom | Toàn bộ nghiệp vụ phân phối |
| Cổng đại lý | Giao diện dành cho đại lý |
| Khu vực Admin | Vận hành nội bộ |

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

## B. Cổng thông tin đại lý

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

## C. Khu vực vận hành nội bộ

```text
- Quản lý kho
- Duyệt đơn
- Lấy hàng
- Giao hàng
- Công nợ
- Báo cáo
```

---

# 8. Triết lý vận hành

Hệ thống phải:

- Quy trình rõ ràng
- Dữ liệu rõ ràng
- Có lịch sử thay đổi
- Dễ kiểm tra
- Dễ đào tạo
- Dễ mở rộng
- Dễ tích hợp AI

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

# LUẬT VẬN HÀNH HỆ THỐNG

> Đây là các luật QUAN TRỌNG NHẤT của hệ thống.  
> Dev không được build logic vi phạm các rule này.

---

# 1. Luật tồn kho

---

## BR-INV-001 — Không cho tồn kho âm

```text
Không đủ hàng
→ không được duyệt đơn
```

---

## BR-INV-002 — Mọi thay đổi tồn kho phải có lịch sử

```text
Không update trực tiếp số tồn
```

---

## BR-INV-003 — Sổ tồn kho là bất biến

```text
Không sửa lịch sử cũ
Chỉ được tạo lịch sử mới
```

---

## BR-INV-004 — Không cho xuất hàng hết hạn

```text
Lô hết hạn
→ không được xuất
```

---

## BR-INV-005 — FEFO bắt buộc

```text
Lô gần hết hạn
→ phải xuất trước
```

---

# 2. Luật công nợ

---

## BR-DEBT-001 — Mọi thay đổi công nợ phải có lịch sử

```text
Không sửa trực tiếp công nợ
```

---

## BR-DEBT-002 — Vượt hạn mức nợ

```text
Đại lý vượt hạn mức công nợ
→ không được duyệt đơn
```

---

## BR-DEBT-003 — Đại lý bị khóa

```text
Đại lý bị block
→ không được tạo đơn
```

---

# 3. Luật đơn hàng

---

## BR-ORDER-001 — Trước khi duyệt đơn phải kiểm tra

```text
- trạng thái đại lý
- công nợ
- tồn kho
- lô hàng
```

---

## BR-ORDER-002 — Duyệt đơn hàng

```text
Duyệt đơn
→ giữ tồn kho
→ tạo danh sách lấy hàng
```

---

# 4. Luật kho

---

## BR-WH-001 — Lấy hàng phải đúng

```text
- đúng lô
- đúng số lượng
- đúng vị trí
```

---

## BR-WH-002 — Không lấy hàng hết hạn

```text
Lô hết hạn
→ bị chặn
```

---

# 5. Luật kiểm tra lịch sử

---

## BR-AUDIT-001 — Hành động quan trọng phải có log

Ví dụ:

```text
- duyệt đơn
- chỉnh kho
- chỉnh công nợ
- xóa dữ liệu
```

---

## BR-AUDIT-002 — Không được xóa lịch sử

```text
Lịch sử phải được lưu lại
```

---

---

# 📄 03-business-entities.md

# CÁC ĐỐI TƯỢNG CHÍNH CỦA HỆ THỐNG

---

# 1. Đại lý

---

## Ý nghĩa

Đại lý là khách hàng mua sỉ.

---

## Vòng đời

```text
Tiềm năng
↓
Đăng ký
↓
Hoạt động
↓
Ngưng hoạt động / Bị khóa
```

---

## Dữ liệu chính

```text
- mã đại lý
- tên đại lý
- số điện thoại
- địa chỉ
- tỉnh/thành
- quận/huyện
- hạn mức công nợ
- thời gian được nợ
- công nợ hiện tại
- sale phụ trách
- trạng thái
```

---

# 2. Sản phẩm

---

## Ý nghĩa

Thuốc BVTV được phân phối.

---

## Dữ liệu chính

```text
- mã sản phẩm
- tên sản phẩm
- danh mục
- đơn vị tính
- giá bán
- trạng thái
```

---

# 3. Lô hàng

---

## Ý nghĩa

Mỗi lần nhập hàng tạo một lô riêng.

---

## Dữ liệu chính

```text
- mã lô
- sản phẩm
- hạn sử dụng
- số lượng
- vị trí kho
- trạng thái
```

---

# 4. Biến động kho

---

## Ý nghĩa

Lịch sử thay đổi tồn kho.

---

## Loại biến động

```text
- nhập kho
- xuất kho
- trả hàng
- hàng hỏng
- điều chỉnh
- chuyển vị trí
```

---

# 5. Đơn hàng

---

## Ý nghĩa

Đơn hàng từ đại lý.

---

## Vòng đời

```text
Nháp
↓
Chờ duyệt
↓
Đã duyệt
↓
Đang lấy hàng
↓
Đã đóng gói
↓
Đang giao
↓
Đã giao
↓
Hoàn tất
```

---

## Dữ liệu chính

```text
- đại lý
- sản phẩm
- số lượng
- lô xuất
- thông tin giao hàng
- công nợ phát sinh
- trạng thái
```

---

# 6. Danh sách lấy hàng

---

## Ý nghĩa

Danh sách để kho đi lấy hàng.

---

## Dữ liệu chính

```text
- sản phẩm
- lô hàng
- số lượng
- vị trí
- nhân viên lấy hàng
- trạng thái
```

---

# 7. Giao hàng

---

## Ý nghĩa

Thông tin giao hàng.

---

## Dữ liệu chính

```text
- đơn hàng
- người giao
- trạng thái giao
- ảnh xác nhận
- thời gian giao
```

---

# 8. Công nợ

---

## Ý nghĩa

Lịch sử thay đổi công nợ.

---

## Loại công nợ

```text
- phát sinh hóa đơn
- thanh toán
- điều chỉnh
```

---

# 9. Vị trí kho

---

## Ý nghĩa

Vị trí vật lý trong kho.

---

## Ví dụ

```text
Dãy 01
→ Kệ 02
→ Ô 03
```

---

# 10. AI cảnh báo

---

## Ý nghĩa

AI hỗ trợ vận hành.

---

## Ví dụ

```text
- hàng sắp hết
- lô sắp hết hạn
- đại lý nợ quá hạn
- sản phẩm bán nhanh
```