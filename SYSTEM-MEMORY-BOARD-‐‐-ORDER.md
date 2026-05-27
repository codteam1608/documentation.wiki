# ORDER MODULE — SYSTEM MEMORY BOARD (TIẾNG VIỆT)

> Dựa trên wireframe: **Order Management MVP**  
> Tích hợp: **WooCommerce · Debt · Inventory · Picking**  
> Tương thích với: **Dealer, Debt, Inventory, Picking, Delivery modules**

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Đơn hàng |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Quản lý đơn hàng từ WooCommerce, tự động validation, duyệt đơn, phân bổ tồn kho |
| Người dùng chính | Quản lý đơn hàng / Kế toán / Quản trị |
| Ưu tiên | Tự động hoá validation, xử lý đơn fail nhanh |
| Phong cách UX | Dẫn dắt bằng cảnh báo · Queue-style table · Drawer chi tiết |
| Tích hợp ngoài | WooCommerce (polling mỗi 3 phút) |

---

# 2. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Đơn hàng (Order) | Đơn từ WooCommerce (hoặc tạo thủ công) |
| Mã WooCommerce | ID đơn bên WooCommerce (WC-xxxx) |
| Trạng thái đơn | Luồng duyệt: Sync → Valid → Duyệt → Kho → Picking → Giao |
| Validation | Kiểm tra 2 điều kiện: Công nợ & Hạn mức + Tồn kho FEFO |
| Kết quả validation | PASS → Tự động duyệt, FAIL → Cần xem xét |
| Phân bổ tồn kho | Giữ hàng theo FEFO khi đơn được duyệt |
| Polling | Đồng bộ đơn mới từ WooCommerce mỗi 3 phút |
| Cảnh báo | Thông báo về đơn cần xem xét, sẵn sàng picking |
| Badge | Số lượng đơn cần xem xét (validation fail) |

---

# 3. MÁY TRẠNG THÁI ĐƠN HÀNG

## Trạng thái Đơn hàng (Order Status Machine)

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   SYNC ──→ VALIDATE ──→ [PASS] ──→ AUTO APPROVE ──→ ALLOCATE ──→ PICKING   │
│   (từ Woo)     (auto)         (tự động)           (FEFO)        (sẵn sàng)  │
│                  │                                                          │
│                  ↓                                                          │
│              [FAIL]                                                         │
│                  │                                                          │
│                  ↓                                                          │
│         NEED REVIEW ──→ [MANUAL DECISION] ──→ REJECT (từ chối)             │
│         (cần xem xét)              │                    │                   │
│                                   ↓                    ↓                   │
│                           (có thể bỏ qua)      DONE (kết thúc)              │
│                           hoặc sửa thủ công                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Bảng trạng thái chi tiết

| Trạng thái | Mô tả | Màu chip | Hành động kế tiếp |
|---|---|---|---|
| Sync | Đồng bộ từ Woo | Xám | Chạy validation |
| Validating | Đang kiểm tra | Xám (chờ) | — |
| Auto Approved | PASS cả 2 điều kiện | 🟢 Xanh + [AUTO] | Phân bổ kho |
| Need Review | FAIL ít nhất 1 điều kiện | 🟡 Vàng | Quản lý quyết định |
| Allocated | Đã phân bổ tồn kho | 🔵 Xanh dương | Chờ picking |
| Ready for Picking | Sẵn sàng lấy hàng | 🔵 Xanh dương | Chuyển Picking |
| Rejected | Bị từ chối thủ công | 🔴 Đỏ | Kết thúc (thông báo đại lý) |
| Picking | Đang lấy hàng (từ module Picking) | Tím | — |
| Delivered | Đã giao (từ module Delivery) | 🟢 Xanh lá | Kết thúc |

---

# 4. QUY TẮC NGHIỆP VỤ CỐT LÕI

## Quy tắc Validation (2 điều kiện)

| ID luật | Luật | Nguồn | PASS | FAIL |
|---|---|---|---|---|
| ORD-001 | (Dư nợ hiện tại + Giá trị đơn) ≤ Hạn mức tín dụng | Module Công nợ | ✅ Tiếp tục | ❌ Cần xem xét (nợ) |
| ORD-002 | Tất cả sản phẩm trong đơn có đủ tồn kho khả dụng | Module Kho hàng | ✅ Tiếp tục | ❌ Cần xem xét (tồn kho) |
| ORD-003 | Cả 2 điều kiện đều PASS | — | ✅ Tự động duyệt | — |
| ORD-004 | Bất kỳ điều kiện nào FAIL | — | — | ⚠️ Cần xem xét |

---

## Quy tắc Phân bổ tồn kho (FEFO)

| ID luật | Luật | Hành động | Nguồn |
|---|---|---|---|
| ORD-005 | Khi đơn được duyệt, phân bổ tồn kho theo FEFO | Gọi module Kho hàng | Inventory |
| ORD-006 | Lô có HSD sớm nhất được chọn trước | Tự động | FEFO |
| ORD-007 | Lô kiểm dịch không được phân bổ | Chặn, báo lỗi | Inventory |
| ORD-008 | Phân bổ thành công → Trạng thái "Allocated" | Cập nhật đơn | Order |
| ORD-009 | Phân bổ thất bại (thiếu hàng) → Quay lại "Need Review" | Cập nhật đơn, ghi lỗi | Order |

---

## Quy tắc Đồng bộ WooCommerce

| ID luật | Luật | Hành động | Tần suất |
|---|---|---|---|
| ORD-010 | Polling tự động mỗi 3 phút | Kéo đơn mới từ Woo API | Tự động |
| ORD-011 | Người dùng có thể click [↻ Đồng bộ] thủ công | Trigger sync ngay lập tức | Thủ công |
| ORD-012 | Đơn mới sync về → Tự động chạy validation | Xử lý ngay | Tự động |
| ORD-013 | Hiển thị trạng thái sync trên topbar | Đèn xanh/vàng + thời gian | UI |

---

# 5. LUỒNG BỘ NHỚ

## FLOW-ORD-001 — Đồng bộ đơn từ WooCommerce (Polling)

| Trường | Nội dung |
|---|---|
| Kích hoạt | Cron mỗi 3 phút HOẶC người dùng click [↻ Đồng bộ] |
| Giao diện | Topbar hiển thị trạng thái "Đang đồng bộ..." |
| Hành động hệ thống | 1. Gọi WooCommerce API lấy đơn mới<br>2. Tạo bản ghi đơn<br>3. Chạy validation tự động<br>4. Cập nhật thời gian sync cuối<br>5. Làm mới bảng |
| Kết quả | Đơn mới xuất hiện trong danh sách |
| UI phản hồi | Đèn xanh + timestamp |

---

## FLOW-ORD-002 — Validation tự động đơn hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | Đơn mới sync về |
| Validation 1 | Kiểm tra công nợ & hạn mức |
| Validation 2 | Kiểm tra tồn kho FEFO |
| PASS | Auto Approved → Phân bổ tồn kho |
| FAIL | Need Review + ghi log |
| Kết quả | Đơn có status phù hợp |

---

# 6. CHUỖI SỰ KIỆN

## Chuỗi sự kiện — Đồng bộ & Validation

```text
Cron job (3 phút) hoặc User click [↻ Đồng bộ]
         ↓
   Gọi WooCommerce API
         ↓
   Tạo bản ghi đơn trong DealerSoft
         ↓
   VALIDATION TỰ ĐỘNG
         ↓
   PASS → Auto Approved
         ↓
   Phân bổ FEFO
         ↓
   Ready for Picking

   HOẶC

   FAIL → Need Review
```

---

# 7. BỘ NHỚ LOGIC GIAO DIỆN

## Logic KPI

| KPI | Cách tính | Màu |
|---|---|---|
| Đơn hôm nay | COUNT(order today) | Bình thường |
| Tự động duyệt | COUNT(Auto Approved) | 🟢 |
| Cần xem xét | COUNT(Need Review) | 🟡 |
| Ready Picking | COUNT(Ready for Picking) | 🔵 |

---

# 8. MA TRẬN HÀNH ĐỘNG

| Hành động | Vai trò | Điều kiện |
|---|---|---|
| Xem đơn | Quản lý / Kế toán | Luôn luôn |
| Từ chối đơn | Quản lý | Need Review |
| Chuyển Picking | Quản lý | Ready for Picking |
| Đồng bộ thủ công | Mọi người dùng | Luôn luôn |

---

# 9. PHỤ THUỘC ĐA MODULE

| Module | Vai trò |
|---|---|
| Debt | Validation công nợ |
| Inventory | Validation tồn kho FEFO |
| Picking | Queue lấy hàng |
| Delivery | Giao hàng |

---

# 10. TỪ ĐIỂN DỮ LIỆU

## Bảng cốt lõi

| Bảng | Mục đích |
|---|---|
| orders | Đơn hàng |
| order_items | Sản phẩm |
| order_validations | Validation |
| order_allocations | Phân bổ tồn kho |
| order_status_log | Lịch sử trạng thái |
| sync_log | Lịch sử đồng bộ |

---

# 11. BẢNG CÂU HỎI MỞ

| ID | Câu hỏi |
|---|---|
| Q-032 | Có cần xác nhận thủ công sau auto approve không? |
| Q-033 | Có auto re-check khi nhập thêm kho không? |
| Q-034 | Webhook thay polling? |
| Q-035 | Dealer có thể tạo lại đơn ngay không? |

---

# 12. BỘ NHỚ RỦI RO

| Rủi ro | Mức độ | Giảm thiểu |
|---|---|---|
| Sync trễ | 🟡 | Polling + manual sync |
| Validation sai | 🔴 | Log + kiểm thử |
| Double allocation | 🔴 | Lock + queue |
| Woo API fail | 🟡 | Retry |

---

# 13. KIỂM TOÁN & PHỤC HỒI

| Hành động | Ghi log |
|---|---|
| Sync đơn | woo_id + timestamp |
| Validation | debt_check + inventory_check |
| Reject | user + reason |
| Allocation | batch_id + quantity |

---

# 14. NGUYÊN TẮC THIẾT KẾ MVP

## Triết lý hệ thống

```text
Module Đơn hàng KHÔNG phải:
- OMS đa kênh
- CMS
- BI system

Module Đơn hàng LÀ:
- Cầu nối WooCommerce → ERP
- Validation gateway
- Điều phối FEFO
- Queue Picking
```

---

# 15. ƯU TIÊN TRIỂN KHAI

## P0 — MVP

- Đồng bộ WooCommerce
- Validation 2 điều kiện
- Auto approve
- Need Review
- Reject flow
- KPI cards
- Sidebar badge

## P1

- Drawer chi tiết
- Timeline
- FEFO allocation
- Picking flow

## P2

- Webhook
- Email notify
- Auto re-validation
- Excel export

---

# 16. TÓM TẮT CÂU HỎI MỞ

| Ưu tiên | Câu hỏi |
|---|---|
| 🔴 | Auto approve cần confirm? |
| 🔴 | Auto re-check inventory? |
| 🟡 | Dealer recreate order? |
| 🟡 | Sidebar badge scope? |
| 🟢 | Webhook MVP? |

---

# ORDER MODULE — SYSTEM MEMORY BOARD v1.0

### Dựa trên:
- Order Management MVP

### Tích hợp:
- WooCommerce
- Debt
- Inventory
- Picking

### Tương thích:
- Dealer
- Debt
- Inventory
- Picking
- Delivery