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

## HOT STORAGE (Server)
Used for active and frequently accessed files.

- Admin Templates
- Customer Saved Designs
- Active Order Designs
- Recent Order Designs (< X months)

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

Manage:
- Archive rules
- Cleanup retention periods
- Automation schedules
- Email reports
- S3 connection
- Storage alerts
┌─────────────────────────────────────────────────────┐
│  SETTINGS                                            │
├─────────────────────────────────────────────────────┤
│                                                      │
│  ARCHIVE SETTINGS                                    │
│  ┌──────────────────────────────────────────────┐   │
│  │ Archive orders older than: [6] months        │   │
│  │ Archive order status:                        │   │
│  │   ✅ Completed                               │   │
│  │   ☐  Processing                             │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  CLEANUP SETTINGS                                    │
│  ┌──────────────────────────────────────────────┐   │
│  │ Delete abandoned designs older than: [7] days│   │
│  │ Keep temp files from last: [30] days         │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  AUTOMATION                                          │
│  ┌──────────────────────────────────────────────┐   │
│  │ Auto cleanup: ✅ Daily at [03:00 AM]         │   │
│  │ Auto archive: ✅ Weekly on [Sunday]          │   │
│  │ Email report: ✅ Send to [admin@email.com]   │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  S3 CONNECTION                                       │
│  ┌──────────────────────────────────────────────┐   │
│  │ Access Key:    [****************]            │   │
│  │ Secret Key:    [****************]            │   │
│  │ Bucket Name:   [your-bucket-name]            │   │
│  │ Region:        [ap-northeast-1 ▼]            │   │
│  │ Storage Class: [Standard-IA ▼]               │   │
│  │                                              │   │
│  │ [Test Connection]  Status: ✅ Connected      │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  ALERTS                                              │
│  ┌──────────────────────────────────────────────┐   │
│  │ Alert when server storage exceeds: [80%]     │   │
│  │ Alert email: [admin@email.com]               │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  [💾 Save Settings]                                  │
└─────────────────────────────────────────────────────┘
### Automation

#### Auto Cleanup
Runs daily:
- Remove temp files
- Delete abandoned designs
- Clear failed/cancelled orders

#### Auto Archive
Runs weekly:
- Move old completed orders to S3
- Archive upload files
- Archive backup folders

---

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