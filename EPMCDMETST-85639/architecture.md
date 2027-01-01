Content:
# Architecture Design — EPMCDMETST-85639 — welcome.html static page

## Changes applied (per review feedback)
1. **Prevent AC5 violations (MINOR):** The design now explicitly constrains the manual-test HTML comment to contain **only two lines** (two steps) and **no extra header/title/bullets** inside the comment.

---

## 1. Overview

### Goal
Add a single static HTML page named **welcome.html** that, when opened directly in a browser, shows **only** an **H1** heading reading **“Welcome to our team”**, styled **blue** and centered **both horizontally and vertically** in the viewport.

### Non-goals
- No routing, server-side rendering, templates, or build tooling changes.
- No JavaScript.
- No buttons or any other visible UI elements.
- No automated tests.

### Assumptions
- Reviewers will verify by opening the file locally in a browser.
- “Only one visible element” means one rendered element in the page body content. Non-visible metadata in `<head>` (like `<title>`, `<meta>`) is allowed.

### Affected components (file paths)
- **New file:** `EPMCDMETST-85639/welcome.html`

(Repository exploration was not possible in this environment, so no other existing paths are referenced.)

---

## 2. Detailed Design

### Page structure
- Single file: `EPMCDMETST-85639/welcome.html`
- The HTML contains:
  - Standard document boilerplate (`<!doctype html>`, `<html>`, `<head>`, `<meta charset="utf-8">`, `<meta name="viewport" ...>`)
  - Internal `<style>` in `<head>`
  - `<body>` contains **only one element**:
    - `<h1>Welcome to our team</h1>`
  - The file contains **exactly one** HTML comment block with **exactly two lines**, each line being a short manual test step, and **no other text** in the comment (no header line, no “Manual tests:” label, no extra blank lines, no bullets).

### CSS approach (in the same file)
Use internal CSS to ensure consistent centering and styling:

- Center the heading using flexbox on the `body`:
  - `display: flex;`
  - `align-items: center;` (vertical centering)
  - `justify-content: center;` (horizontal centering)
  - `min-height: 100vh;` (use full viewport height)
  - `margin: 0;` (remove default body margin)
- Style the heading:
  - `color: blue;` (matches acceptance criteria)
  - `margin: 0;` (remove default H1 margins so it is visually centered)

Keep styling minimal and limited to `body` and `h1`.

### Interactions / sequence
1. User opens `EPMCDMETST-85639/welcome.html` in a browser (double-click or “Open File”).
2. Browser loads the HTML and applies internal CSS.
3. Browser renders a single blue H1 centered in the viewport.

### Data model changes
- None.

### API changes
- None.

### Error cases and edge cases
- **Extra visible content:** Any extra visible element or text node in `<body>` violates the “only one visible element” requirement. Keep `<body>` strictly limited to the single `<h1>`.
- **Centering drift:** Default margins on `body` and `h1` can make the heading appear off-center. This is addressed by `body { margin: 0; }` and `h1 { margin: 0; }`.
- **AC5 drift risk:** Adding extra lines (like a label) inside the comment would violate “exactly two short manual test steps.” This design explicitly constrains the comment content.

---

## 3. Security

### Authentication / Authorization
- Not applicable; this is a static file with no backend integration.

### Input validation
- Not applicable; there is no user input.

### Sensitive data handling
- None. No secrets, storage, cookies, or network requests.

---

## 4. Failure Handling, Logging, Monitoring

- No runtime services involved:
  - No retries/timeouts.
  - No idempotency concerns.
  - No logs/metrics/traces/alerts.
- The only likely failures are visual/layout mistakes, reduced by using simple, standard CSS.

---

## 5. Alternatives Considered

1. **Center using CSS Grid**
   - Example: `body { display: grid; place-items: center; }`
   - Pros: Very concise.
   - Cons: Flexbox is a very common pattern and is already sufficient; not chosen to keep the approach broadly familiar.

2. **Center using absolute positioning + transform**
   - Example: `h1 { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }`
   - Pros: Works without flex/grid.
   - Cons: More brittle and less clean for full-viewport centering; not chosen.

---

## 6. Test Approach

### Manual tests (must be included in the HTML file as a comment)
- Include exactly one HTML comment block.
- The comment must contain **exactly two lines**, each line being a short step.
- The comment must contain **only** the two steps and nothing else (no title line, no numbering requirement, no extra whitespace lines).

Example of acceptable comment content (exactly two lines inside the comment):
- Line 1: Open the file in a browser and confirm only “Welcome to our team” is visible.
- Line 2: Resize the window and confirm the heading stays centered and blue.

### Automated tests
- Not required; none will be added.

### Negative checks (manual reviewer checks)
- Confirm there is no `<script>` tag.
- Confirm there is no `<button>` element.
- Confirm there are no other visible elements (no links, paragraphs, images, or extra text).

---

## 7. Implementation Plan

### Tasks (ordered) with acceptance criteria mapping
1. **Create the file at the required path**
   - Add: `EPMCDMETST-85639/welcome.html`
   - Covers: **AC1**

2. **Add HTML skeleton and ensure only one visible element**
   - In `<body>`, include only: `<h1>Welcome to our team</h1>`
   - Covers: **AC2**

3. **Add internal CSS for color and centering**
   - Add:
     - `body { margin: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center; }`
     - `h1 { color: blue; margin: 0; }`
   - Covers: **AC3**, **AC4**

4. **Add exactly two manual test steps as an HTML comment**
   - Add exactly one comment block with exactly two lines/steps and no other text.
   - Covers: **AC5**

5. **Verify constraints: no JavaScript and no buttons**
   - Ensure there are no `<script>` tags and no `<button>` elements in the file.
   - Covers: **AC6**

### Rollout / migration
- No rollout steps needed; it is a static file addition.
- No backward compatibility concerns.

---

## 8. Open Questions / Risks

### Open Questions
- None.

### Risks
- **Accidental extra visible content** could break the “only one visible element” rule.  
  Mitigation: keep `<body>` limited to a single `<h1>` element and avoid any additional text nodes.
- **Manual test comment drift** could break AC5 if extra lines are added.  
  Mitigation: keep the comment to exactly two lines with no label/header.

---

## Acceptance Criteria Coverage Matrix

- **AC1: A single file named welcome.html exists** → Task 1 (create `EPMCDMETST-85639/welcome.html`)
- **AC2: Only one visible element; H1 exact text** → Task 2
- **AC3: Heading text is blue** → Task 3
- **AC4: Heading is centered horizontally and vertically** → Task 3
- **AC5: Exactly two short manual test steps as an HTML comment** → Task 4
- **AC6: No JavaScript and no buttons** → Task 5

Question: Do you approve this architecture design?
Type Yes to continue, or write what to change.
Your answer:
