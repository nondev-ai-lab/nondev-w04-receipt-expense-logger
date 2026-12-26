# n8n Receipt & Expense Logger — Gmail Receipt → Google Sheets Expense Row with Gemini

**A free n8n workflow template.** Every new receipt-like email in Gmail (subject contains receipt, invoice, 영수증, order or payment) is read by Google Gemini (`models/gemini-3.5-flash-lite`), turned into one clean expense record, and appended as a row to the `Expenses` tab of your Google Sheets expense tracker. Each row carries a short fingerprint in the `Key` column, so a repeated poll never logs the same email twice. Emails with almost no readable text skip the AI call and become a manual-check row; rows the model is not sure about are marked `Confidence: low` — and can optionally be flagged in Slack.

No API keys or credentials are included — you connect your own Gmail, Google Sheets and Google Gemini accounts.

> **Optional free starter pack ($0+):** The free MIT-licensed workflow works on its own. Optional free starter pack / templates bundle: [Free starter pack on Gumroad](https://nondevlab.gumroad.com/l/gkedam?utm_source=github_w04&utm_medium=readme&utm_campaign=jan2027) — W01 preview, the Approval Rule and a sample sheet.

| At a glance | |
|---|---|
| **Workflow file** | `W04-receipt-expense-logger-free-v1.1.json` (n8n, v1.1) |
| **Trigger** | Gmail Trigger — polls every minute for new mail from the last 2 days whose subject matches receipt / invoice / 영수증 / order / payment |
| **Apps** | Gmail · Google Sheets · Google Gemini (Slack optional) |
| **AI model** | `models/gemini-3.5-flash-lite` (Google Gemini API) |
| **Nodes** | 13 workflow nodes (12 active + 1 optional Slack node disabled by default) + 9 sticky notes on the canvas |
| **Setup time** | about 3 minutes (estimate — not timed) |
| **Validation** | Re-imported and live-run in n8n Cloud on 2026-12-27 (v1.1): **3 runs Succeeded — 6.236s / 3.265s / 5.915s · $0 · 429 not force-tested (retry 3×3s configured)** |
| **License** | MIT (see `LICENSE`) |

## What it does

```
New receipt email → Clean email text → Load existing expenses → Skip already logged emails → Has readable text?
  true  → Extract the expense → Parse expense → Prepare expense row → Log to Expenses → Low confidence? → Flag for a quick check (optional, disabled)
  false → Queue unreadable email → Prepare expense row
  error → Queue failed extraction → Prepare expense row
```

| Node | Type | What it does |
|---|---|---|
| `New receipt email` | Gmail Trigger (gmailTrigger 1.2) | Checks every minute for new mail from the last 2 days whose subject matches `receipt`, `invoice`, `영수증`, `order` or `payment` (`newer_than:2d (subject:receipt OR subject:invoice OR subject:영수증 OR subject:order OR subject:payment)`). Every matched email becomes its own item. |
| `Clean email text` | Code | Flattens each email into one text block: From, Subject, and the body with HTML stripped, cut to the first 4,000 characters. Adds a deterministic fingerprint (`Key` = `k` + 8 hex characters, FNV-1a over sender \| subject \| first 1,000 characters of the body) and sets `text_status` to `ok` when the body has at least 20 characters of text, otherwise `empty`. |
| `Load existing expenses` | Google Sheets (googleSheets 4.5) | Reads the `Expenses` tab once (`executeOnce`, always outputs an item even when the tab is empty) so the next node knows which `Key` values are already logged. |
| `Skip already logged emails` | Code | Drops any email whose fingerprint is already in the `Key` column. If every new email is a duplicate, nothing passes on and no row is written. |
| `Has readable text?` | IF (if 2.2) | True when `text_status` is `ok` (20+ characters of text). False (image-only or near-empty emails) skips Gemini. |
| `Queue unreadable email` | Code | Builds a low-confidence manual-check row without calling Gemini: Category `Other`, note `No readable text (image or attachment only) - open this email and enter the amount by hand`. |
| `Extract the expense` | Google Gemini (`@n8n/n8n-nodes-langchain.googleGemini` 1.2) | Calls `models/gemini-3.5-flash-lite` and asks for one JSON object per email: `vendor`, `date`, `amount`, `currency`, `category`, `payment_method`, `confidence`, `note`. Category is one of Software, Ads, Supplies, Travel, Meals, Professional services, Rent, Utilities, Other. The node retries 3 times, 3 seconds apart, on failure (e.g. HTTP 429); if the call still fails, its error output goes to `Queue failed extraction` instead of stopping the workflow. |
| `Queue failed extraction` | Code | Builds a low-confidence row with the note `Gemini call failed after 3 tries - check the API key, quota or 429 limit, then delete this row and re-run` (plus up to 60 characters of the error message). |
| `Parse expense` | Code | Joins all parts of the Gemini reply, strips markdown fences, takes the first `{` to the last `}`, and parses the JSON in a try/catch. Never throws: a reply that cannot be parsed becomes a low-confidence row with the note `Model reply could not be parsed - check this email`. Looks up the original email (subject and fingerprint) with `itemMatching`. |
| `Prepare expense row` | Code | Normalises every path (parsed, unreadable, failed) into the 11 `Expenses` columns: amount to a number (`$29.00` → `29`), currency to uppercase, category limited to the fixed list (anything else → `Other`), confidence limited to `high` / `medium` / `low` (anything else → `low`), note cut to 200 characters, date cut to 10 characters, `LoggedAt` stamped as `yyyy-MM-dd HH:mm` in the workflow timezone. |
| `Log to Expenses` | Google Sheets (googleSheets 4.5) | Appends one row per email to the `Expenses` tab of the spreadsheet you pick (placeholder `YOUR_GOOGLE_SHEET_ID`): Date, Vendor, Amount, Currency, Category, Payment, Confidence, Source, Note, LoggedAt, Key. |
| `Low confidence?` | IF (if 2.2) | True only when the prepared row's `needs_check` is `yes` (i.e. `Confidence` is `low`). |
| `Flag for a quick check` | Slack (slack 2.3, **disabled by default**) | Optional. Posts `Receipt needs a 10-second check: <vendor> <amount> <currency> — <note>` to the channel you pick (placeholder `YOUR_SLACK_CHANNEL_ID`). Enable it only if you want the alert. |

It is a read-and-record workflow: it never replies to anyone, never sends an email, and never touches anything outside the spreadsheet you pick (and the Slack channel if you enable that node).

## What you need

- **n8n** — tested on n8n Cloud. Node versions in the JSON: `gmailTrigger 1.2`, `code 2`, `googleGemini (@n8n/n8n-nodes-langchain) 1.2`, `googleSheets 4.5`, `if 2.2`, `slack 2.3`. A very old self-hosted n8n may not carry these node versions — update first. Self-hosted n8n was not tested.
- **Credentials** (you connect them in n8n): Gmail (for the trigger), Google Sheets (for both `Load existing expenses` and `Log to Expenses`), and a Google Gemini API key (from Google AI Studio). Slack OAuth2 only if you enable the optional flag.
- **A Gmail account** that receives receipt-like mail. The trigger looks at the **subject line only** — receipt, invoice, 영수증, order or payment — for mails from the last 2 days, checked every minute. Mail with other subjects is ignored.
- **A Google Sheet** named however you like, with a tab named exactly `Expenses` and this header row in row 1 (11 columns — `Key` must be the last one):

  ```
  Date | Vendor | Amount | Currency | Category | Payment | Confidence | Source | Note | LoggedAt | Key
  ```

  Example rows (from the 2026-12-27 v1.1 test runs):

  ```
  2026-12-26 | Northwind Office Supplies | 64.5 | USD | Supplies | company card ending 1881 | high | Invoice #B-2099 — Northwind Office Supplies | Toner cartridge & … | 2026-12-27 0:48 | k35cb8fbd
  (blank)    | (blank)                  |      |     | Other    |                             | low  | Receipt photo from Seoul Print Shop                | No readable text (image or attachment only) - open this email and enter the amount by hand | 2026-12-27 0:42 | k2bac5443
  ```

  `Source` is the email subject, `LoggedAt` is the date and time the row was written, `Category` is one of the fixed categories listed above, and `Key` is the fingerprint the duplicate check compares against. Do not rename or delete the `Key` column. Rows with an empty `Key` (for example rows you added by hand) are simply never matched.

- **A Slack channel** — only if you enable `Flag for a quick check`.

## Quick start (about 3 minutes — estimate, not timed)

1. Download [`W04-receipt-expense-logger-free-v1.1.json`](W04-receipt-expense-logger-free-v1.1.json) from this repo.
2. In n8n: **Workflows → Create Workflow → ⋯ menu → Import from File** (or copy the JSON and paste it on an empty canvas).
3. Open every node that shows a warning and connect your credential: **Gmail** on `New receipt email`, **Google Gemini** on `Extract the expense`, **Google Sheets** on `Load existing expenses` and `Log to Expenses`. (If `New receipt email` shows no credential after import, pick your Gmail connection from the dropdown on that node — this happened in the 2026-12-25 test.)
4. Create the `Expenses` tab with the 11 header columns above, in row 1, `Key` last.
5. In **both** Google Sheets nodes pick your spreadsheet and the `Expenses` tab (placeholder `YOUR_GOOGLE_SHEET_ID`). On `Log to Expenses` → **Values to Send → Actions → Refresh Column List** so the 11 column mappings load.
6. Send yourself a test receipt email (or use any matching mail from the last 2 days) and click **Execute workflow**. Check that one new row appeared in `Expenses`.
7. Only then turn the workflow **Active** (toggle in the top right).

Optional: enable `Flag for a quick check`, pick your Slack channel (placeholder `YOUR_SLACK_CHANNEL_ID`) and connect Slack.

## Validation and honest limits

> **Gemini free tier — privacy:** Google's unpaid Gemini API tier may use inputs/outputs to improve its products and may be reviewed by humans. Do not send sensitive or personal data (especially receipts with full personal/billing details in W04) on the free tier.
>
> **EEA / Switzerland / UK notice:** Google's Gemini API terms restrict offering API clients to EEA, Switzerland, and UK users to the paid tier. If you are in those regions or deploy this for users there, review Google's current Gemini API terms and use a paid API key.

- **Import check:** the exact v1.1 JSON in this repo imported cleanly in n8n Cloud on 2026-12-27.
- **Live execution:** 2026-12-27 (KST) — the exact v1.1 JSON ran in n8n Cloud: **3 runs Succeeded — #20 6.236s (2-character email → manual-check row), #21 3.265s (same email polled again → duplicate skipped, 0 rows), #22 5.915s (normal receipt via the Gmail Trigger poll → high-confidence row)**, `models/gemini-3.5-flash-lite`, $0.
- **What the runs showed:**
  - #20 — a matched email whose body was `Hi` (2 characters) set `text_status` to `empty`, took the **false** branch of `Has readable text?` (`Queue unreadable email`, Gemini not called), and wrote row 6: Category `Other`, `Confidence: low`, note `No readable text (image or attachment only) - open this email and enter the amount by hand`, `Key: k2bac5443`. `Low confidence?` sent it down the true (flag) branch; the Slack node itself stays disabled by default.
  - #21 — the same email was returned again: `Load existing expenses` read 5 rows and `Skip already logged emails` dropped the email because the `Key k2bac5443` was already in the sheet (0 items), so no row was added.
  - #22 — a readable receipt (`Invoice #B-2099 — Northwind Office Supplies`) went through Gemini → `Parse expense` → `Prepare expense row` → `Log to Expenses` and wrote row 7: `2026-12-26`, `Northwind Office Supplies`, `64.5`, `USD`, `Supplies`, `company card ending 1881`, `Confidence: high`, `Key: k35cb8fbd`. `Low confidence?` took the false branch (no Slack).
- **Manual Execute note:** in n8n Cloud a manual run of the Gmail Trigger returned only the most recent matching email; when the workflow was Active, the regular poll picked up the next new email (#22).
- **Not tested:** a real HTTP 429 was not force-triggered — the Gemini node is set to retry 3 times, 3 seconds apart; if it still fails, its error output goes to `Queue failed extraction` and writes a low-confidence row. That error branch and the invalid-JSON fallback in `Parse expense` were checked with a JavaScript logic test (38/38 checks across W04 and W02), not in a live failure run. **Image- or PDF-only receipts** have no body text: emails under 20 characters of text skip Gemini and become a manual-check row (no OCR). Very long emails are trimmed to the first 4,000 characters. The Slack flag was not delivered in a live run (node disabled). Self-hosted n8n and long-running unattended stability are untested. Free-tier rate limits and model availability can change.
- **Cost in the test:** $0 — the Gemini API key came from Google AI Studio with no billing enabled. Check current Gemini API pricing and free-tier limits before you rely on it.
- **Before you rely on it:** run the workflow once with a real receipt email and check the row in `Expenses`; then turn it Active. If Google asks you to reconnect, re-authorise once.

Exact validation line: `2026-12-27 3 live executions succeeded (v1.1, n8n Cloud) · models/gemini-3.5-flash-lite · 6.236s / 3.265s / 5.915s · $0 · 429 not force-tested (retry 3×3s configured)`

## Screenshots

![n8n execution — Succeeded in 7.472s, ID#14](screenshots/01-n8n-execution-succeeded.png)

![Google Sheets Expenses tab — header row and the row logged by run #14](screenshots/02-expenses-sheet-row.png)

These two screenshots were captured from the **2026-12-25 v1.0 test** (`[TEST] W04-free-v1.0-2026-12-25` copy in n8n Cloud and the shared test spreadsheet, tab `Expenses`), so they show the earlier 10-column sheet without the `Key` column. v1.1 adds the 11th column `Key` and the duplicate check, unreadable-email guard, Gemini error branch and normalisation described above; the 2026-12-27 v1.1 runs are summarised under Validation and honest limits. Account name, trial strip, the "Started by" name and the Google avatar are blurred, masked or cropped out. The test receipts are synthetic.

## FAQ

**Is this n8n receipt workflow free?**
Yes — the JSON in this repo is MIT-licensed and free to import and adapt. The optional $9 Quick-Start pack is a separate starter pack for the W01 morning-brief workflow (see below).

**Do I need OpenAI?**
No. This n8n workflow calls Google Gemini (`models/gemini-3.5-flash-lite`). No OpenAI key is needed.

**Which emails does it pick up?**
New mail from the last 2 days whose **subject** contains `receipt`, `invoice`, `영수증`, `order` or `payment`. The search runs in `New receipt email` — edit the query there to match the receipts you actually get.

**Does it work with Gmail and Google Sheets?**
Yes — it reads your Gmail and appends rows to the `Expenses` tab of one Google Sheet. Slack is optional and off by default.

**How does it avoid logging the same receipt twice?**
Every email gets a short fingerprint (`Key` = `k` + 8 hex characters of a hash over sender, subject and the first 1,000 characters of the body). Before Gemini is called, `Load existing expenses` reads the `Expenses` tab once and `Skip already logged emails` drops any email whose `Key` is already in the sheet — so a repeated poll or a manual re-run writes no second row.

**What happens if Gemini fails or returns something odd?**
If the call still fails after 3 retries (for example HTTP 429), the error branch `Queue failed extraction` writes a low-confidence row telling you to check the API key, quota or 429 limit and re-run, instead of stopping silently. A reply that is not valid JSON becomes a low-confidence row with the note `Model reply could not be parsed - check this email`. Every path is then normalised by `Prepare expense row` (numeric amount, uppercase currency, fixed categories, `high`/`medium`/`low` confidence).

**Does it send emails or messages to other people?**
No. It only reads your own Gmail, appends rows to your sheet, and (if you enable the node) posts a one-line flag to your own Slack channel.

**What data goes to the AI?**
The sender, subject and up to 4,000 characters of the body of each matched email that has at least 20 characters of text. Emails under 20 characters are not sent to Gemini at all. Don't use it with a mailbox whose contents you can't share with Google Gemini.

**What about receipts that are only an image or a PDF attachment?**
There is no body text to read: the email falls under the 20-character guard, skips Gemini, and is logged with a blank amount, `Category: Other`, `Confidence: low` and a note to enter the amount by hand (no OCR). Add an OCR step before `Extract the expense` if you need image receipts read automatically.

**Can I start with a sheet that already has rows?**
Yes. Existing rows are read only for their `Key` values; rows with an empty `Key` are never matched. The workflow only appends — it does not edit or delete rows.

**Can I change the categories, the search or the sheet columns?**
Yes — edit the category list and JSON schema in `Extract the expense`, the 20-character guard in `Clean email text`, the Gmail query in `New receipt email`, and the 11 column mappings in `Log to Expenses` (keep the `Expenses` header row in row 1).

## What's next — free templates and the $9 Quick-Start pack

| Free template | What it does | Where |
|---|---|---|
| W01 · Morning 5-line brief | Weekday 07:00: Google Calendar + unread Gmail + overdue rows → 5-line Gemini brief → Slack | [nondev-ai-lab/nondev-w01-morning-brief](https://github.com/nondev-ai-lab/nondev-w01-morning-brief) |
| **W04 · Receipt & expense logger** | Receipt email → Gemini → one Google Sheets `Expenses` row | [this repo](https://github.com/nondev-ai-lab/nondev-w04-receipt-expense-logger) |
| W02 · One video → 7-slide carousel | Video transcript → Gemini → review Google Doc + `Content queue` row | [nondev-ai-lab/nondev-w02-video-to-carousel](https://github.com/nondev-ai-lab/nondev-w02-video-to-carousel) |

**The split, honestly:** free templates help you explore one workflow each — import it, change the placeholders, see how it runs. The **$9 Quick-Start AI Ops Pack** saves setup time for the W01 morning brief: the W01 workflow in both n8n and Make formats with a click-by-click guide, 8 starter prompts, the one-page Approval Rule, a 15-minute morning routine SOP, and the three Google Sheets tabs W01 expects (`Open items`, `Invoices`, `Action items`) — 15 files in total. W04 and W02 are **not** in the $9 pack; they stay free in these repos.

- **$9 Quick-Start AI Ops Pack:** [Get it on Gumroad](https://nondevlab.gumroad.com/l/nondev-quickstart?utm_source=github&utm_medium=readme&utm_campaign=w04_free)
- **Free sample ($0+)** — W01 preview, the Approval Rule and a sample sheet: [Get the free sample on Gumroad](https://nondevlab.gumroad.com/l/nondev-free-sample?utm_source=github&utm_medium=readme&utm_campaign=w04_free)

The paid pack is optional. This repository stands on its own.

## What should we automate next?

**What repetitive task should we automate next? Open an issue in 1 line.**

One line is enough — the task you repeat most and the tool it lives in (Gmail, Sheets, Slack…). It is the fastest way to say which free n8n template to build next.

Provided as is, with no support guaranteed. Never post receipts or API keys in public Issues.

## Files in this repo

```
README.md                                       ← you are here
W04-receipt-expense-logger-free-v1.1.json       ← import this into n8n (v1.1)
LICENSE                                         ← MIT
.gitignore
screenshots/
  01-n8n-execution-succeeded.png                ← from the 2026-12-25 v1.0 run
  02-expenses-sheet-row.png                     ← from the 2026-12-25 v1.0 run
  SOURCES.md                                    ← where each screenshot came from and what was masked
```

## License and disclaimer

MIT — see [`LICENSE`](LICENSE).

Not affiliated with, endorsed by or sponsored by n8n, Google, Slack or Gumroad. Product names and trademarks belong to their owners. You use your own accounts and API keys and are responsible for usage costs and for each service's terms. Validation is limited to the live tests described above; no specific outcome is guaranteed. The categories and totals are AI-extracted — check rows marked low confidence before using them for accounting or tax.
