## Changes (per feedback)
- Updated the **file name** from `hello.html` to **`hello.htm`**.
- Added an explicit requirement for the **page title** (browser tab) to align with “title should be hello.htm”.
- Noted “**SDLC flow**” as a delivery/process note (no functional change requested), without inventing extra process steps.

### Summary
Create `hello.htm` that shows “Hello Team”, a “Click me” button, and reveals “Welcome!” below the button when clicked.

### Description
As a user, I want to open a simple web page that displays a heading and a button, and when I click the button I see a welcome message, so that the page demonstrates basic HTML/CSS/JavaScript interaction in a single file.

Scope/constraints:
- One file only: `hello.htm`
- Use only HTML, CSS, and plain JavaScript (no external libraries or frameworks)
- The HTML `<title>` (browser tab title) is `hello.htm`
- “Welcome!” is hidden on initial load
- On first click, show “Welcome!” once below the button
- Subsequent clicks do not duplicate the message and do not hide it
- Include a short list of manual test steps (no automated tests)
- SDLC flow: deliver via the standard team SDLC process (no additional workflow steps specified)

### Acceptance criteria
1. A single file named `hello.htm` exists and contains all required HTML, CSS, and JavaScript (no external dependencies).
2. The page `<title>` is `hello.htm`.
3. When `hello.htm` is opened in a browser, the heading text “Hello Team” is visible.
4. A button labeled “Click me” is visible below (or near) the heading.
5. Before any interaction, the text “Welcome!” is not visible on the page.
6. When the user clicks the “Click me” button, the text “Welcome!” appears below the button.
7. If the user clicks the button multiple times, “Welcome!” remains visible and appears only once (no duplicates; no toggle/hide behavior).
8. The file includes a short list of manual test steps covering the behaviors above.

### Priority
Low
