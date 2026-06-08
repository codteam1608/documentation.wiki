```
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PROMPT — TRANG CHI TIẾT ĐƠN HÀNG</h1>
<h1>Dùng để build giao diện với AI (Claude, GPT, v0, Cursor, Lovable...)</h1>
<h1>Xuất được: Wireframe ASCII + React/HTML Prototype</h1>
<hr>
<h2>CONTEXT</h2>
<p>Bạn là senior UI developer đang build trang chi tiết đơn hàng cho hệ thống quản lý kho và đại lý thuốc bảo vệ thực vật (BVTV) tại Việt Nam. Người dùng cuối là chủ doanh nghiệp và nhân viên, độ tuổi 40–55, ít kinh nghiệm phần mềm. Ưu tiên rõ ràng, đơn giản, không gây nhầm lẫn.</p>
<p>Stack: React + TypeScript + Tailwind CSS (prefix tw-) + shadcn/ui + Lucide React. Mount trong WordPress Admin.</p>
<hr>
<h2>YÊU CẦU TỔNG QUAN</h2>
<p>Tạo trang chi tiết đơn hàng với:</p>
<ul>
<li>Layout 2 cột: cột trái 60%, cột phải 40%</li>
<li>Breadcrumb trên cùng</li>
<li>Responsive (mobile: stack thành 1 cột)</li>
<li>Tất cả text tiếng Việt</li>
</ul>
<hr>
<h2>WIREFRAME</h2>
<pre><code>← Đơn hàng / #DH001

#DH001 — Trần Văn B
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CỘT TRÁI (60%)                    CỘT PHẢI (40%)
┌─────────────────────────────┐   ┌───────────────────┐
│ THÔNG TIN ĐƠN HÀNG          │   │ TRẠNG THÁI        │
│ Mã đơn         #DH001       │   │                   │
│ Ngày tạo  01/06/2026 08:30  │   │ ● Chờ duyệt       │
│ Đại lý    Trần Văn B →      │   │   01/06 08:30     │
│ Loại đơn  [badge: Ký gửi]   │   │ ─────────────     │
└─────────────────────────────┘   │ ○ Đã duyệt  —     │
                                  │ ○ Đã xuất   —     │
┌─────────────────────────────┐   │ ○ Hoàn thành —    │
│ THÔNG TIN HỆ THỐNG          │   └───────────────────┘
│ Người tạo   Nguyễn Văn A    │
│             · 01/06 08:30   │   ┌───────────────────┐
│ Người duyệt Chưa duyệt      │   │ LOẠI XUẤT         │
│ Người xuất  Chưa xuất       │   │ · đổi được trước  │
│ ─────────────────────────── │   │   khi duyệt       │
│ [Xem nguồn đơn →]           │   │                   │
└─────────────────────────────┘   │ ☑ Ký gửi toàn bộ  │
                                  │ ☐ Bán hết toàn bộ │
┌─────────────────────────────┐   └───────────────────┘
│ SẢN PHẨM                    │
│ SP    ĐVT  SL  Đơn giá  TT  │   ┌───────────────────┐
│ ─────────────────────────── │   │ THÔNG TIN CÔNG NỢ │
│ Filia 525SE                 │   │ Hạn mức  50.000k  │
│ Chai   2  5.000k  10.000k   │   │ Nợ HT   35.000k   │
│ [tag: Lô chưa xuất]         │   │ Đơn này +14.250k  │
│                             │   │ ───────────────── │
│ Amistar Top                 │   │ Sau ĐN  49.250k   │
│ Gói    1  5.000k   5.000k   │   │ * Công nợ chưa    │
│ [tag: Lô chưa xuất]         │   │   bao gồm ký gửi  │
│ ─────────────────────────── │   │                   │
│ Tạm tính      15.000.000đ   │   │ ⚠ Sắp hết hạn mức│
│ CK (5%)       −750.000đ     │   └───────────────────┘
│ TỔNG CỘNG  14.250.000đ      │
└─────────────────────────────┘   ┌───────────────────┐
                                  │ HÀNH ĐỘNG         │
┌─────────────────────────────┐   │ [  Duyệt đơn  ]   │
│ LỊCH SỬ                     │   │ [    Sửa      ]   │
│ ● 01/06 08:30               │   │ [  Huỷ đơn    ]   │
│   Đơn hàng được tạo         │   └───────────────────┘
│   Nguyễn Văn A (Admin)
│   "Đại lý B gọi đặt hàng"
│
│ ○ Đang chờ — Đã duyệt       (mờ)
│ ○ Đang chờ — Đã xuất kho    (mờ)
│ ○ Đang chờ — Hoàn thành     (mờ)
└─────────────────────────────┘
</code></pre>
<hr>
<h2>CHI TIẾT TỪNG SECTION</h2>
<h3>1. BREADCRUMB</h3>
<ul>
<li>"← Đơn hàng" (link xanh, có icon arrow-left)</li>
<li>Separator "/"</li>
<li>"#DH001" (text thường)</li>
<li>Tiêu đề trang: "#DH001 — Trần Văn B" font-size 17px, font-weight 600</li>
</ul>
<hr>
<h3>2. THÔNG TIN ĐƠN HÀNG</h3>
<p>Card với header "THÔNG TIN ĐƠN HÀNG"
Các dòng label/value:</p>
<ul>
<li>Mã đơn: #DH001</li>
<li>Ngày tạo: 01/06/2026 08:30</li>
<li>Đại lý: "Trần Văn B →" (link xanh #185FA5, clickable)</li>
<li>Loại đơn: Badge màu xanh dương nhạt (background #E6F1FB, text #0C447C) với text "Ký gửi"</li>
</ul>
<hr>
<h3>3. THÔNG TIN HỆ THỐNG</h3>
<p>Card với header "THÔNG TIN HỆ THỐNG"</p>
<ul>
<li>Người tạo: "Nguyễn Văn A · 01/06 08:30" (timestamp màu xám nhẹ)</li>
<li>Người duyệt: "Chưa duyệt" (in nghiêng, màu xám nhạt)</li>
<li>Người xuất kho: "Chưa xuất" (in nghiêng, màu xám nhạt)</li>
<li>Divider</li>
<li>Nút "Xem nguồn đơn →" (outline, icon external-link, màu xanh #185FA5)</li>
</ul>
<p>LOGIC: Khi đơn được duyệt → "Người duyệt" tự động điền "Tên · timestamp"
Khi đơn được xuất → "Người xuất kho" tự động điền "Tên · timestamp"</p>
<hr>
<h3>4. SẢN PHẨM</h3>
<p>Card với header "SẢN PHẨM"
Bảng 5 cột: Sản phẩm | ĐVT | SL | Đơn giá | Thành tiền</p>
<ul>
<li>Tên sản phẩm: font-weight 500</li>
<li>Dưới mỗi tên có tag nhỏ màu xám "Lô: chưa xuất"
→ Sau khi xuất kho: tag đổi thành "Lô L614 · HSD 15/06/2026"</li>
<li>Số tiền căn phải, font tabular-nums
Footer bảng (padding riêng, border-top):
<ul>
<li>Tạm tính: 15.000.000đ</li>
<li>Chiết khấu (5%): −750.000đ (màu xanh lá)</li>
<li>Tổng cộng: 14.250.000đ — nền xám, font lớn hơn, đậm, màu xanh lá</li>
</ul>
</li>
</ul>
<hr>
<h3>5. LỊCH SỬ</h3>
<p>Card với header "LỊCH SỬ"
Timeline dọc với dot + đường kẻ dọc:</p>
<p>Sự kiện đã xảy ra (hiển thị rõ nét):</p>
<ul>
<li>Dot: tròn đặc màu xanh lá (#1D9E75)</li>
<li>Timestamp: font-size 11px màu xám</li>
<li>Tên hành động: font-weight 500</li>
<li>Người thực hiện: font-size 11px màu xám</li>
<li>Ghi chú: font-size 11px màu xám, in nghiêng, có dấu ngoặc kép</li>
</ul>
<p>Sự kiện tương lai / placeholder (hiển thị mờ):</p>
<ul>
<li>Dot: tròn rỗng, border xám</li>
<li>Text: màu xám nhạt, in nghiêng</li>
<li>Label: "Đang chờ"</li>
<li>Các bước: Đã duyệt / Đã xuất kho / Hoàn thành</li>
</ul>
<hr>
<h3>6. TRẠNG THÁI ĐƠN HÀNG (cột phải)</h3>
<p>Card với header "TRẠNG THÁI ĐƠN HÀNG"
Vertical progress steps, 4 bước nối bằng đường kẻ dọc:</p>
<p>Bước active (đang ở đây):</p>
<ul>
<li>Icon tròn màu cam (#E8821A) chứa icon clock</li>
<li>Text màu cam, font-weight 500</li>
<li>Có timestamp bên dưới</li>
</ul>
<p>Bước todo (chưa đến):</p>
<ul>
<li>Icon tròn xám nhạt chứa số thứ tự (2, 3, 4)</li>
<li>Text màu xám nhạt</li>
<li>Timestamp "—"</li>
</ul>
<p>4 bước: Chờ duyệt → Đã duyệt → Đã xuất kho → Hoàn thành</p>
<p>STATE MACHINE:</p>
<ul>
<li>Chờ duyệt: bước 1 active</li>
<li>Đã duyệt: bước 1 done (xanh lá + checkmark), bước 2 active (cam)</li>
<li>Đã xuất kho: bước 1+2 done, bước 3 active</li>
<li>Hoàn thành: tất cả done</li>
</ul>
<hr>
<h3>7. LOẠI XUẤT (cột phải)</h3>
<p>Card header: "LOẠI XUẤT · đổi được trước khi duyệt"
(chữ "· đổi được trước khi duyệt" màu cam #854F0B, font-weight 400)</p>
<p>2 radio button dạng card:</p>
<ul>
<li>Selected: border xanh lá, background xanh lá nhạt</li>
<li>Unselected: border xám</li>
</ul>
<p>Options:</p>
<ul>
<li>Ký gửi toàn bộ</li>
<li>Bán hết toàn bộ</li>
</ul>
<p>LOGIC: Sau khi duyệt → disabled hoàn toàn (opacity 0.5, cursor not-allowed)</p>
<hr>
<h3>8. THÔNG TIN CÔNG NỢ (cột phải)</h3>
<p>Card header: "THÔNG TIN CÔNG NỢ"</p>
<p>Các dòng:</p>
<ul>
<li>Hạn mức: 50.000.000đ</li>
<li>Nợ hiện tại: 35.000.000đ</li>
<li>Đơn này: +14.250.000đ (màu cam)</li>
<li>Divider</li>
<li>Sau đơn này: 49.250.000đ (màu theo ngưỡng)</li>
<li>Chú thích ngay dưới: "* Công nợ chưa bao gồm đơn ký gửi này"
(font-size 11px, in nghiêng, màu xám nhạt, căn phải)</li>
<li>Trạng thái hạn mức: 1 dòng icon + text (xem logic màu bên dưới)</li>
</ul>
<p>LOGIC MÀU "Sau đơn này":</p>

Ngưỡng | Màu số | Icon trạng thái
-- | -- | --
< 70% | Xanh lá | Không hiện
70–90% | Cam | Không hiện
90–100% | Cam đậm | ⚠ "Sắp hết hạn mức" (cam)
> 100% | Đỏ | 🚫 "Vượt hạn mức" (đỏ)


<hr>
<h3>10. MODAL HUỶ ĐƠN</h3>
<p>Overlay tối rgba(0,0,0,0.45)
Card trắng, border-radius 12px, max-width 300px:</p>
<ul>
<li>Tiêu đề: "Huỷ đơn hàng #DH001?" font-weight 600</li>
<li>Mô tả: "Hành động này không thể hoàn tác. Vui lòng nhập lý do huỷ."</li>
<li>Input text: placeholder "Nhập lý do huỷ đơn..." (bắt buộc)</li>
<li>2 nút grid 1:1:
<ul>
<li>"Không huỷ": outline xám</li>
<li>"Xác nhận huỷ": background đỏ #E24B4A, text trắng</li>
</ul>
</li>
<li>Click overlay để đóng</li>
</ul>
<hr>
<h2>PROPS / DATA INTERFACE (TypeScript)</h2>
<pre><code class="language-typescript">interface OrderDetail {
  id: string                    // "DH001"
  wc_order_id: number           // WooCommerce order ID
  dealer: {
    id: number
    name: string
    current_debt: number        // 35000000
    credit_limit: number        // 50000000
  }
  export_type: 'consignment' | 'sell'
  status: 'pending_approval' | 'approved' | 'exported' | 'delivered' | 'cancelled'
  items: OrderItem[]
  subtotal: number
  discount_pct: number
  discount_amount: number
  total: number
  created_by: string
  created_at: string
  approved_by?: string
  approved_at?: string
  exported_by?: string
  exported_at?: string
  notes?: string
  history: HistoryEvent[]
}

interface OrderItem {
  product_name: string
  unit: string
  quantity_ordered: number
  quantity_exported: number
  unit_price: number
  line_total: number
  lot_code?: string             // null = chưa xuất
  expiry_date?: string          // null = chưa xuất
}

interface HistoryEvent {
  timestamp: string
  action: string
  actor: string
  note?: string
  is_future: boolean            // true = placeholder mờ
}
</code></pre>
<hr>
<h2>COMPUTED VALUES</h2>
<pre><code class="language-typescript">// Tổng nợ sau đơn này
const debtAfter = dealer.current_debt + (export_type === 'sell' ? total : 0)
const debtPct = (debtAfter / dealer.credit_limit) * 100

// Màu "Sau đơn này"
const debtColor =
  debtPct &gt; 100 ? '#E24B4A' :
  debtPct &gt; 90  ? '#C45C00' :
  debtPct &gt; 70  ? '#E8821A' : '#1D9E75'

// Trạng thái hạn mức
const debtStatus =
  debtPct &gt; 100 ? { icon: 'ban', text: 'Vượt hạn mức', color: '#E24B4A' } :
  debtPct &gt; 90  ? { icon: 'alert-triangle', text: 'Sắp hết hạn mức', color: '#C45C00' } :
  null
</code></pre>
<hr>
<h2>DESIGN TOKENS</h2>
<pre><code>Font: system-ui / Inter
Font sizes: 11px (meta) / 12px (label) / 13px (body) / 14px (total) / 17px (title)

Colors:
  Primary green:  #1D9E75  (approve, success)
  Warning orange: #E8821A  (active step, warning)
  Deep orange:    #C45C00  (near limit)
  Danger red:     #E24B4A  (cancel, over limit)
  Link blue:      #185FA5  (links)
  Text primary:   var(--color-text-primary)
  Text secondary: var(--color-text-secondary)
  Text tertiary:  var(--color-text-tertiary)
  Border:         var(--color-border-tertiary)
  Bg secondary:   var(--color-background-secondary)

Badge Ký gửi:  bg #E6F1FB  text #0C447C
Badge An toàn: bg #EAF3DE  text #27500A
Badge Cảnh báo: bg #FAEEDA text #854F0B
Badge Nguy hiểm: bg #FCEBEB text #791F1F

Spacing: 8px / 10px / 12px / 14px / 16px
Border-radius card: 10px
Border-radius button: 8px
Border-radius badge: 4px
</code></pre>
<hr>
<h2>LƯU Ý QUAN TRỌNG</h2>
<ol>
<li>Không dùng localStorage — dùng React state</li>
<li>Tailwind prefix: tw- (vd: tw-flex tw-gap-2)</li>
<li>Scope CSS vào #wms-app để tránh xung đột WP Admin</li>
<li>Nút radio "Loại xuất" disabled sau khi status !== 'pending_approval'</li>
<li>Lịch sử: sự kiện tương lai opacity 0.4, cursor default</li>
<li>Số tiền: luôn dùng font-variant-numeric: tabular-nums</li>
<li>Modal: bắt buộc nhập lý do mới cho submit (input required, validate trước khi gọi API)</li>
<li>"Xem nguồn đơn": mở tab mới window.open() với WC admin order URL</li>
</ol>
<hr>
<h2>OUTPUT YÊU CẦU</h2>
<p>Khi dùng prompt này với AI, yêu cầu output theo thứ tự:</p>
<ol>
<li>Wireframe ASCII (như mẫu trên)</li>
<li>Component React đầy đủ (1 file, có đủ state, props, logic)</li>
<li>CSS / Tailwind classes theo design tokens</li>
<li>Không cần mock API — dùng props truyền vào</li>
</ol>
<hr>
<p><em>Prompt version: 1.0 | Module: ORDER DETAIL | System: WMS Plugin WordPress</em></p></body></html><!--EndFragment-->
</body>
</html>
```