MASTER BUSINESS RULE MATRIX

```
<html>
<body>
<!--StartFragment--><html><head></head><body>
Rule ID | Business Rule | Trigger | Condition | State Before | State After | Inventory | Virtual Inventory | Credit | Event
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
ORD-001 | Tạo đơn hàng | Tạo đơn | Đại lý tồn tại, không bị chặn | - | Chờ duyệt | - | - | - | OrderCreated
ORD-002 | Sửa đơn hàng | Nhấn Sửa | Chờ duyệt hoặc Đã duyệt | Chờ duyệt / Đã duyệt | Không đổi | - | - | - | OrderUpdated
ORD-003 | Duyệt đơn | Nhấn Duyệt | Trạng thái = Chờ duyệt | Chờ duyệt | Đã duyệt | - | - | - | OrderApproved
ORD-004 | Hủy đơn | Nhấn Hủy | Chưa xuất kho | Chờ duyệt / Đã duyệt | Đã hủy | - | - | - | OrderCancelled
ORD-005 | Xuất kho bán hết | Xuất kho | Xuất đủ hàng | Đã duyệt | Đã xuất kho | ↓ | - | ↑ | InventoryExported
ORD-006 | Xuất kho ký gửi | Xuất kho | Xuất đủ hàng | Đã duyệt | Đã xuất kho | ↓ | ↑ | - | InventoryExported
ORD-007 | Xuất kho bán hết thiếu | Xuất kho | Xuất thiếu | Đã duyệt | Đã xuất kho | ↓ thực tế | - | ↑ thực tế | InventoryPartiallyExported
ORD-008 | Xuất kho ký gửi thiếu | Xuất kho | Xuất thiếu | Đã duyệt | Đã xuất kho | ↓ thực tế | ↑ thực tế | - | InventoryPartiallyExported
ORD-009 | Hoàn thành đơn | Hoàn thành | Đã xuất kho | Đã xuất kho | Hoàn thành | - | - | - | OrderCompleted
ORD-010 | In phiếu giao | In phiếu | Đã xuất kho | Không đổi | Không đổi | - | - | - | DeliveryNotePrinted
ORD-011 | In đơn hàng | In đơn | Hoàn thành | Không đổi | Không đổi | - | - | - | OrderPrinted
ORD-012 | Tạo đơn tương tự | Tạo lại đơn | Hoàn thành | Hoàn thành | Đơn mới = Chờ duyệt | - | - | - | OrderDuplicated
ORD-013 | Kiểm tra hạn mức | Xuất kho bán hết | Debt + Order ≤ Limit | Đã duyệt | Đã xuất kho | ↓ | - | ↑ | CreditCreated
ORD-014 | Vượt hạn mức | Xuất kho bán hết | Debt + Order > Limit | Đã duyệt | Chờ xác nhận | - | - | - | CreditLimitExceeded
ORD-015 | Đại lý bị chặn | Tạo đơn / Duyệt | Agent = Blocked | Bất kỳ | Từ chối | - | - | - | AgentBlockedRejected

</body></html><!--EndFragment-->
</body>
</html>
```