
Research Publication & Financial Tracking Dashboard

CUREEYA | Round 2 Practical Assessment – AI Development & Automation Internship (Claude Code)
Candidate: Khushi Agrawal · khushi26124@gmail.com · +91 9172034577


	
Live dashboard	:
Project file : 	index.html 
Screenshots / demo	
Tools used	Claude Code, HTML, CSS, JavaScript, inline SVG charts, GitHub, GitHub Pages / Vercel

All data is dummy data. Authors, institutions, journals, paper titles, dates and payments are made up for this assessment.

1. What this prototype does

A single-page administrative dashboard with two sections.

Publication tracking
Author names, institutions, paper titles and journals
Total papers, plus counts for Drafting, Pending submission, Submitted, Under review, Accepted, Rejected
Acceptance, rejection and review rates, with the formulas shown on the page
Recent status updates (latest six changes)
Author-wise summary table and an all-papers table with status filters
Financial tracking
Total confirmed sales, total collected, outstanding balance, collection rate
Fully paid and partially paid authors
Monthly confirmed sales and monthly collections (chart and table)
Author-wise payments with automatic pending balance and a progress bar
Payment ledger (every receipt with its date)
Rate formulas (also stated on the dashboard)
Metric	Formula
Acceptance rate	Accepted ÷ (Submitted + Under review + Accepted + Rejected) × 100
Rejection rate	Rejected ÷ (Submitted + Under review + Accepted + Rejected) × 100
Review rate	Under review ÷ (Submitted + Under review + Accepted + Rejected) × 100
Pending balance	Agreed fee − Paid
Collection rate	Total paid ÷ Total confirmed sales × 100

Drafting and Pending-submission papers are not counted in the publication rates, because they have not yet been sent to a journal.

Calculation check (matches the assessment dataset)
Total agreed fee (confirmed sales)	Total paid (collected)	Total pending	Collection rate
₹2,00,000	₹1,36,000	₹64,000	68%
10 authors × ₹20,000 agreed fee each
Fully paid: 2 (Author 05, Author 10) · Partially paid: 8
Publication sample: 14 papers → 3 accepted, 1 rejected, 4 under review, with a base of 10 decided/submitted papers → 30% acceptance, 10% rejection, 40% review

Confirmed sales vs. actual collections are kept separate. A sale is booked on the author's confirmation date, and a collection is booked on the date money is received. Both are shown by month, and the outstanding balance at each month end is the cumulative sales minus the cumulative collections.

2. Simulated features (clearly identified)
Item	Status
Authors, papers, journals, dates, payments	Simulated – dummy records inside index.html
Backend, API, login, database	Not built – data lives in the page, nothing is saved
Google Sheets / Excel sync	Not built – described in section 3.5
Gmail and WhatsApp reminders	Not built – described in section 3.4 and 3.5
AI agent	Not built – described in section 3.5
Calculations, rates, monthly figures, charts, filters	Real – computed by code from the records, so editing a record changes every figure
3. Technical understanding
3.1 Claude Code and vibe coding

Tools: Claude Code for generation and iteration, HTML/CSS/JavaScript for the page, inline SVG for charts (no chart library), a headless browser for screenshots and testing, GitHub and GitHub Pages / Vercel for hosting.

Steps followed

Read the brief and listed every required item (publication metrics, financial metrics, dataset, rate formulas, simulated-feature labelling).
Described the product in plain language to Claude Code: the two sections, the dummy dataset, and the rules that mattered most, such as "calculate balances automatically" and "distinguish confirmed sales from actual collections".
Designed the dummy data first: ten authors with ₹20,000 fees and the exact paid amounts from the brief, split into dated payments across July–December 2026 so each author's receipts sum to their paid total. Fourteen papers across all six statuses.
Generated the page with the data in one place and every number computed from it (no hard-coded totals).
Verified calculations by running the page in a browser and comparing the on-screen totals to the brief: ₹2,00,000, ₹1,36,000, ₹64,000, 68%.
Reviewed a full-page screenshot, fixed layout issues, and checked the page for JavaScript errors.
Packaged for hosting as a standalone index.html and published it.

Example prompts used

"Build a single-page admin dashboard for research publication tracking and author fee collection using dummy data only. Show summary cards, charts and tables."
"Use this dataset: ten authors, agreed fee ₹20,000 each, paid amounts 10,000 / 15,000 / 18,000 / 10,000 / 20,000 / 12,000 / 5,000 / 16,000 / 10,000 / 20,000. Calculate pending balances automatically. The collection rate must come out at 68%."
"Separate confirmed sales from collections and show both month by month, with dates spread across several months."
"Show acceptance, rejection and review rates and print the formulas on the page."
"Label anything that is simulated. Make it work on a phone and in dark mode."
3.2 Frontend and backend

Connecting the interface to a working backend

Frontend: React (or Next.js) using the same layout as this prototype. The in-page arrays become API calls.
Backend: a REST API in FastAPI (Python) or Node/Express, for example:
GET /api/authors, POST /api/authors
GET /api/papers?status=under_review, PATCH /api/papers/:id/status
GET /api/payments, POST /api/payments
GET /api/dashboard/summary returns all totals, rates and monthly series
Flow: the dashboard calls /api/dashboard/summary; the server calculates in SQL and returns JSON; the frontend only renders. Calculating on the server keeps one source of truth, so Sheets exports, emails and the dashboard always agree.
Real-time updates: polling every minute at first, then WebSockets or server-sent events.
3.3 Database

Choice: PostgreSQL. The data is relational (an author has many papers and many payments) and money needs accurate decimals, transactions and constraints.

Table	Key columns
institutions	id, name, city
authors	id, name, email, phone, institution_id
papers	id, author_id, title, journal, status, submitted_on, updated_at
paper_status_history	id, paper_id, old_status, new_status, changed_at, changed_by (feeds "recent status updates")
agreements	id, author_id, agreed_fee, confirmed_on (this is a confirmed sale)
payments	id, agreement_id, amount, received_on, mode, reference
status is a restricted list: drafting, pending_submission, submitted, under_review, accepted, rejected.
Pending balance is not stored. It is agreed_fee − SUM(payments.amount), calculated by a view, so it cannot drift out of sync.
Money uses NUMERIC(12,2); payments are never overwritten, only added (corrections are new rows), which gives an audit trail.
3.4 Automation
Payment calculations: a database view or trigger recalculates balances and collection rate whenever a payment is inserted. A nightly job refreshes monthly summaries.
Reminders: a scheduler (cron, Celery or a managed scheduler) finds authors with a pending balance past an agreed date and sends a message through Gmail or WhatsApp using an approved template. It records every reminder sent to avoid duplicates and sets a minimum gap between reminders.
Manuscript updates: when a paper's status changes (manually or via an incoming webhook or email), the system writes a paper_status_history row, refreshes the dashboard and notifies the author. Accepted and rejected decisions can also trigger the next step, such as a final-payment reminder.
Failures: jobs retry with backoff and alert an admin if they keep failing.
3.5 Integrations and AI agents
Tool	How it would connect
Google Sheets	Google Sheets API with a service account. Two-way: import author and payment rows from a sheet, export dashboard summaries back. Validate every imported row before saving.
Excel	Upload and download .xlsx / .csv through the API (import wizard with a preview and error report).
Gmail	Gmail API (OAuth) to send reminders and read replies or journal decision emails.
WhatsApp	WhatsApp Business Cloud API with pre-approved message templates and opt-in recorded per author.
Other APIs	Webhooks from payment gateways (confirm a payment automatically) and journal or submission systems (status updates).
AI agents	An agent with limited, logged tools: it reads status and payment data, drafts reminder messages, summarises weekly progress, reads a decision email and proposes a status change, and flags unusual payments. A human approves anything that is sent or changes money or status.
3.6 Security and deployment

Protecting data and credentials

Login with role-based access (admin, finance, editor, read-only)
Secrets (API keys, database password, OAuth tokens) in environment variables or a secrets manager; never in the repository
HTTPS everywhere; encryption at rest; regular encrypted backups
Input validation and parameterised queries to prevent injection; rate limiting on the API
Least-privilege database user and service accounts; audit log of who changed what
Minimise stored personal data (phone, email) and follow applicable data-protection rules

Deployment

Containerise with Docker; frontend on Vercel (or static hosting), API and PostgreSQL on a managed cloud service
CI/CD with GitHub Actions: run tests, build, deploy
Separate staging and production environments; monitoring and error alerts
3.7 Future development

Proposed next steps and features

Backend, database and login (replace the dummy data)
Create/edit screens for authors, papers and payments
Google Sheets and Excel import/export
Automated email and WhatsApp reminders
Status-change notifications and manuscript timeline per paper
AI assistant for weekly summaries and draft messages
Downloadable reports (PDF, Excel) and per-author statements
Role-based access and audit log

Estimated timeline (one developer, about 4 weeks)

Week	Work
1	Database design, backend API, summary calculations
2	Authentication, roles, create/edit screens, connect the dashboard to the API
3	Sheets/Excel import-export, Gmail and WhatsApp reminders, scheduled jobs
4	AI assistant, testing, security review, deployment and handover
