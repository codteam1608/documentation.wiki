# NBdesigner Storage Manager Plugin

A standalone WordPress plugin installed via WP Admin, fully independent from NBdesigner core.

Provides a centralized dashboard to manage:
- Storage overview
- Cleanup tasks
- S3 archive management
- Automation schedules
- Activity logs

---

# Storage Structure

---

# `/nbdesigner/designs/`

## Storage Lifecycle

| Action | Folder Type | Description |
|---|---|---|
| 🗑️ Delete | Temporary backup files (`_old`) | Auto-generated during editing and no longer needed |
| 🗑️ Delete | Abandoned designs | Customer started designing but never placed an order (> 7 days) |
| 🗑️ Delete | Failed/Cancelled Order Designs `[session_id]` | Files related to failed or cancelled orders |
| 🗑️ Delete | Failed/Cancelled `[order_id]_[session_id]` | Backup folders from failed/cancelled orders |
| ✅ Keep on server | Admin Templates | Templates created and managed by admin |
| ✅ Keep on server | Customer Saved Designs | Customer personal saved designs |
| ✅ Keep on server | Active Order Designs `[session_id]` | Recently active order sessions |
| ✅ Keep on server | Recent Order Designs `[session_id]` | Orders newer than X months |
| 📦 Move to cold folder (S3) | Old Order Designs `[session_id]` | Completed orders older than X months |
| 📦 Move to cold folder (S3) | Order Backup Files `[order_id]_[session_id]` | Long-term backup files retrievable anytime |

---

# `/nbdesigner/uploads/`

## Storage Lifecycle

| Action | Folder Type | Description |
|---|---|---|
| 🗑️ Delete | Files from failed/cancelled orders | Upload files no longer needed |
| ✅ Keep on server | Files from active/recent orders | Frequently accessed files (< X months) |
| 📦 Move to cold folder (S3) | Files from completed orders | Orders older than X months |

---

# `/temp`

Temporary uploaded images used during the design process.

## Contains

- Images uploaded by customers while designing
- Example:
  - Photos added to invitation designs
  - Card images
  - Custom uploaded assets

---

## Problem

It is difficult to determine whether an uploaded image is still being used in:
- Existing templates
- Saved customer designs
- Active order designs

Deleting the wrong file could break existing designs.

---

## Solution

Use NBdesigner's built-in cleanup feature (already available in Admin Settings).

### Cleanup Logic

```text id="w1kzq7"
Keep recent files
        ↓
Delete old temp files
        ↓
Based on configurable "keep last X days" rule