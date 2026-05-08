# OVERVIEW
A standalone WordPress plugin that automatically manages NBdesigner storage.

Main goals:
- Reduce server storage usage
- Automatically clean unused files
- Archive old orders to S3 cold storage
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