<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wireframe — Debt Management MVP</h1>
<blockquote>
<p>Bố cục cải tiến · Hướng người dùng phổ thông · Tinh giản</p>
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
│► Công nợ [15]│                                                      │
│  Kho hàng    │                                                      │
│  Đơn hàng    │                                                      │
│  ──────────  │                                                      │
│  Cài đặt     │                                                      │
└──────────────┴──────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>►</code> = mục đang active · <code>[15]</code> = badge số cảnh báo</p>
</blockquote>
<hr>
<h2>3. CONTENT AREA — chi tiết từng khu vực</h2>
<h3>3.1 Page Header</h3>
<pre><code>Quản lý công nợ
Theo dõi và xử lý công nợ đại lý trong hệ thống
</code></pre>
<hr>
<h3>3.2 KPI Bar — 3 thẻ ngang</h3>
<pre><code>┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ TỔNG DƯ NỢ      │  │ QUÁ HẠN         │  │ VƯỢT HẠN MỨC   │
│                 │  │                 │  │                 │
│   247M          │  │   58M  ⚠        │  │   3 đại lý ⚠   │
│ 32 đại lý nợ   │  │ 12 cần xử lý   │  │ Đang bị khoá   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
                           (màu đỏ)             (màu vàng)
</code></pre>
<hr>
<h3>3.3 Operational Alerts — có thể click để lọc bảng</h3>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│ 🔴  12 đại lý quá hạn thanh toán — Cần xử lý sớm          ›│
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│ 🟡  3 đại lý vượt hạn mức — Đã bị chặn tạo đơn mới        ›│
└─────────────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p>Click vào alert → bảng bên dưới tự lọc theo trạng thái đó</p>
</blockquote>
<hr>
<h3>3.4 Toolbar — tìm kiếm + lọc + hành động chính</h3>
<pre><code>┌────────────────────────┐  [Tất cả] [Quá hạn] [Bình thường]  [+ Ghi thanh toán]
│ 🔍  Tìm tên đại lý...  │
└────────────────────────┘
</code></pre>
<blockquote>
<ul>
<li>Filter button active = nền đen, chữ trắng</li>
<li>"Ghi thanh toán" = nút primary, nền đen</li>
</ul>
</blockquote>
<hr>
<h3>3.5 Debt Snapshot Table</h3>
<pre><code>┌────────────┬──────────────┬──────────────────────────┬────────────┬──────────────┬────────────────────────┐
│ ĐẠI LÝ     │ DƯ NỢ        │ HẠN MỨC SỬ DỤNG          │ TÌNH TRẠNG │ TRẠNG THÁI   │                        │
│            │ HIỆN TẠI     │                          │ NỢ         │              │                        │
├────────────┼──────────────┼──────────────────────────┼────────────┼──────────────┼────────────────────────┤
│ Đại lý ABC │ 85M          │ [████████░░░░] 85%  100M  │ 31–60 ngày │ ● Quá hạn    │ [Thanh toán] [Sao kê]  │
│ ABC-01     │              │                          │ (màu vàng) │   (vàng)     │                        │
├────────────┼──────────────┼──────────────────────────┼────────────┼──────────────┼────────────────────────┤
│ Minh Phát  │ 22M          │ [████░░░░░░░░] 44%   50M  │ 0–30 ngày  │ ● Bình thường│ [Thanh toán] [Sao kê]  │
│ MP-07      │              │                          │ (màu xám)  │   (xanh)     │                        │
├────────────┼──────────────┼──────────────────────────┼────────────┼──────────────┼────────────────────────┤
│ Green      │ 140M ⚠       │ [████████████] 100% 120M  │ 61–90 ngày │ ● Vượt hạn   │ [Thanh toán] [Sao kê]  │
│ Motors     │              │ (bar màu đỏ)             │ (màu đỏ)   │   mức (đỏ)   │                        │
│ GM-12      │              │                          │            │              │                        │
└────────────┴──────────────┴──────────────────────────┴────────────┴──────────────┴────────────────────────┘
</code></pre>
<blockquote>
<ul>
<li>Click vào hàng → mở Drawer "Chi tiết đại lý"</li>
<li>Click [Thanh toán] → mở Drawer "Ghi thanh toán"</li>
<li>Click [Sao kê] → mở Drawer "Sao kê công nợ"</li>
<li>Bar màu: xanh &lt; 80% · vàng 80–99% · đỏ ≥ 100%</li>
</ul>
</blockquote>
<hr>
<h2>4. RIGHT DRAWER (trượt từ phải vào, overlay mờ nền)</h2>
<h3>4A. Drawer — Chi tiết đại lý</h3>
<p><em>(mở khi click vào hàng)</em></p>
<pre><code>                              ┌───────────────────────────────┐
                              │ Đại lý ABC              [✕]   │
                              │ Mã: ABC-01 · NV Minh          │
                              ├───────────────────────────────┤
                              │                               │
                              │  ┌──────────┐ ┌──────────┐   │
                              │  │ Dư nợ    │ │ Hạn mức  │   │
                              │  │  85M     │ │  100M    │   │
                              │  └──────────┘ └──────────┘   │
                              │                               │
                              │  Sử dụng hạn mức      85%    │
                              │  [████████████████░░░░░░░░]   │
                              │                               │
                              │  ● Quá hạn  (chip vàng)      │
                              │                               │
                              │  Tình trạng nợ  31–60 ngày   │
                              │  Phụ trách      NV Minh      │
                              │                               │
                              │  [  Xem sao kê chi tiết   ]  │
                              │                               │
                              ├───────────────────────────────┤
                              │  [    Đóng    ] [Thanh toán]  │
                              └───────────────────────────────┘
</code></pre>
<hr>
<h3>4B. Drawer — Ghi thanh toán</h3>
<p><em>(mở khi click [Thanh toán] hoặc nút primary trên toolbar)</em></p>
<pre><code>                              ┌───────────────────────────────┐
                              │ Ghi thanh toán          [✕]   │
                              │ Đại lý ABC                    │
                              ├───────────────────────────────┤
                              │                               │
                              │  ┌─────────────────────────┐  │
                              │  │ Đại lý ABC  · ABC-01    │  │
                              │  │ Dư nợ hiện tại   85M ⚠  │  │
                              │  │ Hạn mức          100M   │  │
                              │  └─────────────────────────┘  │
                              │                               │
                              │  Số tiền thanh toán (đồng)    │
                              │  ┌─────────────────────────┐  │
                              │  │ Ví dụ: 10,000,000       │  │
                              │  └─────────────────────────┘  │
                              │  * Nhập số tiền thực nhận     │
                              │                               │
                              │  Ngày thanh toán              │
                              │  ┌─────────────────────────┐  │
                              │  │ 24/05/2025              │  │
                              │  └─────────────────────────┘  │
                              │                               │
                              │  Hình thức                    │
                              │  ┌─────────────────────────┐  │
                              │  │ Chuyển khoản ngân hàng ▾│  │
                              │  └─────────────────────────┘  │
                              │                               │
                              │  Ghi chú (tuỳ chọn)           │
                              │  ┌─────────────────────────┐  │
                              │  │                         │  │
                              │  └─────────────────────────┘  │
                              │                               │
                              ├───────────────────────────────┤
                              │  [   Huỷ   ] [Xác nhận ✓  ]  │
                              └───────────────────────────────┘
</code></pre>
<hr>
<h3>4C. Drawer — Sao kê công nợ</h3>
<p><em>(mở khi click [Sao kê])</em></p>
<pre><code>                              ┌───────────────────────────────┐
                              │ Sao kê công nợ          [✕]   │
                              │ Đại lý ABC                    │
                              ├───────────────────────────────┤
                              │                               │
                              │ [Lịch sử giao dịch] [Tóm tắt]│
                              │  ────────────────────────     │
                              │                               │
                              │  Đơn hàng #INV-2241  +34M    │
                              │  15/05/2025                   │
                              │  ─────────────────────────    │
                              │  Thanh toán          -17M    │
                              │  10/05/2025          (xanh)  │
                              │  ─────────────────────────    │
                              │  Đơn hàng #INV-2198  +30M    │
                              │  01/05/2025                   │
                              │  ─────────────────────────    │
                              │  Thanh toán          -13M    │
                              │  25/04/2025          (xanh)  │
                              │  ─────────────────────────    │
                              │  Đơn hàng #INV-2101  +26M    │
                              │  15/04/2025                   │
                              │                               │
                              ├───────────────────────────────┤
                              │  [   Đóng   ] [Thanh toán]   │
                              └───────────────────────────────┘
</code></pre>
<blockquote>
<p>Tab "Tóm tắt": hiện dư nợ, hạn mức, tình trạng, nhân viên phụ trách</p>
</blockquote>
<hr>
<h2>5. TRẠNG THÁI &amp; MÀU SẮC — Quy ước</h2>

Trạng thái | Màu chip | Màu bar | Màu aging
-- | -- | -- | --
Bình thường | 🟢 Xanh lá | Xanh lá | Xám
Quá hạn | 🟡 Vàng | Vàng | Vàng
Vượt hạn mức | 🔴 Đỏ | Đỏ | Đỏ


<hr>
<h2>6. LUỒNG TƯƠNG TÁC chính</h2>
<pre><code>[Alert quá hạn]  →  click  →  Bảng tự lọc "Quá hạn"
[Hàng bảng]      →  click  →  Drawer: Chi tiết đại lý
[Thanh toán]     →  click  →  Drawer: Form ghi thanh toán  →  [Xác nhận] → thông báo thành công
[Sao kê]         →  click  →  Drawer: Lịch sử giao dịch    →  tab Tóm tắt
[+ Ghi thanh toán] (toolbar) → Drawer: Form (chọn đại lý thủ công)
</code></pre>
<hr>
<p><em>MVP Scope — không bao gồm: phân trang, xuất file, role permission, mobile layout</em></p></body></html><!--EndFragment-->
</body>
</html>