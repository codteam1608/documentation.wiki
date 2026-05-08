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


<html>
<body>
<!--StartFragment--><html><head></head><body>
Action | File Type
-- | --
🗑️ Delete | Temporary backup files (_old)
🗑️ Delete | Abandoned designs
🗑️ Delete | Failed/cancelled order designs
✅ Keep on server | Admin templates
✅ Keep on server | Customer saved designs
✅ Keep on server | Active & recent order designs
📦 Archive to S3 | Old completed order designs
📦 Archive to S3 | Backup order folders

</body></html><!--EndFragment-->
</body>
</html>