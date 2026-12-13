# Hi, I'm Serhiy Onischenko 👋

**Junior Data Analyst · AI & automation** · Odesa region, Ukraine

I have 13 years of experience running a retail and manufacturing business. I built the accounting, reporting and automation for it myself, so I'm used to working with real data. Today I automate this work with **PostgreSQL + AI agents (Claude, MCP)**: the AI reads supplier invoices from photos, writes them to the database, checks them, and prepares payments and reports.

## 🛠 Tech stack
- **AI & automation:** Claude, MCP (Model Context Protocol), AI agents for business processes
- **SQL:** PostgreSQL, PL/pgSQL, BigQuery, CTE, window functions
- **BI:** Tableau, Power BI (Power Query, DAX), Looker Studio
- **Spreadsheets:** Google Sheets, Excel
- **Product analytics:** Amplitude, cohort & retention analysis
- **Python:** basics, Pandas, NumPy *(currently learning)*
- **Other:** Git/GitHub, 1C

## 🚀 Featured: AI-driven accounting automation *(real project)*
A live system for invoices, payments and debts of ~55 suppliers of two grocery stores. Claude is connected to PostgreSQL through MCP. It enters ~250 supplier invoices a week from photos and turns cash register sales into tax invoices for M.E.Doc. SQL logic calculates payment terms and debts and generates bank (Privat24) and 1C files.

**Results:**
- one staff position made unnecessary;
- supplier settlements take **3 hours less per day**;
- tax invoice work takes **6 days less per month**;
- errors that used to go unnoticed are now caught: wrong VAT rates, units and product codes (UKTZED); product names and the database are cleaner.

**How it is built:**
- **Database:** PostgreSQL 18, 13 schema migrations, 31 rule seed scripts; business logic in SQL views and PL/pgSQL functions (payment terms, FIFO allocation of payments, returns offset, payment audit before every payment run).
- **Rules in the database:** working rules for the AI live in a `rules` table, so behaviour changes without code changes; rules are switched off, never deleted.
- **AI + MCP:** Claude works with the database through MCP; own read-only MCP server in Python (FastMCP, Google OAuth, e-mail whitelist) for the store owner.
- **1C integration:** custom module (~2000 lines of BSL) that loads the invoice XLSX into 1C as a goods receipt: header autofill from the file name, counterparty matching by tax ID/name, XLSX reader without Excel (ZIP + XML), UKTZED codes — [`1c/invoice_import`](https://github.com/serhiyonischenko/settlements-db-public/tree/main/1c/invoice_import).
- **Safety:** least-privilege roles (read/write without DELETE, read-only for viewing), secrets only in `.env`, change log for every edit, daily `pg_dump` backups with a monthly restore test, acceptance tests in SQL, `main` branch protected (pull requests only).

👉 **[settlements-db-public](https://github.com/serhiyonischenko/settlements-db-public)** — anonymized public copy with demo data, schema, tests and a runnable demo. *(The production repository is private: real suppliers and amounts.)*

## 📊 Course projects
| Project | Tools | What it shows |
|---|---|---|
| [Retention Cohort Analysis](https://github.com/serhiyonischenko/retention-cohort-analysis) | PostgreSQL, Google Sheets | Promo vs organic user retention, data cleaning, business recommendations |
| [E-commerce Sales Dashboard](https://github.com/serhiyonischenko/ecommerce-sales-dashboard) | SQL, Looker Studio | Online + offline sales in one custom query, KPIs, cross-filtered revenue dashboard |
| [School Performance Report](https://github.com/serhiyonischenko/school-performance-powerbi) | Power BI, Power Query, DAX | Star schema, 14 custom + 2 quick DAX measures, drill-through, tooltip page, YTD and MoM analysis, 5-page report |
| [SaaS and Mobile Game Analytics](https://public.tableau.com/app/profile/.76438679/viz/HW14_17964124736500/Dashboard3) | Tableau Public | 4 dashboards: revenue by location and product, ARPPU and paid users (dual-axis), game activity heatmap, cohort table and New MRR (LOD FIXED, LOOKUP) |
| Onboarding Funnel, Engagement & Retention | Amplitude | Funnel by platform (iOS vs Android), daily conversion and time to convert, events per user, Day 0–30 retention, 2 dashboards |

## 🎓 Education
- Data Analyst, GoIT (2026)
- Accounting & VAT course, Genius.Space (2026)
- Master's degree, Aircraft Engine Manufacturing Technology, Kharkiv National Aerospace University (2012)

## 🌐 Languages
Ukrainian (native) · Russian (fluent) · English (Pre-Intermediate)

## 📫 Contact
serhiyonischenko@gmail.com · [LinkedIn](https://www.linkedin.com/in/serhiy-onischenko-67638576) · [Tableau Public](https://public.tableau.com/app/profile/.76438679/viz/HW14_17964124736500/Dashboard3)
