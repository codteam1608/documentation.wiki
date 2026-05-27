# DEBT MODULE — SYSTEM MEMORY BOARD (TIẾNG VIỆT)

> Dựa trên wireframe: Debt Management MVP · Tư duy kiến trúc AI-native

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Công nợ |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Theo dõi công nợ, giám sát hạn mức, xử lý thanh toán |
| Người dùng chính | Kế toán / Trưởng kinh doanh / Quản trị |
| Ưu tiên | Chính xác thời gian thực (tiền bạc) |
| Phong cách UX | Dẫn dắt bằng cảnh báo · Lọc nhanh · Hành động trong Drawer |

---

# 2. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Đại lý | Khách hàng có quan hệ tín dụng |
| Số dư công nợ | Số tiền chưa thanh toán hiện tại |
| Hạn mức tín dụng | Số nợ tối đa được phép |
| Hạn mức khả dụng | Hạn mức − Công nợ hiện tại |
| Nhóm quá hạn | Phân loại theo số ngày quá hạn |
| Thanh toán | Giao dịch làm giảm công nợ |
| Hoá đơn | Giao dịch làm tăng công nợ |
| Ảnh chụp nhanh công nợ | Trạng thái công nợ tại thời điểm |
| Cảnh báo | Thông báo nghiệp vụ |

---

# 3. MÁY TRẠNG THÁI CÔNG NỢ

## Trạng thái Công nợ (dựa trên số ngày quá hạn)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   HIỆN TẠI          →      QUÁ HẠN 1-30    →      QUÁ HẠN 31-60        │
│   (0 ngày)                 (cảnh báo)              (nguy kịch)          │
│       │                        │                       │                │
│       │                        │                       ↓                │
│       │                        │               QUÁ HẠN 61-90           │
│       │                        │               (nghiêm trọng)           │
│       │                        │                       │                │
│       ↓                        ↓                       ↓                │
│   BÌNH THƯỜNG            CẢNH BÁO              KHẨN CẤP                │
│   (xanh)                 (vàng)                (đỏ)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘