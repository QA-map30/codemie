## Changes made (based on feedback: “Use the suggested answers.”)
- Set behavior so **“Welcome!” is hidden on initial load**.
- On click, **“Welcome!” appears once and stays visible** (no duplicates, no toggle).
- Removed the open questions and converted them into explicit requirements/assumptions.

## Short summary of the requirements
Create one simple single-file HTML page named **hello.html** using only **HTML, CSS, and plain JavaScript**. It displays a heading **“Hello Team”** and a button **“Click me”**. The text **“Welcome!”** is not shown initially; when the user clicks the button, **“Welcome!”** appears **below the button**, and further clicks do not add more text or hide it. Include a short list of **manual test steps** on the page or in an HTML comment (either is acceptable unless you prefer one).

## Clarified behavior (applied from suggested answers)
- Initial state: “Welcome!” **not visible**.
- On first click: show “Welcome!” **once** under the button.
- On subsequent clicks: “Welcome!” **remains visible**; no duplicate messages; no toggle.

## Manual test steps (to include)
1. Open `hello.html` in a browser.
2. Verify the heading “Hello Team” is visible.
3. Verify a button labeled “Click me” is visible.
4. Verify “Welcome!” is **not** shown before clicking the button.
5. Click “Click me” and verify “Welcome!” appears below the button.
6. Click the button multiple times and verify “Welcome!” still appears only once and stays visible.

No open questions.
