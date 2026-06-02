# NGUYÊN TẮC NGHIỆP VỤ CỐT LÕI

| Nguyên tắc | Mô tả |
|------------|--------|
| **Kho chỉ thay đổi khi hàng vật lý thay đổi** | Trừ kho khi hàng rời khỏi kệ. Tăng kho khi hàng thực sự về đến kho. |
| **Công nợ chỉ thay đổi khi hàng đã rời kho** | Tăng công nợ khi hàng thực sự được xuất. Giảm công nợ khi nhận tiền hoặc nhận trả hàng. |
| **Kho ảo chỉ thay đổi khi hàng đến đại lý** | Tăng kho ảo khi hàng được giao cho đại lý. Giảm kho ảo khi đại lý bán hoặc trả hàng. |

## Tóm tắt

### Kho vật lý

- Xuất kho → Giảm tồn kho
- Nhập kho → Tăng tồn kho

### Công nợ

- Xuất hàng thành công → Tăng công nợ
- Thu tiền → Giảm công nợ
- Nhận trả hàng → Giảm công nợ

### Kho ảo đại lý

- Giao hàng cho đại lý → Tăng kho ảo
- Đại lý bán hàng → Giảm kho ảo
- Đại lý trả hàng → Giảm kho ảo

# RÀ SOÁT LẠI TOÀN BỘ LUỒNG ĐƠN HÀNG

```
BƯỚC 1: TẠO ĐƠN (WOO)
  │  Admin tạo đơn trong WooCommerce.
  │  Trạng thái: Chờ duyệt.
  │  → KHÔNG ảnh hưởng kho, công nợ, kho ảo.
  │
  ▼
BƯỚC 2: [DUYỆT]
  │  Admin xem lại đơn, chọn loại xuất (Bán hết/Ký gửi).
  │  Admin nhấn [Duyệt].
  │  Trạng thái: Đã duyệt (chờ xuất kho).
  │  → KHÔNG ảnh hưởng kho, công nợ, kho ảo.
  │
  ▼
BƯỚC 3: [XUẤT KHO] (QUAN TRỌNG NHẤT)
  │  Admin/Thủ kho ra kho, kiểm tra hàng thực tế.
  │  Đây là lúc hàng VẬT LÝ rời khỏi kho.
  │
  ├── [Xuất đủ]
  │   → Trừ Kho Tổng (inventory).
  │   → Nếu Ký gửi: Tăng Kho ảo (virtual_inventory).
  │   → Nếu Bán hết: Tăng Công nợ (credit_ledger).
  │   → Ghi nhật ký (inventory_log).
  │   → Trạng thái: Đã xuất kho.
  │
  ├── [Xuất thiếu]
  │   → Nhập số lượng thực tế.
  │   → Trừ Kho Tổng số thực tế.
  │   → Nếu Ký gửi: Tăng Kho ảo số thực tế.
  │   → Nếu Bán hết: Tăng Công nợ số thực tế.
  │   → Ghi nhật ký.
  │   → Trạng thái: Đã xuất kho.
  │
  └── [Hủy]
      → Trạng thái: Hủy.
      → KHÔNG ảnh hưởng kho, công nợ, kho ảo.
  │
  ▼
BƯỚC 4: [GIAO HÀNG]
  │  Hàng đang trên đường đến đại lý.
  │  Trạng thái: Đang giao.
  │  → KHÔNG ảnh hưởng kho, công nợ, kho ảo (đã cập nhật ở Bước 3).
  │
  ▼
BƯỚC 5: [XÁC NHẬN ĐÃ GIAO]
  │  Đại lý đã nhận hàng.
  │  Woo Order: Processing → Completed.
  │  Trạng thái: Đã giao.
  │  → KHÔNG ảnh hưởng kho, công nợ, kho ảo (đã cập nhật ở Bước 3).
```

# Điểm cập nhật dữ liệu

| Bước | Hành động | Kho Tổng | Kho Ảo | Công nợ | Nhật ký |
|------|-----------|-----------|---------|---------|----------|
| **1. Tạo đơn (Woo)** | Tạo đơn | ❌ | ❌ | ❌ | ❌ |
| **2. Duyệt** | Admin duyệt đơn | ❌ | ❌ | ❌ | ❌ |
| **3. Xuất kho** | Hàng rời kho vật lý | ✅ Trừ | ✅ Tăng (nếu Ký gửi) | ✅ Tăng (nếu Bán hết) | ✅ Ghi |
| **4. Giao hàng** | Đang vận chuyển | ❌ | ❌ | ❌ | ❌ |
| **5. Xác nhận đã giao** | Đại lý nhận hàng | ❌ | ❌ | ❌ | ❌ |

## Nguyên tắc

> Hệ thống chỉ cập nhật dữ liệu tại thời điểm hàng thực tế rời khỏi kho (Bước 3 - Xuất kho).

### Kho Tổng

- Trừ tồn kho khi xuất kho thực tế.

### Kho Ảo

- Tăng khi xuất theo hình thức Ký gửi.

### Công nợ

- Tăng khi xuất theo hình thức Bán hết.

### Nhật ký

- Ghi nhận toàn bộ giao dịch xuất kho thực tế.


# Cập nhật giao diện Module Đơn Hàng

Trước đây hệ thống gộp **Duyệt** và **Xuất kho** thành một hành động duy nhất.

Hiện tại cần tách thành **2 bước nghiệp vụ riêng biệt** để phản ánh đúng quy trình vận hành thực tế:

- Sale/Admin chịu trách nhiệm duyệt đơn.
- Thủ kho chịu trách nhiệm xuất kho.
- Shipper/Admin chịu trách nhiệm giao hàng.

## Trạng thái và hành động

| Trạng thái | Hành động khả dụng | Người thực hiện |
|------------|-------------------|-----------------|
| Chờ duyệt | `[Duyệt]` `[Hủy]` | Admin (Sale) |
| Đã duyệt | `[Xuất kho]` `[Hủy]` | Admin / Thủ kho |
| Đã xuất kho | `[Bắt đầu giao]` | Admin / Shipper |
| Đang giao | `[Xác nhận đã giao]` | Admin / Shipper |
| Đã giao | Không có hành động | - |

# RÀ SOÁT LẠI TOÀN BỘ HỆ THỐNG

## Bảng: Tất cả các điểm cập nhật dữ liệu

| Module | Hành động | Kho Tổng | Kho Ảo | Công nợ | Nhật ký |
|----------|----------|----------|----------|----------|----------|
| Đơn Hàng | [Xuất kho] - Xuất đủ (Bán hết) | ✅ Trừ | ❌ | ✅ Tăng | ✅ |
| Đơn Hàng | [Xuất kho] - Xuất đủ (Ký gửi) | ✅ Trừ | ✅ Tăng | ❌ | ✅ |
| Đơn Hàng | [Xuất kho] - Xuất thiếu (Bán hết) | ✅ Trừ số thực tế | ❌ | ✅ Tăng số thực tế | ✅ |
| Đơn Hàng | [Xuất kho] - Xuất thiếu (Ký gửi) | ✅ Trừ số thực tế | ✅ Tăng số thực tế | ❌ | ✅ |
| Đơn Hàng | [Hủy] trước khi xuất kho | ❌ | ❌ | ❌ | ❌ |
| Kho Hàng | [Nhập kho] | ✅ Tăng | ❌ | ❌ | ✅ |
| Kho Hàng | [Điều chỉnh tồn kho] | ✅ Sửa | ❌ | ❌ | ✅ |
| Trả Hàng | [Tạo phiếu trả] | ❌ (chờ nhập kho) | ✅ Giảm | ✅ Giảm | ❌ |
| Trả Hàng | [Xác nhận nhập kho] | ✅ Tăng | ❌ (đã giảm) | ❌ (đã giảm) | ✅ |
| Trả Hàng | [Hủy phiếu] | ❌ | ✅ Hoàn tác tăng | ✅ Hoàn tác tăng | ❌ |
| Đại Lý | [Thu tiền] | ❌ | ❌ | ✅ Giảm | ❌ |
| Đại Lý | [Xác nhận đã bán] (đối soát ký gửi) | ❌ | ✅ Giảm | ✅ Tăng | ❌ |


# Quy tắc vàng

| Quy tắc | Mô tả |
|----------|----------|
| Kho Tổng chỉ thay đổi khi hàng vật lý di chuyển | Xuất kho (hàng rời kệ), Nhập kho (hàng về kệ), Trả hàng nhập kho (hàng về kệ). |
| Kho Ảo chỉ thay đổi khi hàng đến/tại đại lý | Tăng khi xuất kho ký gửi. Giảm khi đại lý bán (đối soát) hoặc trả hàng. |
| Công nợ chỉ thay đổi khi hàng đã rời kho (Bán hết) hoặc khi có thanh toán | Tăng khi xuất kho Bán hết. Giảm khi Thu tiền hoặc Trả hàng. |
| Duyệt đơn không ảnh hưởng gì cả | Chỉ là bước xác nhận hành chính, chưa có tác động vật lý. |