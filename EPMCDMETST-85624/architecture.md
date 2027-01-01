## 1) Confirmed inputs

### Jira Story
- **Key:** EPMCDMETST-85624  
- **Summary:** Enable column sorting on Employee and Vendor listing pages  
- **Priority:** Medium  
- **Description (key points):**
  - Add column sorting on **Employee** and **Vendor** listing pages.
  - Sort applies to **all displayed data columns**, excluding **Actions / checkbox / row-number**.
  - **Single-column** sort only.
  - Click column header toggles **Ascending ↔ Descending** and shows a sort indicator.
  - **Default sort:** Name ascending (Employee Name / Vendor Name).
  - Sorting is **server-side**, works with **pagination**, and sort persists while paging.
  - Sort **resets to default** on refresh or navigating away/returning.
  - **Null/blank last** in both asc/desc.
  - Type-aware sorting: text (case-insensitive), numbers numeric, dates by actual date.

### Acceptance Criteria (as received)
1–10 exactly as in the story description (captured below in the mapping section).

---

## 2) Repository exploration (blocked)

I cannot inspect the repository file tree or search code in this chat because no repository tools or repo content were provided. That means I **cannot**:
- Cite real file paths for Employee/Vendor list pages, API controllers, services, repositories, or existing table/grid components.
- Verify the current API shape (query params, pagination format) or DB/ORM conventions.

**Assumption (to proceed with design):** There is an existing server-side listing API for employees and vendors that already supports pagination and returns a list of rows; we will extend it to accept sort parameters using the project’s existing controller/service/repository pattern.

If you share repo access/tools (or paste key files/paths), I will revise this document to reference **real file paths** and reuse exact existing patterns.

---

# Architecture / Solution Design (review-ready)

## 1. Overview

### Goal
Add **server-side single-column sorting** to the **Employee** and **Vendor** listing pages for all data columns (excluding Actions/checkbox/row-number), with correct toggling (asc/desc), default sort by Name ascending, and consistent behavior with pagination.

### Non-goals
- No filtering/search feature (only sorting).
- No multi-column sorting.
- No persistence of sort across refresh/navigation (must reset to default).
- No schema/DB structure changes unless required for performance (not expected).

### Assumptions
- Employee and Vendor lists are powered by server APIs (not purely client-side arrays).
- Pagination already exists (page/size or offset/limit).
- We can safely add optional query parameters for sorting without breaking existing consumers.
- The “Name” column exists for both entities (Employee Name, Vendor Name / Company Name).

### Affected components (paths not verified)
Because repository inspection is unavailable, the following are **logical components** that will be affected:
- UI listing pages for Employee and Vendor (table headers + sort indicator + request building).
- API endpoints for listing employees/vendors (add sort query params parsing/validation).
- Service/repository/data-access layer (translate sort request into DB `ORDER BY`).
- Possibly shared table component if both pages reuse a common grid.

---

## 2. Detailed Design

### 2.1 User interaction / sequence

#### Default load
1. User opens Employee list page.
2. UI sends list request with pagination and default sort:
   - `sortBy = name`
   - `sortDir = asc`
3. Server returns paginated results ordered by name ascending.

Same for Vendor list page.

#### User sorts a column
1. User clicks a sortable column header.
2. UI determines:
   - If this column is not currently active: set `sortBy = clickedColumn`, `sortDir = asc`
   - If this column is already active: toggle `sortDir` between `asc` and `desc`
3. UI requests the server with the new `sortBy/sortDir` while keeping current pagination (or resets page to 1; see note below).
4. Server validates sort request and returns ordered results.

**Pagination behavior:** The story requires “persist while paging”, but does not say whether sorting resets to page 1.  
Simplest predictable behavior: **when the sort column changes, reset to page 1**; when only direction toggles, also reset to page 1. This avoids empty pages and confusing jumps. (If you require “stay on same page index”, we can do that, but page 1 reset is typical.)

#### Reset behavior
- Since the story says sorting resets on refresh/navigation away+return:
  - Do **not** store sort state in localStorage.
  - Do **not** encode sort state into URL query params (because that would persist across refresh).
  - Keep sort state only in in-memory page state.

### 2.2 API changes

#### Proposed query parameters (backward compatible)
For both endpoints:
- `sortBy`: string (optional)
- `sortDir`: string enum: `asc | desc` (optional)

If omitted:
- Use defaults:
  - Employee: `sortBy=name`, `sortDir=asc`
  - Vendor: `sortBy=name`, `sortDir=asc`

#### Validation rules
- Allow sorting only on an **allowlist** of sortable columns per entity.
  - Exclude Actions/checkbox/row-number by simply not including those in the allowlist.
- If `sortBy` not in allowlist:
  - Return HTTP **400 Bad Request** with a clear message (preferred for correctness), or
  - Fallback silently to default (preferred for resilience).
  
Given this is UI-driven and we want predictable behavior, I recommend:
- **400** for invalid sort values (helps catch bugs / misuse),
- but can be switched to “fallback to default” if existing API standards prefer leniency.

#### Data type sorting
The DB layer should sort by the underlying typed column:
- Text: case-insensitive ordering
- Numbers: numeric
- Dates: datetime ordering
- Null/blank last for both asc/desc

Implementation details depend on DB:
- Postgres: use `ORDER BY (col IS NULL), lower(col) ASC` etc.
- SQL Server: use `ORDER BY CASE WHEN col IS NULL THEN 1 ELSE 0 END, col ASC` (and appropriate LOWER for text).
- MySQL: `ORDER BY col IS NULL, LOWER(col)`.

**Key point:** do not sort formatted strings (e.g., UI date strings). Sort on actual DB columns.

### 2.3 Server-side sorting design (service/repository)

#### Sort mapping
Define an internal mapping from `sortBy` request values to actual DB columns/expressions.

Example (logical, not code):
- Employees sortable fields:
  - `name` -> `employees.name`
  - `employeeId` -> `employees.employee_id`
  - `department` -> `departments.name` (if joined)
  - `createdAt` -> `employees.created_at`
- Vendors sortable fields:
  - `name` -> `vendors.name`
  - `vendorCode` -> `vendors.vendor_code`
  - `createdAt` -> `vendors.created_at`

This prevents SQL injection and ensures only supported sorts are executed.

#### Null/blank last requirement
- For true NULL values: implement “NULLS LAST” (or equivalent).
- For “blank” text values (`''`):
  - If the DB stores blanks as empty strings, treat them similarly to null by ordering:
    - `CASE WHEN col IS NULL OR col = '' THEN 1 ELSE 0 END` first, then the column value.
- For numbers/dates, blank typically means NULL.

### 2.4 UI changes

#### Header click behavior
- Each data column header becomes clickable and displays:
  - no icon if not active
  - ascending icon if active asc
  - descending icon if active desc

#### Excluding non-sortable columns
- Do not render as clickable:
  - selection checkbox header
  - row-number column header
  - actions column header

#### Request construction
- Keep current pagination params.
- Add `sortBy` and `sortDir` to the API request.
- On column click: update in-memory state; trigger reload.

#### Reset behavior
- Since we do not persist sort in URL or storage:
  - Refresh/navigation naturally resets to defaults.

---

## 3. Security

### Authentication / Authorization
- Use existing authn/authz: Employee/Vendor list endpoints should already require proper permissions.
- Sorting must not allow access to hidden data. Only allow sorting by fields already present/allowed.

### Input validation
- Strict allowlist for `sortBy`.
- Strict enum for `sortDir`.
- Enforce max length for query params (defensive).

### Sensitive data handling
- Do not log full query responses.
- Logs may include `sortBy/sortDir` values (safe), but avoid logging PII if present in filters (not in scope).

---

## 4. Failure Handling, Logging, Monitoring

### Expected failures
- Invalid `sortBy` / `sortDir` → 400 (or fallback).
- Sort on joined field without join → ensure repository layer includes required joins when a sort field requires it.
- DB performance issues if sorting on unindexed large columns.

### Retries / timeouts
- Use existing API timeouts.
- No special retry logic needed for sorting; it’s part of normal list fetch.

### Idempotency
- GET list calls are idempotent.

### Logging
- At API layer: log request id + endpoint + pagination + sort params.
- On validation failure: log warning with invalid param values.

### Monitoring
- Track endpoint latency (p95/p99) before and after change.
- Optional: dashboard metric “list endpoint duration by sortBy” to detect slow sorts (especially on unindexed columns).

---

## 5. Alternatives Considered

### Alternative A: Client-side sorting (fetch all rows then sort in browser)
- Pros: simplest server; easy UI logic.
- Cons: violates “server-side” requirement; breaks with pagination; poor performance for large datasets.
- Not chosen because requirement explicitly says server-side and must work with pagination.

### Alternative B: Persist sorting in URL query parameters
- Pros: shareable links; back/forward navigation works; preserves sort across refresh.
- Cons: directly conflicts with requirement “reset to default on refresh/navigation away+return”.
- Not chosen due to explicit reset requirement.

### Alternative C: Persist sort in localStorage/sessionStorage
- Pros: user preference “sticks”.
- Cons: conflicts with reset requirement; can cause confusing behavior.
- Not chosen.

---

## 6. Test Approach

### Unit tests (backend)
- Sort param validation:
  - valid `sortBy/sortDir` accepted
  - invalid `sortBy` rejected (or defaulted, depending on final decision)
  - invalid `sortDir` rejected/defaulted
- Repository query generation:
  - correct ORDER BY expression for text/number/date
  - null/blank last logic applied

### Integration tests (backend + DB)
- Seed employees/vendors with:
  - mixed-case names: “alice”, “Bob”
  - null and empty string names (if allowed)
  - numeric fields (codes/ids)
  - dates
- Verify ordering for:
  - asc/desc
  - nulls/blanks last in both
  - pagination consistency (page 1 then page 2 preserves ordering)

### UI tests
- Component tests:
  - clicking column toggles icon and triggers fetch with correct params
  - non-sortable columns not clickable
- E2E tests:
  - default load sorted by Name asc
  - click column sorts asc then desc
  - pagination retains sort
  - refresh resets to default (no persisted sort)

### Negative cases
- API called with unsupported sortBy: verify 400 (or fallback behavior).
- Sorting by date columns: verify order is correct for real dates (not string comparison).

---

## 7. Implementation Plan (ordered tasks)

> Note: file paths cannot be specified without repo access. Replace placeholders with actual modules once the repo is inspected.

### Task 1 — Identify sortable columns and define allowlists (Employee + Vendor)
- Create per-entity allowlist of sortable columns (data columns only).
- Map UI column IDs → API `sortBy` values → DB expressions.
- **AC covered:** 3, 5, 10

### Task 2 — Backend: extend Employee listing endpoint to accept `sortBy/sortDir`
- Parse query params; apply defaults (`name`, `asc`).
- Validate with allowlist.
- Apply ORDER BY with null/blank last and correct typing.
- **AC covered:** 1, 3, 6, 9, 10

### Task 3 — Backend: extend Vendor listing endpoint to accept `sortBy/sortDir`
- Same as Task 2 with Vendor defaults and allowlist.
- **AC covered:** 2, 3, 6, 9, 10

### Task 4 — Backend: ensure pagination retains sort
- Confirm list queries apply sorting before pagination (ORDER BY then LIMIT/OFFSET).
- Add tests verifying stable ordering across pages.
- **AC covered:** 6, 7

### Task 5 — UI: implement sortable headers on Employee list
- Click header toggles sort.
- Show sort indicator.
- Exclude non-sortable columns.
- Default sort in memory to Name asc.
- Ensure no persistence in URL/storage.
- **AC covered:** 1, 3, 4, 5, 8

### Task 6 — UI: implement sortable headers on Vendor list
- Same as Task 5.
- **AC covered:** 2, 3, 4, 5, 8

### Task 7 — UI: pagination integration
- Keep sort params when changing pages.
- Optionally reset page index to 1 on sort change (recommended).
- **AC covered:** 7

### Task 8 — Testing + regression
- Add backend unit/integration tests.
- Add UI component/E2E tests.
- **AC covered:** all (1–10)

### Rollout / migration
- Backward compatible: new query params are optional.
- No data migrations expected.
- Deploy backend first (safe), then UI.

---

## 8. Acceptance-criteria coverage mapping (explicit)

1. **Employee default Name asc**  
   - Design: default `sortBy=name&sortDir=asc` on Employee list load; backend defaults if omitted.  
   - Tasks: 2, 5

2. **Vendor default Name asc**  
   - Design: default `sortBy=name&sortDir=asc` on Vendor list load; backend defaults if omitted.  
   - Tasks: 3, 6

3. **Click header sorts asc then toggles desc**  
   - Design: UI toggling logic + API accepts `sortBy/sortDir`.  
   - Tasks: 2, 3, 5, 6

4. **One active sorted column at a time**  
   - Design: UI state holds single `activeSort`.  
   - Tasks: 5, 6

5. **Actions/checkbox/row-number not sortable**  
   - Design: do not register click handlers; exclude from allowlist; no icons.  
   - Tasks: 1, 5, 6

6. **Server-side sorting works with pagination**  
   - Design: DB ORDER BY before LIMIT/OFFSET; API-driven.  
   - Tasks: 2, 3, 4

7. **Paging retains sort column+direction**  
   - Design: UI includes `sortBy/sortDir` on page changes.  
   - Tasks: 4, 7

8. **Refresh / navigate away resets to default**  
   - Design: do not persist in URL/localStorage; in-memory only.  
   - Tasks: 5, 6

9. **Null/blank last in both directions**  
   - Design: ORDER BY expression places NULL/blank last for asc and desc.  
   - Tasks: 2, 3, 8

10. **Type-correct sorting: text/number/date**  
   - Design: map sort fields to typed DB columns/expressions; lower-case for text.  
   - Tasks: 1, 2, 3, 8

---

## 9. Open Questions / Risks

### Open questions
- **Repository-specific:** What are the actual column keys shown in each UI table, and what is the existing API contract for listing endpoints (pagination params, response shape)?  
- **DB-specific:** Which database (Postgres/MySQL/SQL Server) and ORM/query builder is used? Null/blank-last syntax differs.
- **UX-specific:** Confirm if sorting should reset to page 1 when changing sort (recommended, but not explicitly stated).

### Risks
- **Performance:** Sorting on large unindexed columns can be slow. Mitigation: verify indexes for common sort columns (Name, CreatedAt, Code).
- **Joined sorts:** Sorting by related fields (e.g., department name) can require joins and impact performance; mitigate by ensuring correct joins and indexes.
