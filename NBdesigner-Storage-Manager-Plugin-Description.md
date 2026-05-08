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

## `/designs` Folder

| Action | Folder Type |
|---|---|
| 🗑️ Delete | Temporary backup files (`_old`) |
| 🗑️ Delete | Abandoned designs older than 7 days |
| 🗑️ Delete | Designs from failed/cancelled orders |
| ✅ Keep on server | Admin Templates |
| ✅ Keep on server | Customer Saved Designs |
| ✅ Keep on server | Active & recent order designs |
| 📦 Move to cold folder | Old order designs (completed > X months) |
| 📦 Move to cold folder | Order backup files (retrievable anytime) |