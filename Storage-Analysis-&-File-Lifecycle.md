# Storage Analysis & File Lifecycle

## 1. Overview

This document explains the current NBdesigner storage structure and the proposed cleanup/archive workflow.

The objective is to safely reduce server storage usage while keeping important design files accessible and recoverable when needed.

---

# 2. Technical Notes

NBdesigner storage is significantly more complex than a normal media cleanup system because files may still be connected to:

- Customer saved designs
- Active/completed orders
- Reorder workflows
- Uploaded assets
- Templates
- Temporary editing backups

Some files may still be referenced by older designs or templates.

Because of this, cleanup and archive logic must be implemented carefully to avoid:

- Broken designs
- Missing assets
- Failed reorder workflows
- Lost customer data

The proposed solution focuses on:

- Safe cleanup rules
- Configurable retention periods
- Reliable archive/retrieve workflows

---

# 3. Storage Lifecycle

```text
ACTIVE FILES
    ↓
RECENT FILES
    ↓
ARCHIVE TO S3
    ↓
RETRIEVE WHEN NEEDED
```

| Stage | Purpose |
|---|---|
| Active Files | Files currently used by customers and active orders |
| Recent Files | Recently completed orders kept for fast access |
| Archive to S3 | Older completed orders moved to low-cost storage |
| Retrieve When Needed | Archived orders can be restored anytime |

---

# 4. Design Storage Structure

## Folder

```text
/nbdesigner/designs/
```

This is the primary folder consuming server storage.

---

## DELETE

```text
DELETE
├── Temporary backup files [_old]
│   └── Auto-generated while editing designs
│
├── Abandoned designs
│   └── Customer started designing
│       but never completed checkout
│
├── Failed/Cancelled Order Designs [session_id]
└── Failed/Cancelled [order_id]_[session_id]
```

### Notes

| Type | Description |
|---|---|
| `_old` folders | Backup files automatically created during editing |
| Abandoned designs | Unfinished customer designs |
| Failed/Cancelled orders | Designs linked to unsuccessful orders |

---

## KEEP ON SERVER (HOT FOLDER)

```text
KEEP ON SERVER (HOT FOLDER)
├── Admin Templates
├── Customer Saved Designs
├── Active Order Designs [session_id]
└── Recent Order Designs [session_id]
```

### Purpose

- Fast access for active orders
- Faster reorder workflow
- Better customer experience
- Immediate template access

---

## ARCHIVE TO S3 (COLD FOLDER)

```text
ARCHIVE TO S3 (COLD FOLDER)
├── Old Order Designs [session_id]
│   └── Completed orders older than X months
│
└── Order Backup Files [order_id]_[session_id]
```

### Purpose

- Reduce server storage usage
- Lower hosting costs
- Keep old orders recoverable
- Support long-term storage scalability

---

# 5. Upload Storage Structure

## Folder

```text
/nbdesigner/uploads/
```

---

## Rules

```text
DELETE
└── Files from failed/cancelled orders

KEEP ON SERVER
└── Files from active/recent orders (< X months)

ARCHIVE TO S3
└── Files from completed orders (> X months)
```

---

# 6. Temp Upload Folder

## Folder

```text
/temp
```

This folder stores temporary images uploaded during the design process.

### Examples

- Customer photos
- Invitation images
- Uploaded graphics
- Temporary design assets

---

## Important Limitation

Some uploaded images may still be connected to:

- Templates
- Saved customer designs
- Unfinished projects
- Reorder workflows

Because of this, deleting temp files incorrectly could break existing designs.

---

## Proposed Solution

Use NBdesigner’s existing built-in cleanup behavior.

```text
Keep recent files
    ↓
Delete older temp files automatically
    ↓
Based on configurable retention period
```

### Benefits

- Safer cleanup process
- Lower implementation risk
- Uses existing NBdesigner behavior
- No additional custom logic required

---

# 7. Archive & Retrieve Logic

## HOT Storage

Used for:

- Active orders
- Recent completed orders
- Frequently accessed files

### Benefits

- Faster access
- Faster reorder/edit workflow
- Better server performance

---

## COLD Storage (S3 Archive)

Used for:

- Old completed orders
- Old uploads
- Backup order folders

Archived files remain retrievable anytime.

---

## Retrieve Workflow

```text
Archive Tab
    ↓
Search archived order
    ↓
Click "Retrieve"
    ↓
System downloads files from S3
    ↓
Files become available on server again
```

Optional behavior:

```text
After X inactive days
    ↓
Automatically archive again
```

---

# 8. Questions / Clarifications

## Retention Period

How long should completed order files remain on the server before being archived to S3?

### Examples

- 1 month
- 3 months
- 6 months
- 12 months

---

## Old Order Usage

Do you ever need to:

- Edit old completed designs?
- Allow customers to reorder using old designs?

---

## Customer Saved Designs

Should inactive customer "My Designs" be cleaned up?

### Example

```text
Customer inactive for 1–3 years
    ↓
Automatically remove saved designs
```