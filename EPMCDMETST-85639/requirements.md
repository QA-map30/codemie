Title: Requirements for EPMCDMETST-85639
Content:
## Changes applied (from feedback)
- Applied suggested answers:
  - “Centered on the page” = centered both **horizontally and vertically** in the viewport.
  - Blue color = CSS named color **`blue`** (equivalent to **#0000FF**).
- Removed the open clarification questions (none remain).

## Short summary of the requirements
- Create a single HTML file named **welcome.html**.
- The page must display **only** one visible element: an H1 heading with the exact text **“Welcome to our team”**.
- The heading must be:
  - **Blue** (use CSS color `blue` / #0000FF)
  - **Centered horizontally and vertically** in the browser viewport
- Use **only HTML and CSS** in this one file (no external assets).
- Include **no buttons** and **no JavaScript**.
- Add **2 short manual test steps** as an **HTML comment** in the file.
- **No automated tests** needed. Priority: **Low**.

## Completeness / ambiguity / risks noted (now treated as assumptions)
- “Shows only the heading” is interpreted as **only one visible on-page element**; standard HTML metadata (doctype, `<head>`, `<title>`) is allowed since it’s not visible.

No open questions.

Question: Are these requirements correct?
Answer any questions above, or type Yes to accept, or type stop.
Your answer:
