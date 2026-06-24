MASTER BUSINESS RULE MATRIX

```
| Rule ID | Action | State Before | State After | Inventory | Virtual Inventory | Credit Ledger | Event |
|----------|----------|-------------|-------------|------------|------------------|---------------|--------|
| ORD-001 | Tạo đơn hàng | - | Chờ duyệt | - | - | - | OrderCreated |
| ORD-002 | Sửa đơn hàng | Chờ duyệt | Chờ duyệt | - | - | - | OrderUpdated |
| ORD-003 | Sửa đơn hàng | Đã duyệt | Đã duyệt | - | - | - | OrderUpdated |
| ORD-004 | Duyệt đơn | Chờ duyệt | Đã duyệt | - | - | - | OrderApproved |
| ORD-005 | Hủy đơn | Chờ duyệt | Đã hủy | - | - | - | OrderCancelled |
| ORD-006 | Hủy đơn | Đã duyệt | Đã hủy | - | - | - | OrderCancelled |
| ORD-007 | Xuất kho (Bán hết) | Đã duyệt | Đã xuất kho | Giảm | - | Tăng | InventoryExported |
| ORD-008 | Xuất kho (Ký gửi) | Đã duyệt | Đã xuất kho | Giảm | Tăng | - | InventoryExported |
| ORD-009 | Xuất kho thiếu (Bán hết) | Đã duyệt | Đã xuất kho | Giảm thực tế | - | Tăng thực tế | InventoryPartiallyExported |
| ORD-010 | Xuất kho thiếu (Ký gửi) | Đã duyệt | Đã xuất kho | Giảm thực tế | Tăng thực tế | - | InventoryPartiallyExported |
| ORD-011 | Hoàn thành đơn | Đã xuất kho | Hoàn thành | - | - | - | OrderCompleted |
| ORD-012 | In phiếu giao hàng | Đã xuất kho | Đã xuất kho | - | - | - | DeliveryNotePrinted |
| ORD-013 | In đơn hàng | Hoàn thành | Hoàn thành | - | - | - | OrderPrinted |
| ORD-014 | Tạo đơn tương tự | Hoàn thành | Hoàn thành | - | - | - | OrderDuplicated |
```