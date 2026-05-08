# NBdesigner Storage Manager

A standalone WordPress plugin for managing NBdesigner storage automatically.

The plugin helps:
- Reduce server storage usage
- Clean unused design files
- Archive old orders to S3
- Keep active orders on fast-access storage
- Restore archived files anytime when needed

All features are managed from a single dashboard inside WP Admin.

---

# Dashboard Modules

| Module | Purpose |
|---|---|
| **Overview** | Monitor server storage, archived files, and cleanup opportunities |
| **Cleanup** | Remove temp files, abandoned designs, and failed/cancelled order files |
| **Archive** | Move old completed orders and uploads to S3 cold storage |
| **Retrieve** | Restore archived orders back from S3 when needed |
| **Settings** | Configure retention rules, automation schedules, and S3 connection |
| **Logs** | Track cleanup, archive, retrieve, and automation activities |

---

# Storage Lifecycle

```text
ACTIVE FILES
     ↓
RECENT FILES
     ↓
ARCHIVE TO S3
     ↓
RETRIEVE WHEN NEEDED
     ↓
AUTO RE-ARCHIVE
```

---

# Storage Structure

## `/nbdesigner/designs/`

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

## `/nbdesigner/uploads/`

| Action | Folder Type | Description |
|---|---|---|
| 🗑️ Delete | Files from failed/cancelled orders | Upload files no longer needed |
| ✅ Keep on server | Files from active/recent orders | Frequently accessed files (< X months) |
| 📦 Move to cold folder (S3) | Files from completed orders | Orders older than X months |

---

## `/temp`

Temporary uploaded images used during the design process.

### Contains

- Images uploaded by customers while designing
- Example:
  - Photos added to invitation designs
  - Card images
  - Custom uploaded assets

### Problem

It is difficult to determine whether an uploaded image is still being used in:
- Existing templates
- Saved customer designs
- Active order designs

Deleting the wrong file could break existing designs.

### Solution

Use NBdesigner's built-in cleanup feature (already available in Admin Settings).

```text
Keep recent files
        ↓
Delete old temp files
        ↓
Based on configurable "keep last X days" rule
```

### Notes

- No custom development required
- Uses existing NBdesigner cleanup functionality
- Safer than direct file detection/removal

---

# Cleanup Features

## Automatic Cleanup Tasks

- Remove temporary backup folders (`_old`)
- Delete abandoned designs
- Delete failed/cancelled order files
- Clean old temp upload files

## Safety Features

- Preview before delete
- Cleanup logs
- Scan before cleanup
- Keep backup if original file does not exist

---

# Archive Features

## Archive Rules

- Archive completed orders older than X months
- Archive upload files from old orders
- Archive backup folders for long-term storage

## S3 Archive Features

- S3 connection validation
- Archive preview
- Estimated storage cost
- Archived files browser
- Search archived orders

---

# Retrieve from S3

Archived orders can be restored anytime.

## Retrieve Flow

```text
Archive Tab
    ↓
Search Archived Order
    ↓
Click [Retrieve]
    ↓
Download from S3
    ↓
Files available on server instantly
    ↓
Auto archive again after X inactive days
```

---

# Automation

| Task | Schedule |
|---|---|
| Auto Cleanup | Daily |
| Auto Archive | Weekly |
| Email Reports | Optional |
| Storage Alerts | Configurable |

## Auto Cleanup

Runs automatically to:
- Remove temp files
- Delete abandoned designs
- Clean failed/cancelled order files

## Auto Archive

Runs automatically to:
- Move old orders to S3
- Archive uploads and backup files
- Reduce server storage usage

---

# Settings

| Section | Configuration |
|---|---|
| **Archive Rules** | Archive completed orders after configurable retention period |
| **Cleanup Rules** | Define cleanup periods for abandoned/temp files |
| **Automation** | Schedule automatic cleanup and archive tasks |
| **S3 Storage** | Configure bucket, region, and storage class |
| **Alerts & Reports** | Storage alerts and email notifications |
| **Logs & Monitoring** | Activity tracking and exportable logs |

---

# Logs & Monitoring

Track:
- Cleanup history
- Archive actions
- Retrieve actions
- Automation status
- Storage savings

Export logs to CSV when needed.

---

# Main Benefits

- Lower hosting costs
- Reduce server storage usage
- Keep recent orders fast-accessible
- Preserve old orders safely on S3
- Fully automated storage lifecycle management
- Easy restore for archived orders