# Cấu trúc Menu TOÀN BỘ HỆ THỐNG
```
┌──────────────────────────────────────────────────────────────────┐
│  SIDEBAR                                                         │
│                                                                  │
│  📊 Dashboard                                                    │
│  👤 Đại Lý                                                       │
│  📒 Sổ Nợ                                                        │
│  📦 Đơn Hàng                                                     │
│  🏭 Kho Hàng  ← Active                                           │
│     ├── 📦 Tồn kho                                               │
│     ├── ➕ Nhập kho                                               │
│     ├── 🔄 Trả hàng (3)                                          │
│     └── 📋 Biến động                                             │
│  ⚙️ Cài đặt                                                      │
│     ├── Tài chính                                                │
│     └── Triết khấu                                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```
## GIẢI THÍCH

| Thành phần | Loại | Mô tả |
|------------|-------|--------|
| Dashboard, Đại Lý, Sổ Nợ, Đơn Hàng | Module chính | Mỗi module là một trang riêng. |
| Kho Hàng | Module chính + Tab | Một module duy nhất. Khi nhấn vào, hiển thị 4 tab ở đầu trang: Tồn kho, Nhập kho, Trả hàng, Biến động. |
| Cài đặt | Module chính + Trang con | Hai trang cài đặt riêng biệt: Tài chính, Triết khấu. |
