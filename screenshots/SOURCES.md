# Screenshot sources and privacy edits

Originals stay untouched in `downloads/2026-12-25-n8n-w04-w02/`.
Only the crops / masks below were made for this GitHub package (2026-12-25).

| File here | Original (`downloads/2026-12-25-n8n-w04-w02/`) | Edit |
|---|---|---|
| `01-n8n-execution-succeeded.png` | `w04-02-run1-exec14-succeeded-2026-12-25.png` | (1) Bottom UI bar cropped: height 945 → 920 (rows 920–944 removed). That bar contained a hover link preview showing part of the instance URL and the workflow ID. (2) The line after "Started" in the status row (x 939–1260, y 136–206) filled with white over the earlier partial blur – it covered the "Started by <account name>" text. The trial-banner and account areas at the top-left / top-right were already blurred in the source image and stay blurred. |
| `02-expenses-sheet-row.png` | `w04-04-run1-expenses-sheet-row-2026-12-25.png` | The Google account avatar in the top-right corner (x 1860–1912, y 6–56) masked with the toolbar background colour (#F8FAFD). No email address appears anywhere in the image. The document title `W01 Test Tracker (nondev-ai-lab)` is the brand's shared test spreadsheet – kept as is. |

## What was re-checked before copying

- **Trial banner / account name:** on both n8n screenshots the trial strip and account area at the top-left and top-right are blurred. The bottom account row of the source screenshots is outside the kept crop.
- **"Started by":** the source image for #14 had a blurred block but the text before it was cut mid-word; the whole name area is now a uniform white block (see edit above).
- **Email addresses:** none visible in either kept screenshot.
- **Other test data visible:** the Gmail subject line in the `Source` column (`Receipt from Acme Cloud Hosting — Invoice #1042`) is a synthetic test receipt sent to the test mailbox for this run; it is not a real vendor or customer.
- **Executions list in 01:** the left list also shows `Error in 97ms` (run #13, 22:11:54) – that was the first run before the Gmail Trigger credential was selected on the node; runs #14, #15, #16 succeeded. Kept because it is part of the real test record (see README, "Validation and honest limits").

## Not used for the public repo

- `w04-01-canvas-and-executions-id13-16-2026-12-25.png` – overlaps 01 and shows a wider execution list.
- `w04-03-run1-exec14-gemini-node-output-2026-12-25.png` – shows the test account's credential label (`Gemini nondev.ai.lab`, not a key) and the raw Gemini reply including a signature blob.
- `w04-05-fixture-expenses-tab-header-2026-12-25.png` – empty-tab header screenshot, redundant with 02.
