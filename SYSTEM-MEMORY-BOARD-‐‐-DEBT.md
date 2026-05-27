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
```

## Trạng thái Tín dụng (dựa trên hạn mức)

```text
HOẠT ĐỘNG                    CẢNH BÁO                       KHOÁ
(khả dụng > 0)        (khả dụng ≤ 0 nhưng            (khả dụng ≤ 0 VÀ
                      chưa khoá thủ công)             khoá thủ công HOẶC
                                                     quá hạn nghiêm trọng)

      │                          │                            │
      │                          │                            │
      ↓                          ↓                            ↓

 Được đặt hàng            Được đặt hàng?                 Không đặt hàng

                    (Câu hỏi mở: Q-010 tuỳ luật)
```

---

# 4. QUY TẮC NGHIỆP VỤ CỐT LÕI

## Quy tắc Tín dụng

| ID luật | Luật | Hành động hệ thống | Ghi đè |
|---|---|---|---|
| DBT-001 | Công nợ = Tổng(hoá đơn) − Tổng(thanh toán) | Tính toán sau mỗi thanh toán/hoá đơn | Không |
| DBT-002 | Hạn mức khả dụng = Hạn mức − Công nợ | Tính toán thời gian thực | Không |
| DBT-003 | Nếu khả dụng < 0 → Kích hoạt cảnh báo "Vượt hạn mức" | Hiển thị badge đỏ, làm nổi bật trong bảng | Không |
| DBT-004 | Xác thực đơn hàng: Khả dụng ≥ Giá trị đơn | Từ chối tạo đơn hàng | Quản trị ghi đè kèm log |

## Quy tắc Quá hạn

| ID luật | Luật | Nhóm quá hạn | Màu | Hành động |
|---|---|---|---|---|
| DBT-005 | Số ngày quá hạn = Hôm nay − Ngày đến hạn (hoá đơn cũ nhất chưa thanh toán) | — | — | Tính toán hàng ngày |
| DBT-006 | Nếu 0 < quá hạn ≤ 30 | 1-30 ngày | 🟡 Vàng | Chip cảnh báo |
| DBT-007 | Nếu 30 < quá hạn ≤ 60 | 31-60 ngày | 🟠 Hổ phách | Cảnh báo + alert |
| DBT-008 | Nếu 60 < quá hạn ≤ 90 | 61-90 ngày | 🔴 Đỏ | Nguy kịch + có thể khoá |
| DBT-009 | Nếu quá hạn > 90 | 90+ ngày | 🔴 Đỏ đậm | Khẩn cấp + khoá đặt hàng |

## Quy tắc Cảnh báo

| ID luật | Luật | Loại cảnh báo | Click hành động |
|---|---|---|---|
| DBT-010 | Bất kỳ đại lý nào có quá hạn > 0 | "X đại lý quá hạn" | Lọc bảng theo quá hạn |
| DBT-011 | Bất kỳ đại lý nào có khả dụng < 0 | "X đại lý vượt hạn mức" | Lọc bảng theo vượt hạn mức |
| DBT-012 | Badge trên sidebar = Đếm(CẢNH BÁO + VƯỢT HẠN MỨC) | Badge đỏ [n] | — |

## Quy tắc Thanh toán

| ID luật | Luật | Hành động hệ thống | Xác thực |
|---|---|---|---|
| DBT-013 | Số tiền thanh toán > 0 | Tạo giao dịch | Số dương |
| DBT-014 | Thanh toán không thể vượt quá công nợ hiện tại | Cho phép thanh toán một phần hoặc toàn bộ | Cảnh báo nhưng cho phép? (Câu hỏi mở: Q-011) |
| DBT-015 | Ngày thanh toán ≤ ngày hiện tại | Dùng ngày hệ thống hoặc thủ công | Không thể là tương lai |
| DBT-016 | Thanh toán được ghi → Tính lại công nợ ngay | Cập nhật giao diện thời gian thực | Quan trọng cho UX |

---

# 5. LUỒNG BỘ NHỚ

## FLOW-DBT-001 — Ghi thanh toán

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Thanh toán] trên dòng bảng HOẶC [+ Ghi thanh toán] trên thanh công cụ |
| Giao diện | Drawer — Ghi thanh toán |
| Đầu vào | Đại lý (được điền sẵn hoặc chọn), Số tiền, Ngày, Hình thức, Ghi chú |
| Xác thực | Số tiền > 0, Ngày ≤ hôm nay, Đại lý tồn tại |
| Hành động hệ thống | 1. Tạo giao dịch thanh toán<br>2. Cập nhật số dư công nợ đại lý<br>3. Tính lại hạn mức khả dụng<br>4. Làm mới nhóm quá hạn<br>5. Cập nhật dòng bảng<br>6. Đóng drawer<br>7. Hiển thị thông báo thành công |
| Kết quả | Công nợ giảm, bảng được cập nhật |
| Quan trọng | Thời gian thực — không cần tải lại trang |

## FLOW-DBT-002 — Xem chi tiết công nợ

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click dòng bảng |
| Giao diện | Drawer — Chi tiết đại lý |
| Dữ liệu hiển thị | Thông tin đại lý, công nợ hiện tại, hạn mức, thanh tiến độ sử dụng, trạng thái quá hạn, nhân viên phụ trách |
| Hành động có sẵn | [Thanh toán], [Xem sao kê] |
| Hành động hệ thống | Lấy dữ liệu công nợ mới nhất, lấy lịch sử giao dịch |
| Kết quả | Toàn bộ thông tin công nợ mà không rời trang |

## FLOW-DBT-003 — Xem sao kê

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click [Sao kê] trên dòng bảng |
| Giao diện | Drawer — Sao kê công nợ |
| Tab | [Lịch sử giao dịch] + [Tóm tắt] |
| Danh sách giao dịch | Hoá đơn (+), Thanh toán (−), Ngày, Mã tham chiếu |
| Tab Tóm tắt | Công nợ, hạn mức, tình trạng, nhân viên phụ trách |
| Hành động hệ thống | Lấy lịch sử giao dịch (90 ngày gần nhất hoặc toàn bộ) |
| Kết quả | Toàn bộ dấu vết kiểm toán |

## FLOW-DBT-004 — Lọc theo cảnh báo

| Trường | Nội dung |
|---|---|
| Kích hoạt | Click cảnh báo nghiệp vụ (thanh đỏ/vàng) |
| Hành động giao diện | Áp dụng bộ lọc cho bảng công nợ |
| Bộ lọc | "Quá hạn" → quá hạn > 0<br>"Vượt hạn mức" → khả dụng < 0 |
| Hành động hệ thống | Hiển thị lại bảng với bộ lọc, làm nổi bật chip lọc đang hoạt động |
| Kết quả | Danh sách tập trung các đại lý có vấn đề |

---

# 6. CHUỖI SỰ KIỆN

## Chuỗi sự kiện — Thanh toán được ghi

```text
Người dùng click [Xác nhận]
         ↓
   Xác thực dữ liệu thanh toán
         ↓
   Tạo giao dịch thanh toán
         ↓
   UPDATE dealer SET debt = debt - amount
         ↓
   Tính lại khả dụng = limit - debt
         ↓
   NẾU debt <= 0 → Xoá cờ quá hạn
         ↓
   NẾU khả dụng > 0 → Cập nhật trạng thái thành BÌNH THƯỜNG
         ↓
   Làm mới dòng bảng công nợ
         ↓
   NẾU đại lý đang trong danh sách đã lọc → Giữ hay xoá? (Câu hỏi mở: Q-012)
         ↓
   Cập nhật thẻ KPI (Tổng dư nợ, Số lượng quá hạn)
         ↓
   Cập nhật badge trên sidebar
         ↓
   Hiển thị thông báo thành công
         ↓
   Đóng drawer
```

## Chuỗi sự kiện — Đơn hàng được tạo (từ module Đơn hàng)

```text
Đơn hàng được tạo trong WooCommerce
         ↓
   Đồng bộ đơn hàng sang module Công nợ
         ↓
   Tạo giao dịch hoá đơn (+số tiền)
         ↓
   UPDATE dealer SET debt = debt + amount
         ↓
   Tính lại hạn mức khả dụng
         ↓
   NẾU khả dụng < 0 → Kích hoạt cảnh báo vượt hạn mức
         ↓
   Cập nhật quá hạn dựa trên ngày đến hạn
         ↓
   NẾU xác thực đơn hàng thất bại → Thông báo cho module Đơn hàng
         ↓
   Làm mới bảng công nợ
         ↓
   Cập nhật thẻ KPI
```

---

# 7. BỘ NHỚ LOGIC GIAO DIỆN

## Cột tính toán trong Bảng Công nợ

| Cột | Logic | Định dạng | Quy tắc màu |
|---|---|---|---|
| Dư nợ hiện tại | Công nợ hiện tại | {giá trị}M (triệu) | Bình thường |
| Hạn mức sử dụng | (nợ / hạn mức) × 100% | Thanh tiến độ + % | <80% xanh<br>80-99% vàng<br>≥100% đỏ |
| Tình trạng nợ | Số ngày quá hạn | "0–30 ngày" / "31–60 ngày" / "61–90 ngày" | Xám / Vàng / Đỏ |
| Trạng thái | Dựa trên nợ + quá hạn | Chip: Bình thường / Quá hạn / Vượt hạn mức | Xanh / Vàng / Đỏ |

## Logic thẻ KPI

| KPI | Cách tính | Nguồn |
|---|---|---|
| Tổng dư nợ | TỔNG(nợ) của tất cả đại lý có nợ > 0 | Bảng công nợ |
| Quá hạn | TỔNG(nợ) của đại lý có quá hạn > 0 | Tính toán quá hạn |
| Vượt hạn mức | ĐẾM(đại lý có khả dụng < 0) | Tính toán tín dụng |

## Logic cảnh báo nghiệp vụ

| Cảnh báo | Điều kiện | Click lọc |
|---|---|---|
| 🔴 X đại lý quá hạn | ĐẾM(quá hạn > 0) > 0 | Lọc: quá hạn = true |
| 🟡 X đại lý vượt hạn mức | ĐẾM(khả dụng < 0) > 0 | Lọc: vượt hạn mức = true |

### Nguyên tắc thiết kế quan trọng

```text
Cảnh báo là phím tắt nghiệp vụ, KHÔNG phải bảng phân tích.
Mỗi cảnh báo ánh xạ đến CHÍNH XÁC MỘT hành động lọc.
```

---

# 8. MA TRẬN HÀNH ĐỘNG

| Hành động | Vai trò được phép | Điều kiện | Hành vi hệ thống |
|---|---|---|---|
| Xem bảng công nợ | Kinh doanh, Kế toán, Quản trị | Luôn luôn | Toàn quyền truy cập |
| Ghi thanh toán | Kế toán, Quản trị | Đại lý tồn tại | Cập nhật công nợ thời gian thực |
| Xem sao kê | Kinh doanh, Kế toán, Quản trị | Đại lý tồn tại | Hiển thị lịch sử giao dịch |
| Xuất sao kê | Kế toán, Quản trị | (Phạm vi tương lai) | Không có trong MVP |
| Điều chỉnh hạn mức | Chỉ Quản trị | Có lý do | Cần dấu vết kiểm toán |
| Ghi đè khoá thủ công | Chỉ Quản trị | Khẩn cấp | Ghi log lý do + thông báo |

---

# 9. PHỤ THUỘC ĐA MODULE

## Module ảnh hưởng đến Công nợ

| Module | Sự kiện | Hành động của Công nợ |
|---|---|---|
| Đơn hàng | Đơn hàng được tạo | Thêm hoá đơn (+ nợ) |
| Giao hàng | Giao hàng được xác nhận | Đã tính ở đơn hàng — không thay đổi |
| Picking | — | Không ảnh hưởng trực tiếp |

## Module bị ảnh hưởng bởi Công nợ

| Module | Thay đổi của Công nợ | Hành động cần thiết |
|---|---|---|
| Đơn hàng | Đại lý vượt hạn mức | Chặn đơn hàng mới |
| Đơn hàng | Thanh toán được ghi | Kiểm tra lại đơn đang chờ (nếu hạn mức khả dụng) |
| Đại lý | Hạn mức thay đổi | Tính lại khả dụng, kiểm tra lại quyền đặt hàng |

---

# 10. TỪ ĐIỂN DỮ LIỆU

## Bảng cốt lõi

| Bảng | Mục đích | Trường chính |
|---|---|---|
| dealer_debt | Trạng thái công nợ hiện tại | dealer_id, debt_balance, credit_limit, available_credit, last_updated |
| debt_transactions | Tất cả biến động công nợ | transaction_id, dealer_id, type (HOÁ_ĐƠN/THANH_TOÁN), amount, date, reference |
| debt_aging | Tính toán quá hạn | dealer_id, aging_bucket, overdue_days, oldest_invoice_date |
| debt_alerts | Cảnh báo nghiệp vụ | alert_id, dealer_id, type, triggered_at, resolved_at |

## Đặc tả trường

| Trường | Kiểu | Định dạng | Xác thực | Ghi chú |
|---|---|---|---|---|
| debt_balance | decimal(15,2) | VND | ≥ 0 | Chưa thanh toán hiện tại |
| credit_limit | decimal(15,2) | VND | ≥ 0, NULL cho phép | NULL = không giới hạn |
| available_credit | decimal(15,2) | VND | Tính toán | limit − debt |
| overdue_days | integer | ngày | 0..365 | Tính toán hàng ngày |
| payment_amount | decimal(15,2) | VND | > 0 | Không thể vượt quá nợ? (Câu hỏi mở: Q-011) |
| transaction_type | enum | HOÁ_ĐƠN/THANH_TOÁN/ĐIỀU_CHỈNH | Bắt buộc | Loại quyết định + hoặc − |

---

# 11. BẢNG CÂU HỎI MỞ

## Câu hỏi chưa được giải quyết

| ID | Câu hỏi | Tại sao quan trọng | Trạng thái |
|---|---|---|---|
| Q-010 | Khi vượt hạn mức nhưng chưa khoá thủ công — đại lý vẫn có thể đặt hàng không? | Phụ thuộc module Đơn hàng | Cần quyết định sản phẩm |
| Q-011 | Thanh toán có thể vượt quá công nợ hiện tại (trả thừa) không? Nếu có, xử lý thế nào? | Nhất quán kế toán | Cần quy tắc tài chính |
| Q-012 | Sau thanh toán, nếu đại lý không còn khớp bộ lọc — xoá khỏi danh sách đã lọc hay giữ lại? | Nhất quán UX | Cần quyết định UX |
| Q-013 | "Quá hạn" tính thế nào — dựa trên hoá đơn cũ nhất chưa thanh toán hay tổng nợ? | Cốt lõi tính toán nợ | Cần quy tắc kế toán |
| Q-014 | Quản trị viên có thể ghi đè hạn mức tạm thời không (VD: mùa cao điểm)? | Linh hoạt bán hàng | Cần chính sách |
| Q-015 | Nhiều điều khoản thanh toán cho một đại lý (dòng sản phẩm khác nhau)? | Khả năng mở rộng | Sau MVP |
| Q-016 | Phân bổ thanh toán một phần — FIFO hay hoá đơn cũ nhất trước? | Chuẩn kế toán | Cần quy tắc tài chính |

---

# 12. BỘ NHỚ RỦI RO

| Rủi ro | Mô tả | Mức độ | Giảm thiểu |
|---|---|---|---|
| Không nhất quán công nợ | Điều kiện đua khi thanh toán + hoá đơn cập nhật cùng lúc | 🔴 Cao | Dùng khoá giao dịch, hàng đợi sự kiện |
| Cập nhật thời gian thực bị trễ | Giao diện hiển thị công nợ cũ sau thanh toán | 🟡 Trung bình | Cập nhật lạc quan, làm mới khi đóng drawer |
| Tính toán quá hạn sai | Quá hạn sai dẫn đến khoá không chính xác | 🔴 Cao | Kiểm thử logic quá hạn, đối chiếu hàng ngày |
| Lỗi thanh toán thủ công | Người dùng nhập sai số tiền | 🟡 Trung bình | Hộp thoại xác nhận, dấu vết kiểm toán, khả năng huỷ |
| Ảnh hưởng thay đổi hạn mức | Giảm hạn mức khi đại lý có đơn đang chờ | 🟡 Trung bình | Kiểm tra đơn đang chờ trước khi thay đổi, cảnh báo |
| Tiền tệ/Hiển thị triệu | Nhầm lẫn 247M vs 247,000,000 | 🟢 Thấp | Lưu đơn vị gốc, hiển thị có định dạng |

---

# 13. KIỂM TOÁN & PHỤC HỒI

## Những gì được ghi log

| Hành động | Trường được log | Lưu giữ | Đường phục hồi |
|---|---|---|---|
| Thanh toán được ghi | người_dùng, thời gian, số_tiền, đại_lý | Vĩnh viễn | Huỷ thanh toán (đảo ngược nợ) |
| Hạn mức thay đổi | người_dùng, thời gian, giá_trị_cũ, giá_trị_mới | Vĩnh viễn | Khôi phục về giá trị cũ |

## Quy trình phục hồi

| Tình huống | Hành động phục hồi | Ai có thể |
|---|---|---|
| Nhập sai thanh toán | Huỷ thanh toán trong module Công nợ | Kế toán |
| Sai hạn mức | Khôi phục về giá trị cũ | Quản trị viên |

---

# 14. NGUYÊN TẮC THIẾT KẾ MVP

## Triết lý hệ thống

```text
Module Công nợ KHÔNG phải:
  - Báo cáo tài chính
  - Bảng phân tích
  - Công cụ phân tích xu hướng lịch sử

Module Công nợ LÀ:
  - Công cụ theo dõi công nợ thời gian thực
  - Hệ thống cảnh báo nghiệp vụ
  - Công cụ nhập thanh toán nhanh
  - Công cụ thực thi quyền đặt hàng
```

## Triết lý UX

| Nguyên tắc | Thực thi |
|---|---|
| Thực thi nhanh | Thanh toán trong ≤3 click từ bảng |
| Ít cú click | Drawer, không phải điều hướng trang |
| Mật độ cao | Bảng gọn, thẻ KPI, cảnh báo |
| Dẫn dắt bằng cảnh báo | Click cảnh báo → lọc ngay |
| Phản hồi thời gian thực | Không tải lại trang sau thanh toán |

---

# 15. ƯU TIÊN TRIỂN KHAI

## P0 — Bắt buộc cho MVP

- Bảng công nợ với dữ liệu thực
- Luồng ghi thanh toán
- Xác thực hạn mức tín dụng
- Tính toán quá hạn (0-30, 31-60, 61-90)
- Cảnh báo nghiệp vụ (quá hạn + vượt hạn mức)
- Badge trên sidebar (số lượng vấn đề)
- Thẻ KPI

## P1 — Nên có

- Drawer sao kê (lịch sử giao dịch)
- Chip lọc (Tất cả, Quá hạn, Bình thường)
- Thanh tiến độ sử dụng hạn mức

## P2 — Có thể có (sau MVP)

- Xuất sao kê (PDF/Excel)
- Nhắc nhở thanh toán theo lịch
- Biểu đồ quá hạn công nợ
- Ghi thanh toán hàng loạt

---

# 16. TÓM TẮT CÂU HỎI MỞ (cho Nhóm Sản phẩm)

| Ưu tiên | Câu hỏi | Người phụ trách |
|---|---|---|
| 🔴 Cao | Q-013: Cách tính quá hạn (hoá đơn cũ nhất hay tổng nợ)? | Kế toán |
| 🔴 Cao | Q-011: Cho phép trả thừa? | Tài chính |
| 🟡 Trung bình | Q-010: Vượt hạn mức nhưng chưa khoá — được đặt hàng? | Sản phẩm |
| 🟡 Trung bình | Q-016: Phân bổ thanh toán một phần (FIFO hay cũ nhất)? | Kế toán |
| 🟢 Thấp | Q-012: Hành vi lọc sau thanh toán? | UX |
| 🟢 Thấp | Q-014: Ghi đè hạn mức tạm thời? | Chính sách bán hàng |
| 🟢 Thấp | Q-015: Nhiều điều khoản thanh toán cho một đại lý? | Phạm vi tương lai |

---

# Debt Module — System Memory Board v1.0 (Tiếng Việt)

- Dựa trên wireframe: Debt Management MVP
- Tương thích với: Đơn hàng, Đại lý, Giao hàng modules