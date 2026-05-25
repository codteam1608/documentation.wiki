<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wireframe — Order Management MVP</h1>
<blockquote>
<p>Quản lý đơn hàng · Tích hợp WooCommerce · Tự động validation &amp; duyệt · Bố cục tinh giản</p>
</blockquote>
<hr>
<h2>1. TOPBAR (sticky, toàn màn hình)</h2>
<pre><code>┌──────────────────────────────────────────────────────────────────────────────┐
│  [DS] DealerSoft          ● Đồng bộ 2 phút trước  [↻ Đồng bộ]     [NT ▾]  │
└──────────────────────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>Sync Status Indicator (góc phải topbar):</strong></p>
<pre><code>Trạng thái bình thường  →  ● (xanh)  "Đồng bộ 2 phút trước"   [↻ Đồng bộ]
Đang đồng bộ            →  ● (vàng, nhấp nháy)  "Đang đồng bộ..."
Vừa xong                →  ● (xanh)  "Vừa đồng bộ xong"
</code></pre>
<blockquote>
<p>Polling tự động mỗi 3 phút từ WooCommerce.
Nút <code>[↻ Đồng bộ]</code> cho phép người dùng kéo thủ công khi cần gấp.</p>
</blockquote>
<hr>
<h2>2. LAYOUT CHÍNH</h2>
<pre><code>┌──────────────┬──────────────────────────────────────────────────────┐
│   SIDEBAR    │   CONTENT                                            │
│   188px      │   co giãn                                            │
│              │                                                      │
│  Tổng quan   │                                                      │
│  Đại lý      │                                                      │
│  Công nợ     │                                                      │
│  Kho hàng    │                                                      │
│► Đơn hàng [3]│                                                      │
│  Picking     │                                                      │
│  Giao hàng   │                                                      │
│  ──────────  │                                                      │
│  Cài đặt     │                                                      │
└──────────────┴──────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>[3]</code> = badge chỉ đếm đơn <strong>cần xem xét</strong> (validation fail) — không đếm tất cả</p>
</blockquote>
<hr>
<h2>3. CONTENT AREA</h2>
<h3>3.1 Page Header</h3>
<pre><code>Quản lý đơn hàng
Theo dõi, xem xét và xử lý đơn hàng từ đại lý · Tự động đồng bộ từ WooCommerce mỗi 3 phút
</code></pre>
<hr>
<h3>3.2 KPI Bar — 4 thẻ ngang</h3>
<pre><code>┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ ĐƠN HÔM NAY      │  │ TỰ ĐỘNG DUYỆT    │  │ CẦN XEM XÉT      │  │ SẴN SÀNG PICKING │
│                  │  │                  │  │                  │  │                  │
│       14         │  │    9  ✓          │  │    3  ⚠          │  │       5          │
│  Tổng 312M đồng  │  │  Pass validation │  │  Validation fail │  │  Chờ bộ phận kho │
└──────────────────┘  └──────────────────┘  └──────────────────┘  └──────────────────┘
                           (màu xanh)            (màu vàng)
</code></pre>
<hr>
<h3>3.3 Operational Alerts — click để lọc bảng</h3>
<pre><code>┌──────────────────────────────────────────────────────────────────────────┐
│ 🟡  3 đơn cần xem xét — Vượt hạn mức hoặc không đủ tồn kho             ›│
│     Quản lý có thể từ chối hoặc bỏ qua                                  │
└──────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────┐
│ 🔵  5 đơn sẵn sàng picking — Đã tự duyệt · Kho có thể bắt đầu xử lý   ›│
└──────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────┐
│ 🔴  2 đơn đã từ chối hôm nay — Đại lý cần được thông báo điều chỉnh    ›│
└──────────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h3>3.4 Toolbar</h3>
<pre><code>┌──────────────────────────────┐  [Tất cả][Tự động duyệt][Cần xem xét][Sẵn sàng][Từ chối]  [+ Tạo đơn]
│ 🔍  Tìm mã đơn, tên đại lý... │
└──────────────────────────────┘
</code></pre>
<blockquote>
<p>Filter "Cần xem xét" = highlight vàng khi có dữ liệu</p>
</blockquote>
<hr>
<h3>3.5 Order Table</h3>
<pre><code>┌────────────┬──────────────┬────────┬──────────┬─────────────┬──────────────────────────┬─────────────────────────┐
│ MÃ ĐƠN     │ ĐẠI LÝ       │ GIÁ TRỊ│ NGÀY ĐẶT │ HẠN MỨC     │ TRẠNG THÁI               │                         │
│            │              │        │          │ CÒN LẠI     │                          │                         │
├────────────┼──────────────┼────────┼──────────┼─────────────┼──────────────────────────┼─────────────────────────┤
│ ORD-2241   │ Đại lý ABC   │ 24M    │ 24/05    │ -8M ⚠       │ ● Vượt hạn mức (vàng)    │ [Từ chối] [Chi tiết]    │
│ WC-8821    │ ABC-01       │        │          │ vượt hạn    │                          │                         │
├────────────┼──────────────┼────────┼──────────┼─────────────┼──────────────────────────┼─────────────────────────┤
│ ORD-2238   │ Minh Phát    │ 12M    │ 24/05    │ +28M        │ ● Tự động duyệt [AUTO]   │ [Chi tiết]              │
│ WC-8819    │ MP-07        │        │          │ còn lại     │   (xanh + badge AUTO)    │                         │
├────────────┼──────────────┼────────┼──────────┼─────────────┼──────────────────────────┼─────────────────────────┤
│ ORD-2235   │ Green Farm   │ 35M    │ 23/05    │ +65M        │ ● Sẵn sàng picking (xanh)│ [→ Picking] [Chi tiết]  │
│ WC-8815    │ GF-12        │        │          │ còn lại     │                          │                         │
├────────────┼──────────────┼────────┼──────────┼─────────────┼──────────────────────────┼─────────────────────────┤
│ ORD-2230   │ Phú Thịnh    │ 58M    │ 23/05    │ +30M        │ ● Thiếu tồn kho (vàng)   │ [Từ chối] [Chi tiết]    │
│ WC-8810    │ PT-03        │        │          │ còn lại     │                          │                         │
├────────────┼──────────────┼────────┼──────────┼─────────────┼──────────────────────────┼─────────────────────────┤
│ ORD-2220   │ Tân Tiến     │ 42M    │ 21/05    │ -12M ⚠      │ ● Đã từ chối (đỏ)        │ [Chi tiết]              │
│ WC-8798    │ TT-04        │        │          │ vượt hạn    │                          │                         │
└────────────┴──────────────┴────────┴──────────┴─────────────┴──────────────────────────┴─────────────────────────┘
</code></pre>
<p><strong>Quy tắc Action Button theo trạng thái:</strong></p>

Trạng thái | Nút hiển thị
-- | --
Cần xem xét | [Từ chối] + [Chi tiết]
Tự động duyệt | [Chi tiết]
Sẵn sàng picking | [→ Picking] + [Chi tiết]
Đã từ chối | [Chi tiết]


<hr>
<h2>7. VALIDATION TỰ ĐỘNG — 2 ĐIỀU KIỆN</h2>
<pre><code>Điều kiện 1: Công nợ &amp; Hạn mức
─────────────────────────────────
PASS: (Dư nợ hiện tại + Giá trị đơn) ≤ Hạn mức tín dụng
FAIL: Vượt hạn mức → Trạng thái "Cần xem xét"

Điều kiện 2: Tồn kho theo FEFO
─────────────────────────────────
PASS: Tất cả sản phẩm trong đơn có đủ tồn khả dụng
      → Phân bổ lô theo FEFO tự động
FAIL: Ít nhất 1 sản phẩm thiếu tồn → "Cần xem xét"

Cả 2 PASS → "Tự động duyệt" [AUTO] → "Sẵn sàng Picking"
Bất kỳ FAIL → "Cần xem xét" → Quản lý quyết định từ chối
</code></pre>
<hr>
<h2>8. TÍCH HỢP WOOCOMMERCE</h2>
<pre><code>LUỒNG TẠO ĐƠN (Admin tạo thay đại lý):
  [+ Tạo đơn] → Chọn đại lý → [Mở WooCommerce ↗]
                                     ↓
                         WooCommerce prefill sẵn:
                         · Customer = Dealer ID
                         · Billing/Shipping = Địa chỉ đại lý
                         · Internal note = Nhân viên phụ trách
                                     ↓
                         Admin thêm sản phẩm &amp; xác nhận trên Woo
                                     ↓
                         Đơn tự sync về hệ thống trong ~3 phút

LUỒNG SYNC VỀ:
  Polling mỗi 3 phút  →  Kéo đơn mới từ WooCommerce API
  Nút [↻ Đồng bộ]    →  Trigger sync ngay lập tức
  Mỗi đơn sync về    →  Chạy validation tự động ngay

LINK NGƯỢC (từ hệ thống → WooCommerce):
  Mỗi đơn hiển thị mã WooCommerce (VD: WC-8821)
  Nút [WooCommerce ↗] → Mở thẳng trang đơn trên WooCommerce admin
</code></pre>
<hr>
<h2>9. LUỒNG TƯƠNG TÁC CHÍNH</h2>
<pre><code>[Alert "Cần xem xét"]  → click → Bảng lọc "Cần xem xét"
[Alert "Sẵn sàng"]     → click → Bảng lọc "Sẵn sàng picking"

[Hàng bảng]            → click → Drawer 5B: Chi tiết đơn
[Từ chối] (bảng)       → click → Drawer 5C: Form từ chối
[→ Picking] (bảng)     → click → Drawer 5D: Xác nhận picking

Drawer 5B (cần xem xét) → [Từ chối đơn] → Drawer 5C
Drawer 5B (sẵn sàng)    → [→ Chuyển Picking] → Drawer 5D
Drawer 5B (đã duyệt)    → [WooCommerce ↗] → Redirect Woo

Drawer 5C → [Xác nhận từ chối] → Thông báo → Đóng drawer
Drawer 5D → [Xác nhận Picking] → Đơn chuyển sang module Picking

[+ Tạo đơn] (toolbar)  → Drawer 5A: Chọn đại lý
Drawer 5A  → [Mở WooCommerce ↗] → Redirect + prefill
</code></pre>
<hr>
<h2>10. SCOPE MVP — Không bao gồm</h2>
<ul>
<li>Notification realtime cho đại lý khi đơn bị từ chối</li>
<li>Webhook thay thế polling (nâng cấp sau MVP)</li>
<li>Đại lý tự tạo đơn trực tiếp trên WooCommerce frontend</li>
<li>Chỉnh sửa đơn sau khi tạo (phải hủy + tạo lại trên Woo)</li>
<li>Lịch sử thay đổi trạng thái (audit log)</li>
<li>Phân quyền: nhân viên chỉ thấy đơn của mình</li>
<li>Báo cáo doanh số theo kỳ</li>
<li>Giao diện mobile</li>
</ul>
<hr>
<p><em>Order MVP Wireframe · Phiên bản 1.0 · Tích hợp WooCommerce · Hệ thống DealerSoft</em></p></body></html><!--EndFragment-->
</body>
</html>