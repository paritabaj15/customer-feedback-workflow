# Customer Feedback Weekly Summary (n8n)

An n8n workflow that reads customer feedback from a Google Sheet, classifies each item with an LLM, groups it by theme, and emails a product manager a short weekly brief with the top 3 themes, a real customer quote and a recommended action for each.

Built for a product management assignment.

## Files

- [`customer_feedback_weekly_summary.json`](customer_feedback_weekly_summary.json): the exported workflow, ready to import into n8n.
- [`docs/Writeup_Customer_Feedback_Agent.pdf`](docs/Writeup_Customer_Feedback_Agent.pdf): write-up covering the problem, the user, what the agent got wrong and what I would change, with screenshots of the workflow and email.
- [`docs/Evaluation_15_Hand_Labels.xlsx`](docs/Evaluation_15_Hand_Labels.xlsx): my hand labels on 15 rows compared with the agent's labels.

## Results

On 15 hand-labelled rows: theme 93%, sentiment 93%, severity 67%, overall 84% (38 of 45 labels). See the write-up for the failure analysis.

## How it works

| Step | Node(s) | What it does |
|---|---|---|
| 1. Trigger | Manual Trigger, Weekly Schedule | Run by hand for testing, then every Monday at 9:00. |
| 2. Read | Read Feedback Sheet | Reads up to 50 feedback rows from the `feedback` tab. |
| Guardrail | Guardrail - Strip PII | A Code node removes names, emails, phone numbers and addresses **before** any text reaches an LLM. |
| 3. Classify | Classify Feedback (LLM), Parse & Validate Labels | One LLM call per row returns JSON with `theme`, `sentiment` (positive / neutral / negative) and `severity` (low / medium / high). Labels are checked against the allowed lists. The prompt treats feedback as data, so injected instructions are ignored. |
| 4. Aggregate | Aggregate by Theme, Append row in sheet | Counts feedback per theme and ranks the top 3. All labels are also saved to the `agent_labels` tab for evaluation. |
| 5. Summarise | Generate Summary (LLM), Build Email | A second LLM call picks one quote and one recommended action per top theme. The quote is checked against the real quotes before use. |
| 6. Send | Send Email (Gmail) | Emails the HTML brief. |

## Models

Both LLM calls use Groq (free tier):

- Classifier: `openai/gpt-oss-20b`, temperature 0
- Summary: `openai/gpt-oss-120b`, temperature 0

## Setup

1. In n8n, go to **Workflows → Import from File** and choose `customer_feedback_weekly_summary.json`.
2. Create a Google Sheet with two tabs:
   - `feedback` with columns `id, date, customer_name, email, channel, feedback`
   - `agent_labels` with columns `id, date, channel, feedback, theme, sentiment, severity, reason, parse_ok`
3. Connect credentials (none are included in this file):
   - **Google Sheets OAuth2** on *Read Feedback Sheet* and *Append row in sheet*
   - **Groq API** on *Groq LLM (classifier)* and *Groq LLM (summary)* (free key from console.groq.com)
   - **Gmail OAuth2** on *Send Email (Gmail)*
4. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_URL` in both Google Sheets nodes
   - `YOUR_EMAIL@example.com` in *Send Email (Gmail)*
5. Click **Execute workflow** to test, then activate the workflow to turn on the weekly schedule.

## Privacy

This export contains no API keys, credential IDs, sheet IDs or personal email addresses. Customer names and emails are stripped by the guardrail node before any LLM call. The test dataset is synthetic, so any names, emails or phone numbers in the evaluation sheet are made up (some rows deliberately hide personal data in the feedback text to test the guardrail).
