1. **# Storage Structure — Folder /nbdesigner/designs/ **

DELETE:
├── Temporary backup files [_old] 		← hệ thống tự tạo khi edit, không dùng nữa
└── Abandoned designs > 				← customer bắt đầu design nhưng không đặt hàng (> 7 ngày)
└── Failed/Cancelled Order Designs [session_id]
    + Failed/Cancelled [order_id]_[session_id]	
                                  
KEEP ON SERVER (HOT FOLDER):
├── Admin Templates
├── Customer Saved Designs
├── Active Order Designs [session_id]     ← recent
└── Recent Order Designs [session_id]     ← < X months

ARCHIVE S3 (MOVE TO COLD FOLDER):
├── Old Order Designs [session_id]        ← completed > X months
└── Order Backup files [order_id]_[session_id]




2. **# Storage Structure - Folder /nbdesigner/uploads/**

DELETE:
└── Files from failed/cancelled orders

KEEP ON SERVER:
└── Files from active/recent orders < X months

ARCHIVE S3:
└── Files from completed orders > X months



**3. # Storage Structure — Folder /temp**
(Ảnh upload trong quá trình design)

CONTAINS:
└── Images uploaded by customers during the design process (e.g. photos added to a card or invitation design)

PROBLEM:
└── Cannot determine which images are still actively used in templates or saved designs — deleting incorrectly could break existing designs

SOLUTION:
└── Using NBdesigner's built-in cleanup feature (already available in Admin Settings)
    → Keep recent files → Delete old files
    → Based on a configurable "keep last X days" rule
    → No custom development needed