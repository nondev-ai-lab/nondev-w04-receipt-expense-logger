# n8n Receipt & Expense Logger — Gmail Receipt → Google Sheets Expense Row with Gemini

**A free n8n workflow template.** Every new receipt-like email in Gmail (subject contains receipt, invoice, 영수증, order or payment) is read by Google Gemini (`models/gemini-3.5-flash-lite`), turned into one clean expense record, and appended as a row to the `Expenses` tab of your Google Sheets expense tracker. Rows the model is not sure about are marked `Confidence: low` — and can optionally be flagged in Slack.

No API keys or credentials are included — you connect your own Gmail, Google Sheets and Google Gemini accounts.

| At a glance | |
|---|---|
| **Workflow file** | `W04-receipt-expense-logger-free-v1.0.json` (n8n, v1.0) |
| **Trigger** | Gmail Trigger — polls every minute for new mail from the last 2 days whose subject matches receipt / invoice / 영수증 / order / payment |
| **Apps** | Gmail · Google Sheets · Google Gemini (Slack optional) |
| **AI model** | `models/gemini-3.5-flash-lite` (Google Gemini API) |
| **Nodes** | 6 active nodes + 1 optional Slack node (disabled by default) |
| **Setup time** | about 3 minutes (estimate — not timed) |
| **Validation** | Re-imported and live-run in n8n Cloud on 2026-12-25 (v1.0): **3 runs Succeeded — 7.472s / 5.9s / 6.113s · $0 · 429 not force-tested (retry 3×3s configured)** |
| **License** | MIT (see `LICENSE`) |

## What it does

`New receipt email` → `Clean email text` → `Extract the expense` → `Parse expense` → `Log to Expenses` → `Low confidence?` → `Flag for a quick check` (optional, disabled)

| Node | Type | What it does |
|---|---|---|
| `New receipt email` | Gmail Trigger (gmailTrigger 1.2) | Checks every minute for new mail from the last 2 days whose subject matches `receipt`, `invoice`, `영수증`, `order` or `payment` (`newer_than:2d (subject:receipt OR subject:invoice OR subject:영수증 OR subject:order OR subject:payment)`). Every matched email becomes its own item, so two receipts in one poll produce two rows. |
| `Clean email text` | Code | Flattens each email into one text block: From, Subject, and the body with HTML stripped, cut to the first 4,000 characters. Runs once per email. |
| `Extract the expense` | Google Gemini (`@n8n/n8n-nodes-langchain.googleGemini` 1.2) | Calls `models/gemini-3.5-flash-lite` and asks for one JSON object per email: `vendor`, `date`, `amount`, `currency`, `category`, `payment_method`, `confidence`, `note`. Category is one of Software, Ads, Supplies, Travel, Meals, Professional services, Rent, Utilities, Other. The node retries 3 times, 3 seconds apart, on failure (e.g. HTTP 429), then stops. |
| `Parse expense` | Code | Joins all parts of the Gemini reply, strips markdown fences, takes the first `{` to the last `}`, and parses the JSON in a try/catch. A reply that cannot be parsed becomes a row with empty fields, `Confidence: low` and the note `Model reply could not be parsed - check this email`. Only `high` / `medium` are kept as they are — anything else is recorded as `low`. Amount strings are normalised to numbers. |
| `Log to Expenses` | Google Sheets (googleSheets 4.5) | Appends one row per email to the `Expenses` tab of the spreadsheet you pick (placeholder `YOUR_GOOGLE_SHEET_ID`). |
| `Low confidence?` | IF | True only when the row's `Confidence` is `low`. |
| `Flag for a quick check` | Slack (slack 2.3, **disabled by default**) | Optional. Posts `Receipt needs a 10-second check: <vendor> <amount> <currency> — <note>` to the channel you pick (placeholder `YOUR_SLACK_CHANNEL_ID`). Enable it only if you want the alert. |

It is a read-and-record workflow: it never replies to anyone, never sends an email, and never touches anything outside the spreadsheet you pick (and the Slack channel if you enable that node).

## What you need

- **n8n** — tested on n8n Cloud. Node versions in the JSON: `gmailTrigger 1.2`, `code 2`, `googleGemini (@n8n/n8n-nodes-langchain) 1.2`, `googleSheets 4.5`, `if 2.2`, `slack 2.3`. A very old self-hosted n8n may not carry these node versions — update first. Self-hosted n8n was not tested.
- **Credentials** (you connect them in n8n): Gmail (for the trigger), Google Sheets, and a Google Gemini API key (from Google AI Studio). Slack OAuth2 only if you enable the optional flag.
- **A Gmail account** that receives receipt-like mail. The trigger looks at the **subject line only** — receipt, invoice, 영수증, order or payment — for mails from the last 2 days, checked every minute. Mail with other subjects is ignored.
- **A Google Sheet** named however you like, with a tab named exactly `Expenses` and this header row in row 1:

  ```
  Date | Vendor | Amount | Currency | Category | Payment | Confidence | Source | Note | LoggedAt
  ```

  Example row (from the test run):

  ```
  2026-12-24 | Acme Cloud Hosting Inc. | 29 | USD | Software | Visa ending 4242 | high | Receipt from Acme Cloud Hosting — Invoice #1042 | Monthly cloud server plan payment. | 2026-12-25 22:12
  ```

  `Source` is the email subject, `LoggedAt` is the date and time the row was written, `Category` is one of the fixed categories listed above.
- **A Slack channel** — only if you enable `Flag for a quick check`.

## Quick start (about 3 minutes — estimate, not timed)

1. Download [`W04-receipt-expense-logger-free-v1.0.json`](W04-receipt-expense-logger-free-v1.0.json) from this repo.
2. In n8n: **Workflows → Create Workflow → ⋯ menu → Import from File** (or copy the JSON and paste it on an empty canvas).
3. Open every node that shows a warning and connect your credential: **Gmail** on `New receipt email`, **Google Gemini** on `Extract the expense`, **Google Sheets** on `Log to Expenses`. (If `New receipt email` shows no credential after import, pick your Gmail connection from the dropdown on that node — this happened in the 2026-12-25 test.)
4. In `Log to Expenses`, pick your spreadsheet and the `Expenses` tab (placeholder `YOUR_GOOGLE_SHEET_ID`). If the column list looks empty: pick the document and tab first, then **Values to Send → Actions → Refresh Column List**.
5. Send yourself a test receipt email (or use any matching mail from the last 2 days) and click **Execute workflow**. Check that one new row appeared in `Expenses`.
6. Only then turn the workflow **Active** (toggle in the top right).

Optional: enable `Flag for a quick check`, pick your Slack channel (placeholder `YOUR_SLACK_CHANNEL_ID`) and connect Slack.

## Validation and honest limits

> **Gemini free tier — privacy:** Google's unpaid Gemini API tier may use inputs/outputs to improve its products and may be reviewed by humans. Do not send sensitive or personal data (especially receipts with full personal/billing details in W04) on the free tier.
>
> **EEA / Switzerland / UK notice:** Google's Gemini API terms restrict offering API clients to EEA, Switzerland, and UK users to the paid tier. If you are in those regions or deploy this for users there, review Google's current Gemini API terms and use a paid API key.

- **Import check:** the exact v1.0 JSON in this repo imported cleanly in n8n Cloud on 2026-12-25.
- **Live execution:** 2026-12-25 (KST) — the exact v1.0 JSON ran in n8n Cloud: **3 runs Succeeded — #14 7.472s (normal receipt), #15 5.9s (email with no amount), #16 6.113s (two receipts in one poll)**, `models/gemini-3.5-flash-lite`, $0.
- **What the runs showed:** a normal receipt wrote a row with vendor, amount, currency, category, payment, `Confidence: high`. An email without any amount wrote a row with a blank amount and `Confidence: low`, and the `Low confidence?` node sent it down the true (flag) branch — the Slack node itself stays disabled by default. Two receipts in one poll both reached every node and wrote two rows. The second row of run #16 has a blank vendor because that test email did not name a vendor.
- **First attempt failed (kept in the screenshot):** run #13 ended in `Error in 97ms` because the Gmail Trigger credential was not auto-assigned after import. After selecting the Gmail credential on `New receipt email`, runs #14–#16 succeeded.
- **Not tested:** a real HTTP 429 was not force-triggered — the Gemini node is set to retry 3 times, 3 seconds apart, and then stop the workflow. **Image- or PDF-only receipts** have no body text: the row is logged with a blank amount and `Confidence: low` (no OCR). Very long emails are trimmed to the first 4,000 characters. The Slack flag was not delivered in a live run (node disabled). Self-hosted n8n and long-running unattended stability are untested. Free-tier rate limits and model availability can change.
- **Cost in the test:** $0 — the Gemini API key came from Google AI Studio with no billing enabled. Check current Gemini API pricing and free-tier limits before you rely on it.
- **Before you rely on it:** run the workflow once with a real receipt email and check the row in `Expenses`; then turn it Active. If Google asks you to reconnect, re-authorise once.

Exact validation line: `2026-12-25 3 live executions succeeded (v1.0, n8n Cloud) · models/gemini-3.5-flash-lite · 7.472s / 5.9s / 6.113s · $0 · 429 not force-tested (retry 3×3s configured)`

## Screenshots

![n8n execution — Succeeded in 7.472s, ID#14](screenshots/01-n8n-execution-succeeded.png)

![Google Sheets Expenses tab — header row and the row logged by run #14](screenshots/02-expenses-sheet-row.png)

These are from the `[TEST] W04-free-v1.0-2026-12-25` copy in n8n Cloud and the shared test spreadsheet (the tab is `Expenses`). Account name, trial strip, the "Started by" name and the Google avatar are blurred, masked or cropped out. The Executions list in the first screenshot also shows the initial `Error in 97ms` (run #13, missing Gmail credential on import) and the two later runs. The test receipt (`Acme Cloud Hosting — Invoice #1042`) is synthetic.

## FAQ

**Is this n8n receipt workflow free?**
Yes — the JSON in this repo is MIT-licensed and free to import and adapt. The optional $9 Quick-Start pack is a separate starter pack for the W01 morning-brief workflow (see below).

**Do I need OpenAI?**
No. This n8n workflow calls Google Gemini (`models/gemini-3.5-flash-lite`). No OpenAI key is needed.

**Which emails does it pick up?**
New mail from the last 2 days whose **subject** contains `receipt`, `invoice`, `영수증`, `order` or `payment`. The search runs in `New receipt email` — edit the query there to match the receipts you actually get.

**Does it work with Gmail and Google Sheets?**
Yes — it reads your Gmail and appends rows to the `Expenses` tab of one Google Sheet. Slack is optional and off by default.

**Does it send emails or messages to other people?**
No. It only reads your own Gmail, appends rows to your sheet, and (if you enable the node) posts a one-line flag to your own Slack channel.

**What data goes to the AI?**
The sender, subject and up to 4,000 characters of the body of each matched email. Don't use it with a mailbox whose contents you can't share with Google Gemini.

**What about receipts that are only an image or a PDF attachment?**
There is no body text to read, so the row is logged with a blank amount and `Confidence: low` (no OCR). Add an OCR step before `Extract the expense` if you need image receipts.

**Can I change the categories, the search or the sheet columns?**
Yes — edit the category list and JSON schema in `Extract the expense`, the Gmail query in `New receipt email`, and the column mapping in `Log to Expenses` (keep the `Expenses` header row in row 1).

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

## Files in this repo

```
README.md                                  ← you are here
W04-receipt-expense-logger-free-v1.0.json  ← import this into n8n (v1.0)
LICENSE                                    ← MIT
.gitignore
screenshots/
  01-n8n-execution-succeeded.png
  02-expenses-sheet-row.png
  SOURCES.md                               ← where each screenshot came from and what was masked
```

## License and disclaimer

MIT — see [`LICENSE`](LICENSE).

Not affiliated with, endorsed by or sponsored by n8n, Google, Slack or Gumroad. Product names and trademarks belong to their owners. You use your own accounts and API keys and are responsible for usage costs and for each service's terms. Validation is limited to the live tests described above; no specific outcome is guaranteed. The categories and totals are AI-extracted — check rows marked low confidence before using them for accounting or tax.
