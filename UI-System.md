# MODULE 1: DASHBOARD (Màn hình chính)

## Tổng quan hôm nay

Hiển thị các chỉ số tổng quan:

- Tổng nợ
- Tổng quá hạn
- Đơn chờ duyệt
- Sản phẩm sắp hết hạn sử dụng

## Cảnh báo quan trọng

Danh sách cảnh báo:

- Đại lý quá hạn nợ
- Đại lý sắp đầy hạn mức
- Sản phẩm sắp hết hạn trong 30 ngày
- Đơn hàng chờ xử lý quá 24 giờ

## Hoạt động gần đây

Hiển thị 10 giao dịch gần nhất:

- Đơn hàng mới
- Thanh toán
- Trả hàng

## Biểu đồ (Tùy chọn)

- Doanh thu 7 ngày gần nhất
- Top 5 đại lý nợ nhiều nhất

---

# MODULE 2: ĐẠI LÝ

## Màn hình danh sách

### Thanh công cụ

- Tìm kiếm theo:
  - Tên đại lý
  - Số điện thoại
- Nút: **+ Thêm đại lý**

### Danh sách đại lý

Mỗi dòng hiển thị:

| Trường | Mô tả |
|----------|----------|
| Tên đại lý | Tên đại lý |
| SĐT | Số điện thoại |
| Nợ / Hạn mức | Thanh tiến trình |
| Trạng thái | ● Hoạt động / 🔴 Tạm dừng / ⛔ Chặn |

> Nhấn vào đại lý để mở trang chi tiết.

---

## Trang chi tiết đại lý

### Thông tin chung

Hiển thị:

- Tên đại lý
- Số điện thoại
- Địa chỉ
- Nợ / Hạn mức
  - Giá trị số
  - Thanh tiến trình

### Hành động nhanh

| Nút | Chức năng |
|------|------|
| 📦 Gửi hàng | Chuyển sang tạo đơn hàng và tự động chọn đại lý |
| 💰 Thu tiền | Mở popup thu tiền |
| 🔄 Nhận trả hàng | Chuyển sang màn hình trả hàng |

---

### Tab: Tổng quan

Hiển thị dòng thời gian giao dịch:

- Đơn hàng
- Thu tiền
- Trả hàng

---

### Tab: Hàng đang gửi

Hiển thị:

- Kho ảo của đại lý
- Danh sách sản phẩm đang gửi
- Cảnh báo hạn sử dụng

---

### Tab: Sổ nợ

Hiển thị:

- Lịch sử công nợ
- Sao kê công nợ

Nút:

- Thu tiền

---

### Tab: Đơn hàng

Danh sách đơn hàng của đại lý.

---

### Góc phải trên

- Nút **Sửa**
- Nút **Chặn / Tạm dừng**

---

# MODULE 3: SỔ NỢ

*(Tên cũ: Công nợ)*

## Màn hình chính

### Tổng quan

Hiển thị:

- Tổng nợ
- Tổng quá hạn
- Số đại lý sắp đầy hạn mức

### Bộ lọc

- Tất cả
- Quá hạn
- Sắp đầy hạn mức
- Bình thường

### Danh sách đại lý

| Trường | Mô tả |
|----------|----------|
| Tên đại lý | Tên đại lý |
| SĐT | Số điện thoại |
| Nợ / Hạn mức | Thanh tiến trình + % |
| Quá hạn | Số ngày quá hạn |

> Nhấn vào đại lý sẽ mở Module Đại lý và chuyển tới tab **Sổ nợ**.

### Góc phải trên

Nút:

- Lịch sử thanh toán

Hiển thị toàn bộ giao dịch thu tiền.

---

# MODULE 4: ĐƠN HÀNG

## Màn hình danh sách

### Bộ lọc trạng thái

- Tất cả
- Chờ duyệt
- Đang lấy hàng
- Đang giao
- Đã giao
- Hủy

### Hành động

- Nút **+ Tạo đơn mới**

---

## Danh sách đơn hàng

Mỗi dòng hiển thị:

| Trường | Mô tả |
|----------|----------|
| Mã đơn hàng | Mã đơn |
| Đại lý | Tên đại lý |
| Tổng tiền | Giá trị đơn |
| Loại xuất | Bán hết / Ký gửi |
| Trạng thái | Hiển thị màu trạng thái |

### Loại xuất

- Bán hết *(Mặc định)*
- Ký gửi

---

# Workflow Đơn Hàng

```text
Tạo đơn (WooCommerce)
       │
       ▼
   Chờ duyệt
       │
       ├── Hủy
       │       ▼
       │      Hủy
       │
       └── Duyệt & Xuất kho
                │
                ├── Xuất đủ
                │      ▼
                │   Đang giao
                │      ▼
                │ Xác nhận đã giao
                │      ▼
                │    Đã giao
                │
                └── Xuất một phần
                       │
                       ▼
                    Đang giao
                       ▼
                 Xác nhận đã giao
                       ▼
                    Đã giao
```

---

## Trạng thái đơn hàng

### Chờ duyệt

Các hành động:

- Duyệt & Xuất kho
- Xuất một phần
- Hủy

### Duyệt & Xuất kho

Ý nghĩa:

- Admin đã kiểm tra kho
- Hàng đủ số lượng
- Xác nhận xuất kho

Kết quả:

- Chuyển sang trạng thái **Đang giao**

---

### Xuất một phần

Ý nghĩa:

- Kho không đủ hàng
- Chỉ xuất được một phần số lượng

Kết quả:

- Chuyển sang trạng thái **Đang giao**

---

### Hủy

Ý nghĩa:

- Admin từ chối đơn hàng

Kết quả:

- Chuyển sang trạng thái **Hủy**

---

### Đang giao

Hành động:

- Xác nhận đã giao

Kết quả:

- Hệ thống bắt đầu cập nhật công nợ
- Chuyển sang trạng thái **Đã giao**

---

### Đã giao

Kết quả:

- Tự động cập nhật công nợ
- Đồng bộ trạng thái WooCommerce:

```text
Processing
      ▼
Complete
      ▼
Hoàn tất
```

---

### Hủy

Kết quả:

- Đồng bộ trạng thái WooCommerce thành:

```text
Cancelled
```