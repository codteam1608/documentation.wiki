# 05-development

> Tài liệu mô tả:
>
> - Dev cần build hệ thống theo thứ tự nào
> - MVP gồm những gì
> - Những gì làm trước / làm sau
> - Quy tắc phát triển hệ thống
> - Cách tránh technical debt
> - Checklist để build hệ thống ổn định

---

# 📁 Cấu trúc tài liệu

```text
05-development/
│
├── 01-development-roadmap.md
├── 02-mvp-scope.md
├── 03-development-principles.md
├── 04-coding-standards.md
├── 05-database-guidelines.md
├── 06-workflow-rules.md
├── 07-testing-checklist.md
└── 08-future-scaling.md
```

---

---

# 📄 01-development-roadmap.md

# ROADMAP PHÁT TRIỂN

---

# 1. Giai đoạn 1 — Foundation

## Mục tiêu

Build hệ thống core để vận hành thật.

---

## Build trước

```text
- Dealer management
- Inventory management
- Batch tracking
- Warehouse locations
- Order workflow
- Debt tracking
- Picking workflow
- Delivery workflow
```

---

## Kết quả cần đạt

```text
- Có thể vận hành thật
- Không cần giấy tờ thủ công
- Theo dõi tồn kho realtime
- Theo dõi công nợ realtime
```

---

# 2. Giai đoạn 2 — Optimization

## Build tiếp

```text
- Reports
- Alerts
- AI suggestions
- Dealer portal
- Reorder
- Promotions
```

---

## Kết quả cần đạt

```text
- Vận hành nhanh hơn
- Ít sai sót hơn
- Dealer bắt đầu tự đặt hàng
```

---

# 3. Giai đoạn 3 — Scaling

## Build tiếp

```text
- Mobile workflows
- Barcode scanning
- QR warehouse
- Smart routing
- Advanced analytics
- AI forecasting
```

---

## Kết quả cần đạt

```text
- Scale warehouse
- Scale dealer network
- Tăng tốc vận hành
```

---

# 4. Giai đoạn 4 — Enterprise

## Khi business lớn hơn

Có thể tích hợp:

```text
- MISA
- ERP
- Accounting systems
- BI systems
```

---

---

# 📄 02-mvp-scope.md

# MVP SCOPE

---

# 1. MVP là gì?

MVP =

```text
Hệ thống tối thiểu
nhưng chạy được thật
```

---

# 2. MVP phải có

---

## Dealer

```text
- create dealer
- dealer status
- credit limit
```

---

## Inventory

```text
- stock tracking
- batch tracking
- expiry tracking
- warehouse locations
```

---

## Orders

```text
- create order
- approve order
- reserve inventory
```

---

## Warehouse

```text
- picking
- packing
- delivery
```

---

## Debt

```text
- debt ledger
- payment tracking
- overdue alerts
```

---

# 3. MVP chưa cần

```text
- AI forecasting
- barcode scanning
- mobile app
- advanced analytics
- automation everywhere
```

---

# 4. Nguyên tắc MVP

```text
Build đúng workflow trước
Optimize sau
```

---

---

# 📄 03-development-principles.md

# NGUYÊN TẮC PHÁT TRIỂN

---

# 1. Workflow-first

KHÔNG build:

```text
màn hình trước
```

PHẢI build:

```text
workflow trước
```

---

# 2. Business-first

Mọi logic phải phục vụ:

```text
- warehouse operations
- dealer operations
- debt operations
```

KHÔNG build vì:

```text
"trông hiện đại"
```

---

# 3. Modular Architecture

Mỗi module:

```text
- độc lập
- dễ mở rộng
- dễ test
```

---

# 4. Avoid Overengineering

Không build:

```text
- microservices
- distributed systems
- enterprise complexity
```

ở giai đoạn đầu.

---

# 5. Keep Data Clean

```text
- immutable history
- audit logs
- no hidden calculations
```

---

# 6. AI is Assistant

AI:

```text
- suggest
- warn
- analyze
```

AI không:

```text
- tự approve
- tự sửa tồn
- tự sửa công nợ
```

---

---

# 📄 04-coding-standards.md

# QUY TẮC CODE

---

# 1. Không viết logic trong UI

Sai:

```text
Admin Screen
→ xử lý inventory logic
```

Đúng:

```text
Admin Screen
→ gọi service layer
```

---

# 2. Không query DB khắp nơi

Phải đi qua:

```text
Repositories
```

---

# 3. Mỗi workflow phải có service riêng

Ví dụ:

```text
ApproveOrderService
ReserveInventoryService
```

---

# 4. Không hardcode rules

Rules phải nằm ở:

```text
Settings
```

---

# 5. Không sửa stock trực tiếp

Sai:

```text
update stock = stock - 10
```

Đúng:

```text
create inventory movement
→ recalculate stock
```

---

# 6. Naming conventions

Ví dụ:

```text
DealerService
InventoryMovementRepository
PickingWorkflowService
```

---

# 7. Logs quan trọng

Phải log:

```text
- approve order
- inventory adjustment
- debt changes
- delivery confirmation
```

---

---

# 📄 05-database-guidelines.md

# DATABASE GUIDELINES

---

# 1. Triết lý database

Database phải:

```text
- traceable
- scalable
- normalized enough
- easy to debug
```

---

# 2. Không dùng chỉ post meta cho everything

Vì:

```text
inventory
debt
batch
ledger
```

là dữ liệu lớn.

---

# 3. Các bảng custom cần có

```text
- inventory_batches
- inventory_movements
- debt_ledger
- warehouse_locations
- picking_tasks
- deliveries
```

---

# 4. Immutable Data

KHÔNG:

```text
edit history
```

PHẢI:

```text
append new records
```

---

# 5. Auditability

Mọi thay đổi cần biết:

```text
- ai sửa
- sửa khi nào
- sửa cái gì
```

---

# 6. Important Indexes

Ví dụ:

```text
product_id
batch_id
dealer_id
expiry_date
order_id
```

---

---

# 📄 06-workflow-rules.md

# WORKFLOW RULES

---

# 1. Order Approval Rules

Không approve nếu:

```text
- dealer blocked
- vượt công nợ
- thiếu hàng
- batch expired
```

---

# 2. Inventory Rules

```text
- no negative stock
- no expired batch picking
- all movements logged
```

---

# 3. Debt Rules

```text
- debt updated only after delivery
- payment must create ledger entry
```

---

# 4. Delivery Rules

```text
- delivery proof required
- failed delivery requires reason
```

---

# 5. Warehouse Rules

```text
- picking confirmation required
- batch verification required
```

---

---

# 📄 07-testing-checklist.md

# TESTING CHECKLIST

---

# 1. Dealer Tests

```text
□ create dealer
□ block dealer
□ duplicate phone validation
□ credit limit validation
```

---

# 2. Inventory Tests

```text
□ create batch
□ FEFO allocation
□ expiry validation
□ inventory movement tracking
```

---

# 3. Order Tests

```text
□ approve order
□ reserve inventory
□ insufficient stock
□ overdue debt block
```

---

# 4. Warehouse Tests

```text
□ picking workflow
□ packing workflow
□ wrong batch handling
```

---

# 5. Delivery Tests

```text
□ mark delivered
□ failed delivery
□ proof upload
```

---

# 6. Debt Tests

```text
□ debt creation
□ payment deduction
□ overdue alerts
```

---

---

# 📄 08-future-scaling.md

# ĐỊNH HƯỚNG MỞ RỘNG

---

# 1. Dealer Scaling

Tương lai:

```text
- dealer self-service
- online ordering
- reorder automation
```

---

# 2. Warehouse Scaling

Tương lai:

```text
- barcode
- QR picking
- mobile warehouse
```

---

# 3. AI Scaling

Tương lai:

```text
- demand prediction
- smart inventory optimization
- dealer behavior analysis
```

---

# 4. Integration Scaling

Khi business lớn hơn:

```text
- MISA
- ERP
- BI dashboards
- accounting systems
```

---

# 5. Infrastructure Scaling

Khi traffic lớn:

```text
- object cache
- queue workers
- CDN
- dedicated DB
```

---

# 6. Important Philosophy

```text
Scale business first

Scale architecture second
```