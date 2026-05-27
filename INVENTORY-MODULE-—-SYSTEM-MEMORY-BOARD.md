# INVENTORY MODULE — SYSTEM MEMORY BOARD (TIẾNG VIỆT)

> Dựa trên wireframe: Inventory Management MVP · Đặc thù nông hoá chất · FEFO · Kiểm dịch

---

# 1. MỤC ĐÍCH MODULE

| Trường | Nội dung |
|---|---|
| Module | Quản lý Kho hàng |
| Loại | Module ERP Nghiệp vụ |
| Mục tiêu | Theo dõi tồn kho, quản lý lô hàng, giám sát hạn sử dụng, xuất hàng theo FEFO |
| Người dùng chính | Thủ kho / Quản lý kho / Quản trị |
| Ưu tiên | Chính xác số lượng, cảnh báo hạn sử dụng kịp thời |
| Phong cách UX | Dẫn dắt bằng cảnh báo · Card cho lô hàng · Drawer cho nhập/xuất/điều chỉnh |
| Đặc thù ngành | Nông hoá chất (thuốc BVTV, phân bón) — có hạn sử dụng, kiểm dịch, FEFO |

---

# 2. ĐỐI TƯỢNG NGHIỆP VỤ CỐT LÕI

| Đối tượng | Mô tả |
|---|---|
| Sản phẩm | Hàng hoá trong kho (thuốc BVTV, phân bón) |
| Lô hàng (Batch) | Một đợt nhập kho, có mã lô, hạn sử dụng, vị trí lưu trữ |
| Tồn kho (On Hand) | Tổng số lượng vật lý trong kho |
| Đã phân bổ (Allocated) | Số lượng đã giữ cho đơn hàng, chưa xuất |
| Khả dụng (Available) | Tồn kho − Đã phân bổ (có thể bán/phân bổ thêm) |
| Hạn sử dụng (Expiry Date) | Ngày hết hạn của lô hàng |
| FEFO | First Expired, First Out — lô hết hạn sớm nhất xuất trước |
| Kiểm dịch (Quarantine) | Lô hàng bị cách ly, chưa được phép xuất |
| Vị trí lưu kho | Mã kệ, mã kho (VD: R12-S03, kho HCM-A1) |
| Biến động kho | Lịch sử nhập/xuất/điều chỉnh |
| Cảnh báo | Thông báo về hết hạn, tồn thấp, kiểm dịch |
| Ngưỡng tồn kho tối thiểu | Mức cảnh báo khi tồn kho dưới ngưỡng |

---

# 3. MÁY TRẠNG THÁI KHO

## Trạng thái Sản phẩm (tổng thể)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   BÌNH THƯỜNG         →        SẮP HẾT HẠN        →       QUÁ HẠN      │
│   (tồn đủ,                     (có lô hết hạn            (đã quá hạn    │
│    hạn > 90 ngày)               trong ≤ 90 ngày)          sử dụng)      │
│       │                              │                         │         │
│       │                              │                         │         │
│       ↓                              ↓                         ↓         │
│   Xuất được                    Xuất được                   KHÔNG XUẤT   │
│   bình thường                  (ưu tiên FEFO)              (chờ xử lý)  │
│                                                                         │
│   TỒN THẤP ──────────────────────────────────────────────────────────→│
│   (dưới ngưỡng tối thiểu) — cảnh báo độc lập                           │
│                                                                         │
│   KIỂM DỊCH ──────────────────────────────────────────────────────────→│
│   (lô bị cách ly) — KHÔNG XUẤT, chờ giải phóng                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Trạng thái Lô hàng

| Trạng thái | Ý nghĩa | Điều kiện | Xuất được? |
|---|---|---|---|
| Bình thường | Lô còn hạn dài | HSD > 90 ngày | ✅ Có |
| Sắp hết hạn | Cần xuất sớm | HSD ≤ 90 ngày | ✅ Có (ưu tiên FEFO) |
| Nguy kịch | Sắp quá hạn | HSD ≤ 30 ngày | ✅ Có (khẩn cấp) |
| Quá hạn | Không thể xuất | HSD < hôm nay | ❌ Không |
| Kiểm dịch | Chờ phê duyệt | Cờ quarantine = true | ❌ Không |

## Trạng thái Tồn kho (theo sản phẩm)

| Trạng thái | Ý nghĩa | Điều kiện | Cảnh báo |
|---|---|---|---|
| Bình thường | Tồn kho đủ | Available ≥ Min stock | 🟢 Xanh |
| Tồn thấp | Cần nhập thêm | Available < Min stock | 🟡 Vàng |
| Hết hàng | Không còn để bán | Available = 0 | 🔴 Đỏ |
| Tồn đầy | Gần đầy kho (tuỳ config) | Available ≥ Max stock (nếu có) | 🟣 Tím |

---

# 4. QUY TẮC NGHIỆP VỤ CỐT LÕI

## Quy tắc Tồn kho & Tính toán

| ID luật | Luật | Hành động hệ thống | Ghi chú |
|---|---|---|---|
| INV-001 | Tồn kho (On Hand) = Tổng nhập − Tổng xuất (theo lô) | Tính toán sau mỗi giao dịch | Theo dõi theo lô |
| INV-002 | Khả dụng = Tồn kho − Đã phân bổ | Tính toán thời gian thực | Dùng cho đặt hàng |
| INV-003 | Đã phân bổ = Tổng số lượng trong đơn hàng đã duyệt chưa xuất | Cập nhật khi có đơn mới | Giữ hàng cho đơn |
| INV-004 | Khi xuất kho → Giải phóng phân bổ → Giảm tồn kho | Giao dịch atomic | Tránh double booking |

## Quy tắc FEFO (First Expired, First Out)

| ID luật | Luật | Hành động hệ thống | Ưu tiên |
|---|---|---|---|
| INV-005 | Xuất kho phải chọn lô có hạn sử dụng sớm nhất | Tự động đề xuất lô FEFO | ⭐ Cao nhất |
| INV-006 | Không thể xuất lô quá hạn | Chặn, hiển thị lỗi | Cứng |
| INV-007 | Không thể xuất lô đang kiểm dịch | Chặn, yêu cầu giải phóng | Cứng |
| INV-008 | UI hiển thị lô FEFO với badge [FEFO] ⭐ | Đánh dấu trong danh sách lô | UX |

## Quy tắc Hạn sử dụng (Expiry)

| ID luật | Luật | Nhóm | Màu bar | Hành động |
|---|---|---|---|---|
| INV-009 | HSD > 90 ngày | Bình thường | 🟢 Xanh | Không cảnh báo |
| INV-010 | 30 < HSD ≤ 90 ngày | Sắp hết hạn | 🟡 Vàng | Cảnh báo, ưu tiên FEFO |
| INV-011 | HSD ≤ 30 ngày | Nguy kịch | 🔴 Đỏ | Cảnh báo khẩn cấp |
| INV-012 | HSD < hôm nay | Quá hạn | ⚫ Đen | Chặn xuất, báo huỷ |

## Quy tắc Cảnh báo

| ID luật | Luật | Loại cảnh báo | Click lọc |
|---|---|---|---|
| INV-013 | Bất kỳ lô nào có HSD ≤ 90 ngày | "X lô sắp hết hạn" | Lọc lô theo expiry |
| INV-014 | Bất kỳ sản phẩm nào có Available < Min stock | "X sản phẩm tồn thấp" | Lọc sản phẩm theo tồn kho |
| INV-015 | Bất kỳ lô nào có quarantine = true | "X lô đang kiểm dịch" | Lọc lô theo quarantine |
| INV-016 | Badge trên sidebar = Tổng(HSD≤90 + tồn thấp + kiểm dịch) | Badge đỏ [n] | — |

## Quy tắc Nhập kho

| ID luật | Luật | Hành động hệ thống | Xác thực |
|---|---|---|---|
| INV-017 | Mã lô phải là duy nhất | Kiểm tra trước khi nhập | Tránh trùng lặp |
| INV-018 | HSD phải > ngày nhập | Kiểm tra | Không thể nhập lô quá hạn |
| INV-019 | Số lượng nhập > 0 | Kiểm tra | Số dương |
| INV-020 | Vị trí lưu kho có thể để trống nhưng khuyến khích nhập | Gợi ý, không bắt buộc | Hỗ trợ quản lý kho |

## Quy tắc Điều chỉnh kho (Kiểm kê)

| ID luật | Luật | Hành động hệ thống | Dấu vết |
|---|---|---|---|
| INV-021 | Điều chỉnh chỉ được thực hiện bởi quản lý kho | Phân quyền | Bắt buộc |
| INV-022 | Chênh lệch phải có lý do | Bắt buộc nhập lý do | Log đầy đủ |
| INV-023 | Điều chỉnh được ghi nhật ký riêng (khác nhập/xuất thường) | Log riêng biệt | Kiểm toán |

---

# 5. LUỒNG BỘ NHỚ

## FLOW-INV-001 — Nhập kho (tạo lô mới)

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [+ Nhập hàng] trên thanh công cụ HOẶC [Nhập thêm hàng] từ drawer chi tiết |
| Giao diện | Drawer — Nhập kho |
| Đầu vào | Sản phẩm (chọn), Mã lô, Hạn sử dụng, Số lượng, Đơn vị tính, Kho, Vị trí kệ, Ghi chú |
| Xác thực | Mã lô duy nhất, HSD > ngày nhập, Số lượng > 0, Sản phẩm tồn tại |
| Hành động hệ thống | 1. Tạo lô hàng mới<br>2. Cập nhật tồn kho sản phẩm (+số lượng)<br>3. Ghi nhận biến động (Nhập kho +)<br>4. Cập nhật progress bar expiry<br>5. Kiểm tra lại cảnh báo tồn thấp (giảm nếu có)<br>6. Làm mới bảng tồn kho<br>7. Đóng drawer<br>8. Hiển thị thông báo thành công |
| Kết quả | Hàng mới có trong kho, sẵn sàng xuất |
| Đặc biệt | Mã lô có thể sinh tự động: {Mã SP}-YYYYMMDD |

## FLOW-INV-002 — Xuất kho (theo FEFO) — từ module Picking

| Trường | Nội dung |
|---|---|
| Kích hoạt | Từ module Picking, khi xác nhận lấy hàng |
| Giao diện | Drawer Picking (module riêng) |
| Đầu vào | Sản phẩm, Số lượng cần xuất, Lô được chọn (theo FEFO) |
| Xác thực | Lô không quá hạn, không kiểm dịch, đủ số lượng |
| Hành động hệ thống | 1. Giảm tồn kho lô (-số lượng)<br>2. Giảm tồn kho sản phẩm<br>3. Giải phóng phân bổ (nếu có)<br>4. Ghi nhận biến động (Xuất kho −)<br>5. Nếu lô hết → Đánh dấu lô là hết<br>6. Kiểm tra lại ngưỡng tồn thấp<br>7. Cập nhật bảng tồn kho |
| Kết quả | Hàng được xuất, tồn kho giảm |
| FEFO đảm bảo | Hệ thống ưu tiên lô HSD sớm nhất |

## FLOW-INV-003 — Xem chi tiết sản phẩm

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click dòng bảng tồn kho |
| Giao diện | Drawer — Chi tiết sản phẩm |
| Dữ liệu hiển thị | Thông tin sản phẩm, tồn kho, đã phân bổ, khả dụng, đơn vị tính, kho lưu trữ, số lô đang có, HSD gần nhất, trạng thái |
| Hành động có sẵn | [Xem chi tiết lô hàng], [Xem biến động tồn kho], [Nhập thêm hàng] |
| Hành động hệ thống | Lấy dữ liệu sản phẩm, lấy danh sách lô, lấy biến động gần đây |
| Kết quả | Toàn bộ thông tin sản phẩm và lô hàng |

## FLOW-INV-004 — Xem danh sách lô (FEFO)

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Xem lô] trên bảng HOẶC từ drawer chi tiết |
| Giao diện | Drawer — Chi tiết lô hàng |
| Dữ liệu hiển thị | Danh sách tất cả lô của sản phẩm, xếp theo HSD tăng dần (FEFO), hiển thị vị trí, số lượng, phân bổ |
| Điểm đặc biệt | Lô FEFO (HSD sớm nhất) được đánh dấu ⭐ |
| Trạng thái lô | Bình thường / Sắp hết hạn / Quá hạn / Kiểm dịch |
| Hành động có sẵn | [Quay lại], [Điều chỉnh kho] (cho từng lô) |
| Nguyên tắc FEFO | Lô hết hạn sớm nhất luôn ở đầu danh sách |

## FLOW-INV-005 — Xem biến động tồn kho

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Biến động] trên bảng HOẶC từ drawer chi tiết |
| Giao diện | Drawer — Biến động tồn kho |
| Tab | [Tất cả] [Nhập kho] [Xuất kho] |
| Dữ liệu hiển thị | Lịch sử giao dịch: Thời gian, Loại, Số lượng, Mã tham chiếu (đơn hàng, phiếu nhập) |
| Màu sắc | Nhập kho (+): 🟢 Xanh, Xuất kho (−): 🔴 Đỏ, Điều chỉnh: 🔵 Xanh dương |
| Hành động hệ thống | Lấy lịch sử biến động (90 ngày hoặc toàn bộ) |
| Kết quả | Dấu vết đầy đủ của mọi thay đổi tồn kho |

## FLOW-INV-006 — Điều chỉnh tồn kho (kiểm kê)

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Điều chỉnh kho] từ drawer lô hàng |
| Giao diện | Drawer — Điều chỉnh tồn kho |
| Quyền | Chỉ Quản lý kho / Quản trị |
| Đầu vào | Chọn lô, Số lượng thực tế (đếm được), Lý do điều chỉnh, Ghi chú |
| Xác thực | Lý do không được trống, Số lượng ≥ 0 |
| Hành động hệ thống | 1. Tính chênh lệch (Thực tế − Hệ thống)<br>2. Cập nhật tồn kho lô<br>3. Cập nhật tồn kho sản phẩm<br>4. Ghi nhận biến động (Điều chỉnh, màu xanh dương)<br>5. Ghi log kiểm toán (lý do, người thực hiện)<br>6. Nếu chênh lệch lớn → Cảnh báo thêm<br>7. Làm mới bảng tồn kho<br>8. Đóng drawer<br>9. Hiển thị thông báo |
| Rủi ro | Có thể che dấu mất mát hàng hoá — cần giám sát log |

## FLOW-INV-007 — Lọc theo cảnh báo

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click cảnh báo nghiệp vụ (đỏ/vàng/tím) |
| Hành động giao diện | Áp dụng bộ lọc cho bảng tồn kho |
| Bộ lọc | "Sắp hết hạn" → HSD ≤ 90 ngày<br>"Tồn thấp" → Available < Min stock<br>"Kiểm dịch" → quarantine = true |
| Hành động hệ thống | Hiển thị lại bảng với bộ lọc, làm nổi bật chip lọc đang hoạt động |
| Kết quả | Danh sách tập trung các sản phẩm/lô có vấn đề |

---

# 6. CHUỖI SỰ KIỆN

## Chuỗi sự kiện — Nhập kho

```text
Người dùng click [Xác nhận nhập]
         ↓
   Xác thực dữ liệu đầu vào
         ↓
   Tạo lô hàng mới (batch_id, expiry_date, location)
         ↓
   UPDATE product SET on_hand = on_hand + quantity
         ↓
   IF allocated > 0 → available = on_hand - allocated (recalc)
         ↓
   Ghi biến động: type = RECEIPT, amount = +quantity
         ↓
   Kiểm tra expiry date → Cập nhật warning flags
         ↓
   IF on_hand >= min_stock → Giảm/ xoá cảnh báo tồn thấp
         ↓
   Làm mới bảng tồn kho
         ↓
   Cập nhật thẻ KPI
         ↓
   Hiển thị thông báo thành công
         ↓
   Đóng drawer
```

## Chuỗi sự kiện — Xuất kho (từ Picking)

```text
Picking module xác nhận lấy hàng (chọn lô theo FEFO)
         ↓
   Kiểm tra lô có khả dụng không (hết hạn? kiểm dịch?)
         ↓
   IF không khả dụng → Từ chối, yêu cầu chọn lô khác
         ↓
   UPDATE batch SET quantity = quantity - picked_qty
         ↓
   UPDATE product SET on_hand = on_hand - picked_qty
         ↓
   IF allocated > 0 → allocated = allocated - picked_qty
         ↓
   Ghi biến động: type = ISSUE, amount = -picked_qty
         ↓
   IF batch.quantity == 0 → Đánh dấu lô là hết (inactive)
         ↓
   IF on_hand < min_stock → Kích hoạt cảnh báo tồn thấp
         ↓
   Làm mới bảng tồn kho
         ↓
   Thông báo cho Picking module thành công
```

## Chuỗi sự kiện — Đơn hàng được tạo (từ Order module, ảnh hưởng phân bổ)

```text
Đơn hàng được duyệt (từ Order module)
         ↓
   Order module yêu cầu phân bổ tồn kho
         ↓
   Inventory module áp dụng FEFO: chọn lô có HSD sớm nhất
         ↓
   UPDATE batch SET allocated = allocated + order_qty (theo từng lô)
         ↓
   UPDATE product SET allocated = allocated + order_qty
         ↓
   Recalc available = on_hand - allocated
         ↓
   IF available < 0 → Báo thiếu tồn kho cho Order module
         ↓
   Order module xử lý theo validation (Cần xem xét)
         ↓
   Lưu thông tin phân bổ theo lô
```

## Chuỗi sự kiện — Hết hạn hàng ngày (Cron job)

```text
Chạy hàng ngày lúc 00:00
         ↓
   Quét tất cả lô có HSD <= 30 ngày
         ↓
   Kích hoạt cảnh báo "Nguy kịch" (đỏ)
         ↓
   Quét tất cả lô có HSD <= 90 ngày
         ↓
   Kích hoạt cảnh báo "Sắp hết hạn" (vàng)
         ↓
   Quét tất cả lô có HSD < hôm nay
         ↓
   Đánh dấu quá hạn, chặn xuất
         ↓
   Cập nhật badge trên sidebar
         ↓
   (Tuỳ chọn) Gửi email thông báo cho quản lý kho
```

---

# 7. BỘ NHỚ LOGIC GIAO DIỆN

## Cột tính toán trong Bảng Tồn kho

| Cột | Logic | Định dạng | Quy tắc màu |
|---|---|---|---|
| Tên sản phẩm | product.name + code | Dòng 1: Tên<br>Dòng 2: Mã | — |
| Tồn kho | on_hand | {value} {unit} | Bình thường |
| Đã phân bổ | allocated | {value} {unit} | Vàng nếu > 0 |
| Khả dụng | on_hand − allocated | {value} {unit} | Xanh nếu > min_stock |
| HSD gần nhất | min(expiry_date of all batches) | Progress bar + số ngày | Xanh >90, Vàng 31-90, Đỏ ≤30 |
| Trạng thái | Dựa trên expiry + stock level | Chip | Xanh/Vàng/Đỏ/Tím |

## Logic thanh HSD (Expiry Bar)

| Màu | Điều kiện | Mức độ rủi ro |
|---|---|---|
| 🟢 Xanh | HSD > 90 ngày | Bình thường |
| 🟡 Vàng | 31 ≤ HSD ≤ 90 ngày | Cần theo dõi |
| 🔴 Đỏ | HSD ≤ 30 ngày | Khẩn cấp |

## Logic thẻ KPI

| KPI | Cách tính | Nguồn | Màu |
|---|---|---|---|
| Tổng sản phẩm | COUNT(distinct product_id) | Bảng sản phẩm | Bình thường |
| Lô sắp hết hạn | COUNT(batch where HSD ≤ 90 ngày) | Bảng lô | 🔴 Đỏ |
| Tồn kho thấp | COUNT(product where available < min_stock) | Bảng sản phẩm | 🟡 Vàng |
| Lô kiểm dịch | COUNT(batch where quarantine = true) | Bảng lô | 🟣 Tím |

## Logic cảnh báo nghiệp vụ

| Cảnh báo | Điều kiện | Click lọc |
|---|---|---|
| 🔴 X lô sắp hết hạn | COUNT(HSD ≤ 90) > 0 | Lọc: HSD ≤ 90 |
| 🟡 X sản phẩm tồn thấp | COUNT(available < min_stock) > 0 | Lọc: tồn thấp |
| 🟣 X lô kiểm dịch | COUNT(quarantine = true) > 0 | Lọc: kiểm dịch |

---

# 8. MA TRẬN HÀNH ĐỘNG

| Hành động | Vai trò được phép | Điều kiện | Hành vi hệ thống |
|---|---|---|---|
| Xem bảng tồn kho | Thủ kho, Quản lý kho, Quản trị | Luôn luôn | Toàn quyền truy cập |
| Xem chi tiết sản phẩm | Thủ kho, Quản lý kho, Quản trị | Sản phẩm tồn tại | Drawer chi tiết |
| Xem lô hàng | Thủ kho, Quản lý kho | Sản phẩm tồn tại | Drawer FEFO |
| Xem biến động | Thủ kho, Quản lý kho, Kế toán | Sản phẩm tồn tại | Lịch sử giao dịch |
| Nhập kho | Thủ kho, Quản lý kho | HSD > ngày nhập, mã lô duy nhất | Tạo lô, tăng tồn kho |
| Điều chỉnh kho | Quản lý kho, Quản trị | Có lý do, có quyền | Ghi log, cập nhật tồn kho |
| Xuất kho | Thủ kho (qua Picking) | Đơn hàng đã duyệt, FEFO | Giảm tồn kho, giải phóng phân bổ |
| Giải phóng kiểm dịch | Quản lý kho, Quản trị | Chỉ định | Chuyển trạng thái lô |

---

# 9. PHỤ THUỘC ĐA MODULE

## Module ảnh hưởng đến Kho hàng

| Module | Sự kiện | Hành động của Kho |
|---|---|---|
| Picking | Xác nhận lấy hàng | Xuất kho, giảm tồn, giải phóng phân bổ |
| Order | Đơn hàng được duyệt | Phân bổ tồn kho theo FEFO |
| Order | Đơn hàng bị huỷ | Giải phóng phân bổ, cộng lại khả dụng |

## Module bị ảnh hưởng bởi Kho hàng

| Module | Thay đổi của Kho | Hành động cần thiết |
|---|---|---|
| Order | Thiếu tồn kho | Từ chối/ Cần xem xét đơn hàng |
| Picking | Không đủ hàng để xuất | Báo thiếu hàng, chờ xử lý |
| Order | Hết hạn lô | Cập nhật trạng thái, thông báo |

---

# 10. TỪ ĐIỂN DỮ LIỆU

## Bảng cốt lõi

| Bảng | Mục đích | Trường chính |
|---|---|---|
| products | Danh mục sản phẩm | product_id, code, name, unit, min_stock, max_stock |
| batches | Lô hàng | batch_id, product_id, batch_code, expiry_date, quantity, allocated, location, quarantine, status |
| inventory | Tồn kho tổng hợp | product_id, on_hand, allocated, available, last_updated |
| inventory_transactions | Biến động kho | transaction_id, product_id, batch_id, type, quantity, reference, user_id, timestamp |
| inventory_adjustments | Điều chỉnh kiểm kê | adjustment_id, batch_id, old_quantity, new_quantity, reason, user_id, timestamp |

## Đặc tả trường

| Trường | Kiểu | Định dạng | Xác thực | Ghi chú |
|---|---|---|---|---|
| batch_code | string(30) | {product_code}-YYYYMMDD | Required, unique | Có thể sinh tự động |
| expiry_date | date | YYYY-MM-DD | Required, > today | Ngày hết hạn |
| quantity | decimal(15,2) | Số | ≥ 0 | Số lượng lô |
| allocated | decimal(15,2) | Số | ≥ 0, ≤ quantity | Đã giữ cho đơn |
| location | string(20) | {kho}-{kệ} | Optional | VD: HCM-A1, R12-S03 |
| quarantine | boolean | true/false | Default false | Kiểm dịch |
| transaction_type | enum | RECEIPT/ISSUE/ADJUSTMENT | Required | Loại biến động |
| min_stock | decimal(15,2) | Số | ≥ 0 | Ngưỡng tồn thấp |
| unit | enum | lít/kg/gói/chai | Required | Đơn vị tính |

---

# 11. BẢNG CÂU HỎI MỞ

## Câu hỏi chưa được giải quyết

| ID | Câu hỏi | Tại sao quan trọng | Trạng thái |
|---|---|---|---|
| Q-025 | Ngưỡng "tồn thấp" có thể cấu hình theo sản phẩm không? | Linh hoạt quản lý | Cần thiết kế |
| Q-026 | Lô quá hạn có tự động huỷ hay cần thao tác thủ công? | Tự động dọn dẹp | Cần quy trình |
| Q-027 | Có cho phép xuất lô trước khi có đơn (xuất mượn) không? | Nghiệp vụ đặc biệt | Cần quy tắc |
| Q-028 | Kiểm dịch — ai có quyền giải phóng? | Phân quyền | Cần chính sách |
| Q-029 | FEFO có bị ghi đè thủ công trong trường hợp đặc biệt không? | Linh hoạt xuất hàng | Cần quy tắc |
| Q-030 | Có hỗ trợ nhiều kho vật lý không? | Khả năng mở rộng | Sau MVP |
| Q-031 | Có tích hợp quét mã vạch khi nhập/xuất không? | Tăng tốc thao tác | Sau MVP |

---

# 12. BỘ NHỚ RỦI RO

| Rủi ro | Mô tả | Mức độ | Giảm thiểu |
|---|---|---|---|
| Xuất nhầm lô | Không tuân thủ FEFO, lô cũ bị bỏ lại | 🔴 Cao | Hệ thống tự động đề xuất, chặn chọn lô sai |
| Kiểm dịch lẫn lộn | Lô kiểm dịch được xuất nhầm | 🔴 Cao | Chặn cứng, không cho xuất |
| Tồn kho âm | Xuất nhiều hơn tồn do race condition | 🔴 Cao | Kiểm tra trước khi xuất, dùng lock |
| Hết hạn không được xử lý | Lô quá hạn vẫn trong kho, chiếm chỗ | 🟡 Trung bình | Cron hàng ngày, cảnh báo, báo cáo |
| Điều chỉnh sai | Nhập sai số lượng kiểm kê, che dấu mất mát | 🟡 Trung bình | Log đầy đủ, cần lý do, giám sát |
| Phân bổ không chính xác | Đơn huỷ nhưng phân bổ không được giải phóng | 🟡 Trung bình | Sự kiện từ Order module, cleanup job |

---

# 13. KIỂM TOÁN & PHỤC HỒI

## Những gì được ghi log

| Hành động | Trường được log | Lưu giữ | Đường phục hồi |
|---|---|---|---|
| Nhập kho | người_dùng, thời gian, số_lượng, mã_lô, HSD | Vĩnh viễn | Không thể xoá, chỉ điều chỉnh |
| Xuất kho | người_dùng, thời gian, số_lượng, mã_lô, tham_chiếu_đơn | Vĩnh viễn | Không thể xoá, chỉ điều chỉnh |
| Điều chỉnh | người_dùng, thời gian, số_cũ, số_mới, lý_do | Vĩnh viễn | Có thể đảo ngược bằng điều chỉnh khác |
| Giải phóng kiểm dịch | người_dùng, thời gian, mã_lô, lý_do | Vĩnh viễn | Log riêng |

## Quy trình phục hồi

| Tình huống | Hành động phục hồi | Ai có thể |
|---|---|---|
| Nhập sai số lượng | Điều chỉnh kho với lý do "Sửa lỗi nhập" | Quản lý kho |
| Xuất nhầm lô | Ghi nhận nhập lại + điều chỉnh (phức tạp) | Quản lý kho + Kế toán |
| Sai HSD khi nhập | Tạo lô mới đúng, điều chỉnh lô cũ về 0 | Quản lý kho |

---

# 14. NGUYÊN TẮC THIẾT KẾ MVP

## Triết lý hệ thống

```text
Module Kho hàng KHÔNG phải:
  - Hệ thống quản lý kho đa vị trí phức tạp (WMS)
  - Theo dõi chi tiết từng kệ hàng
  - Tối ưu hoá vị trí lưu trữ

Module Kho hàng LÀ:
  - Theo dõi tồn kho chính xác theo lô
  - Đảm bảo FEFO cho nông hoá chất
  - Cảnh báo hết hạn và tồn thấp
  - Hỗ trợ kiểm dịch
```

## Triết lý UX

| Nguyên tắc | Thực thi |
|---|---|
| Tra cứu nhanh | Lọc theo trạng thái, tìm kiếm theo tên/mã lô |
| FEFO trực quan | Badge ⭐ cho lô ưu tiên, progress bar màu |
| Cảnh báo rõ ràng | Màu sắc phân biệt hết hạn/tồn thấp/kiểm dịch |
| Thao tác nhanh | Drawer cho nhập/điều chỉnh, không trang mới |
| Dấu vết đầy đủ | Mọi biến động được ghi log |

---

# 15. ƯU TIÊN TRIỂN KHAI

## P0 — Bắt buộc cho MVP

- Bảng tồn kho (sản phẩm, tồn, khả dụng, HSD gần nhất)
- Nhập kho (tạo lô mới)
- Xuất kho (tích hợp Picking, FEFO)
- Cảnh báo hết hạn (≤90 ngày, ≤30 ngày)
- Cảnh báo tồn thấp
- Badge trên sidebar (tổng cảnh báo)

## P1 — Nên có

- Drawer chi tiết sản phẩm
- Drawer danh sách lô (FEFO, có badge ⭐)
- Drawer biến động tồn kho
- Bộ lọc (Tất cả, Sắp hết hạn, Tồn thấp, Kiểm dịch)
- Điều chỉnh kho (kiểm kê)

## P2 — Có thể có (sau MVP)

- Cảnh báo kiểm dịch (tím) — đã có trong P0 nhưng có thể sau
- Xuất báo cáo tồn kho (Excel)
- Sinh mã lô tự động
- Gợi ý vị trí lưu kho
- Nhiều kho vật lý
- Quét mã vạch

---

# 16. TÓM TẮT CÂU HỎI MỞ (cho Nhóm Sản phẩm)

| Ưu tiên | Câu hỏi | Người phụ trách |
|---|---|---|
| 🔴 Cao | Q-025: Ngưỡng tồn thấp — cấu hình theo sản phẩm? | Quản lý kho |
| 🔴 Cao | Q-028: Kiểm dịch — ai có quyền giải phóng? | Quản lý kho + Pháp lý |
| 🟡 Trung bình | Q-026: Lô quá hạn — tự động huỷ hay thủ công? | Quản lý kho |
| 🟡 Trung bình | Q-029: FEFO có được ghi đè thủ công không? | Quản lý kho |
| 🟢 Thấp | Q-027: Xuất mượn trước đơn — có hỗ trợ không? | Nghiệp vụ |
| 🟢 Thấp | Q-030: Nhiều kho — có trong MVP không? | Sản phẩm |
| 🟢 Thấp | Q-031: Quét mã vạch — có không? | Sản phẩm |

---

# Inventory Module — System Memory Board v1.0 (Tiếng Việt)

- Dựa trên wireframe: Inventory Management MVP
- Đặc thù: Nông hoá chất · FEFO · Kiểm dịch
- Tương thích với: Picking, Order modules