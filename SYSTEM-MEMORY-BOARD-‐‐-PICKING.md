# PICKING MODULE — SYSTEM MEMORY BOARD (TIẾNG VIỆT)

Dựa trên wireframe: Picking MVP · Card system · Shortage handling · FEFO

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Picking (Lấy hàng) |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Thực hiện lấy hàng cho đơn đã duyệt, xử lý thiếu hàng, đảm bảo FEFO |
| Người dùng chính | Nhân viên kho / Quản lý kho / Quản trị |
| Ưu tiên | Thao tác nhanh, xử lý shortage rõ ràng |
| Phong cách UX | Card-based queue · Drawer cho từng đơn · Form nhập số lượng thực tế |
| Đặc thù | FEFO, shortage có 3 hướng xử lý do quản lý quyết định |

---

# 2. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Đơn Picking | Đơn hàng đã được duyệt, chờ lấy hàng |
| Queue Picking | Danh sách đơn cần lấy hàng (dạng card) |
| Trạng thái đơn picking | Chờ / Đang lấy / Thiếu hàng / Hoàn thành |
| Item picking | Một sản phẩm trong đơn, có lô FEFO, vị trí, số lượng cần |
| Shortage (thiếu hàng) | Khi số lượng thực tế lấy < số lượng cần |
| Xử lý shortage | 3 lựa chọn do quản lý quyết định |
| FEFO | Lô hết hạn sớm nhất được ưu tiên lấy |
| Vị trí lưu kho | Mã kệ, giúp nhân viên tìm hàng nhanh |
| Tiến độ | Số item đã lấy / Tổng số item |

---

# 3. MÁY TRẠNG THÁI PICKING

## Trạng thái Đơn Picking

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   CHỜ LẤY HÀNG ──→ ĐANG PICKING ──→ [ĐỦ HÀNG] ──→ HOÀN THÀNH ──→ GIAO HÀNG│
│   (ready)           (picking)                      (done)        (delivery) │
│       │                  │                            │                    │
│       │                  ↓                            │                    │
│       │           [THIẾU HÀNG]                        │                    │
│       │                  │                            │                    │
│       │                  ↓                            │                    │
│       │           CHỜ QUẢN LÝ ──→ [QUYẾT ĐỊNH] ────────┘                    │
│       │           (shortage)         │                                      │
│       │                              ↓                                      │
│       │                    ┌─────────┼─────────┐                            │
│       │                    ↓         ↓         ↓                            │
│       │               Giao thiếu  Giữ đơn   Huỷ item                         │
│       │               (giao)      (giữ)     (huỷ)                           │
│       │                    │         │         │                            │
│       │                    ↓         ↓         ↓                            │
│       └────────────────────┴─────────┴─────────┘                            │
│                              (về Giao hàng hoặc kết thúc)                    │
│                                                                             │
│   CHỜ KHẨN (urgent) = Chờ > 2 giờ ──→ viền đỏ, cảnh báo                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Bảng trạng thái chi tiết

| Trạng thái | Mô tả | Màu viền card | Màu chip | Hành động kế tiếp |
|---|---|---|---|---|
| Chờ lấy hàng (ready) | Đã sẵn sàng, chưa có ai nhận | Xám | Xám | Nhận & bắt đầu |
| Chờ lấy hàng (khẩn) | Chờ > 2 giờ | 🔴 Đỏ | 🔴 Đỏ | Nhận & bắt đầu (ưu tiên) |
| Đang picking | Có nhân viên đang xử lý | 🔵 Xanh dương | 🔵 Xanh dương | Tiếp tục picking |
| Thiếu hàng | Có item báo shortage | 🟡 Vàng | 🟡 Vàng | Xử lý thiếu hàng |
| Hoàn thành | Đã lấy đủ tất cả items | 🟢 Xanh lá (mờ) | 🟢 Xanh lá | Xem kết quả → Giao hàng |

## Trạng thái Item Picking (trong drawer)

| Trạng thái | Mô tả | Màu nền | Hành động |
|---|---|---|---|
| Chưa xử lý | Chưa nhập số lượng | Trắng | Nhập số → Xác nhận |
| Đã lấy đủ | Đã xác nhận, số lượng = cần | 🟢 Xanh nhạt (mờ) | Chỉ xem |
| Thiếu hàng | Xác nhận với số < cần | 🟡 Vàng nhạt | Chờ quản lý |

---

# 4. QUY TẮC NGHIỆP VỤ CỐT LÕI

## Quy tắc Queue & Card

| ID luật | Luật | Hành động hệ thống | UX |
|---|---|---|---|
| PCK-001 | Đơn từ Order (status = Ready for Picking) tự động vào queue | Thêm vào danh sách Chờ | Tự động |
| PCK-002 | Card xếp theo thứ tự: Khẩn → Chờ → Đang → Thiếu → Hoàn thành | Sắp xếp động | UI |
| PCK-003 | Chờ > 2 giờ → Tự động chuyển sang trạng thái "Khẩn" | Đổi viền đỏ, alert | Cron job |
| PCK-004 | Badge trên sidebar = COUNT(đơn thiếu hàng) | Badge đỏ [n] | Tổng quan |

## Quy tắc Nhận & Bắt đầu

| ID luật | Luật | Hành động hệ thống | Quyền |
|---|---|---|---|
| PCK-005 | Click [Nhận & bắt đầu] → Gán đơn cho nhân viên hiện tại | Ghi log: picked_by = current_user | Nhân viên kho |
| PCK-006 | Sau khi nhận → Status = "Đang picking" | Cập nhật card | Hệ thống |
| PCK-007 | Một đơn chỉ có thể có 1 người picking tại 1 thời điểm | Chặn nếu đã có người khác | Lock |

## Quy tắc Thực thi Picking (trong drawer)

| ID luật | Luật | Hành động hệ thống | Xác thực |
|---|---|---|---|
| PCK-008 | Mỗi item có form nhập "Thực tế lấy" | Input number | 0 ≤ value ≤ required_qty |
| PCK-009 | Nếu nhập số = required_qty → Đánh dấu "Đã lấy đủ" | Chuyển nền xanh, disable form | Tự động |
| PCK-010 | Nếu nhập số < required_qty → Cảnh báo trước khi xác nhận | Popup confirm | UX |
| PCK-011 | Click [⚠ Báo thiếu] → Bỏ qua input | Item → nền vàng | Nhân viên kho |
| PCK-012 | Click [✓ Xác nhận] với số < required | Tự động chuyển shortage | Nhân viên kho |

## Quy tắc Tiến độ & Footer

| ID luật | Luật | Footer hiển thị | Hành động |
|---|---|---|---|
| PCK-013 | Còn item chưa xong | [Lưu & đóng] [Lưu tiến độ] | Tạm lưu |
| PCK-014 | Tất cả items done | [Đóng] [✓ Hoàn thành → Giao] | Chuyển Delivery |
| PCK-015 | Có ít nhất 1 item shortage | [Đóng] [⚠ Xử lý thiếu hàng] | Mở drawer shortage |

## Quy tắc Xử lý Shortage

| ID luật | Luật | Hành động hệ thống | Hệ quả |
|---|---|---|---|
| PCK-016 | Giao hàng thiếu | Ghi nhận thiếu hụt | Delivery nhận note thiếu |
| PCK-017 | Giữ đơn, chờ bổ sung kho | Status = Tạm giữ | Alert khi nhập kho |
| PCK-018 | Huỷ item thiếu | Cập nhật đơn | Delivery nhận đơn rút gọn |
| PCK-019 | Bắt buộc chọn 1 trong 3 | Disable nút xác nhận | UX |
| PCK-020 | Ghi chú lý do shortage | Log kèm | Kiểm toán |

---

# 5. LUỒNG BỘ NHỚ

## FLOW-PCK-001 — Nhận & bắt đầu picking

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Nhận & bắt đầu lấy hàng] |
| Giao diện | Drawer — Thực thi Picking |
| Hành động hệ thống | 1. Status = Đang picking<br>2. Gán picked_by<br>3. Load items<br>4. Load FEFO + vị trí<br>5. Hiển thị form nhập |
| Kết quả | Drawer mở, sẵn sàng nhập số lượng |

## FLOW-PCK-002 — Xác nhận lấy item

| Trường | Nội dung |
|---|---|
| Kích hoạt | Nhập số lượng = required_qty |
| Xác thực | required_qty = actual_qty |
| Hành động hệ thống | 1. Đánh dấu item DONE<br>2. Chuyển nền xanh<br>3. Disable form<br>4. Update progress |
| Ghi chú | Chưa cập nhật tồn kho thực tế |

## FLOW-PCK-003 — Báo thiếu hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | actual_qty < required_qty |
| Giao diện | Popup confirm |
| Hành động hệ thống | 1. Item = SHORTAGE<br>2. Nền vàng<br>3. Ghi shortage_qty<br>4. Disable form<br>5. Update progress<br>6. Footer shortage<br>7. Status đơn = Thiếu hàng |
| Kết quả | Chờ quản lý xử lý |

## FLOW-PCK-004 — Xử lý thiếu hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [⚠ Xử lý thiếu hàng] |
| Giao diện | Drawer 3 lựa chọn |
| Quyền | Quản lý kho / Quản trị |
| Đầu vào | Hướng xử lý + ghi chú |
| Lựa chọn 1 | 📦 Giao thiếu |
| Lựa chọn 2 | ⏳ Giữ đơn |
| Lựa chọn 3 | ❌ Huỷ item |
| Hành động hệ thống | Ghi log + cập nhật tồn + chuyển Delivery hoặc ON_HOLD |
| Kết quả | Đơn được xử lý |

## FLOW-PCK-005 — Hoàn thành picking

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [✓ Hoàn thành → Giao] |
| Hành động hệ thống | 1. Trừ tồn kho<br>2. Status DONE<br>3. Chuyển Delivery<br>4. Đóng drawer |
| Kết quả | Đơn sẵn sàng giao hàng |

---

# 6. CHUỖI SỰ KIỆN

## Chuỗi sự kiện — Đơn vào Queue

```text
Order module: status = Ready for Picking
         ↓
Picking module nhận sự kiện
         ↓
Tạo bản ghi picking
         ↓
Load items + FEFO + vị trí
         ↓
Thêm vào queue
         ↓
Hiển thị card
```

## Chuỗi sự kiện — Nhân viên lấy hàng

```text
Nhập số = required
         ↓
Validate
         ↓
DONE item
         ↓
Update progress
         ↓
IF all done
         ↓
Hoàn thành picking
         ↓
Update Inventory
         ↓
Tạo Delivery
```

## Chuỗi sự kiện — Shortage flow

```text
Nhập số < required
         ↓
Confirm
         ↓
SHORTAGE
         ↓
Manager xử lý
         ↓
1. Ship short
2. Hold
3. Cancel item
```

---

# 7. BỘ NHỚ LOGIC GIAO DIỆN

## Logic Card Queue

| Thành phần | Logic | Vị trí |
|---|---|---|
| Viền trái | Theo status | Bên trái |
| Tiêu đề | order_code + status | Dòng 1 |
| Đại lý | dealer_name | Dòng 2 |
| Progress bar | done/total | Footer |
| Action buttons | Theo status | Footer |

## Logic Progress Bar

| Thành phần | Giá trị | Định dạng |
|---|---|---|
| done_items | Số item done | Integer |
| total_items | Tổng item | Integer |
| percent | done/total × 100 | 0-100% |

## Logic Footer

| Variant | Điều kiện | Nút trái | Nút phải |
|---|---|---|---|
| A | Chưa xong | Lưu & đóng | Lưu tiến độ |
| B | Tất cả done | Đóng | Hoàn thành |
| C | Có shortage | Đóng | Xử lý thiếu |

---

# 8. MA TRẬN HÀNH ĐỘNG

| Hành động | Vai trò | Điều kiện | Hành vi |
|---|---|---|---|
| Xem queue | Nhân viên kho | Luôn luôn | Hiển thị card |
| Nhận đơn | Nhân viên kho | READY | Assign |
| Xác nhận item | Nhân viên kho | PICKING | Update progress |
| Báo thiếu | Nhân viên kho | PICKING | SHORTAGE |
| Lưu tiến độ | Nhân viên kho | Đang xử lý | Save state |
| Xử lý shortage | Quản lý kho | SHORTAGE | Drawer |
| Hoàn thành | Nhân viên kho | All done | Delivery |
| Lọc queue | Mọi người | Luôn luôn | Filter |

---

# 9. PHỤ THUỘC ĐA MODULE

## Picking phụ thuộc vào

| Module | Dữ liệu cần | Khi nào |
|---|---|---|
| Order | Đơn đã duyệt | Tạo picking |
| Inventory | FEFO + tồn | Hiển thị |
| Inventory | Update stock | Hoàn thành |

## Module bị ảnh hưởng

| Module | Picking thay đổi | Hành động |
|---|---|---|
| Inventory | Xác nhận lấy | Giảm tồn |
| Inventory | Shortage | Ghi nhận |
| Delivery | Hoàn thành | Tạo giao hàng |
| Order | Hoàn thành | Update status |

---

# 10. TỪ ĐIỂN DỮ LIỆU

## Bảng cốt lõi

| Bảng | Mục đích | Trường chính |
|---|---|---|
| picking_orders | Đơn picking | picking_id, order_id |
| picking_items | Item picking | item_id, product_id |
| picking_shortage | Shortage | shortage_id |
| picking_queue | Queue | queue_id |

## Đặc tả trường

| Trường | Kiểu | Định dạng | Xác thực | Ghi chú |
|---|---|---|---|---|
| status | enum | READY/PICKING/... | Required | Trạng thái |
| item_status | enum | PENDING/DONE/... | Required | Item |
| required_qty | decimal | Số | >0 | Từ đơn |
| actual_qty | decimal | Số | ≤ required | Thực tế |
| shortage_qty | decimal | required-actual | Auto | Tự động |

---

# 11. BẢNG CÂU HỎI MỞ

| ID | Câu hỏi | Tại sao quan trọng | Trạng thái |
|---|---|---|---|
| Q-039 | Lưu tiến độ có auto assign? | UX | Cần thiết kế |
| Q-040 | Hold → auto quay lại? | Workflow | Cần quy trình |
| Q-041 | Có cho bỏ qua shortage? | Chính sách | Chưa rõ |
| Q-042 | Batch picking? | Hiệu suất | Sau MVP |
| Q-043 | Ngưỡng urgent configurable? | Linh hoạt | Cần config |
| Q-044 | In phiếu picking? | Nghiệp vụ | Sau MVP |
| Q-045 | Barcode scanning? | Tốc độ | Sau MVP |

---

# 12. BỘ NHỚ RỦI RO

| Rủi ro | Mô tả | Mức độ | Giảm thiểu |
|---|---|---|---|
| Nhầm shortage | Báo thiếu sai | 🟡 | Confirm |
| Quyết định sai | Manager xử lý sai | 🟡 | Log |
| Pick sai lô | Không đúng FEFO | 🔴 | FEFO enforced |
| Sai tồn kho | Update sai | 🔴 | Atomic |
| Đơn bị treo | Hold quá lâu | 🟡 | Alert |
| Xung đột phân công | 2 người nhận | 🟢 | Lock |

---

# 13. KIỂM TOÁN & PHỤC HỒI

## Ghi log

| Hành động | Log | Lưu giữ | Phục hồi |
|---|---|---|---|
| Nhận đơn | user + time | Vĩnh viễn | Transfer |
| Confirm item | qty + user | Vĩnh viễn | Điều chỉnh |
| Báo thiếu | shortage_qty | Vĩnh viễn | Manager xử lý |
| Xử lý shortage | decision | Vĩnh viễn | Không rollback |

## Quy trình phục hồi

| Tình huống | Hành động | Ai |
|---|---|---|
| Confirm sai | Điều chỉnh tồn | Quản lý |
| Báo thiếu sai | Huỷ shortage | Quản lý |
| Hold quá lâu | Can thiệp | Quản lý |

---

# 14. NGUYÊN TẮC THIẾT KẾ MVP

## Triết lý hệ thống

```text
Module Picking KHÔNG phải:
- WMS đầy đủ
- Tối ưu đường đi
- Quản lý KPI nhân viên

Module Picking LÀ:
- Công cụ lấy hàng
- Quản lý shortage
- Đảm bảo FEFO
- Queue đơn giản
```

## Triết lý UX

| Nguyên tắc | Thực thi |
|---|---|
| Card-based | Dễ đọc |
| Ít click | Card → Drawer |
| Cảnh báo trực quan | Viền màu |
| Shortage rõ ràng | 3 lựa chọn |
| Lưu tiến độ | Resume |

---

# 15. ƯU TIÊN TRIỂN KHAI

## P0 — MVP

- Queue card
- Nhận đơn
- Drawer picking
- Confirm item
- Shortage
- Progress bar
- Hoàn thành → Delivery

## P1 — Nên có

- Drawer xử lý shortage
- Alert urgent
- Filter queue
- Save progress
- Badge shortage

## P2 — Sau MVP

- Batch picking
- In phiếu
- Barcode
- Auto assign
- KPI picking

---

# 16. TÓM TẮT CÂU HỎI MỞ

| Ưu tiên | Câu hỏi | Người phụ trách |
|---|---|---|
| 🔴 Cao | Q-040 Hold auto return? | Product + Warehouse |
| 🔴 Cao | Q-039 Resume assign? | Product |
| 🟡 Trung bình | Q-041 Skip shortage? | Warehouse |
| 🟡 Trung bình | Q-043 Config urgent? | Product |
| 🟢 Thấp | Q-042 Batch picking? | Product |
| 🟢 Thấp | Q-044 Print picking? | Product |
| 🟢 Thấp | Q-045 Barcode? | Product |

---

# Picking Module — System Memory Board v1.0 (Tiếng Việt)

- Dựa trên wireframe: Picking MVP
- Đặc thù: Card system · Shortage handling · 3 lựa chọn xử lý
- Tương thích với: Order, Inventory, Delivery modules