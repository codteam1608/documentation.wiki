# NBdesigner Storage Manager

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

# Main Features

## Cleanup
- Remove unused backup files
- Delete abandoned designs
- Clean failed/cancelled orders

## Archive
- Move old orders to S3
- Reduce server storage usage
- Keep orders retrievable anytime

## Retrieve
Restore archived orders from S3 with one click.

## Automation
- Auto cleanup
- Auto archive
- Email reports
- Storage alerts

---

# Safety Features

- Preview before delete
- Activity logs
- Configurable retention rules
- Archived files can be restored anytime

---

# Main Benefits

- Lower hosting costs
- Reduce server storage usage
- Fully automated storage management
- Easy restore for archived orders