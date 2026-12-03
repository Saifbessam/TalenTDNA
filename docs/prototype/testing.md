# Prototype v0.1 — test record

Date: 2026-12-03
Tested source Git blob: 9c4feed5da7b0600ba0f4900fed8af1c9dbc6211
Environment: system Chromium controlled by Python Playwright, desktop 1440×900 and mobile 390×844. The exact downloaded HTML was injected into a browser page because the sandbox blocked direct file and localhost navigation. No external requests are needed.

## Observed results
- PASS: custom intern registration and personalized greeting.
- PASS: all seven intern navigation pages.
- PASS: mentor message, illustrative source reference, deliverable checklist and task submission.
- PASS: manager role switch and all seven manager navigation pages.
- PASS: manager approval, assignment creation and company guidance creation.
- PASS: approved feedback visible to intern; different-department task and guidance excluded.
- PASS: narrow-screen horizontal overflow check on mentor and overview.
- PASS: fresh browser page resets state; no uncaught page errors observed in the tested flow.

An initial registration-state issue was corrected before browser testing. The first mobile test failed due to horizontal overflow; the CSS grid and navigation sizing were corrected, and the repeated test passed.

## Manual demonstration / acceptance checklist
1. Open prototype/index.html in a browser; select Intern and try a sample profile or fictional details.
2. Explore each navigation page; open AI Mentor. Send a question and check a deliverable.
3. Enter fictional work and submit; verify Feedback shows Submitted.
4. Switch to manager; open Reviews, add feedback and approve (or request revision).
5. Switch back to intern; view feedback and progress.
6. As manager, create a task and guidance for a different department; verify they are not visible in the Marketing intern workspace.
7. Resize the browser or open developer tools mobile emulation; ensure content is usable.
8. Refresh the page; confirm the demo returns to entry.

## Not yet verified
Direct local-file launch in the user's browser, other browsers and devices, full accessibility audit, invalid dates/revision-request paths, security testing and hosted deployment. Browser tests used content injection, not a deployed server. No claims about actual AI or RAG quality are made.