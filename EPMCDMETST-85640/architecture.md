## Changes made (per your feedback)
- Replaced the previous app/backend/database-oriented design with a **standalone static demo page**.
- Set the deliverable to **one file only** at: `EPMCDMETST-85640/delete-demo.html`.
- Removed all backend/API/database/migration content and replaced it with **in-memory soft delete** logic.
- Added an explicit “in use” rule for one sample item to produce a **blocked delete error**.
- Replaced automated test strategy with **manual test steps only**.
- Updated implementation plan and acceptance-criteria mapping to match the single-file demo scope.

---

## 1) Confirmed Inputs

### Story
**EPMCDMETST-85640** — Add a confirmation step to the Delete button so users must confirm before a record is deleted (soft delete).

### Key description points (as understood)
- Delete exists on a **List** view and a **Details** view for a single item.
- Clicking Delete must show a **confirmation modal** before deleting.
- Modal message: **“Are you sure you want to delete this item?”** and include the **item name** when available.
- Modal has **Confirm** and **Cancel** (closing modal counts as Cancel).
- Confirm performs a **soft delete** (in this demo: mark deleted in memory).
- On success: hide the item from the list UI and show **“Deleted successfully.”**
- If deletion is blocked (item “in use”): show a **clear error message** and do not delete.

### Acceptance criteria
1. Clicking/tapping Delete opens a confirmation modal and does not delete immediately.
2. Modal shows the required message and includes item name when available.
3. Confirm performs a soft delete of the selected record.
4. Cancel/close results in no deletion and no change.
5. After successful delete, item is removed from the list UI and “Deleted successfully.” is shown.
6. If deletion is blocked (e.g., item in use), show an error and keep the item unchanged.

### Priority
High

---

## 2) Repository exploration (and how we’ll handle it)
You stated there is **no existing app/backend/database** to reuse. The solution is therefore a **standalone demo** with no dependency on repository frameworks or build tooling.

**Deliverable file path (required):**
- `EPMCDMETST-85640/delete-demo.html`

No other files will be added.

---

## 3) Overview

### Goal
Create a single, standalone HTML page that demonstrates Delete confirmation behavior for both:
- a list of items, and
- a simple details view,

including successful soft delete and blocked delete (item in use).

### Non-goals
- No backend/API integration.
- No database or persistence across refresh.
- No routing framework, bundler, or external libraries.
- No automated tests.

### Assumptions
- This is a demo page meant to show behavior and UX only.
- “Soft delete” in this demo means: set an in-memory flag `deleted = true` and hide the item from UI.
- One item is preconfigured as “in use” and cannot be deleted.

### Affected components (real file path)
- `EPMCDMETST-85640/delete-demo.html` (contains HTML + CSS + JavaScript in one file)

---

## 4) Detailed Design

### 4.1 Page layout and UI states
The page will be split into two main sections:

1. **List panel**
   - Shows a list of 3 sample items (excluding deleted ones).
   - Each row shows:
     - Item name
     - Optional badge “In use” for the blocked item
     - Buttons:
       - **View** (opens the item in the details panel)
       - **Delete** (opens confirmation modal)

2. **Details panel**
   - Shows selected item name and status (Active / In use / Deleted).
   - Contains a **Delete** button for the currently selected item (disabled or hidden if deleted, see below).
   - If the selected item becomes deleted, details panel should show “Deleted” state and guide the user to select another item.

3. **Global message area**
   - A lightweight message/toast area near the top of the page.
   - Used to show:
     - Success: “Deleted successfully.”
     - Error: “This item can’t be deleted because it is in use.”

4. **Modal dialog**
   - Hidden by default.
   - When opened it shows:
     - Message: “Are you sure you want to delete this item?”
     - Item name (always shown in this demo since all sample items have names)
     - Buttons: **Confirm**, **Cancel**
     - Close action: clicking outside modal or pressing Escape closes (counts as Cancel)

### 4.2 In-memory data model
In JavaScript, define an array of 3 items:

- Fields:
  - `id` (string or number)
  - `name` (string)
  - `inUse` (boolean)
  - `deleted` (boolean)

Initial sample data (example intent):
- Item A: normal
- Item B: **inUse = true** (blocked delete)
- Item C: normal

Soft delete behavior:
- On successful delete: set `deleted = true` (do not remove from array).
- UI list rendering filters out `deleted = true`.

### 4.3 Delete behavior (list and details)
Both list and details Delete buttons call the same delete flow with the targeted item:

**Delete click**
1. Store the target item id as `pendingDeleteId`.
2. Open modal.
3. Modal displays:
   - “Are you sure you want to delete this item?”
   - “Item: <name>”

**Cancel / close modal**
- Clear `pendingDeleteId`.
- Close modal.
- No state changes.

**Confirm**
1. Lookup item by `pendingDeleteId`.
2. If item is `inUse = true`:
   - Do not change item state.
   - Show error message: “This item can’t be deleted because it is in use.”
   - Close modal.
3. Else:
   - Set `deleted = true`.
   - If deleted item is currently selected in details, update details panel to show it is deleted (and optionally clear selection).
   - Re-render list (deleted item disappears).
   - Show success message: “Deleted successfully.”
   - Close modal.
4. Clear `pendingDeleteId`.

### 4.4 Rendering strategy (simple and predictable)
- Implement small render functions:
  - `renderList()`: builds the list from current items (filtering deleted).
  - `renderDetails()`: displays selected item state.
  - `showMessage(type, text)`: shows success/error message (and auto-hides after a few seconds).
  - `openModal(item)` / `closeModal()`: manage modal visibility and focus.

To keep it simple:
- Re-render list and details after any state change.
- Keep state variables:
  - `selectedItemId`
  - `pendingDeleteId`

### 4.5 Accessibility and usability considerations (still within “simple demo”)
- Modal uses `role="dialog"` and `aria-modal="true"`.
- Focus management:
  - When modal opens, focus the Confirm button.
  - When modal closes, return focus to the Delete button that opened it (store a reference).
- Escape key closes modal (Cancel behavior).
- Buttons have clear labels and a destructive style for Confirm.

---

## 5) Security
Since this is a standalone static demo with no backend:
- No authentication/authorization.
- No sensitive data.
- Input is not user-provided (only sample data), so input validation is minimal.
- The design avoids `innerHTML` with untrusted input; item names are inserted via `textContent` to prevent injection (good practice even for demos).

---

## 6) Failure Handling, Logging, Monitoring

### Expected failures in this demo
- Blocked delete when item is “in use”.
- No network or server failures (none exist).

### Failure handling behavior
- If item is in use:
  - Show a clear error message.
  - Do not mark deleted.
  - Item stays visible in list and details.

### Logging / monitoring
- None required for a single-file demo.
- Optional: `console.log` for debugging during development, but not required by the story.

---

## 7) Alternatives Considered

### Alternative A: Use `window.confirm()`
- Pros: very small and fast.
- Cons: not a modal we can style, does not show item name nicely, not consistent with typical UI expectations.
- Not chosen because the story explicitly requires a confirmation modal dialog.

### Alternative B: Two-step inline confirmation (click Delete twice)
- Pros: no modal implementation needed.
- Cons: unclear UX, easier to misclick, doesn’t meet the “modal” requirement.
- Not chosen.

---

## 8) Test Approach (manual only)

### Manual test steps
1. **Modal appears and no immediate delete (List)**
   - Load `EPMCDMETST-85640/delete-demo.html`.
   - In the list, click **Delete** for Item A.
   - Verify modal opens and Item A is still visible behind the modal.

2. **Modal content includes item name**
   - In the modal, verify the text “Are you sure you want to delete this item?”
   - Verify the item name (Item A) is shown.

3. **Cancel does nothing**
   - Click **Cancel** (or click outside modal / press Escape).
   - Verify modal closes.
   - Verify Item A still appears in the list.
   - Verify no success message shown.

4. **Confirm deletes (soft delete) and shows success**
   - Click **Delete** for Item A again.
   - Click **Confirm**.
   - Verify success message “Deleted successfully.”
   - Verify Item A no longer appears in the list (hidden).
   - If Item A was selected in details, verify details show it as deleted or selection is cleared (per implementation choice).

5. **Blocked delete for “in use” item**
   - Identify the item marked “In use” (Item B).
   - Click **Delete** for Item B and click **Confirm**.
   - Verify error message like “This item can’t be deleted because it is in use.”
   - Verify Item B remains visible in the list.
   - Verify Item B is not marked deleted in details.

6. **Details delete path**
   - Click **View** for Item C to open details.
   - Click **Delete** in details.
   - Confirm in modal.
   - Verify Item C is removed from list and “Deleted successfully.” shows.

---

## 9) Implementation Plan (ordered tasks)

1. **Create the demo file**
   - Add `EPMCDMETST-85640/delete-demo.html` with basic page structure (list panel, details panel, message area, modal).
   - Acceptance criteria: supports AC1, AC2 groundwork.

2. **Add in-memory items and rendering**
   - Implement items array (3 items; one is `inUse = true`).
   - Implement `renderList()` and `renderDetails()` with View/Delete buttons.
   - Acceptance criteria: supports AC5 and demo completeness.

3. **Implement modal open/close and wiring**
   - Open modal on Delete from list or details.
   - Populate modal with required message and item name.
   - Implement Cancel/close behavior (including Escape/outside click).
   - Acceptance criteria: AC1, AC2, AC4.

4. **Implement confirm delete logic**
   - On Confirm:
     - If `inUse`: show error, do not delete.
     - Else: set `deleted = true`, re-render, show success.
   - Acceptance criteria: AC3, AC5, AC6.

5. **Polish UI/UX**
   - Basic CSS for two-column layout, buttons, modal overlay, and message styling.
   - Optional focus management improvements for usability.
   - Acceptance criteria: improves clarity for all ACs but does not add new requirements.

---

## 10) Acceptance Criteria Coverage Map

1. **Delete opens confirmation modal; no immediate delete**
   - Design elements: modal open before state change (section 4.3)
   - Implementation tasks: tasks 3

2. **Modal shows required message and item name**
   - Design elements: modal content (sections 4.1, 4.3)
   - Implementation tasks: tasks 3

3. **Confirm performs soft delete**
   - Design elements: set `deleted = true` in memory (section 4.2, 4.3)
   - Implementation tasks: tasks 4

4. **Cancel/close does nothing**
   - Design elements: cancel path clears pending id and closes (section 4.3)
   - Implementation tasks: tasks 3

5. **After successful delete: removed from list + “Deleted successfully.”**
   - Design elements: list filters deleted + success message (sections 4.2–4.4)
   - Implementation tasks: tasks 4

6. **If blocked (in use): show error and keep item**
   - Design elements: `inUse` check and error message (section 4.3)
   - Implementation tasks: tasks 4

All acceptance criteria are covered.

---

## Open Questions / Risks

### Open questions
- None for this demo scope (requirements are explicit).

### Risks
- Because this is in-memory only, refreshing the page will reset deletions. This is expected for a standalone demo.
- If focus management is skipped, accessibility may be reduced; however the core story requirements still work.
