Title: User story EPMCDMETST-85624
Jira link: https://jiraeu.epam.com/browse/EPMCDMETST-85624
Content:
### Summary
Enable column sorting on Employee and Vendor listing pages

### Description
As a user, I want to sort the Employee listing and Vendor listing by clicking any data column header so that I can view records in ascending or descending order.

Sorting must:
- Be available on both **Employee list** and **Vendor list** pages.
- Work for **all displayed data columns**.
- Exclude **non-data columns** (Actions, checkbox/select, row-number/serial) from sorting.
- Use **single-column sorting** only.
- Toggle **Ascending ↔ Descending** when the user clicks the column header, and show a sort indicator on the active column.
- Default on initial load:
  - Employee list: **Employee Name** ascending (A→Z)
  - Vendor list: **Vendor Name/Company Name** (the UI “Name” column) ascending (A→Z)
- Be **server-side** and compatible with pagination.
- Persist the chosen sort (column + direction) while paging, but **reset to default** on page refresh or when navigating away and returning.
- Handle values and data types correctly:
  - **Null/blank values** appear **last** in both ascending and descending sorts.
  - **Text** sorting is case-insensitive alphabetical.
  - **Numbers** sort numerically.
  - **Dates** sort by underlying date/time value (not formatted string).

### Acceptance criteria
1. Employee list loads by default sorted by **Employee Name** in **ascending** order (A→Z).
2. Vendor list loads by default sorted by **Vendor Name/Company Name** (the UI “Name” column) in **ascending** order (A→Z).
3. Clicking any **sortable data column** header sorts the list by that column in **ascending** order; clicking the same header again toggles to **descending** order.
4. Only **one** column can be actively sorted at a time; sorting a new column replaces the previous sort and updates the sort indicator accordingly.
5. **Actions**, **checkbox/select**, and **row-number/serial** columns are **not sortable** (no sorting action and no sort indicator).
6. Sorting is performed **server-side** and works correctly with pagination.
7. After applying a sort, moving between pagination pages retains the same **sort column and direction**.
8. Refreshing the page or navigating away and returning resets sorting to the default (**Name ascending**).
9. For any sorted column, **null/blank values** appear **at the end** of the list for both ascending and descending sorting.
10. Sorting respects data types: **text** (case-insensitive), **numbers** (numeric), **dates** (by actual date/time value).

### Priority
Medium
