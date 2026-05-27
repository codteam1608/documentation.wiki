# 02-workflows

> Tài liệu mô tả:
>
> - Hệ thống vận hành như thế nào
> - Dữ liệu đi qua các bước ra sao
> - Các trạng thái thay đổi như thế nào
> - Điều kiện kiểm tra ở từng bước
> - Các workflow quan trọng của business

---

# 📁 Cấu trúc tài liệu

```text
02-workflows/
│
├── 01-order-workflow.md
├── 02-inventory-workflow.md
├── 03-debt-workflow.md
├── 04-delivery-workflow.md
├── 05-dealer-workflow.md
└── 06-return-workflow.md
```

---

---

# 📄 01-order-workflow.md

# WORKFLOW ĐƠN HÀNG

---

# 1. Mục tiêu

Chuẩn hóa quy trình:

```text
Nhận order
→ duyệt đơn
→ giữ tồn kho
→ tạo danh sách lấy hàng
→ giao hàng
→ cập nhật công nợ
```

---

# 2. Workflow tổng thể

```text
Đại lý đặt hàng
↓
Sale nhập đơn
↓
Kiểm tra đại lý
↓
Kiểm tra công nợ
↓
Kiểm tra tồn kho
↓
Gợi ý lô hàng (FEFO)
↓
Duyệt đơn
↓
Giữ tồn kho
↓
Tạo danh sách lấy hàng
↓
Kho lấy hàng
↓
Đóng gói
↓
Giao hàng
↓
Xác nhận giao hàng
↓
Tăng công nợ
↓
Hoàn tất
```

---

# 3. Trạng thái đơn hàng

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

# 4. Kiểm tra trước khi duyệt đơn

## Bắt buộc kiểm tra

```text
- Đại lý có bị khóa không
- Có vượt hạn mức công nợ không
- Có đủ tồn kho không
- Batch có hợp lệ không
- Batch có hết hạn không
```

---

# 5. FEFO (Xuất lô gần hết hạn trước)

## Ví dụ

```text
LOT-001 → HSD 01/06/2026
LOT-002 → HSD 01/12/2026
```

Kết quả:

```text
LOT-001 phải được ưu tiên xuất trước
```

---

# 6. Sau khi duyệt đơn

Hệ thống phải:

```text
- Giữ tồn kho
- Khóa số lượng đã đặt
- Tạo picking task
- Gửi thông báo cho kho
```

---

# 7. Edge Cases (Tình huống đặc biệt)

---

## Không đủ hàng

```text
→ Không cho approve
```

---

## Đại lý vượt công nợ

```text
→ Chặn duyệt đơn
```

---

## Batch hết hạn

```text
→ Không được xuất
```

---

## Kho lấy thiếu hàng

```text
→ Cho phép partial pick
```

---

---

# 📄 02-inventory-workflow.md

# WORKFLOW QUẢN LÝ KHO

---

# 1. Mục tiêu

Kiểm soát:

```text
- tồn kho
- batch
- hạn dùng
- vị trí hàng
- biến động kho
```

---

# 2. Các loại biến động kho

```text
- nhập kho
- xuất kho
- trả hàng
- hàng hỏng
- điều chỉnh
- chuyển vị trí
```

---

# 3. Workflow nhập kho

```text
Nhập hàng
↓
Tạo batch
↓
Nhập hạn sử dụng
↓
Gán vị trí kho
↓
Cập nhật tồn kho
↓
Tạo lịch sử biến động
```

---

# 4. Workflow xuất kho

```text
Approve order
↓
Reserve inventory
↓
Generate picking task
↓
Kho lấy hàng
↓
Confirm picking
↓
Xuất kho
↓
Giảm tồn
↓
Tạo inventory movement
```

---

# 5. Workflow chuyển vị trí

```text
Chọn batch
↓
Chọn vị trí mới
↓
Confirm transfer
↓
Update warehouse location
↓
Lưu lịch sử
```

---

# 6. Smart Inventory Locator

## Mục tiêu

Cho phép tìm nhanh vị trí hàng.

---

## Ví dụ

```text
Search: THUOC-A

LOT-001
SL: 200
Vị trí:
Dãy 01 / Kệ 02 / Ô 03
```

---

# 7. Rules quan trọng

```text
- Không tồn âm
- Không sửa trực tiếp stock
- Mọi thay đổi phải có lịch sử
- Batch hết hạn không được xuất
```

---

---

# 📄 03-debt-workflow.md

# WORKFLOW CÔNG NỢ

---

# 1. Mục tiêu

Kiểm soát:

```text
- nợ hiện tại
- hạn mức nợ
- thanh toán
- overdue
```

---

# 2. Workflow phát sinh công nợ

```text
Đơn giao thành công
↓
Tạo debt entry
↓
Tăng công nợ đại lý
↓
Update debt ledger
```

---

# 3. Workflow thanh toán

```text
Nhập thanh toán
↓
Xác nhận thanh toán
↓
Giảm công nợ
↓
Update debt ledger
```

---

# 4. Workflow overdue

```text
Đến hạn thanh toán
↓
Kiểm tra debt
↓
Nếu chưa thanh toán
↓
Đánh dấu overdue
↓
Gửi cảnh báo
```

---

# 5. Rules quan trọng

```text
- Không sửa trực tiếp công nợ
- Mọi thay đổi phải có lịch sử
- Dealer vượt hạn mức → block approve
```

---

---

# 📄 04-delivery-workflow.md

# WORKFLOW GIAO HÀNG

---

# 1. Mục tiêu

Kiểm soát:

```text
- trạng thái giao hàng
- xác nhận giao hàng
- ảnh giao hàng
- thất bại giao hàng
```

---

# 2. Workflow giao hàng

```text
Đóng gói xong
↓
Tạo delivery
↓
Assign người giao
↓
Đang giao
↓
Đại lý nhận hàng
↓
Chụp ảnh / ký nhận
↓
Delivered
```

---

# 3. Proof of Delivery

## Có thể gồm

```text
- ảnh giao hàng
- chữ ký
- ghi chú
```

---

# 4. Failed Delivery

```text
Không giao được
↓
Đánh dấu failed
↓
Ghi lý do
↓
Tạo workflow xử lý tiếp
```

---

# 5. Rules quan trọng

```text
- Chỉ delivered mới tăng công nợ
- Delivery phải có lịch sử
```

---

---

# 📄 05-dealer-workflow.md

# WORKFLOW ĐẠI LÝ

---

# 1. Mục tiêu

Quản lý vòng đời đại lý.

---

# 2. Workflow đăng ký đại lý

```text
Dealer submit form
↓
Admin review
↓
Approve / Reject
↓
Create account
↓
Dealer active
```

---

# 3. Workflow block dealer

```text
Dealer overdue quá lâu
↓
Block dealer
↓
Không cho tạo đơn
```

---

# 4. Workflow inactive

```text
Dealer lâu không hoạt động
↓
Inactive
```

---

# 5. Rules quan trọng

```text
- Phone phải unique
- Dealer code auto generate
- Blocked dealer không được tạo order
```

---

---

# 📄 06-return-workflow.md

# WORKFLOW HÀNG TRẢ

---

# 1. Mục tiêu

Quản lý:

```text
- hàng trả
- hàng lỗi
- hàng hỏng
```

---

# 2. Workflow trả hàng

```text
Dealer báo trả hàng
↓
Admin review
↓
Kiểm tra tình trạng hàng
↓
Approve return
↓
Nhập lại kho hoặc hủy
↓
Điều chỉnh công nợ
```

---

# 3. Trường hợp hàng hỏng

```text
Không nhập lại kho
↓
Move to damaged inventory
```

---

# 4. Rules quan trọng

```text
- Return phải có lịch sử
- Không tự tăng stock thủ công
- Damaged inventory phải track riêng
```