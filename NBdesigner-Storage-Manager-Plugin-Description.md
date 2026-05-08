# NBdesigner Storage Manager Plugin

A standalone WordPress plugin installed via WP Admin, fully independent from NBdesigner core.

Provides a centralized dashboard to manage:
- Storage overview
- Cleanup tasks
- S3 archive management
- Automation schedules
- Activity logs

---


# Storage Structure — `/nbdesigner/designs/`

## DELETE

Files that are no longer needed and can be safely removed.

```text
/nbdesigner/designs/
├── Temporary backup files [_old]
│   └── Auto-generated during editing, no longer used
│
├── Abandoned designs
│   └── Customer started designing but never placed an order (> 7 days)
│
└── Failed/Cancelled Order Designs
    ├── [session_id]
    └── Failed/Cancelled [order_id]_[session_id]

## COLD STORAGE (S3 Archive)
Used for long-term storage.

- Old Order Designs (> X months)
- Order Backup Files
- Archived Upload Files

## AUTO CLEANUP
Unused files that can be safely deleted.

- Temporary backup folders (`_old`)
- Abandoned designs
- Failed / cancelled order files
- Temp upload files

---

# Dashboard Modules

## 1. Overview

Displays:
- Total storage usage
- HOT vs COLD storage
- Cleanable files
- Estimated savings
- Latest scan status

---

## 2. Cleanup

Tools to:
- Scan unused files
- Preview deletable items
- Remove abandoned/temp files
- Delete failed/cancelled order files

### Cleanup Tasks

#### Temporary Backup Files (`_old`)
- Detect safe-to-delete backup folders
- Keep folders if original files do not exist

#### Abandoned Designs
- Remove designs older than X days

#### Failed / Cancelled Orders
- Delete files from failed or cancelled orders

#### Temp Upload Files
- Clean `/temp` folder files older than X days

> All cleanup actions are logged and irreversible.

---

## 3. Archive

Archive old files to S3:
- Order designs
- Upload files
- Backup folders

### Features
- Archive preview
- Estimated S3 storage cost
- Search archived orders
- Retrieve archived files back to server

### Archive Rules

#### Old Order Designs
- Archive completed orders older than X months

#### Order Backup Files
- Archive all `[order_id]_[session_id]` backup folders

#### Upload Files
- Archive upload files from old orders

---

## 4. Settings

The plugin provides flexible configuration for:

| Module | Features |
|---|---|
| **Archive Rules** | Automatically move old completed orders to S3 storage after a configurable retention period |
| **Cleanup Rules** | Automatically remove abandoned designs, temp files, and failed/cancelled order files |
| **Automation** | Schedule automatic cleanup and archive tasks (daily / weekly) |
| **S3 Storage** | Configure S3 bucket, region, storage class, and connection settings |
| **Alerts & Reports** | Receive email notifications and storage usage alerts |
| **Logs & Monitoring** | Track cleanup, archive, retrieve, and automation activities |

### Automation Examples

#### Auto Cleanup
- Remove temp files
- Delete abandoned designs
- Clear failed/cancelled orders

#### Auto Archive
- Move old completed orders to S3
- Archive upload files
- Archive backup folders

## 5. Logs

Track:
- Cleanup history
- Archive/retrieve actions
- Automation status
- Exportable CSV reports

---

# Special Feature — Retrieve from S3

Admins can restore archived orders anytime:

1. Search archived order
2. Click `Retrieve`
3. System downloads files from S3 back to server
4. Files become instantly available
5. Auto-archive again after X inactive days

---

# Main Benefits

- Reduce server storage usage
- Lower hosting cost
- Keep recent orders fast-accessible
- Preserve old orders safely on S3
- Fully automated storage lifecycle management