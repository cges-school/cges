CGES Quick Receipt Delete + Click Fix (based on Notes 22 build)

Upload/replace these files in the CGES GitHub repository:
- app.js
- online.js

The Quick Receipt Register and Quick Receipt page now bind View/Edit/Delete using explicit click listeners instead of inline onclick attributes.
Delete removes the receipt from active lists and reports by using the existing accountant-authorized cges_cancel_quick_receipt RPC. It intentionally retains the database row and audit history for accounting safety; this is a reversible/accounting-safe soft delete, not a permanent SQL DELETE.

No new SQL is required. The existing RPC cges_cancel_quick_receipt(TEXT,TEXT) must already be installed and executable by authenticated users.
After deployment, hard refresh (Ctrl+F5), open Quick Receipt Register, and test Edit and Delete on a test receipt.
