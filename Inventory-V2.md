<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wireframe — Inventory Management MVP</h1>
<blockquote>
<p>Quản lý kho hàng · Bố cục cải tiến · Hướng người dùng phổ thông · Đặc thù nông hoá chất</p>
</blockquote>
<hr>
<h2>1. TOPBAR (sticky, toàn màn hình)</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐
│  [DS] DealerSoft                                            [NT ▾]  │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>2. LAYOUT CHÍNH = SIDEBAR (trái) + CONTENT (phải)</h2>
<pre><code>┌──────────────┬──────────────────────────────────────────────────────┐
│   SIDEBAR    │   CONTENT                                            │
│   188px      │   co giãn                                            │
│              │                                                      │
│  Tổng quan   │                                                      │
│  Đại lý      │                                                      │
│  Công nợ     │                                                      │
│► Kho hàng[11]│                                                      │
│  Đơn hàng    │                                                      │
│  Giao hàng   │                                                      │
│  ──────────  │                                                      │
│  Cài đặt     │                                                      │
└──────────────┴──────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>►</code> = mục đang active · <code>[11]</code> = badge tổng cảnh báo (8 hết hạn + 3 tồn thấp)</p>
</blockquote>
<hr>
<h2>3. CONTENT AREA</h2>
<h3>3.1 Page Header</h3>
<pre><code>Quản lý kho hàng
Theo dõi tồn kho, lô hàng và hạn sử dụng
</code></pre>
<hr>
<h3>3.2 KPI Bar — 4 thẻ ngang</h3>
<pre><code>┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│ TỔNG SẢN PHẨM  │ │ LÔ SẮP HẾT HẠN│ │ TỒN KHO THẤP   │ │ LÔ KIỂM DỊCH  │
│                │ │                │ │                │ │                │
│      24        │ │    8 lô  ⚠     │ │   3 sp  ⚠      │ │   2 lô  🔒     │
│  6 loại sp     │ │ Trong 90 ngày  │ │ Dưới mức tối   │ │ Chờ giải phóng│
│                │ │                │ │ thiểu          │ │                │
└────────────────┘ └────────────────┘ └────────────────┘ └────────────────┘
                        (màu đỏ)          (màu vàng)          (màu tím)
</code></pre>
<hr>
<h3>3.3 Operational Alerts — click để lọc bảng</h3>
<pre><code>┌──────────────────────────────────────────────────────────────────────┐
│ 🔴  8 lô hàng sắp hết hạn — Cần xuất trước hoặc báo cáo đại lý    ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🟡  3 sản phẩm tồn kho thấp — Glyphosate, NPK 20-20, Urea 46%      ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🟣  2 lô đang kiểm dịch — Chờ phê duyệt giải phóng                 ›│
└──────────────────────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p>Click vào alert → bảng tự lọc theo trạng thái tương ứng</p>
</blockquote>
<hr>
<h3>3.4 Toolbar</h3>
<pre><code>┌─────────────────────────────┐  [Tất cả] [Sắp hết hạn] [Tồn thấp] [Kiểm dịch]  [+ Nhập hàng]
│ 🔍  Tìm sản phẩm, mã lô...  │
└─────────────────────────────┘
</code></pre>
<blockquote>
<ul>
<li>Filter active = nền đen, chữ trắng</li>
<li>"Nhập hàng" = nút primary, nền đen, góc phải</li>
</ul>
</blockquote>
<hr>
<h3>3.5 Inventory Snapshot Table</h3>
<pre><code>┌──────────────────┬──────────────┬──────────────┬──────────────┬─────────────────────────────┬──────────────────┬───────────────────────┐
│ SẢN PHẨM         │ TỒN KHO      │ ĐÃ PHÂN BỔ   │ KHẢ DỤNG     │ HẾT HẠN GẦN NHẤT            │ TRẠNG THÁI       │                       │
├──────────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────────┼──────────────────┼───────────────────────┤
│ Glyphosate 480SL │ 240 lít      │ 60 lít       │ 180 lít      │ [████░░░░░░░░░░] 45 ngày ⚠  │ ● Sắp hết hạn    │ [Xem lô] [Biến động]  │
│ GLY-480          │              │              │ (xanh)       │ (bar màu đỏ)                │   (đỏ)           │                       │
├──────────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────────┼──────────────────┼───────────────────────┤
│ Paraquat 276SL   │ 120 lít      │ 40 lít       │ 80 lít       │ [████████░░░░░] 120 ngày    │ ● Bình thường    │ [Xem lô] [Biến động]  │
│ PAR-276          │              │              │ (xanh)       │ (bar màu xanh)              │   (xanh)         │                       │
├──────────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────────┼──────────────────┼───────────────────────┤
│ NPK 20-20-15     │ 500 kg       │ 120 kg       │ 380 kg       │ [██████░░░░░░░] 60 ngày ⚠   │ ● Sắp hết hạn    │ [Xem lô] [Biến động]  │
│ NPK-20           │              │              │ (xanh)       │ (bar màu vàng)              │   (đỏ)           │                       │
├──────────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────────┼──────────────────┼───────────────────────┤
│ Urea 46%         │ 80 kg        │ 20 kg        │ 60 kg        │ [████████████░] 200 ngày    │ ● Tồn thấp       │ [Xem lô] [Biến động]  │
│ URE-46           │              │ (vàng)       │ (xanh)       │ (bar màu xanh)              │   (vàng)         │                       │
├──────────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────────┼──────────────────┼───────────────────────┤
│ Imidacloprid     │ 350 lít      │ 80 lít       │ 270 lít      │ [███░░░░░░░░░░] 15 ngày ⚠   │ ● Kiểm dịch      │ [Xem lô] [Biến động]  │
│ IMI-200          │              │              │ (xanh)       │ (bar màu đỏ)                │   (tím)          │                       │
└──────────────────┴──────────────┴──────────────┴──────────────┴─────────────────────────────┴──────────────────┴───────────────────────┘
</code></pre>
<p><strong>Ghi chú cột:</strong></p>
<ul>
<li><strong>Tồn kho</strong> = On Hand (tổng vật lý trong kho)</li>
<li><strong>Đã phân bổ</strong> = Allocated (đã giữ cho đơn hàng, chưa xuất)</li>
<li><strong>Khả dụng</strong> = On Hand − Allocated (có thể bán/phân bổ thêm)</li>
<li><strong>Hết hạn gần nhất</strong> = Ngày hết hạn của lô gần nhất (theo FEFO)
<ul>
<li>Bar đỏ = ≤ 30 ngày · Bar vàng = 31–90 ngày · Bar xanh = &gt; 90 ngày</li>
</ul>
</li>
<li>Click vào hàng → Drawer <strong>Chi tiết sản phẩm</strong></li>
<li>[Xem lô] → Drawer <strong>Lô hàng</strong> · [Biến động] → Drawer <strong>Biến động kho</strong></li>
</ul>
<hr>
<h2>4. RIGHT DRAWER (trượt từ phải, overlay mờ nền)</h2>
<blockquote>
<p>Một pattern nhất quán — không có panel tĩnh trên trang</p>
</blockquote>
<hr>
<h3>4A. Drawer — Chi tiết sản phẩm</h3>
<p><em>(mở khi click vào hàng bất kỳ)</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Glyphosate 480SL          [✕] │
                              │ Mã: GLY-480 · Kho: HCM-A1     │
                              ├────────────────────────────────┤
                              │                                │
                              │  ┌─────────┐┌─────────┐┌─────┐│
                              │  │ Tồn kho ││Đã phân  ││Khả  ││
                              │  │   240   ││  bổ 60  ││dụng ││
                              │  │         ││ (vàng)  ││ 180 ││
                              │  └─────────┘└─────────┘└─────┘│
                              │                                │
                              │  Đơn vị tính       lít        │
                              │  Kho lưu trữ       HCM-A1     │
                              │  Số lô đang có     3 lô       │
                              │  Hết hạn gần nhất  45 ngày ⚠  │
                              │  Trạng thái    ● Sắp hết hạn  │
                              │                                │
                              │  [ Xem chi tiết lô hàng    ]  │
                              │  [ Xem biến động tồn kho   ]  │
                              │                                │
                              ├────────────────────────────────┤
                              │  [   Đóng   ]  [Nhập thêm hàng]│
                              └────────────────────────────────┘
</code></pre>
<hr>
<h3>4B. Drawer — Lô hàng (FEFO)</h3>
<p><em>(mở khi click [Xem lô] hoặc từ Drawer 4A)</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Chi tiết lô hàng          [✕] │
                              │ Glyphosate 480SL               │
                              ├────────────────────────────────┤
                              │                                │
                              │ ℹ Xuất theo FEFO — lô hết hạn │
                              │   sớm nhất được ưu tiên xuất  │
                              │   trước                        │
                              │                                │
                              │ ┌──────────────────────────┐   │
                              │ │ GLY-20250801  [FEFO] ⭐   │   │
                              │ │ Vị trí: R12-S03           │   │
                              │ │ HSD: 2025-08-01 (45 ngày) │   │
                              │ │                  100 lít  │   │
                              │ │                  Phân bổ: 40  │
                              │ └──────────────────────────┘   │
                              │                                │
                              │ GLY-20251201                   │
                              │ Vị trí: R12-S04 · HSD: 2025-12│
                              │                        90 lít  │
                              │ ─────────────────────────────  │
                              │ GLY-20260501                   │
                              │ Vị trí: R13-S01 · HSD: 2026-05│
                              │                        50 lít  │
                              │                                │
                              ├────────────────────────────────┤
                              │  [Quay lại] [Điều chỉnh kho]  │
                              └────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>[FEFO] ⭐</code> = lô được ưu tiên xuất kho tiếp theo
Lô kiểm dịch hiển thị chip tím <code>● Kiểm dịch</code>, không thể xuất</p>
</blockquote>
<hr>
<h3>4C. Drawer — Biến động tồn kho</h3>
<p><em>(mở khi click [Biến động])</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Biến động tồn kho         [✕] │
                              │ Glyphosate 480SL               │
                              ├────────────────────────────────┤
                              │                                │
                              │ [Tất cả] [Nhập kho] [Xuất kho]│
                              │  ──────────────────────────    │
                              │                                │
                              │  Nhập kho              +200 lít│
                              │  22/05/2025            (xanh)  │
                              │  ─────────────────────────     │
                              │  Xuất đơn #4821         -60 lít│
                              │  20/05/2025             (đỏ)   │
                              │  ─────────────────────────     │
                              │  Xuất đơn #4798         -40 lít│
                              │  18/05/2025             (đỏ)   │
                              │  ─────────────────────────     │
                              │  Điều chỉnh kiểm kê      +5 lít│
                              │  15/05/2025             (xanh) │
                              │  ─────────────────────────     │
                              │  Nhập kho              +150 lít│
                              │  10/05/2025            (xanh)  │
                              │                                │
                              ├────────────────────────────────┤
                              │  [   Đóng   ]  [Nhập hàng]    │
                              └────────────────────────────────┘
</code></pre>
<hr>
<h3>4D. Drawer — Nhập kho</h3>
<p><em>(mở khi click [+ Nhập hàng] trên toolbar hoặc [Nhập thêm hàng])</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Nhập kho                  [✕] │
                              │ Tạo phiếu nhập mới             │
                              ├────────────────────────────────┤
                              │                                │
                              │  Sản phẩm                      │
                              │  ┌──────────────────────────┐  │
                              │  │ -- Chọn sản phẩm --    ▾ │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  THÔNG TIN LÔ HÀNG             │
                              │                                │
                              │  Mã lô (Batch)                 │
                              │  ┌──────────────────────────┐  │
                              │  │ VD: GLY-20260801          │  │
                              │  └──────────────────────────┘  │
                              │  * Theo nhà SX hoặc tự đặt     │
                              │                                │
                              │  Hạn sử dụng                   │
                              │  ┌──────────────────────────┐  │
                              │  │ DD/MM/YYYY               │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Số lượng nhập                 │
                              │  ┌──────────────────────────┐  │
                              │  │                          │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Đơn vị tính                   │
                              │  ┌──────────────────────────┐  │
                              │  │ Lít                     ▾│  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  VỊ TRÍ LƯU KHO               │
                              │                                │
                              │  Kho                           │
                              │  ┌──────────────────────────┐  │
                              │  │ HCM-A1                  ▾│  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Vị trí kệ                     │
                              │  ┌──────────────────────────┐  │
                              │  │ VD: R12-S03              │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Ghi chú (tuỳ chọn)            │
                              │  ┌──────────────────────────┐  │
                              │  │                          │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              ├────────────────────────────────┤
                              │  [    Huỷ    ] [Xác nhận nhập] │
                              └────────────────────────────────┘
</code></pre>
<hr>
<h3>4E. Drawer — Điều chỉnh tồn kho</h3>
<p><em>(mở khi click [Điều chỉnh kho] từ Drawer 4B)</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Điều chỉnh tồn kho        [✕] │
                              │ Glyphosate 480SL               │
                              ├────────────────────────────────┤
                              │                                │
                              │ ℹ Chỉ dùng sau kiểm kê.       │
                              │   Mọi thay đổi được ghi        │
                              │   nhật ký đầy đủ.              │
                              │                                │
                              │  Tồn kho hiện tại   240 lít   │
                              │                                │
                              │  Chọn lô cần điều chỉnh        │
                              │  ┌──────────────────────────┐  │
                              │  │ GLY-20250801 — 100 lít  ▾│  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Số lượng thực tế (đếm được)   │
                              │  ┌──────────────────────────┐  │
                              │  │                          │  │
                              │  └──────────────────────────┘  │
                              │  * Hệ thống tự tính chênh lệch │
                              │                                │
                              │  Lý do điều chỉnh              │
                              │  ┌──────────────────────────┐  │
                              │  │ Sai lệch sau kiểm kê    ▾│  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  Ghi chú                       │
                              │  ┌──────────────────────────┐  │
                              │  │ Mô tả chi tiết lý do...  │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              ├────────────────────────────────┤
                              │  [    Huỷ    ] [Lưu điều chỉnh]│
                              └────────────────────────────────┘
</code></pre>
<hr>
<h2>5. QUY ƯỚC MÀU SẮC</h2>
<h3>Trạng thái sản phẩm</h3>

Trạng thái | Màu chip | Điều kiện
-- | -- | --
Bình thường | 🟢 Xanh | Tồn đủ, hạn > 90 ngày
Sắp hết hạn | 🔴 Đỏ | Có lô hết hạn trong ≤ 90 ngày
Tồn thấp | 🟡 Vàng | Dưới mức tồn kho tối thiểu
Kiểm dịch | 🟣 Tím | Có lô đang bị cách ly kiểm dịch


<hr>
<h2>6. NGUYÊN TẮC FEFO</h2>
<pre><code>FEFO = First Expired, First Out
Lô có hạn sử dụng sớm nhất → Xuất kho trước

Hiển thị trong Drawer 4B:
  [FEFO] ⭐  →  Lô được hệ thống ưu tiên xuất tiếp theo
  Lô kiểm dịch  →  Khoá, không được phép xuất
</code></pre>
<hr>
<h2>7. LUỒNG TƯƠNG TÁC CHÍNH</h2>
<pre><code>[Alert sắp hết hạn]   → click → Bảng lọc "Sắp hết hạn"
[Alert tồn thấp]      → click → Bảng lọc "Tồn thấp"
[Alert kiểm dịch]     → click → Bảng lọc "Kiểm dịch"

[Hàng bảng]           → click → Drawer 4A: Chi tiết sản phẩm
  └─ [Xem lô]         → click → Drawer 4B: Lô hàng + FEFO
      └─ [Điều chỉnh] → click → Drawer 4E: Điều chỉnh tồn kho
  └─ [Biến động]      → click → Drawer 4C: Lịch sử biến động
      └─ [Nhập hàng]  → click → Drawer 4D: Form nhập kho

[+ Nhập hàng] (toolbar) → Drawer 4D: Nhập kho (chọn sp thủ công)

Drawer 4D → [Xác nhận nhập] → Thông báo thành công → Đóng drawer
Drawer 4E → [Lưu điều chỉnh] → Thông báo + ghi nhật ký → Đóng drawer
</code></pre>
<hr>
<h2>8. SCOPE MVP — Không bao gồm</h2>
<ul>
<li>Xuất file báo cáo tồn kho</li>
<li>Quản lý nhiều kho (multi-warehouse transfer)</li>
<li>Quy trình phê duyệt giải phóng lô kiểm dịch (cần màn hình riêng)</li>
<li>Cài đặt mức tồn kho tối thiểu theo sản phẩm</li>
<li>Quét mã vạch / QR code khi nhập kho</li>
<li>Phân quyền người dùng (ai được điều chỉnh kho)</li>
<li>Giao diện mobile</li>
</ul>
<hr>
<p><em>Inventory MVP Wireframe · Phiên bản 1.0 · Hệ thống DealerSoft</em></p></body></html><!--EndFragment-->
</body>
</html>