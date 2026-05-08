# Overview

A standalone WordPress plugin that automatically manages NBdesigner storage.

## Main Goals

- Reduce server storage usage
- Clean unused design files
- Archive old orders to S3
- Keep active orders on fast-access storage
- Restore archived files anytime when needed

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
```

---

# Storage Rules

## `/nbdesigner/designs/`

| Action | File Type |
|---|---|
| 🗑️ Delete | Temp backup files (`_old`) |
| 🗑️ Delete | Abandoned designs |
| 🗑️ Delete | Failed/cancelled order files |
| ✅ Keep | Templates & saved designs |
| ✅ Keep | Active/recent orders |
| 📦 Archive to S3 | Old completed orders |
| 📦 Archive to S3 | Backup order folders |

---

## `/nbdesigner/uploads/`

| Action | File Type |
|---|---|
| 🗑️ Delete | Failed/cancelled uploads |
| ✅ Keep | Active/recent uploads |
| 📦 Archive to S3 | Old completed uploads |

---

## `/temp`

Uses existing NBdesigner cleanup rules:
- Keep recent temp files
- Delete old temp files automatically
- Configurable retention period

---

# Dashboard & Management

All features are managed from a single dashboard inside WP Admin.

## Dashboard Modules

| Module | Purpose |
|---|---|
| Overview | Monitor storage usage and savings |
| Cleanup | Remove unused and temporary files |
| Archive | Move old orders/files to S3 |
| Retrieve | Restore archived orders from S3 |
| Settings | Configure retention and automation rules |
| Logs | Track cleanup/archive activities |

---

## Monitoring Features

- Storage usage overview
- Estimated storage savings
- Preview before delete/archive
- Activity logs
- Automation status
- Archived files browser
- Search & retrieve archived orders
- Email reports and alerts