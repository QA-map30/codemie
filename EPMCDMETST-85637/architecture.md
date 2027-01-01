## 1) Confirm inputs

**Jira key:** EPMCDMETST-85637  
**Summary (as understood):** Create a single-file web page `hello.htm` that displays “Hello Team”, a “Click me” button, and shows “Welcome!” below the button when clicked.  
**Priority:** Low  
**Key description points:**
- One file only: `hello.htm`
- Only HTML + CSS + plain JavaScript (no external libraries)
- `<title>` must be `hello.htm`
- “Welcome!” hidden initially; on click show once and keep visible
- Include short manual test steps (no automated tests)
- “SDLC flow” noted as process-only (no functional work implied)

**Acceptance criteria (restated):**
1. Single file `hello.htm` contains all HTML/CSS/JS (no dependencies).
2. `<title>` equals `hello.htm`.
3. “Hello Team” heading visible on load.
4. “Click me” button visible.
5. “Welcome!” not visible before clicking.
6. Clicking button shows “Welcome!” below the button.
7. Multiple clicks do not duplicate message; message stays visible (no toggle).
8. Manual test steps included.

## 2) Repository exploration first (verify before asserting)

No repository/files were provided in this conversation, and no repository exploration tools are available here.  
**Assumption:** This story is implemented as a standalone static file delivered in the repo (location to be determined by the team, e.g., project root or a `static/` or `public/` folder).  
**Action needed by implementers:** Place `hello.htm` in the agreed static-content location for this codebase.

---

# Architecture / Design (review-ready)

## 1. Overview

### Goal
Deliver a single static page `hello.htm` that demonstrates a basic UI interaction: clicking a button reveals a welcome message.

### Non-goals
- No server-side changes, APIs, databases, build pipeline changes, or frameworks.
- No automated tests.
- No complex UI/UX styling or responsive layout requirements beyond basic readability.

### Assumptions
- The file will be served/opened directly in a browser (either via a static server or file system).
- “Welcome!” should appear once and remain visible once shown.
- Accessibility is handled via semantic HTML (heading tag, button element).

### Affected components (paths)
- **New file:** `hello.htm` (exact repository directory is to be decided by the team since repo structure wasn’t provided).

## 2. Detailed Design

### Page structure (HTML)
- Use a semantic heading: `<h1>Hello Team</h1>`
- Use a `<button type="button">Click me</button>`
- Use a dedicated element for the message placed **directly below** the button (e.g., `<div id="message" hidden>Welcome!</div>`)
- Include a small “Manual test steps” section at the bottom (either visible on the page or in an HTML comment; prefer visible to satisfy AC clearly).

### Styling (CSS)
Keep it minimal and self-contained:
- Set basic font family and spacing.
- Ensure the message area has top margin so it is visually “below” the button.
- Optional: make the message text slightly emphasized.

### Behavior (JavaScript)
- On page load: message is hidden (`hidden` attribute or CSS `display: none`).
- Add a click handler to the button:
  - When clicked, reveal the message.
  - Ensure idempotency: repeated clicks keep it visible and do not append duplicates.
- Implementation detail: prefer toggling `hidden = false` on the existing message element rather than creating new DOM nodes.

### Interaction / sequence
1. Browser loads `hello.htm`.
2. DOM renders heading and button; message element is present but hidden.
3. User clicks “Click me”.
4. JS sets message element to visible.
5. Subsequent clicks do nothing visible (message remains visible; no duplication).

### Data model changes
None.

### API changes
None.

### Error cases
- If the message element or button cannot be found (unexpected DOM change), JS should fail quietly (e.g., guard clauses) to avoid runtime errors in the console. Given the simplicity, a minimal guard is sufficient.

## 3. Security

### AuthN/AuthZ
Not applicable (static page only).

### Input validation
No user input is accepted.

### Sensitive data handling
- No secrets, tokens, or personal data.
- All logic is client-side and static.

## 4. Failure Handling, Logging, Monitoring

### Expected failures
- User opens the file in a very old browser that doesn’t support `hidden` attribute well (rare). Mitigation: could use CSS `display:none;` approach; but modern support is typically sufficient.

### Retries/timeouts/idempotency
- Not applicable (no network calls).
- Idempotency: click handler should only reveal existing message element (no repeated inserts).

### Logging/monitoring
- Not required.
- Avoid console logs unless needed for debugging (prefer none).

## 5. Alternatives Considered

### Alternative A: Create the message element dynamically on click
**How:** On click, create a new `<p>` and append it under the button.  
**Pros:** Simple mental model; no hidden element needed.  
**Cons:** Must implement “only once” logic anyway (e.g., check if already appended). Easier to accidentally create duplicates.  
**Decision:** Not chosen; use a pre-existing hidden element for simpler idempotency.

### Alternative B: Use CSS-only solution (e.g., checkbox hack)
**How:** Use a hidden checkbox and CSS selectors to show/hide text.  
**Pros:** No JavaScript.  
**Cons:** Requirement explicitly allows JS, and CSS-only is less straightforward, can be less accessible/maintainable for this scenario, and could imply toggle behavior.  
**Decision:** Not chosen; plain JS click handler is clearer and matches intent.

## 6. Test Approach

Automated tests: **Not needed** (per story).

### Manual test steps (to include in the file)
1. Open `hello.htm` in a browser.
2. Verify the browser tab title reads `hello.htm`.
3. Verify the heading “Hello Team” is visible.
4. Verify the “Click me” button is visible.
5. Verify “Welcome!” is not visible before clicking.
6. Click the button once; verify “Welcome!” appears below the button.
7. Click the button multiple times; verify “Welcome!” remains visible and appears only once.

## 7. Implementation Plan

> Note: Exact directory/path depends on repo conventions (not available here).

1. **Create `hello.htm`** with HTML structure (heading, button, hidden message region, manual test steps).  
   - Covers AC: 1, 3, 4, 5, 8
2. **Set `<title>hello.htm</title>`** in the `<head>`.  
   - Covers AC: 2
3. **Add minimal CSS** for spacing/readability and ensuring the message appears below the button.  
   - Supports AC: 6 (visual placement), general usability
4. **Add JavaScript click handler** that reveals the existing message element and does not duplicate it.  
   - Covers AC: 5, 6, 7
5. **Manual verification** using the included steps (and ensure no console errors).  
   - Covers AC: 2–7 (verification), 8 (steps are present)

### Rollout / migration
- No rollout risk; static file addition only.
- No backward compatibility concerns.

## 8. Acceptance-criteria coverage mapping

| Acceptance Criterion | Design Elements | Implementation Tasks |
|---|---|---|
| AC1: Single file `hello.htm` with HTML/CSS/JS only | One self-contained file, embedded `<style>` and `<script>` | Tasks 1, 3, 4 |
| AC2: `<title>` is `hello.htm` | `<head><title>hello.htm</title></head>` | Task 2 |
| AC3: Heading “Hello Team” visible | `<h1>Hello Team</h1>` | Task 1 |
| AC4: Button “Click me” visible | `<button type="button">Click me</button>` | Task 1 |
| AC5: “Welcome!” not visible initially | Message element with `hidden` (or CSS hidden) | Tasks 1, 4 |
| AC6: Click shows “Welcome!” below button | Message element placed under button; JS reveals it | Tasks 1, 3, 4 |
| AC7: Multiple clicks: no duplicates; stays visible | Reuse single message element; idempotent reveal logic | Task 4 |
| AC8: Manual test steps included | “Manual test steps” section in HTML | Task 1 |

## 9. Open Questions / Risks

- None per approved story.  
- Minor practical risk: repo placement of `hello.htm` could vary; team should place it where static assets live in this codebase.
