<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wireframe — Picking MVP</h1>
<blockquote>
<p>Lấy hàng kho · Queue Card System · Shortage Flow · Tinh giản cho người dùng phổ thông</p>
</blockquote>
<hr>
<h2>1. TOPBAR (sticky, toàn màn hình)</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐
│  [DS] DealerSoft                                            [NT ▾]  │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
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
│  Đơn hàng    │                                                      │
│► Picking [3] │                                                      │
│  Giao hàng   │                                                      │
│  ──────────  │                                                      │
│  Cài đặt     │                                                      │
└──────────────┴──────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>[3]</code> = badge chỉ đếm đơn <strong>thiếu hàng</strong> cần quản lý xử lý</p>
</blockquote>
<hr>
<h2>3. CONTENT AREA</h2>
<h3>3.1 Page Header</h3>
<pre><code>Picking hàng
Nhận và thực hiện lấy hàng cho các đơn đã được duyệt
</code></pre>
<hr>
<h3>3.2 KPI Bar — 4 thẻ ngang</h3>
<pre><code>┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ CHỜ LẤY HÀNG     │ │ ĐANG PICKING      │ │ THIẾU HÀNG       │ │ HOÀN THÀNH HÔM NAY│
│                  │ │                  │ │                  │ │                  │
│       12         │ │    4             │ │    3  ⚠          │ │    8  ✓          │
│ Chưa có người    │ │  Đang xử lý      │ │ Chờ quản lý      │ │ Đã chuyển        │
│ nhận             │ │                  │ │ quyết định       │ │ giao hàng        │
└──────────────────┘ └──────────────────┘ └──────────────────┘ └──────────────────┘
                        (màu xanh dương)     (màu vàng)           (màu xanh lá)
</code></pre>
<hr>
<h3>3.3 Operational Alerts — click để lọc danh sách</h3>
<pre><code>┌──────────────────────────────────────────────────────────────────────┐
│ 🔴  3 đơn chờ quá 2 tiếng — Cần nhận và xử lý ngay                 ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🟡  3 đơn thiếu hàng — Quản lý cần quyết định hướng xử lý          ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🔵  4 đơn đang được xử lý — Tiến độ bình thường                    ›│
└──────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h3>3.4 Toolbar</h3>
<pre><code>┌─────────────────────────────┐  [Tất cả][Chờ lấy hàng][Đang picking][Thiếu hàng][Hoàn thành]
│ 🔍  Tìm mã đơn, tên đại lý...│
└─────────────────────────────┘
</code></pre>
<hr>
<h3>3.5 Picking Queue — Card System</h3>
<blockquote>
<p>Thay bảng truyền thống bằng card — phù hợp thao tác nhanh trong kho,
dễ đọc hơn bảng nhiều cột khi đứng và cầm thiết bị.</p>
</blockquote>
<hr>
<h4>Card — Trạng thái CHỜ LẤY HÀNG (Khẩn)</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái đỏ
│  ORD-2235  ● Chờ lấy — Khẩn  ⏱ Chờ 3 giờ                         │
│  Green Farm                                                         │
│  4 loại sản phẩm                                                    │
│                                                                     │
│  [    Nhận &amp; bắt đầu lấy hàng    ]                                  │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái ĐANG PICKING</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái xanh dương
│  ORD-2238  ● Đang picking  ⏱ Chờ 45 phút                          │
│  Minh Phát                                                          │
│  2 loại sản phẩm · Nhân viên Nam                                   │
│                                                                     │
│  [██████████░░░░░░░░░░]  1/2 sản phẩm · 50%                        │
│                                                                     │
│  [    Tiếp tục picking    ]                                          │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái THIẾU HÀNG</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái vàng
│  ORD-2228  ● Thiếu hàng  ⏱ Chờ 1 giờ                              │
│  Hoàng Long                                                         │
│  3 loại sản phẩm · Nhân viên Hoa                                   │
│                                                                     │
│  [████████████████░░░░]  2/3 sản phẩm · 66%                        │
│                                                                     │
│  [Xử lý thiếu hàng]  [Xem chi tiết]                                │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái HOÀN THÀNH</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái xanh lá, mờ
│  ORD-2225  ● Hoàn thành                                             │
│  Bình An                                                            │
│  1 loại sản phẩm · Nhân viên Nam                                   │
│                                                                     │
│  [████████████████████]  1/1 sản phẩm · 100%                       │
│                                                                     │
│  [Xem kết quả]                                                      │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>Quy tắc viền màu card:</strong></p>

Màu viền trái | Trạng thái | Điều kiện
-- | -- | --
🔴 Đỏ | Chờ — Khẩn | Chờ > 2 tiếng chưa có người nhận
⬜ Xám | Chờ — Bình thường | Chờ < 2 tiếng
🔵 Xanh dương | Đang picking | Có người đang thực hiện
🟡 Vàng | Thiếu hàng | Có item báo shortage
🟢 Xanh lá | Hoàn thành | Tất cả items done


<hr>
<h3>4C. Drawer — Kết quả picking</h3>
<p><em>(mở khi click [Xem kết quả] trên card Hoàn thành)</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Kết quả picking           [✕] │
                              │ ORD-2225 · Bình An             │
                              ├────────────────────────────────┤
                              │                                │
                              │ ✓ Picking hoàn thành           │
                              │ Tất cả sản phẩm đã lấy đủ     │
                              │ Đã chuyển sang Giao hàng       │
                              │                                │
                              │  Đại lý          Bình An       │
                              │  Người thực hiện Nhân viên Nam │
                              │  Số sản phẩm     1 loại        │
                              │                                │
                              │  CHI TIẾT ĐÃ LẤY              │
                              │                                │
                              │  Urea 46%                50 kg │
                              │  Lô: URE-20260101              │
                              │                                │
                              ├────────────────────────────────┤
                              │  [            Đóng           ] │
                              └────────────────────────────────┘
</code></pre>
<hr>
<h2>5. LUỒNG HOÀN CHỈNH</h2>
<h3>5.1 Luồng picking thông thường (Happy path)</h3>
<pre><code>Đơn vào hàng đợi (từ module Order)
        ↓
Người dùng bấm [Nhận &amp; bắt đầu lấy hàng]
        ↓
Mở Drawer 4A — thực thi từng item
  · Nhập số lượng thực tế
  · Bấm [✓ Xác nhận lấy] từng item
        ↓
Tất cả items = done (progress 100%)
        ↓
Nút [✓ Hoàn thành — Chuyển giao hàng] xuất hiện
        ↓
Bấm xác nhận → Đơn chuyển sang module Giao hàng
Card chuyển sang trạng thái "Hoàn thành" (xanh, mờ)
</code></pre>
<h3>5.2 Luồng khi thiếu hàng (Shortage path)</h3>
<pre><code>Đang picking trong Drawer 4A
        ↓
Người dùng bấm [⚠ Báo thiếu hàng] cho item thiếu
        ↓
Item chuyển trạng thái "Thiếu hàng" (vàng)
Card ngoài danh sách chuyển sang "Thiếu hàng" (viền vàng)
        ↓
Khi tất cả items đã xử lý (done hoặc shortage):
Nút [⚠ Xử lý thiếu hàng] xuất hiện trong footer
        ↓
Mở Drawer 4B — Quản lý chọn 1 trong 3 hướng:
  1. Giao thiếu &amp; báo đại lý
  2. Giữ đơn chờ kho
  3. Huỷ item thiếu &amp; giao còn lại
        ↓
[Xác nhận xử lý] → Xử lý theo lựa chọn
        ↓
Chuyển sang Giao hàng (nếu chọn 1 hoặc 3)
hoặc Tạm giữ (nếu chọn 2)
</code></pre>
<hr>
<h2>6. QUY TẮC VALIDATION INPUT</h2>
<pre><code>Trường "Thực tế lấy":
  · Chỉ nhập số dương
  · Tối đa = Qty Required (không lấy nhiều hơn đơn)
  · Nếu nhập &lt; Qty Required → hiện cảnh báo:
    "Số lượng thấp hơn yêu cầu. Tiếp tục sẽ báo thiếu hàng."
  · Bấm [✓ Xác nhận] với số &lt; Qty → tự động chuyển sang Shortage
  · Bấm [⚠ Báo thiếu] bất cứ lúc nào → bỏ qua input, báo thiếu luôn
</code></pre>
<hr>
<h2>7. SCOPE MVP — Không bao gồm</h2>
<ul>
<li>Phân công picking cho nhân viên cụ thể (supervisor assign)</li>
<li>In phiếu picking (picking slip)</li>
<li>Quét mã vạch / QR để xác nhận batch</li>
<li>Picking nhiều đơn cùng lúc (batch picking)</li>
<li>Notification realtime cho quản lý khi có shortage</li>
<li>Lịch sử picking theo nhân viên</li>
<li>Giao diện mobile tối ưu (tuy nhiên card layout thân thiện hơn bảng)</li>
</ul>
<hr>
<p><em>Picking MVP Wireframe · Phiên bản 1.0 · Hệ thống DealerSoft</em></p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wireframe — Picking MVP</h1>
<blockquote>
<p>Lấy hàng kho · Queue Card System · Shortage Flow · Tinh giản cho người dùng phổ thông</p>
</blockquote>
<hr>
<h2>1. TOPBAR (sticky, toàn màn hình)</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐
│  [DS] DealerSoft                                            [NT ▾]  │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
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
│  Đơn hàng    │                                                      │
│► Picking [3] │                                                      │
│  Giao hàng   │                                                      │
│  ──────────  │                                                      │
│  Cài đặt     │                                                      │
└──────────────┴──────────────────────────────────────────────────────┘
</code></pre>
<blockquote>
<p><code>[3]</code> = badge chỉ đếm đơn <strong>thiếu hàng</strong> cần quản lý xử lý</p>
</blockquote>
<hr>
<h2>3. CONTENT AREA</h2>
<h3>3.1 Page Header</h3>
<pre><code>Picking hàng
Nhận và thực hiện lấy hàng cho các đơn đã được duyệt
</code></pre>
<hr>
<h3>3.2 KPI Bar — 4 thẻ ngang</h3>
<pre><code>┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ CHỜ LẤY HÀNG     │ │ ĐANG PICKING      │ │ THIẾU HÀNG       │ │ HOÀN THÀNH HÔM NAY│
│                  │ │                  │ │                  │ │                  │
│       12         │ │    4             │ │    3  ⚠          │ │    8  ✓          │
│ Chưa có người    │ │  Đang xử lý      │ │ Chờ quản lý      │ │ Đã chuyển        │
│ nhận             │ │                  │ │ quyết định       │ │ giao hàng        │
└──────────────────┘ └──────────────────┘ └──────────────────┘ └──────────────────┘
                        (màu xanh dương)     (màu vàng)           (màu xanh lá)
</code></pre>
<hr>
<h3>3.3 Operational Alerts — click để lọc danh sách</h3>
<pre><code>┌──────────────────────────────────────────────────────────────────────┐
│ 🔴  3 đơn chờ quá 2 tiếng — Cần nhận và xử lý ngay                 ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🟡  3 đơn thiếu hàng — Quản lý cần quyết định hướng xử lý          ›│
└──────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ 🔵  4 đơn đang được xử lý — Tiến độ bình thường                    ›│
└──────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h3>3.4 Toolbar</h3>
<pre><code>┌─────────────────────────────┐  [Tất cả][Chờ lấy hàng][Đang picking][Thiếu hàng][Hoàn thành]
│ 🔍  Tìm mã đơn, tên đại lý...│
└─────────────────────────────┘
</code></pre>
<hr>
<h3>3.5 Picking Queue — Card System</h3>
<blockquote>
<p>Thay bảng truyền thống bằng card — phù hợp thao tác nhanh trong kho,
dễ đọc hơn bảng nhiều cột khi đứng và cầm thiết bị.</p>
</blockquote>
<hr>
<h4>Card — Trạng thái CHỜ LẤY HÀNG (Khẩn)</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái đỏ
│  ORD-2235  ● Chờ lấy — Khẩn  ⏱ Chờ 3 giờ                         │
│  Green Farm                                                         │
│  4 loại sản phẩm                                                    │
│                                                                     │
│  [    Nhận &amp; bắt đầu lấy hàng    ]                                  │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái ĐANG PICKING</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái xanh dương
│  ORD-2238  ● Đang picking  ⏱ Chờ 45 phút                          │
│  Minh Phát                                                          │
│  2 loại sản phẩm · Nhân viên Nam                                   │
│                                                                     │
│  [██████████░░░░░░░░░░]  1/2 sản phẩm · 50%                        │
│                                                                     │
│  [    Tiếp tục picking    ]                                          │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái THIẾU HÀNG</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái vàng
│  ORD-2228  ● Thiếu hàng  ⏱ Chờ 1 giờ                              │
│  Hoàng Long                                                         │
│  3 loại sản phẩm · Nhân viên Hoa                                   │
│                                                                     │
│  [████████████████░░░░]  2/3 sản phẩm · 66%                        │
│                                                                     │
│  [Xử lý thiếu hàng]  [Xem chi tiết]                                │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<h4>Card — Trạng thái HOÀN THÀNH</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐ ← viền trái xanh lá, mờ
│  ORD-2225  ● Hoàn thành                                             │
│  Bình An                                                            │
│  1 loại sản phẩm · Nhân viên Nam                                   │
│                                                                     │
│  [████████████████████]  1/1 sản phẩm · 100%                       │
│                                                                     │
│  [Xem kết quả]                                                      │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>Quy tắc viền màu card:</strong></p>

Màu viền trái | Trạng thái | Điều kiện
-- | -- | --
🔴 Đỏ | Chờ — Khẩn | Chờ > 2 tiếng chưa có người nhận
⬜ Xám | Chờ — Bình thường | Chờ < 2 tiếng
🔵 Xanh dương | Đang picking | Có người đang thực hiện
🟡 Vàng | Thiếu hàng | Có item báo shortage
🟢 Xanh lá | Hoàn thành | Tất cả items done


<hr>
<h3>4C. Drawer — Kết quả picking</h3>
<p><em>(mở khi click [Xem kết quả] trên card Hoàn thành)</em></p>
<pre><code>                              ┌────────────────────────────────┐
                              │ Kết quả picking           [✕] │
                              │ ORD-2225 · Bình An             │
                              ├────────────────────────────────┤
                              │                                │
                              │ ✓ Picking hoàn thành           │
                              │ Tất cả sản phẩm đã lấy đủ     │
                              │ Đã chuyển sang Giao hàng       │
                              │                                │
                              │  Đại lý          Bình An       │
                              │  Người thực hiện Nhân viên Nam │
                              │  Số sản phẩm     1 loại        │
                              │                                │
                              │  CHI TIẾT ĐÃ LẤY              │
                              │                                │
                              │  Urea 46%                50 kg │
                              │  Lô: URE-20260101              │
                              │                                │
                              ├────────────────────────────────┤
                              │  [            Đóng           ] │
                              └────────────────────────────────┘
</code></pre>
<hr>
<h2>5. LUỒNG HOÀN CHỈNH</h2>
<h3>5.1 Luồng picking thông thường (Happy path)</h3>
<pre><code>Đơn vào hàng đợi (từ module Order)
        ↓
Người dùng bấm [Nhận &amp; bắt đầu lấy hàng]
        ↓
Mở Drawer 4A — thực thi từng item
  · Nhập số lượng thực tế
  · Bấm [✓ Xác nhận lấy] từng item
        ↓
Tất cả items = done (progress 100%)
        ↓
Nút [✓ Hoàn thành — Chuyển giao hàng] xuất hiện
        ↓
Bấm xác nhận → Đơn chuyển sang module Giao hàng
Card chuyển sang trạng thái "Hoàn thành" (xanh, mờ)
</code></pre>
<h3>5.2 Luồng khi thiếu hàng (Shortage path)</h3>
<pre><code>Đang picking trong Drawer 4A
        ↓
Người dùng bấm [⚠ Báo thiếu hàng] cho item thiếu
        ↓
Item chuyển trạng thái "Thiếu hàng" (vàng)
Card ngoài danh sách chuyển sang "Thiếu hàng" (viền vàng)
        ↓
Khi tất cả items đã xử lý (done hoặc shortage):
Nút [⚠ Xử lý thiếu hàng] xuất hiện trong footer
        ↓
Mở Drawer 4B — Quản lý chọn 1 trong 3 hướng:
  1. Giao thiếu &amp; báo đại lý
  2. Giữ đơn chờ kho
  3. Huỷ item thiếu &amp; giao còn lại
        ↓
[Xác nhận xử lý] → Xử lý theo lựa chọn
        ↓
Chuyển sang Giao hàng (nếu chọn 1 hoặc 3)
hoặc Tạm giữ (nếu chọn 2)
</code></pre>
<hr>
<h2>6. QUY TẮC VALIDATION INPUT</h2>
<pre><code>Trường "Thực tế lấy":
  · Chỉ nhập số dương
  · Tối đa = Qty Required (không lấy nhiều hơn đơn)
  · Nếu nhập &lt; Qty Required → hiện cảnh báo:
    "Số lượng thấp hơn yêu cầu. Tiếp tục sẽ báo thiếu hàng."
  · Bấm [✓ Xác nhận] với số &lt; Qty → tự động chuyển sang Shortage
  · Bấm [⚠ Báo thiếu] bất cứ lúc nào → bỏ qua input, báo thiếu luôn
</code></pre>
<hr>
<h2>7. SCOPE MVP — Không bao gồm</h2>
<ul>
<li>Phân công picking cho nhân viên cụ thể (supervisor assign)</li>
<li>In phiếu picking (picking slip)</li>
<li>Quét mã vạch / QR để xác nhận batch</li>
<li>Picking nhiều đơn cùng lúc (batch picking)</li>
<li>Notification realtime cho quản lý khi có shortage</li>
<li>Lịch sử picking theo nhân viên</li>
<li>Giao diện mobile tối ưu (tuy nhiên card layout thân thiện hơn bảng)</li>
</ul>
<hr>
<p><em>Picking MVP Wireframe · Phiên bản 1.0 · Hệ thống DealerSoft</em></p></body></html><!--EndFragment-->
</body>
</html>