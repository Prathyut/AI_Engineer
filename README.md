# Customer Support Email Analytics & Triage — Coding Assessment

## Overview
You are given a CSV file of **customer support emails** from a fictional SaaS company. Your task is to **ingest**, **analyze**, and **build a lightweight triage system** that helps support teams prioritize and route tickets efficiently.

LLMs are **allowed** (Cursor, Replit, Lovable, etc.). Mention in your README where you used them.

## Dataset
- File: `data/support_emails_v2.csv`
- Rows: 250
- Columns: ticket_id, received_at, customer_id, customer_name, customer_email, subject, body, product, plan, channel, priority, status, assignee, sla_due_at, tags, sentiment, language

### Column Glossary
- `ticket_id`: Unique ticket identifier (integer)
- `received_at`: Email received datetime in `%Y-%m-%d %H:%M:%S`
- `customer_id`: Random customer identifier
- `customer_name`, `customer_email`: Obvious :)
- `subject`, `body`: Email subject and body text
- `product`: Product line (e.g., Nimbus CRM, CloudPay)
- `plan`: Subscription plan (Free, Starter, Pro, Business, Enterprise)
- `channel`: Contact channel (email, web, in-app, phone, chat)
- `priority`: Current priority label (low/medium/high/urgent)
- `status`: Ticket status (open/pending/on-hold/resolved/closed)
- `assignee`: Current owner (or "Unassigned")
- `sla_due_at`: SLA deadline for first response/resolution
- `tags`: Comma-separated descriptors (e.g., `billing,refund`)
- `sentiment`: Coarse sentiment inferred from text (negative/neutral/positive)
- `language`: ISO-ish language code (e.g., en, hi, te)

> Note: Values are **synthetic**. Any resemblance to real persons is coincidental.

## Tasks
### A. Data Ingestion & Cleaning (Mandatory)
1. Load the CSV and parse datetimes and categorical fields properly.
2. Handle missing values, duplicates, and outliers.
3. Derive helpful features: message length, number of tags, days to SLA due, business hours flag, etc.

### B. Exploratory Analysis (Mandatory)
1. Volume trends by day/week, by product and channel.
2. Priority vs. SLA risk: which tickets are likely to breach?
3. Sentiment and top recurring tags/themes from text.
4. Time-to-first-response analysis per assignee/status (assume `received_at` as start; you may note limitations).

### C. Triage Modeling (Mandatory)
Build **at least one** of the following models using the email text (`subject` + `body`) plus metadata:
- **Priority predictor**: predict priority (`low/medium/high/urgent`).
- **Routing recommender**: suggest `assignee` or team.
- **Sentiment classifier**: predict `sentiment`.

> Baselines are welcome (e.g., logistic regression). If you use LLMs for embeddings or zero-shot, explain clearly.

### D. Minimal API or CLI (Mandatory)
Expose an endpoint or command that accepts a JSON payload like:
```json
{
  "subject": "Refund not received",
  "body": "I requested a refund last week but still waiting.",
  "product": "CloudPay",
  "plan": "Pro",
  "channel": "email"
}
```
and returns predicted **priority**, **recommended assignee/team**, and **sentiment**.

### E. Bonus (Optional)
- Dashboard with key metrics (any framework).
- Rule+ML hybrid (e.g., escalate any `security` tag to at least `high`).
- Multilingual handling (basic translation or language-aware features).

## Deliverables
1. Your **code** with clear structure.
2. A short **README** describing approach, assumptions, and how to run.
3. **Reproducible environment** (requirements.txt or environment.yml).
4. **Model artifacts** (if applicable) and example requests.
5. **Notes on LLM usage** (what tools did you use and how).

## Evaluation Rubric
- **Correctness**: Can we run it end-to-end?
- **Data handling**: Clean parsing, robust feature engineering.
- **Modeling quality**: Sensible baselines, metrics, and validation.
- **Design & ergonomics**: Is the API/CLI simple and documented?
- **Communication**: Clarity of README, trade-offs, and LLM disclosure.
- **Pragmatism**: Reasonable assumptions and constraints acknowledged.

## Getting Started (Suggested)
- Language: Python or JS/TS (any is fine)
- Quick baseline: TF-IDF + Logistic Regression (or Naive Bayes)
- Minimal API: FastAPI/Flask (Python) or Express (Node)
- Repro: `requirements.txt` with pinned versions

## Rules
- You may use LLMs (Cursor/Replit/Lovable/etc.). Disclose usage.
- Do not use proprietary data; this dataset is synthetic and permissible.
- Keep secrets out of code; use environment variables.

Good luck! 🚀
