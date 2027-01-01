Title: Requirements for EPMCDMETST-85624
Content:
### Changes made (based on your feedback)
- Confirmed the last open point using the suggested answer:  
  - **Default “Name” column** = **Employee Name** on Employee list; **Vendor Name/Company Name** (the column labeled “Name” in the UI) on Vendor list.

---

## Short summary of the requirements
Add **column sorting** to the **Employee listing** page and **Vendor listing** page. Users can click any **data column header** to toggle **ascending/descending** sorting (one column at a time). Default sorting is by the **Name** column (Employee Name / Vendor Name) ascending. Sorting is **server-side**, works with pagination, keeps the sort while paging, resets to default on refresh/navigation back, sorts nulls/blanks last, and uses correct sorting by data type (text/number/date).

### Detailed requirements (for delivery)
- Scope: Employee list + Vendor list pages only.
- Sorting:
  - Ascending/Descending on **all displayed data columns**.
  - **Not sortable:** Actions column, checkbox/select column, row-number/serial column.
  - **Interaction:** click column header to toggle Asc ↔ Desc; show indicator on active sorted column.
  - **Single-column sorting only**.
  - **Default on load:**  
    - Employee list: **Employee Name** ascending (A→Z)  
    - Vendor list: **Vendor Name/Company Name** (the UI “Name” column) ascending (A→Z)
- Data / behavior:
  - **Server-side sorting** (supports pagination).
  - Sorting persists when navigating between pages of results.
  - Sorting resets to default when page is refreshed or user navigates away and returns.
  - Null/blank values sort **last** in both ascending and descending.
  - Data type rules:
    - Text: case-insensitive alphabetical
    - Numbers: numeric
    - Dates: by underlying date/time value

### Acceptance criteria (testable)
1. Employee list loads sorted by **Employee Name A→Z**.
2. Vendor list loads sorted by **Vendor Name/Company Name A→Z**.
3. Clicking a sortable column header sorts ascending; clicking again sorts descending.
4. Only one column is sorted at a time; activating another column updates the indicator and sorting.
5. Actions/checkbox/row-number columns cannot be sorted and do not show sort UI.
6. After applying a sort, changing pagination pages keeps the same sort column + direction.
7. Refreshing the page or navigating away/returning resets to default Name ascending.
8. Null/blank values appear at the bottom for both ascending and descending sorts.
9. Dates, numbers, and text sort correctly per the defined rules.

### Out of scope
- Filtering/searching
- Multi-column sorting
- Saving sort preference across sessions/users

No open questions.
