# DELIVERY MODULE — SYSTEM MEMORY BOARD (TIẾNG VIỆT)

Dựa trên wireframe: Delivery Management MVP · Tích hợp POD · Tự động cập nhật công nợ

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Giao hàng |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Quản lý và thực hiện giao hàng đến đại lý, xác nhận giao, tự động cập nhật công nợ |
| Người dùng chính | Nhân viên giao hàng (Shipper) / Quản lý giao hàng / Quản trị |
| Ưu tiên | Xác nhận giao nhanh, xử lý thất bại rõ ràng |
| Phong cách UX | Card-based queue · Drawer xác nhận · POD (Proof of Delivery) |
| Tích hợp | Tự động cập nhật công nợ khi xác nhận giao thành công |

---

# 2. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Đơn giao hàng | Đơn đã được picking hoàn thành, chờ giao |
| Queue giao hàng | Danh sách đơn cần giao (dạng card) |
| Trạng thái đơn giao | Chờ xuất phát / Đang giao / Thất bại / Giao thiếu / Hoàn thành |
| Shipper | Nhân viên giao hàng |
| POD (Proof of Delivery) | Ảnh xác nhận đã giao hàng (chụp người nhận / chữ ký / hàng hoá) |
| Xác nhận giao | Hành động xác nhận đã giao thành công |
| Tự động cập nhật công nợ | Khi xác nhận giao → tăng dư nợ đại lý |
| Giao thất bại | Không giao được (không người nhận, sai địa chỉ, từ chối) |
| Giao thiếu | Chỉ giao được một phần số lượng (từ shortage ở picking) |

---

# 3. MÁY TRẠNG THÁI GIAO HÀNG

## Trạng thái Đơn Giao hàng

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   CHỜ XUẤT PHÁT ──→ ĐANG GIAO ──→ [GIAO THÀNH CÔNG] ──→ HOÀN THÀNH        │
│   (ready)           (delivering)         │                   │             │
│       │                  │               ↓                   ↓             │
│       │                  │        Cập nhật công nợ    Kết thúc             │
│       │                  ↓                                                │
│       │           [GIAO THẤT BẠI]                                         │
│       │                  │                                                │
│       │                  ↓                                                │
│       │           CHỜ XỬ LÝ ──→ [QUYẾT ĐỊNH]                              │
│       │           (failed)         │                                      │
│       │                            ↓                                      │
│       │                    ┌───────┴───────┐                              │
│       │                    ↓               ↓                              │
│       │               Giao lại        Trả kho                             │
│       │               (retry)         (return)                            │
│       │                    │               │                              │
│       │                    ↓               ↓                              │
│       │               Quay lại        Huỷ đơn                             │
│       │               Đang giao        + hoàn kho                         │
│       │                                                                   │
│       │   GIAO THIẾU (partial) ──────────────────────────────────────→   │
│       │   (từ shortage ở picking)         │                               │
│       │                                   ↓                               │
│       │                            Hoàn thành                              │
│       │                            (với ghi chú thiếu)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Bảng trạng thái chi tiết

| Trạng thái | Mô tả | Màu viền card | Màu chip | Hành động kế tiếp |
|---|---|---|---|---|
| Chờ xuất phát | Đã picking xong, chờ giao | Xám | Xám | Xuất phát giao hàng |
| Đang giao | Shipper đang trên đường | 🔵 Xanh dương | 🔵 Xanh dương | Xác nhận đã giao / Báo thất bại |
| Thất bại | Giao không thành công | 🔴 Đỏ | 🔴 Đỏ | Xử lý thất bại (giao lại / trả kho) |
| Giao thiếu | Chỉ giao được một phần | 🟡 Vàng | 🟡 Vàng | Xem chi tiết (đã xử lý từ picking) |
| Hoàn thành | Đã giao xong, đã cập nhật nợ | 🟢 Xanh lá (mờ) | 🟢 Xanh lá | Xem kết quả |

---

# 4. QUY TẮC NGHIỆP VỤ CỐT LÕI

## Quy tắc Queue & Card

| ID luật | Luật | Hành động hệ thống | UX |
|---|---|---|---|
| DLV-001 | Đơn từ Picking (status = Hoàn thành) tự động vào queue | Thêm vào danh sách Chờ xuất phát | Tự động |
| DLV-002 | Card xếp theo thứ tự: Chờ → Đang → Thất bại → Giao thiếu → Hoàn thành | Sắp xếp động | UI |
| DLV-003 | Badge trên sidebar = COUNT(đơn thất bại cần xử lý) | Badge đỏ [n] | Tổng quan |

## Quy tắc Xuất phát & Giao hàng

| ID luật | Luật | Hành động hệ thống | Quyền |
|---|---|---|---|
| DLV-004 | Click [🚚 Xuất phát giao hàng] → Gán đơn cho shipper hiện tại | Ghi log: shipper = current_user, started_at = now() | Shipper |
| DLV-005 | Sau khi xuất phát → Status = "Đang giao" | Cập nhật card | Hệ thống |
| DLV-006 | Click [✓ Xác nhận đã giao] → Mở drawer xác nhận với POD | Bắt buộc chụp ảnh (simulate) | Shipper |

## Quy tắc Xác nhận giao & Công nợ

| ID luật | Luật | Hành động hệ thống | Xác thực |
|---|---|---|---|
| DLV-007 | Xác nhận giao thành công → Gọi Debt module tăng dư nợ | Cập nhật debt = debt + order_value | Tự động |
| DLV-008 | POD (ảnh xác nhận) là bắt buộc trước khi xác nhận | Kiểm tra trước khi cho phép xác nhận | UI |
| DLV-009 | Sau khi cập nhật công nợ thành công → Status = "Hoàn thành" | Cập nhật card | Hệ thống |
| DLV-010 | Nếu cập nhật công nợ thất bại → Báo lỗi, không chuyển trạng thái | Rollback, thông báo | Critical |

## Quy tắc Giao thất bại

| ID luật | Luật | Hành động hệ thống | Quyền |
|---|---|---|---|
| DLV-011 | Click [Giao thất bại] (từ card Đang giao) → Mở drawer xử lý | Chọn lý do, chọn hướng xử lý | Shipper / Quản lý |
| DLV-012 | Lựa chọn 1: Giao lại | Status = "Đang giao", không thay đổi hàng | Quản lý |
| DLV-013 | Lựa chọn 2: Trả hàng về kho | Gọi Inventory hoàn nhập, Status = "Rejected" | Quản lý |
| DLV-014 | Bắt buộc chọn lý do thất bại | Dropdown, không được để trống | UX |

## Quy tắc Giao thiếu (từ Picking)

| ID luật | Luật | Hành động hệ thống | Ghi chú |
|---|---|---|---|
| DLV-015 | Đơn có shortage từ Picking → Status = "Giao thiếu" | Tự động khi nhận từ Picking | Hiển thị cảnh báo |
| DLV-016 | Công nợ chỉ tăng theo giá trị thực giao | Gọi Debt với actual_value | Giảm giá trị |
| DLV-017 | Giao thiếu không cần xử lý thêm | Chỉ xem chi tiết, không có nút hành động | UX |

## Quy tắc Cảnh báo

| ID luật | Luật | Loại cảnh báo | Click lọc |
|---|---|---|---|
| DLV-018 | Đơn có status = "Thất bại" | 🔴 X đơn giao thất bại | Lọc Thất bại |
| DLV-019 | Đơn có status = "Giao thiếu" | 🟡 X đơn giao thiếu | Lọc Giao thiếu |
| DLV-020 | Đơn có status = "Đang giao" | 🔵 X đơn đang trên đường | Lọc Đang giao |

---

# 5. LUỒNG BỘ NHỚ

## FLOW-DLV-001 — Xuất phát giao hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [🚚 Xuất phát giao hàng] trên card Chờ xuất phát |
| Giao diện | Drawer — Chi tiết giao hàng (hoặc xác nhận nhanh) |
| Hành động hệ thống | 1. Cập nhật status = "Đang giao"<br>2. Gán shipper = current_user, shipped_at = now()<br>3. Cập nhật card (chuyển viền xanh dương)<br>4. Đóng drawer (hoặc giữ lại để xem thông tin) |
| Kết quả | Đơn chuyển sang trạng thái Đang giao |

## FLOW-DLV-002 — Xác nhận đã giao (Happy path)

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [✓ Xác nhận đã giao] trên card Đang giao |
| Giao diện | Drawer — Xác nhận đã giao (có POD) |
| Đầu vào | Ảnh POD (bắt buộc — simulate: click chụp ảnh), Ghi chú (tuỳ chọn) |
| Xác thực | POD không được để trống |
| Hành động hệ thống | 1. Xác thực POD đã được chụp<br>2. Gọi Debt module: debt = debt + order_value<br>3. Nếu thành công:<br>- Status = "Hoàn thành"<br>- Ghi nhận delivered_at = now()<br>4. Nếu thất bại:<br>- Báo lỗi, không cập nhật status<br>5. Đóng drawer<br>6. Hiển thị thông báo thành công<br>7. Làm mới queue |
| Kết quả | Đơn hoàn thành, công nợ đại lý được cập nhật |

## FLOW-DLV-003 — Xử lý giao thất bại

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Xử lý thất bại] trên card Thất bại HOẶC từ drawer chi tiết khi đang giao |
| Giao diện | Drawer — Xử lý giao thất bại |
| Quyền | Shipper (báo) / Quản lý giao hàng (quyết định) |
| Đầu vào | Lý do thất bại (dropdown), Hướng xử lý (2 lựa chọn), Ghi chú (tuỳ chọn) |
| Lựa chọn 1 | 🔄 Giao lại — giữ nguyên đơn, lên lịch giao lại |
| Lựa chọn 2 | 🏭 Trả hàng về kho — huỷ đơn, hoàn nhập tồn kho |
| Lý do thất bại (dropdown) | Không có người nhận / Địa chỉ sai / Đại lý từ chối / Sự cố phương tiện / Khác |
| Hành động hệ thống (chọn 1) | 1. Status = "Đang giao" (giữ nguyên, sẵn sàng giao lại)<br>2. Ghi log lý do, quyết định<br>3. Thông báo cho shipper (simulate)<br>4. Đóng drawer |
| Hành động hệ thống (chọn 2) | 1. Gọi Inventory module: hoàn nhập số lượng hàng<br>2. Status = "Rejected" (đơn bị huỷ)<br>3. Ghi log lý do, quyết định<br>4. Thông báo đại lý (simulate)<br>5. Xoá khỏi queue giao hàng<br>6. Đóng drawer |
| Kết quả | Đơn được xử lý theo hướng đã chọn |

## FLOW-DLV-004 — Xem chi tiết giao hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click card (bất kỳ trạng thái) |
| Giao diện | Drawer — Chi tiết giao hàng |
| Dữ liệu hiển thị | Thông tin đơn, đại lý, địa chỉ, người nhận, khu vực, danh sách hàng, timeline |
| Timeline | Picking xong → Xuất phát → Đang giao → Hoàn thành (các bước có thể ✓ hoặc ○) |
| Footer | Theo trạng thái (xem Action Matrix) |
| Kết quả | Toàn bộ thông tin đơn giao hàng |

## FLOW-DLV-005 — Xem kết quả giao hàng

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Xem kết quả] trên card Hoàn thành |
| Giao diện | Drawer — Kết quả giao hàng |
| Dữ liệu hiển thị | Thông báo thành công, số tiền đã cập nhật công nợ, danh sách hàng đã giao, người giao |
| Kết quả | Xác nhận đơn đã hoàn tất |

## FLOW-DLV-006 — Lọc Queue

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click cảnh báo hoặc chip lọc |
| Bộ lọc | [Tất cả] [Chờ xuất phát] [Đang giao] [Thất bại] [Giao thiếu] [Hoàn thành] |
| Click alert | "🔴 3 đơn giao thất bại" → Lọc "Thất bại"<br>"🟡 2 đơn giao thiếu" → Lọc "Giao thiếu"<br>"🔵 6 đơn đang trên đường" → Lọc "Đang giao" |
| Hành động hệ thống | Hiển thị lại card theo bộ lọc, làm nổi bật chip active |

---

# 6. CHUỖI SỰ KIỆN

## Chuỗi sự kiện — Đơn vào Queue (từ Picking)

```text
Picking module: status = Hoàn thành
         ↓
   Delivery module nhận sự kiện
         ↓
   Tạo bản ghi delivery: order_id, status = READY
         ↓
   Load thông tin: dealer, address, contact, products, order_value
         ↓
   Nếu có shortage_flag = true → status = PARTIAL (Giao thiếu)
         ↓
   Thêm vào queue (danh sách Chờ xuất phát)
         ↓
   Hiển thị card mới trong danh sách
         ↓
   Cập nhật KPI (Chờ xuất phát +1)
```

## Chuỗi sự kiện — Xác nhận giao thành công

```text
Shipper click [✓ Xác nhận đã giao]
         ↓
   Mở drawer, chụp ảnh POD (simulate)
         ↓
   Click [Xác nhận giao]
         ↓
   Validate: POD đã được chụp
         ↓
   Gọi Debt module API: POST /debt/increase
         ↓
   Body: { dealer_id, amount: order_value, reference: order_id }
         ↓
   Debt module xử lý:
         ↓
   UPDATE dealer SET debt = debt + order_value
         ↓
   Recalculate available credit
         ↓
   IF available_credit < 0 → Trigger exceeded alert
         ↓
   Trả về kết quả: success
         ↓
   Delivery module nhận kết quả
         ↓
   UPDATE delivery SET status = DELIVERED, completed_at = now()
         ↓
   Ghi log: debt_updated = true, debt_amount = order_value
         ↓
   Xoá khỏi queue active
         ↓
   Card chuyển sang trạng thái Hoàn thành (xanh lá, mờ)
         ↓
   Hiển thị thông báo: "✓ Xác nhận giao thành công! Dư nợ đã tăng X đồng"
         ↓
   Đóng drawer
```

## Chuỗi sự kiện — Giao thất bại & Trả kho

```text
Shipper hoặc Quản lý click [Xử lý thất bại]
         ↓
   Mở drawer, chọn lý do (VD: Không có người nhận)
         ↓
   Chọn hướng xử lý: Trả hàng về kho
         ↓
   Click [Xác nhận xử lý]
         ↓
   Gọi Inventory module API: POST /inventory/return
         ↓
   Body: { order_id, batch_id, quantity, reason: "Delivery failed" }
         ↓
   Inventory module xử lý:
         ↓
   UPDATE batch SET quantity = quantity + returned_qty
         ↓
   UPDATE product SET on_hand = on_hand + returned_qty
         ↓
   Ghi biến động: type = RETURN, amount = +returned_qty
         ↓
   Trả về kết quả: success
         ↓
   Delivery module nhận kết quả
         ↓
   UPDATE delivery SET status = REJECTED, rejected_at = now()
         ↓
   Ghi log: returned_to_inventory = true, reason = selected_reason
         ↓
   (Simulate) Gửi thông báo cho đại lý: "Đơn hàng #X đã bị huỷ do giao thất bại"
         ↓
   Xoá khỏi queue giao hàng
         ↓
   Hiển thị thông báo: "Đã xử lý thất bại: Trả kho & huỷ đơn"
         ↓
   Đóng drawer
```

## Chuỗi sự kiện — Giao lại (sau thất bại)

```text
Quản lý chọn hướng: Giao lại
         ↓
   UPDATE delivery SET status = DELIVERING (giữ nguyên)
         ↓
   Không gọi Inventory (hàng vẫn giữ)
         ↓
   Reset shipper (có thể gán lại)
         ↓
   Ghi log: retry_scheduled = true, retry_reason = selected_reason
         ↓
   Card vẫn ở trạng thái Đang giao
         ↓
   Shipper có thể thử giao lại
```

---

# 7. BỘ NHỚ LOGIC GIAO DIỆN

## Logic Card Queue

| Thông tin | Logic | Vị trí |
|---|---|---|
| Viền trái | Theo status: Chờ(xám) / Đang(xanh dương) / Thất bại(đỏ) / Giao thiếu(vàng) / Hoàn thành(xanh lá) | Bên trái card |
| Tiêu đề | {order_code} ● {status_text} | Dòng 1 |
| Đại lý | dealer_name | Dòng 2 |
| Địa chỉ | 📍 {address} | Dòng 3 |
| Liên hệ & giá trị | 👤 {contact} · {items} sản phẩm · {value}M | Dòng 4 |
| Shipper | (nếu có) 🚚 {shipper_name} | Thêm vào dòng 4 |
| Action buttons | Theo status (xem Action Matrix) | Footer card |

## Logic Timeline Stepper (Drawer chi tiết)

| Bước | Tên | Dấu hiệu | Màu |
|---|---|---|---|
| 1 | Picking xong | ✓ / ○ | Xanh / Xám |
| 2 | Xuất phát | ✓ / ○ | Xanh / Xám |
| 3 | Đang giao | ✓ / ○ | Xanh / Xám |
| 4 | Hoàn thành | ✓ / ○ | Xanh / Xám |

## Logic POD (Proof of Delivery)

| Thành phần | Nội dung | Trạng thái |
|---|---|---|
| Upload zone | Box có icon 📷, text "Chụp ảnh xác nhận", subtext "Chụp ảnh người nhận / chữ ký / hàng hóa" | Mặc định hiển thị |
| Preview zone | Sau khi chụp, hiển thị icon ✓ + text "Ảnh POD đã chụp ✓" | Ẩn ban đầu, hiện khi có ảnh |
| Validation | Không thể xác nhận giao nếu chưa có ảnh | Nút Xác nhận disabled |

## Logic Xử lý thất bại (2 lựa chọn)

| Lựa chọn | Icon | Title | Mô tả | Hệ quả |
|---|---|---|---|---|
| 1 | 🔄 | Giao lại | Lên lịch giao lại vào ngày khác. Hàng được giữ nguyên. | Status = Đang giao |
| 2 | 🏭 | Trả hàng về kho | Huỷ đơn. Tồn kho được cộng lại. Đại lý được thông báo. | Status = Rejected, hoàn kho |

---

# 8. MA TRẬN HÀNH ĐỘNG

| Hành động | Vai trò được phép | Điều kiện | Hành vi hệ thống |
|---|---|---|---|
| Xem queue | Shipper, Quản lý giao hàng, Quản trị | Luôn luôn | Hiển thị card |
| Xuất phát giao hàng | Shipper | status = Chờ xuất phát | Gán đơn, chuyển Đang giao |
| Xác nhận đã giao | Shipper | status = Đang giao | Mở drawer POD, cập nhật công nợ |
| Báo thất bại | Shipper | status = Đang giao | Mở drawer xử lý (chọn lý do) |
| Xử lý thất bại (quyết định) | Quản lý giao hàng, Quản trị | status = Thất bại | Chọn hướng: Giao lại / Trả kho |
| Xem chi tiết | Shipper, Quản lý, Quản trị | Luôn luôn | Mở drawer chi tiết |
| Xem kết quả | Shipper, Quản lý, Quản trị | status = Hoàn thành | Mở drawer kết quả |
| Lọc queue | Mọi người dùng | Luôn luôn | Filter cards |

---

# 9. PHỤ THUỘC ĐA MODULE

## Module Delivery phụ thuộc vào

| Module | Dữ liệu cần | Khi nào |
|---|---|---|
| Picking | Đơn hoàn thành picking | Tạo đơn giao hàng |
| Debt | Cập nhật công nợ khi giao thành công | Xác nhận giao |
| Inventory | Hoàn nhập kho khi trả hàng | Xử lý thất bại (chọn trả kho) |
| Dealer | Thông tin đại lý (địa chỉ, liên hệ) | Hiển thị card, drawer |

## Module ảnh hưởng bởi Delivery

| Module | Delivery thay đổi | Hành động |
|---|---|---|
| Debt | Xác nhận giao thành công | Tăng dư nợ đại lý |
| Inventory | Trả hàng về kho | Cộng lại tồn kho |
| Order | Hoàn thành giao hàng | Cập nhật trạng thái đơn cuối cùng |

---

# 10. TỪ ĐIỂN DỮ LIỆU

## Bảng cốt lõi

| Bảng | Mục đích | Trường chính |
|---|---|---|
| deliveries | Đơn giao hàng | delivery_id, order_id, dealer_id, status, shipper_id, shipped_at, delivered_at |
| delivery_items | Sản phẩm trong đơn giao | item_id, delivery_id, product_id, batch_id, quantity, actual_quantity |
| delivery_pod | Ảnh xác nhận giao | pod_id, delivery_id, image_url, captured_at, captured_by |
| delivery_failures | Log thất bại | failure_id, delivery_id, reason, decision, resolved_by, resolved_at |
| delivery_status_log | Lịch sử trạng thái | log_id, delivery_id, old_status, new_status, user_id, timestamp |

## Đặc tả trường

| Trường | Kiểu | Định dạng | Xác thực | Ghi chú |
|---|---|---|---|---|
| status | enum | READY/DELIVERING/FAILED/PARTIAL/DELIVERED/REJECTED | Required | Máy trạng thái |
| shipper_id | UUID | user_id | Required khi status = DELIVERING | Gán khi xuất phát |
| shipped_at | timestamp | ISO 8601 | Required khi status = DELIVERING | Thời điểm xuất phát |
| delivered_at | timestamp | ISO 8601 | Required khi status = DELIVERED | Thời điểm xác nhận |
| pod_image_url | string | URL | Required khi xác nhận giao | Ảnh POD |
| failure_reason | enum | NO_RECEIVER/WRONG_ADDRESS/REJECTED/VEHICLE_ISSUE/OTHER | Required khi status = FAILED | Lý do thất bại |
| failure_decision | enum | RETRY/RETURN_TO_INVENTORY | Required khi xử lý | Hướng xử lý |

---

# 11. BẢNG CÂU HỎI MỞ

## Câu hỏi chưa được giải quyết

| ID | Câu hỏi | Tại sao quan trọng | Trạng thái |
|---|---|---|---|
| Q-046 | POD có cần lưu ảnh thật hay chỉ simulation? | Tích hợp thực tế | Cần quyết định kỹ thuật |
| Q-047 | Giao lại (retry) — có giới hạn số lần thử không? | Quy trình | Cần chính sách |
| Q-048 | Trả hàng về kho — có cần kiểm tra chất lượng hàng trước khi nhập lại không? | Quy trình kho | Cần quy tắc |
| Q-049 | Có tích hợp API giao hàng bên thứ 3 (GrabExpress, Ahamove) không? | Tích hợp | Sau MVP |
| Q-050 | Shipper có thể xem danh sách đơn được giao trong ngày không? | Nghiệp vụ | Cần thiết kế |
| Q-051 | Có cần theo dõi GPS vị trí shipper realtime không? | Tích hợp | Sau MVP |
| Q-052 | Có cần in phiếu giao hàng (delivery note) không? | Nghiệp vụ | Sau MVP |

---

# 12. BỘ NHỚ RỦI RO

| Rủi ro | Mô tả | Mức độ | Giảm thiểu |
|---|---|---|---|
| Xác nhận giao sai | Shipper xác nhận giao nhưng chưa giao thực tế | 🔴 Cao | Bắt buộc POD, audit log |
| Công nợ cập nhật sai | Debt module lỗi, cập nhật không đúng số tiền | 🔴 Cao | Gọi API đồng bộ, rollback nếu fail |
| Trả kho sai | Hàng trả về kho nhưng không đúng lô | 🟡 Trung bình | Kiểm tra batch_id, xác nhận |
| Giao thiếu không được ghi nhận | Không cập nhật đúng số lượng đã giao | 🟡 Trung bình | Log đầy đủ, đối chiếu |
| Shipper bỏ đơn | Nhận đơn nhưng không giao, không báo | 🟡 Trung bình | Timeout, auto reassign |
| POD mất/không rõ | Không có bằng chứng giao hàng | 🟡 Trung bình | Lưu ảnh, backup |

---

# 13. KIỂM TOÁN & PHỤC HỒI

## Những gì được ghi log

| Hành động | Trường được log | Lưu giữ | Đường phục hồi |
|---|---|---|---|
| Xuất phát | người_dùng, thời gian, order_id | Vĩnh viễn | Transfer shipper |
| Xác nhận giao | người_dùng, thời gian, pod_url, debt_updated | Vĩnh viễn | Điều chỉnh công nợ nếu sai |
| Báo thất bại | người_dùng, thời gian, lý_do | Vĩnh viễn | Quản lý xử lý |
| Xử lý thất bại | người_dùng, quyết_định, thời gian | Vĩnh viễn | Không hoàn tác |
| Trả kho | người_dùng, thời gian, batch_id, quantity | Vĩnh viễn | Điều chỉnh nếu sai |

## Quy trình phục hồi

| Tình huống | Hành động phục hồi | Ai có thể |
|---|---|---|
| Xác nhận giao sai | Huỷ xác nhận (nếu trong ngày), điều chỉnh công nợ | Quản lý + Kế toán |
| Công nợ không được cập nhật | Gọi lại API debt/increase thủ công | Quản trị |
| Trả kho sai số lượng | Điều chỉnh tồn kho thủ công | Quản lý kho |

---

# 14. NGUYÊN TẮC THIẾT KẾ MVP

## Triết lý hệ thống

```text
Module Giao hàng KHÔNG phải:
  - Hệ thống theo dõi GPS realtime
  - Tối ưu hoá lộ trình giao hàng
  - Tích hợp với hãng vận chuyển bên thứ 3

Module Giao hàng LÀ:
  - Queue giao hàng đơn giản
  - Xác nhận giao có POD (simulate)
  - Tự động cập nhật công nợ
  - Xử lý thất bại cơ bản
```

## Triết lý UX

| Nguyên tắc | Thực thi |
|---|---|
| Card-based | Nhất quán với Picking, dễ đọc |
| Xác nhận nhanh | POD + 1 click là xong |
| Cảnh báo rõ ràng | Màu sắc phân biệt trạng thái |
| Tích hợp liền mạch | Công nợ tự động cập nhật |
| Thất bại có hướng xử lý | 2 lựa chọn rõ ràng |

---

# 15. ƯU TIÊN TRIỂN KHAI

## P0 — Bắt buộc cho MVP

- Queue dạng card (5 trạng thái)
- Xuất phát giao hàng
- Xác nhận đã giao (có POD simulation)
- Tự động cập nhật công nợ (gọi Debt module)
- Báo thất bại (chọn lý do)
- Xử lý thất bại (Giao lại / Trả kho)

## P1 — Nên có

- Drawer chi tiết giao hàng (timeline)
- Drawer kết quả giao hàng
- Drawer xử lý thất bại (2 lựa chọn)
- Giao thiếu (hiển thị từ Picking)
- Bộ lọc queue
- Cảnh báo nghiệp vụ (click để lọc)

## P2 — Có thể có (sau MVP)

- Tích hợp POD ảnh thật (upload file)
- Tích hợp API giao hàng (GrabExpress, Ahamove)
- Theo dõi GPS shipper
- In phiếu giao hàng
- Báo cáo tỷ lệ giao thành công

---

# 16. TÓM TẮT CÂU HỎI MỞ (cho Nhóm Sản phẩm)

| Ưu tiên | Câu hỏi | Người phụ trách |
|---|---|---|
| 🔴 Cao | Q-046: POD — lưu ảnh thật hay simulation? | Kỹ thuật |
| 🔴 Cao | Q-047: Giao lại — giới hạn số lần thử? | Quản lý giao hàng |
| 🟡 Trung bình | Q-048: Trả kho — có kiểm tra chất lượng hàng trước khi nhập? | Quản lý kho |
| 🟡 Trung bình | Q-050: Shipper xem danh sách đơn trong ngày? | Sản phẩm |
| 🟢 Thấp | Q-049: Tích hợp API giao hàng bên thứ 3? | Sản phẩm |
| 🟢 Thấp | Q-051: GPS theo dõi shipper? | Sản phẩm |
| 🟢 Thấp | Q-052: In phiếu giao hàng? | Sản phẩm |

---

# Delivery Module — System Memory Board v1.0 (Tiếng Việt)

- Dựa trên HTML đã được chuyển đổi từ wireframe
- Đặc thù: POD · Tự động cập nhật công nợ · Xử lý thất bại (2 hướng)
- Tương thích với: Picking, Debt, Inventory, Dealer modules