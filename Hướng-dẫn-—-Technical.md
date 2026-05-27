# 04-technical

> Tài liệu mô tả:
>
> - Kiến trúc code của hệ thống
> - Cách tổ chức plugin
> - Vai trò WordPress / WooCommerce / Plugin
> - Luồng dữ liệu
> - Cách Dev cần build hệ thống
> - Quy tắc kỹ thuật cần tuân thủ

---

# 📁 Cấu trúc tài liệu

```text
04-technical/
│
├── 01-system-architecture.md
├── 02-plugin-structure.md
├── 03-module-design.md
├── 04-data-architecture.md
├── 05-api-architecture.md
├── 06-settings-and-policies.md
├── 07-security-and-permissions.md
└── 08-ai-assistant-architecture.md
```

---

---

# 📄 01-system-architecture.md

# KIẾN TRÚC TỔNG THỂ HỆ THỐNG

---

# 1. Kiến trúc tổng thể

```text
WordPress
│
├── WooCommerce
│
├── Distribution Plugin
│
├── Dealer Portal
│
└── Public Website
```

---

# 2. Vai trò từng phần

---

## A. WordPress

Là nền tảng hệ thống.

Cung cấp:

```text
- User system
- Roles & permissions
- Admin framework
- Routing
- REST API base
- Media management
- Plugin system
- Cron jobs
- Security foundation
```

---

## B. WooCommerce

Là nền tảng thương mại.

Cung cấp:

```text
- Products
- Product categories
- Product pricing
- Cart foundation
- Checkout foundation
- Orders base
- Customer accounts
- Emails
- Taxes
- Coupons
- REST APIs
```

---

## C. Distribution Plugin

Là core business system.

Xử lý:

```text
- Dealer management
- Inventory
- Batch tracking
- FEFO
- Debt tracking
- Picking workflow
- Delivery workflow
- Reports
- AI assistant
```

---

## D. Dealer Portal

Frontend dành cho đại lý.

Cho phép:

```text
- Login
- Place order
- View debt
- Reorder
- Track orders
```

---

## E. Public Website

Website marketing.

Bao gồm:

```text
- Product catalog
- Become dealer
- Contact
- Marketing pages
```

---

# 3. Triết lý kiến trúc

Hệ thống phải:

```text
- Modular
- Easy to extend
- Workflow-driven
- Data-centric
- AI-friendly
```

---

# 4. Nguyên tắc quan trọng

```text
WooCommerce
=
commerce foundation

Plugin custom
=
business operations
```

---

---

# 📄 02-plugin-structure.md

# CẤU TRÚC PLUGIN

---

# 1. Plugin structure

```text
distribution-system/
│
├── src/
│   │
│   ├── Modules/
│   ├── Services/
│   ├── Repositories/
│   ├── Api/
│   ├── Admin/
│   ├── Frontend/
│   ├── AI/
│   └── Shared/
│
├── templates/
├── assets/
├── database/
└── distribution-system.php
```

---

# 2. Vai trò từng thư mục

---

## Modules/

Chứa business modules.

Ví dụ:

```text
- Dealers
- Inventory
- Orders
- Debt
- Warehouse
- Delivery
- Reports
```

---

## Services/

Chứa business logic.

Ví dụ:

```text
- FEFO allocation
- Debt calculation
- Inventory reservation
```

---

## Repositories/

Layer truy cập dữ liệu.

Mục tiêu:

```text
Không query database trực tiếp khắp nơi
```

---

## Api/

REST APIs của hệ thống.

Ví dụ:

```text
- Dealer APIs
- Inventory APIs
- Mobile APIs
```

---

## Admin/

Toàn bộ giao diện wp-admin.

Ví dụ:

```text
- Dashboard
- Inventory screens
- Picking screens
```

---

## Frontend/

Dealer Portal frontend.

---

## AI/

Logic AI hỗ trợ vận hành.

---

## Shared/

Code dùng chung.

Ví dụ:

```text
- Helpers
- Constants
- Traits
- Utilities
```

---

# 3. Nguyên tắc code

```text
- Không viết business logic trong controller
- Không query DB trực tiếp trong UI
- Workflow phải đi qua service layer
- Logic phải reusable
```

---

---

# 📄 03-module-design.md

# THIẾT KẾ MODULES

---

# 1. Dealer Module

Quản lý:

```text
- dealer
- pricing tiers
- credit limit
- dealer status
```

---

# 2. Inventory Module

Quản lý:

```text
- stock
- batches
- expiry
- warehouse locations
- inventory movements
```

---

# 3. Order Module

Quản lý:

```text
- order workflows
- approval
- reservation
- order states
```

---

# 4. Debt Module

Quản lý:

```text
- debt ledger
- payments
- overdue
- debt alerts
```

---

# 5. Warehouse Module

Quản lý:

```text
- picking
- packing
- warehouse operations
```

---

# 6. Delivery Module

Quản lý:

```text
- delivery
- delivery proof
- delivery status
```

---

# 7. Reports Module

Quản lý:

```text
- reports
- analytics
- dashboards
```

---

# 8. AI Module

Hỗ trợ:

```text
- alerts
- reorder suggestions
- inventory insights
- dealer risk alerts
```

---

---

# 📄 04-data-architecture.md

# KIẾN TRÚC DỮ LIỆU

---

# 1. Triết lý dữ liệu

Hệ thống phải:

```text
- track everything
- immutable history
- workflow traceable
```

---

# 2. Các entity chính

```text
- Dealer
- Product
- Batch
- Order
- Inventory Movement
- Debt Entry
- Delivery
- Warehouse Location
```

---

# 3. Inventory Ledger

## Mục tiêu

Theo dõi mọi thay đổi tồn kho.

---

## Ví dụ

```text
+100 nhập kho
-20 xuất kho
-5 damaged
+10 return
```

---

# 4. Debt Ledger

## Mục tiêu

Theo dõi mọi thay đổi công nợ.

---

## Ví dụ

```text
+5,000,000 invoice
-2,000,000 payment
```

---

# 5. Batch-first architecture

Tồn kho phải đi theo:

```text
product
+
batch
+
expiry
+
location
```

KHÔNG chỉ:

```text
product quantity
```

---

# 6. Warehouse Location Structure

Ví dụ:

```text
Dãy 01
→ Kệ 02
→ Ô 03
```

---

# 7. Immutable Principle

```text
Không sửa lịch sử cũ
Chỉ tạo record mới
```

---

---

# 📄 05-api-architecture.md

# KIẾN TRÚC API

---

# 1. Mục tiêu

Cho phép:

```text
- frontend
- mobile
- AI
- integrations
```

truy cập hệ thống.

---

# 2. API Groups

```text
- Dealer APIs
- Inventory APIs
- Orders APIs
- Debt APIs
- Delivery APIs
```

---

# 3. Ví dụ APIs

---

## Dealer APIs

```text
GET /dealers
GET /dealer/{id}
POST /dealer/create
```

---

## Inventory APIs

```text
GET /inventory
GET /inventory/batches
POST /inventory/adjust
```

---

## Order APIs

```text
POST /orders/create
POST /orders/approve
GET /orders
```

---

# 4. Rules

```text
- Validate permissions
- Log important actions
- Never trust frontend
```

---

---

# 📄 06-settings-and-policies.md

# SETTINGS & POLICIES

---

# 1. Mục tiêu

Cho phép business:

```text
- thay đổi rules
- thay đổi workflow
- thay đổi policies
```

mà không cần sửa code.

---

# 2. Inventory Settings

Ví dụ:

```text
- FEFO strict mode
- Allow negative stock
- Expiry warning days
```

---

# 3. Debt Settings

Ví dụ:

```text
- Default credit limit
- Overdue warning days
- Block overdue dealers
```

---

# 4. Warehouse Settings

Ví dụ:

```text
- Require picking confirmation
- Require packing confirmation
```

---

# 5. Delivery Settings

Ví dụ:

```text
- Require delivery photo
- Require signature
```

---

# 6. AI Settings

Ví dụ:

```text
- Enable AI alerts
- Low stock threshold
- Expiry prediction
```

---

---

# 📄 07-security-and-permissions.md

# PHÂN QUYỀN & BẢO MẬT

---

# 1. User Roles

```text
- Admin
- Sale
- Warehouse Staff
- Delivery Staff
- Dealer
```

---

# 2. Permission Examples

---

## Sale

```text
- create orders
- approve orders
- view debt
```

---

## Warehouse

```text
- view picking
- confirm picking
```

---

## Dealer

```text
- place orders
- view debt
- reorder
```

---

# 3. Security Rules

```text
- validate permissions
- sanitize inputs
- audit logs
- protected APIs
```

---

# 4. Audit Logs

Track:

```text
- approve actions
- inventory adjustments
- debt adjustments
- deletions
```

---

---

# 📄 08-ai-assistant-architecture.md

# AI ASSISTANT

---

# 1. Mục tiêu

AI hỗ trợ vận hành.

KHÔNG tự điều hành hệ thống.

---

# 2. AI Features

---

## Inventory Alerts

```text
- hàng sắp hết
- batch sắp hết hạn
```

---

## Dealer Alerts

```text
- overdue
- dealer risk
```

---

## AI Suggestions

```text
- reorder suggestion
- fast moving products
- slow moving products
```

---

# 3. Future AI Features

```text
- demand forecasting
- smart warehouse optimization
- AI chatbot
- AI operational assistant
```

---

# 4. AI Rules

```text
AI chỉ:
- suggest
- analyze
- warn

AI KHÔNG:
- auto approve
- auto adjust inventory
- auto modify debt
```