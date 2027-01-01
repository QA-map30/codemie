Title: User story EPMCDMETST-85640
Jira link: https://jiraeu.epam.com/browse/EPMCDMETST-85640
Content:
## Summary
Add a confirmation step to the Delete button so users must confirm before a record is deleted (soft delete).

## Description
As a user, when I click/tap **Delete** for a single record on the **Item List** or **Item Details** screen, I want to see a **confirmation modal dialog** so that I don’t accidentally delete something.

The confirmation modal will display: **“Are you sure you want to delete this item?”** and, when available, include the item name. The modal will have **Confirm** and **Cancel** actions (closing the modal acts as Cancel). If the user confirms, the system performs a **soft delete** (marks the record as deleted). If the delete succeeds, the item is removed from the list UI and a **“Deleted successfully.”** message is shown. If deletion is not allowed (e.g., permission issue or record is in use), the system shows a clear error message and does not delete the record.

## Acceptance criteria
1. Clicking/tapping **Delete** on a single record opens a **confirmation modal** and does not delete the record immediately.
2. The confirmation modal displays the message **“Are you sure you want to delete this item?”** and includes the item name when available.
3. Selecting **Confirm** performs a **soft delete** of the selected record.
4. Selecting **Cancel** (or closing the modal) results in **no deletion** and no change to the record.
5. After a successful delete, the deleted record is **removed from the list UI** (where applicable) and the user sees **“Deleted successfully.”**
6. If deletion is blocked (e.g., insufficient permissions or record in use), the system shows a **clear error message** and the record remains unchanged.

## Priority
High

Question: Do you approve this story?
Type Yes to continue, or write what to change, or type stop.
Your answer:
