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

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Điểm cập nhật dữ liệu (Đã sửa)</h1>
Bước | Hành động | Kho Tổng | Kho Ảo | Công nợ | Nhật ký
-- | -- | -- | -- | -- | --
1. Tạo đơn (Woo) | Tạo đơn | ❌ | ❌ | ❌ | ❌
2. Duyệt | Admin duyệt đơn | ❌ | ❌ | ❌ | ❌
3. Xuất kho | Hàng rời kho vật lý | ✅ Trừ | ✅ Tăng (nếu Ký gửi) | ✅ Tăng (nếu Bán hết) | ✅ Ghi
4. Giao hàng | Đang vận chuyển | ❌ | ❌ | ❌ | ❌
5. Xác nhận đã giao | Đại lý nhận hàng | ❌ | ❌ | ❌ | ❌

<h2>Nguyên tắc</h2><blockquote><p>Hệ thống chỉ cập nhật dữ liệu tại thời điểm hàng thực tế rời khỏi kho (Bước 3 - Xuất kho).</p></blockquote><h3>Kho Tổng</h3><ul><li><p>Trừ tồn kho khi xuất kho thực tế.</p></li></ul><h3>Kho Ảo</h3><ul><li><p>Tăng khi xuất theo hình thức Ký gửi.</p></li></ul><h3>Công nợ</h3><ul><li><p>Tăng khi xuất theo hình thức Bán hết.</p></li></ul><h3>Nhật ký</h3><ul><li><p>Ghi nhận toàn bộ giao dịch xuất kho thực tế.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>