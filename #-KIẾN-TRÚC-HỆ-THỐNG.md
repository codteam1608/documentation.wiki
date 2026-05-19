# KIẾN TRÚC HỆ THỐNG

```text
                        ┌──────────────────────┐
                        │   PUBLIC WEBSITE     │
                        │ Website công khai    │
                        └──────────┬───────────┘
                                   │
                                   │
                    ┌──────────────▼──────────────┐
                    │       WORDPRESS CORE         │
                    │  Nền tảng hệ thống chính     │
                    └──────────────┬──────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         │                         │                         │
         │                         │                         │
┌────────▼────────┐     ┌──────────▼──────────┐    ┌────────▼────────┐
│  WOOCOMMERCE    │     │ CUSTOM DISTRIBUTION │    │ DEALER PORTAL   │
│ Commerce Engine │     │       PLUGIN        │    │ Frontend đại lý │
└────────┬────────┘     └──────────┬──────────┘    └────────┬────────┘
         │                         │                         │
         │                         │                         │
         │                         │                         │
         │              ┌──────────▼──────────┐              │
         │              │   OPERATION CORE    │              │
         │              │  Logic vận hành     │              │
         │              └──────────┬──────────┘              │
         │                         │                         │
         │                         │                         │
         │       ┌─────────────────┼─────────────────┐       │
         │       │                 │                 │       │
         │       │                 │                 │       │
         │ ┌─────▼─────┐   ┌──────▼──────┐   ┌──────▼──────┐│
         │ │ Inventory │   │ Debt System │   │ Warehouse   ││
         │ │ Quản lý   │   │ Công nợ     │   │ Kho          ││
         │ └─────┬─────┘   └──────┬──────┘   └──────┬──────┘│
         │       │                │                 │       │
         │       │                │                 │       │
         │ ┌─────▼─────┐   ┌──────▼──────┐   ┌──────▼──────┐│
         │ │ Batch &   │   │ Dealer Mgmt │   │ Picking &   ││
         │ │ FEFO      │   │ Đại lý      │   │ Delivery    ││
         │ └─────┬─────┘   └──────┬──────┘   └──────┬──────┘│
         │       │                │                 │       │
         │       └────────────────┼─────────────────┘       │
         │                        │                         │
         │              ┌─────────▼─────────┐               │
         │              │ Reports & AI      │               │
         │              │ Báo cáo & AI      │               │
         │              └───────────────────┘               │
         │
         │
┌────────▼────────┐
│      MISA       │
│ Kế toán / Thuế  │
│ (Tích hợp sau)  │
└─────────────────┘
```

---

# CẤU TRÚC FOLDER PLUGIN

```text
distribution-system/
│
├── src/
│   │
│   ├── Modules/
│   │   │
│   │   ├── Dealers/
│   │   │   ├── DealerService.php
│   │   │   ├── DealerRepository.php
│   │   │   ├── DealerController.php
│   │   │   └── DealerValidator.php
│   │   │
│   │   ├── Inventory/
│   │   │   ├── InventoryService.php
│   │   │   ├── BatchService.php
│   │   │   ├── FEFOService.php
│   │   │   ├── LocationService.php
│   │   │   └── InventoryMovement.php
│   │   │
│   │   ├── Orders/
│   │   │   ├── OrderApprovalService.php
│   │   │   ├── OrderWorkflow.php
│   │   │   ├── ReservationService.php
│   │   │   └── OrderValidator.php
│   │   │
│   │   ├── Debt/
│   │   │   ├── DebtService.php
│   │   │   ├── PaymentService.php
│   │   │   ├── OverdueService.php
│   │   │   └── DebtLedger.php
│   │   │
│   │   ├── Warehouse/
│   │   │   ├── PickingService.php
│   │   │   ├── PackingService.php
│   │   │   ├── WarehouseLocator.php
│   │   │   └── WarehouseMovement.php
│   │   │
│   │   ├── Delivery/
│   │   │   ├── DeliveryService.php
│   │   │   ├── ProofOfDelivery.php
│   │   │   └── DeliveryWorkflow.php
│   │   │
│   │   └── Reports/
│   │       ├── SalesReports.php
│   │       ├── InventoryReports.php
│   │       ├── DebtReports.php
│   │       └── DealerReports.php
│   │
│   ├── Services/
│   │   ├── NotificationService.php
│   │   ├── SettingsService.php
│   │   ├── AuditLogService.php
│   │   └── AIService.php
│   │
│   ├── Repositories/
│   │   ├── BaseRepository.php
│   │   ├── DealerRepository.php
│   │   ├── InventoryRepository.php
│   │   └── OrderRepository.php
│   │
│   ├── Api/
│   │   ├── DealerApi.php
│   │   ├── InventoryApi.php
│   │   ├── OrderApi.php
│   │   └── DeliveryApi.php
│   │
│   ├── Admin/
│   │   ├── Dashboard/
│   │   ├── InventoryScreens/
│   │   ├── PickingScreens/
│   │   ├── DeliveryScreens/
│   │   └── ReportsScreens/
│   │
│   ├── Frontend/
│   │   ├── DealerPortal/
│   │   ├── DealerDashboard/
│   │   ├── DealerOrders/
│   │   └── DealerDebt/
│   │
│   ├── AI/
│   │   ├── Alerts/
│   │   ├── Suggestions/
│   │   └── Forecasting/
│   │
│   └── Shared/
│       ├── Helpers/
│       ├── Traits/
│       ├── Constants/
│       └── Utilities/
│
├── templates/
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── schema/
│
└── distribution-system.php
```

---

# DATABASE STREAM (LUỒNG DỮ LIỆU)

---

# 1. ORDER FLOW

```text
Dealer đặt hàng
↓
WooCommerce Order
↓
Plugin validate order
↓
Kiểm tra công nợ
↓
Kiểm tra tồn kho
↓
FEFO allocation
↓
Reserve inventory
↓
Tạo picking task
↓
Kho xác nhận lấy hàng
↓
Delivery
↓
Delivered
↓
Debt ledger update
↓
Inventory movement update
```

---

# 2. INVENTORY FLOW

```text
Nhập kho
↓
Tạo Batch
↓
Gán vị trí kho
↓
Inventory Ledger +
↓
Stock tăng

-----------------------

Xuất kho
↓
Inventory Reservation
↓
Picking
↓
Inventory Ledger -
↓
Stock giảm
```

---

# 3. DEBT FLOW

```text
Delivered Order
↓
Create Debt Entry
↓
Dealer Current Debt +
↓
Overdue Tracking

-----------------------

Payment Received
↓
Create Payment Entry
↓
Dealer Current Debt -
```

---

# 4. WAREHOUSE FLOW

```text
Approve Order
↓
Generate Picking Task
↓
Warehouse Staff Pick
↓
Packing
↓
Delivery Queue
↓
Delivered
```

---

# 5. AI FLOW

```text
Inventory Data
+
Orders
+
Dealer Data
+
Debt Data
↓
AI Analysis
↓
Alerts / Suggestions
↓
Dashboard Notifications
```

---

# WORKFLOW TỔNG THỂ

---

# 1. WORKFLOW ĐẶT HÀNG

```text
Đại lý
↓
Đặt hàng
↓
Sale/Admin duyệt
↓
Kiểm tra công nợ
↓
Kiểm tra tồn kho
↓
Gợi ý FEFO
↓
Approve
↓
Reserve inventory
↓
Picking
↓
Packing
↓
Delivery
↓
Delivered
↓
Cập nhật công nợ
```

---

# 2. WORKFLOW KHO

```text
Nhập hàng
↓
Tạo batch
↓
Nhập hạn dùng
↓
Gán vị trí
↓
Update inventory

----------------------

Xuất hàng
↓
Picking
↓
Confirm picking
↓
Inventory movement
↓
Stock update
```

---

# 3. WORKFLOW CÔNG NỢ

```text
Delivered
↓
Create debt
↓
Overdue tracking
↓
Alerts

----------------------

Thanh toán
↓
Payment entry
↓
Debt reduction
```

---

# 4. WORKFLOW ĐẠI LÝ

```text
Dealer đăng ký
↓
Admin review
↓
Approve
↓
Create account
↓
Dealer active
↓
Đặt hàng
↓
Theo dõi công nợ
↓
Reorder
```

---

# 5. WORKFLOW PICKING

```text
Order approved
↓
Picking task generated
↓
Nhân viên kho nhận task
↓
Đi tới vị trí hàng
↓
Scan / confirm batch
↓
Confirm picked
↓
Packing
```

---

# 6. WORKFLOW GIAO HÀNG

```text
Packing completed
↓
Create delivery
↓
Assign delivery
↓
Delivery started
↓
Delivered
↓
Photo / signature upload
↓
Close delivery
```