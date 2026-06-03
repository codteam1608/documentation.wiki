# MODULE ĐẠI LÝ

## 1. Màn hình danh sách

```text
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│  ĐẠI LÝ                                                              [+ Thêm đại lý]     │
│                                                                                          │
│  🔍 Tìm theo tên hoặc số điện thoại...                                                  │
│                                                                                          │
│  Trạng thái: [● Tất cả (15)] [🟢 Hoạt động (10)] [⚪ Chưa kích hoạt (2)] [⛔ Bị chặn (3)] │
│  Cảnh báo:  [🔴 Quá hạn (2)] [🔵 Sắp đến hạn (3)] [🟠 Gần hết hạn mức (3)]              │
│                                                                                          │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐  │
│  │ Tên / SĐT          │ Công nợ              │ Cảnh báo              │ Trạng thái   │  │
│  │                    │                      │                       │ [⋯]          │  │
│  ├────────────────────┼──────────────────────┼───────────────────────┼──────────────┤  │
│  │ Trần Văn B         │ 48.000.000           │ 🔴 Quá hạn (15 ngày)  │ 🟢 Hoạt động │  │
│  │ 091xxxxxxx         │ █████████░ 96%       │ 🟠 Gần hết hạn mức    │ [⋯]          │  │
│  │                    │ 48tr/50tr            │                       │              │  │
│  ├────────────────────┼──────────────────────┼───────────────────────┼──────────────┤  │
│  │ Nguyễn Văn A       │ 35.000.000           │ 🔵 Sắp đến hạn (3 ngày)│ 🟢 Hoạt động │  │
│  │ 090xxxxxxx         │ ████████░░░░ 70%     │                       │ [⋯]          │  │
│  │                    │ 35tr/50tr            │                       │              │  │
│  ├────────────────────┼──────────────────────┼───────────────────────┼──────────────┤  │
│  │ Lê Văn C           │ 30.000.000           │                       │ ⛔ Bị chặn    │  │
│  │ 092xxxxxxx         │ ██████████ 100%      │                       │ [⋯]          │  │
│  │                    │ 30tr/30tr            │                       │              │  │
│  ├────────────────────┼──────────────────────┼───────────────────────┼──────────────┤  │
│  │ Nguyễn Văn E       │ 0                    │                       │ ⚪ Chưa k.hoạt│  │
│  │ 094xxxxxxx         │ ░░░░░░░░░░░░ 0%      │                       │ [⋯]          │  │
│  │                    │ 0/20tr               │                       │              │  │
│  └────────────────────┴──────────────────────┴───────────────────────┴──────────────┘  │
│                                                                                          │
│  Hiển thị 1-4 của 15 đại lý                                        [← Trước] [1] →      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Nguyên tắc:**

- Nhấn vào tên đại lý → Vào trang chi tiết.
- Không có nút [Xem] thừa thãi.


## Chi Tiết

| Thông tin | Danh sách | Trang chi tiết |
|-----------|-----------|----------------|
| Tên, SĐT | ✅ | ✅ |
| Công nợ, Hạn mức | ✅ | ✅ |
| Cảnh báo (Quá hạn, Sắp đến hạn, Gần hết HM) | ✅ | ✅ |
| Trạng thái (Hoạt động, Chặn, Chưa kích hoạt) | ✅ | ✅ |
| Có hàng gửi (số lượng, giá trị) | ❌ | ✅ Tab Hàng đang gửi |
| Số đơn hàng, tỉ lệ hủy | ❌ | ✅ Tab Đơn hàng |
| Lịch sử giao dịch | ❌ | ✅ Tab Tổng quan |
| Lý do chặn, lý do cảnh báo | ❌ | ✅ Cột phải |

## 2. Due Date được tạo ra như thế nào?

| Nghiệp vụ | Cách tạo Due Date |
|-----------|-------------------|
| Xuất kho (Bán hết) | Khi Admin nhấn **[Xuất kho]**, hệ thống tự động gán `due_date = TODAY + DEFAULT_CREDIT_DAYS`. |
| Chốt sổ ký gửi | Khi Admin nhấn **[Chốt sổ]**, hệ thống tự động gán `due_date = TODAY + DEFAULT_CREDIT_DAYS`. |
| Thu tiền | Không có Due Date (đây là giao dịch giảm nợ). |
| Trả hàng | Không có Due Date (đây là giao dịch giảm nợ). |

---

## 3. Cấu hình DEFAULT_CREDIT_DAYS

Đây là một tham số hệ thống, được cấu hình trong Settings, không phải trong code cứng.

| Tham số | Giá trị mặc định | Ý nghĩa |
|----------|----------|----------|
| DEFAULT_CREDIT_DAYS | 30 | Số ngày mặc định mà đại lý được phép nợ sau khi nhận hàng. |

Admin có thể thay đổi con số này trong Settings. Ví dụ: nếu muốn tất cả đại lý được nợ 45 ngày, họ đổi thành 45.

Mở rộng sau MVP: Mỗi đại lý có thể có `credit_days` riêng, ghi đè giá trị mặc định. Nhưng với MVP, một con số chung là đủ.

---

## 4. Logic xác định cảnh báo

```text
Với mỗi đại lý:
  │
  ├── Lấy tất cả khoản nợ chưa thanh toán
  │   (type = export/settlement, chưa được bù đắp hoàn toàn
  │    bởi payment/return)
  │
  ├── Nếu có khoản nào có due_date < TODAY:
  │   → Trạng thái = 🔴 Quá hạn
  │
  ├── Nếu không có khoản quá hạn,
  │   nhưng có khoản có due_date ≤ TODAY + 7:
  │   → Trạng thái = 🟡 Cần chú ý (Sắp đến hạn)
  │
  ├── Nếu không có khoản nào sắp đến hạn,
  │   nhưng current_credit / credit_limit > 0.9:
  │   → Trạng thái = 🟡 Cần chú ý (Gần hết hạn mức)
  │
  └── Nếu không có điều kiện nào ở trên:
      → Trạng thái = 🟢 Hoạt động
```

---

## 5. Cấu hình trong Settings

```text
┌──────────────────────────────────────────────────────────────┐
│  SETTINGS → TÀI CHÍNH                                        │
│                                                              │
│  Thời hạn thanh toán mặc định                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ [30] ngày                                              │  │
│  │                                                        │  │
│  │ Số ngày đại lý được phép nợ sau khi nhận hàng.         │  │
│  │ Hết thời gian này, khoản nợ sẽ được cảnh báo "Quá hạn".│  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  Cảnh báo sắp đến hạn                                        │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ [7] ngày trước khi đến hạn                             │  │
│  │                                                        │  │
│  │ Khoản nợ sắp đến hạn trong khoảng thời gian này        │  │
│  │ sẽ được cảnh báo "Sắp đến hạn".                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  Ngưỡng cảnh báo hạn mức                                    │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ [90]%                                                  │  │
│  │                                                        │  │
│  │ Khi đại lý sử dụng vượt ngưỡng này,                    │  │
│  │ sẽ được cảnh báo "Gần hết hạn mức".                    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  [Lưu thay đổi]                                             │
└──────────────────────────────────────────────────────────────┘
```

---

## Tổng kết

| Thành phần | Nguồn dữ liệu |
|------------|---------------|
| Ngày đến hạn (Due Date) | `credit_ledger.due_date` — tự động gán khi xuất kho hoặc chốt sổ. |
| Số ngày mặc định | `Settings → DEFAULT_CREDIT_DAYS` (mặc định: 30). |
| Số ngày cảnh báo sắp đến hạn | `Settings → WARNING_DAYS` (mặc định: 7). |
| Ngưỡng cảnh báo hạn mức | `Settings → CREDIT_LIMIT_WARNING_THRESHOLD` (mặc định: 90%). |
| Hạn mức từng đại lý | `agent_meta.credit_limit` — cấu hình khi thêm/sửa đại lý. |
---

## 2. Trang chi tiết đại lý — Trạng thái Hoạt động + Có hàng gửi

```text
┌──────────────────────────────────────────────────────────────────┐
│  ← Đại lý    NGUYỄN VĂN A                        [Sửa] [Chặn]  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────┬────────────────────────────┐│
│  │                                 │                            ││
│  │  Nguyễn Văn A                   │  NỢ HIỆN TẠI               ││
│  │  090xxxxxxx                     │  35.000.000đ               ││
│  │  123 Nguyễn Huệ, TP. Cần Thơ    │  Hạn mức: 50.000.000đ      ││
│  │  Nhóm giá: VIP (10%)            │  ████████░░░░░░ 70%        ││
│  │                                 │  Còn lại: 15.000.000đ      ││
│  │                                 │                            ││
│  ├─────────────────────────────────┤                            ││
│  │                                 │                            ││
│  │  [📦 Gửi hàng] [💰 Thu tiền]    │  HÀNG ĐANG GỬI             ││
│  │  [🔄 Nhận trả hàng]             │  5 sản phẩm — 35.000.000đ  ││
│  │                                 │  🔴 1 lô sắp hết hạn       ││
│  ├─────────────────────────────────┤                            ││
│  │                                 │                            ││
│  │  [Tổng quan] [Hàng đang gửi]    │                            ││
│  │  [Sổ nợ] [Đơn hàng]             │                            ││
│  │                                 │                            ││
│  ├─────────────────────────────────┤                            ││
│  │                                 │                            ││
│  │  ● 01/06  📦 Gửi hàng #DH001    │                            ││
│  │          15.000.000đ            │                            ││
│  │                                 │                            ││
│  │  ● 30/05  💰 Thu tiền mặt       │                            ││
│  │          10.000.000đ            │                            ││
│  │                                 │                            ││
│  │  ● 28/05  🔄 Nhận trả hàng      │                            ││
│  │          2 thùng (Hết date)     │                            ││
│  │                                 │                            ││
│  └─────────────────────────────────┴────────────────────────────┘│
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Trang chi tiết — Tab Hàng đang gửi

```text
┌──────────────────────────────────────────────────────────────────┐
│  ← Đại lý    NGUYỄN VĂN A                        [Sửa] [Chặn]  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [Tổng quan] [Hàng đang gửi] [Sổ nợ] [Đơn hàng]                 │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ Tổng giá trị: 35.000.000đ                                  │  │
│  │ ████████████████████████████░░░░░░ 80% An toàn              │  │
│  │ ████████░░░░░░░░░░░░░░░░░░░░░░░░ 20% Cần xử lý 🔴          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ 🔴 Có 1 lô cần trả về (đã hết hạn)                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Sản phẩm       SL      Ngày gửi  HSD           Giá trị  Trạng thái│
│  ───────────────────────────────────────────────────────────────── │
│  Filia 525SE    5 thùng  15/04     🔴 Hết hạn    2.500.000 [Trả về]│
│  (Lô L001)                                                       │
│                                                                  │
│  Amistar Top    10 thùng 20/05     🟢 20/12/2026 3.000.000 [Chốt sổ]│
│                                                                  │
│  Dipel 8L       2 thùng  20/05     🟢 15/08/2026 1.000.000 [Chốt sổ]│
│                                                                  │
│  Filia 525SE    8 thùng  01/06     🟢 15/08/2026 4.000.000 [Chốt sổ]│
│  (Lô L002)                                                       │
│  ───────────────────────────────────────────────────────────────── │
│  Tổng: 4 lô — 25 thùng — 10.500.000đ                              │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. Popup [Thu tiền]

```text
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  THU TIỀN — Nguyễn Văn A                                   │
│                                                            │
│  Nợ hiện tại: 35.000.000đ                                  │
│                                                            │
│  Số tiền thu: [__________] đ                               │
│  Ngày: [01/06/2026]                                        │
│  Ghi chú: [________________________]                       │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Sau khi thu: Nợ còn lại ______đ                     │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
│              [Hủy]              [Xác nhận]                  │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### Trường hợp số tiền thu lớn hơn công nợ

```text
┌────────────────────────────────────────────────────────────┐
│  ⚠️ Số tiền thu (60.000.000đ) vượt nợ hiện tại (35.000.000đ)│
│                                                            │
│  Bạn muốn xử lý thế nào?                                   │
│                                                            │
│  [Thu đúng 35.000.000đ]  [Thu toàn bộ 60.000.000đ]        │
│  (Nợ về 0)               (Ghi nhận trả trước 25.000.000đ) │
│                                                            │
│  [Quay lại]                                                │
└────────────────────────────────────────────────────────────┘
```

### Kết quả sau khi thu tiền

```text
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  ✅ THU TIỀN THÀNH CÔNG                                    │
│                                                            │
│  Đã thu: 10.000.000đ                                       │
│  Nợ trước: 35.000.000đ                                     │
│  Nợ sau: 25.000.000đ                                       │
│                                                            │
│  [Đóng]                                                    │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 5. Popup [Chặn đại lý]

```text
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  CHẶN ĐẠI LÝ — Nguyễn Văn A                                │
│                                                            │
│  Khi chặn: Không thể tạo đơn mới.                          │
│  Vẫn có thể thu tiền và nhận trả hàng.                     │
│                                                            │
│  Lý do: [________________________]                         │
│                                                            │
│              [Hủy]              [Xác nhận chặn]             │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 6. Trang chi tiết — Trạng thái Bị chặn

```text
┌──────────────────────────────────────────────────────────────────┐
│  ← Đại lý    LÊ VĂN C                             [Sửa] [Mở chặn]│
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ ⛔ ĐẠI LÝ NÀY ĐANG BỊ CHẶN                                 │  │
│  │                                                            │  │
│  │ Bị chặn từ: 15/05/2026                                     │  │
│  │ Lý do: Nợ quá hạn kéo dài                                  │  │
│  │                                                            │  │
│  │ ❌ Không thể tạo đơn hàng mới                              │  │
│  │ ✅ Vẫn có thể thu tiền                                     │  │
│  │ ✅ Vẫn có thể nhận trả hàng                                │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─────────────────────────────────┬────────────────────────────┐│
│  │                                 │                            ││
│  │  (Thông tin + Tabs như thường)  │  (Tài chính + Hàng gửi)   ││
│  │                                 │                            ││
│  │  [💰 Thu tiền]                  │                            ││
│  │  [🔄 Nhận trả hàng]             │                            ││
│  │  (Không có nút Gửi hàng)        │                            ││
│  │                                 │                            ││
│  └─────────────────────────────────┴────────────────────────────┘│
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 7. Trạng thái đặc biệt

### Empty State — Chưa có đại lý nào

```text
┌────────────────────────────────────────────────────────────┐
│                                                            │
│              👤 Chưa có đại lý nào                          │
│                                                            │
│         Bạn chưa thêm đại lý nào vào hệ thống.              │
│                                                            │
│              [+ Thêm đại lý đầu tiên]                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### Empty State — Không có kết quả lọc

```text
┌────────────────────────────────────────────────────────────┐
│                                                            │
│            ✅ Không có đại lý nào quá hạn                    │
│                                                            │
│       Tất cả đại lý đều đang thanh toán đúng hạn.           │
│                                                            │
│              [Xem tất cả đại lý]                             │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

# TỔNG KẾT NGUYÊN TẮC MODULE ĐẠI LÝ

## Điều hướng & hành động

| Thành phần | Có link? | Ghi chú |
|------------|-----------|----------|
| Tên đại lý trong danh sách | ✅ | Dẫn đến trang chi tiết |
| Card Nợ/Hạn mức | ❌ | Thông tin trạng thái, chỉ đọc |
| 3 nút hành động chính | ✅ | Gửi hàng → Woo Admin. Thu tiền → Popup. Nhận trả → Module Trả Hàng |
| Tab Hàng đang gửi — [Trả về] | ✅ | Mở popup xác nhận, tạo phiếu trả |
| Tab Hàng đang gửi — [Chốt sổ] | ✅ | Mở popup nhập số đã bán |
| Dòng thời gian | ❌ | Nhật ký, chỉ đọc |
| Tab Đơn hàng — Mã đơn | ✅ | Dẫn đến Module Đơn Hàng, trang chi tiết đơn |

## Hành động theo trạng thái

| Trạng thái | Hành động hiển thị |
|------------|-------------------|
| Hoạt động | Gửi hàng, Thu tiền, Nhận trả hàng |
| Quá hạn | Gửi hàng (có cảnh báo), Thu tiền, Nhận trả hàng |
| Bị chặn | Thu tiền, Nhận trả hàng. Ẩn Gửi hàng |

