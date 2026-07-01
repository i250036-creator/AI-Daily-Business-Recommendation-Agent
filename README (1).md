# 📊 AI Daily Recommendation Agent

An autonomous business intelligence agent that pulls operational data, analyzes it with GPT-4o, and delivers actionable, prioritized recommendations to managers every day — via a professional HTML email report, with full audit logging and team alerts.

Built to mirror a real-world freelance requirement: **Azure SQL + n8n + Azure OpenAI** business automation for multi-branch retail/salon operations.

---

## 🎯 What This Agent Does

Every morning, the agent runs unattended and:

1. **Pulls** operational data (sales, inventory, staff performance) from a SQL database
2. **Aggregates** it — revenue totals, branch comparisons, low-stock flags, staff performance gaps
3. **Analyzes** the aggregated data with GPT-4o, producing structured, data-grounded recommendations
4. **Formats** a branded HTML email report (metrics, priority actions, risks, highlights)
5. **Sends** it to the manager via Gmail
6. **Logs** the run to a spreadsheet for historical tracking
7. **Notifies** the team on Slack that the report went out

No human has to open a dashboard, run a query, or write a summary. The agent does the full pipeline: **data → analysis → decision-ready report**.

---

## 🧱 Architecture

```
[Trigger: Schedule / Webhook]
        ↓
[Fetch Data: SQL Query]
        ↓
[Aggregate: revenue, branch performance, low stock, staff gaps]
        ↓
[GPT-4o: structured JSON recommendations]
        ↓
[Format: branded HTML email]
        ↓
[Gmail: send to manager]
        ↓
[Log: append run to spreadsheet]
        ↓
[Slack: notify team]
```

---

## ⚙️ Two Versions — Demo vs. Production

This repo includes **both** versions to show the full engineering path from prototype to deployment-ready.

### 🧪 Demo Version (what's in this repo, runnable today)

| Component | Tool |
|---|---|
| Database | SQLite (Google Colab) |
| Data transport | Python → n8n Webhook (POST) |
| Aggregation | Python (pandas-free, raw SQL queries) |
| Orchestration | n8n |
| Reasoning | GPT-4o (OpenAI API) |
| Delivery | Gmail (HTML email) |
| Logging | Google Sheets |
| Alerts | Slack |

**Why SQLite + Webhook instead of a live cron?** This is a portfolio demo without a persistent client database. SQLite in Colab simulates the exact data shape (sales, inventory, staff) a real Azure SQL warehouse would have, and the aggregation logic (Steps 3) is written in a way that maps 1:1 to T-SQL. The webhook stands in for what would be a native SQL connection in production.

### 🏭 Production Version (client deployment target)

| Component | Tool |
|---|---|
| Database | Azure SQL (client's live warehouse) |
| Trigger | n8n Schedule Trigger (cron, e.g. `0 8 * * *`) — runs unattended, no manual step |
| Aggregation | T-SQL (views / stored procedures, window functions) executed via n8n's native Azure SQL node |
| Everything downstream | **identical** — GPT-4o → HTML → Gmail → Log → Slack |

**Migration is a swap, not a rebuild:** replace the Webhook trigger with a Schedule Trigger, replace the data-fetch step with n8n's Azure SQL node running a T-SQL query, and everything from the aggregation payload onward stays the same, because the GPT-4o and HTML nodes were built to consume a fixed JSON shape regardless of source.

**Example production aggregation query (T-SQL):**
```sql
SELECT 
    branch,
    SUM(revenue) AS branch_revenue,
    SUM(quantity) AS branch_units
FROM sales
WHERE date >= DATEADD(day, -7, CAST(GETDATE() AS date))
GROUP BY branch;

SELECT product, branch, stock_level, reorder_point, last_restocked
FROM inventory
WHERE stock_level < reorder_point;

SELECT TOP 1 staff_id, name, branch, sales_count, target, attendance
FROM staff
ORDER BY sales_count DESC;
```

---

## 🗂️ Data Model

Three operational tables, one log table:

**Sales** — `date, branch, product, quantity, revenue, staff_id`
**Inventory** — `product, branch, stock_level, reorder_point, last_restocked`
**Staff Performance** — `staff_id, name, branch, sales_count, target, attendance`
**Reports Log** (output) — `date, summary, recommendations_count, top_priority`

---

## 🤖 GPT-4o Prompt Design

The model is constrained to return **only valid JSON** — no prose, no markdown outside the JSON block — so the downstream email-formatting code can parse it reliably every run.

**System prompt** enforces the schema:
```json
{
  "executive_summary": "...",
  "top_priority": "...",
  "recommendations": [
    { "area": "Sales | Inventory | Staff | Operations", "priority": "High | Medium | Low", "recommendation": "...", "expected_impact": "..." }
  ],
  "positive_highlights": ["..."],
  "risks": ["..."],
  "tomorrow_focus": "..."
}
```

**User prompt** injects the real aggregated numbers (revenue, branch performance, low-stock items, staff below target, top performer) — so every recommendation is grounded in that day's actual data, not generic advice.

**Example real output from a test run:**
> *"The total revenue for the last 7 days is $2600 with 52 units sold across both branches. Branch A outperformed Branch B with $1500 in revenue. Low stock levels and staff performance below target in some areas require immediate attention."*
>
> Top priority: *Reorder Product X for both Branch A and Branch B to avoid stockouts and potential loss of sales.*

---

## 📧 The Deliverable: HTML Email Report

The report isn't a raw JSON dump — it's a branded, client-ready email:
- Header with report date
- Key metrics as visual cards (revenue, units sold, low-stock count)
- Color-coded priority recommendations (red/amber/green by High/Medium/Low)
- Highlights and risks as separate sections
- "Tomorrow's focus" callout

Built to render correctly in Gmail/Outlook (inline CSS, table-safe layout, no external stylesheets).

---

## 🐛 Engineering Notes (bugs hit + fixed)

- **GPT output parsing:** Azure/OpenAI chat responses sometimes wrap JSON in ` ```json ` fences — the Code node strips these before `JSON.parse()`, with a hard error thrown (not silently swallowed) if parsing still fails, so bad runs are visible instead of silently sending broken emails.
- **Response shape mismatch:** initial Code node assumed `message.content`; actual webhook/LLM node output was flat `content` — fixed by inspecting the real node output panel rather than assuming structure.
- **Sheet log readability:** full `executive_summary` (2–3 sentences) was breaking row height in Google Sheets — logging now truncates to 150 characters before appending, since the full text already lives in the email itself.

---

## 🔧 Tech Stack

`n8n` · `GPT-4o (OpenAI API)` · `SQLite` (demo) / `Azure SQL` (production) · `Python` · `Gmail API` · `Google Sheets API` · `Slack API` · `HTML/CSS`

---

## 📁 Repo Contents

- `project7_recommendation_agent.json` — importable n8n workflow (webhook-based demo version)
- `notebook/business_operations_setup.ipynb` — Colab notebook: SQLite setup, sample data, aggregation, webhook send
- `screenshots/` — HTML email, n8n canvas, Sheets log, Slack alert
- `sql/production_queries.sql` — T-SQL equivalents for Azure SQL deployment

---

## 💼 Portfolio Context

Built as part of a 10–15 project Upwork automation portfolio, this project specifically targets **data + AI reasoning** engagements — client briefs requiring SQL data modeling, n8n orchestration, and structured LLM output for business decision support.
