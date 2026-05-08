# Storage Analysis & File Lifecycle

## Overview

This document explains the current NBdesigner storage structure and the proposed cleanup/archive strategy.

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

# 1. Design Storage Structure

Folder:

```text
/nbdesigner/designs/
```

## Delete

These files are considered safe to remove.

```text
DELETE
├── Temporary backup files [_old]
│   └── Auto-generated while editing designs
│       No longer needed after editing
│
├── Abandoned designs
│   └── Customer started designing
│       but never placed an order
│       (e.g. older than 7 days)
│
├── Failed/Cancelled Order Designs [session_id]
└── Failed/Cancelled [order_id]_[session_id]
```

---

## Keep on Server (HOT Folder)

These files should remain on the main server for fast access.

```text
KEEP ON SERVER (HOT FOLDER)
├── Admin Templates
├── Customer Saved Designs
├── Active Order Designs [session_id]
└── Recent Order Designs [session_id]
    └── Completed orders within retention period
```

---

## Archive to S3 (COLD Folder)

Older completed orders can be moved to S3 storage.

```text
ARCHIVE TO S3 (COLD FOLDER)
├── Old Order Designs [session_id]
│   └── Completed orders older than X months
│
└── Order Backup Files [order_id]_[session_id]
```

---

# 2. Upload Storage Structure

Folder:

```text
/nbdesigner/uploads/
```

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

# 3. Temp Upload Folder

Folder:

```text
/temp
```

This folder contains images uploaded during the design process.

Examples:
- customer photos
- invitation images
- temporary design assets

---

## Important Limitation

Some uploaded images may still be used by:
- templates
- saved customer designs
- unfinished projects

Because of this, deleting temp files incorrectly could break existing designs.

---

## Proposed Solution

Use NBdesigner's existing built-in cleanup system.

```text
Keep recent files
Delete old files automatically
Based on configurable "keep last X days" rule
```

### Benefits

- safer cleanup process
- no custom development required
- lower implementation risk
- uses existing NBdesigner behavior

---

# 4. Archive & Retention Logic

## HOT Storage

Used for:
- active orders
- recent completed orders
- frequently accessed files

Provides:
- fast access
- faster reorder/edit workflow

---

## COLD Storage (S3 Archive)

Used for:
- old completed orders
- old uploads
- backup order folders

Benefits:
- reduce server storage usage
- lower hosting costs
- long-term scalable storage

Archived files remain retrievable anytime.

---

# 5. Retrieve from S3

Archived orders can be restored when needed.

## Workflow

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

Optionally:
- auto archive again after X inactive days

---

# 6. Questions / Clarifications

## Retention Period

How long should completed order files remain on the server before being archived to S3?

Examples:
- 1 month
- 3 months
- 6 months
- 12 months

---

## Old Order Usage

Do you ever need to:
- edit old completed designs?
- allow customers to reorder using old designs?

---

## Customer Saved Designs

Should inactive customer "My Designs" be cleaned up?

Example:
- customer inactive for 1–3 years
- automatically remove saved designs

---

# Technical Notes

NBdesigner storage is more complex than a normal media cleanup system because files may still be connected to:

- customer saved designs
- active/completed orders
- reorder workflows
- uploaded assets
- temporary editing backups

Some files may still be referenced by templates or old designs.

Because of this, cleanup and archive logic must be implemented carefully to avoid:
- broken designs
- missing assets
- failed reorder workflows

The proposed solution focuses on safe cleanup rules, configurable retention periods, and reliable archive/retrieve workflows.