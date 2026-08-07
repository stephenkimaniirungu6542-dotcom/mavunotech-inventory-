# 📦 Mavunotech Inventory Management System

A full-stack web application for tracking inventory, sales, and suppliers in real time — built to replace spreadsheet-based stock management with a proper, auditable system.

> 🔒 **Note:** This repository is a project showcase. The full source code lives in a private repository. This README documents the system design, features, and engineering decisions. Reach out if you'd like a walkthrough or access to the codebase.

---

## 🧩 The Problem

Many small and mid-sized businesses manage inventory using spreadsheets, notebooks, or nothing at all. This creates real, costly problems:

- No real-time visibility into stock levels — products run out before anyone notices, or overstock ties up working capital
- No structured audit trail linking sales to stock movements, so shrinkage and errors are hard to trace
- No centralized supplier or purchasing history, making supplier performance a guessing game
- Reporting (what's selling, what's not, what's low) requires manually digging through files rather than a live dashboard

**Mavunotech Inventory** solves this with a single web application that centralizes products, stock, sales, and suppliers behind role-based access, with built-in reporting.

---

## ✨ Key Features

| Area | What it does |
|---|---|
| **Authentication** | Secure login with hashed passwords (scrypt), session-based auth, role-based access control (Admin vs Staff) |
| **Product Management** | Add, edit, and categorize products; track SKUs, pricing, and stock thresholds |
| **Stock Transactions** | Log every stock movement (received, sold, adjusted) with a full transaction history per product |
| **Sales Recording** | Record sales with itemized line items, automatically decrementing stock on each sale |
| **Supplier Management** | Track suppliers and link purchases/stock-in events to specific suppliers |
| **Reporting Dashboards** | Live SQL-backed views: inventory valuation, low-stock alerts, daily sales summaries, top-selling products, and supplier performance |
| **Account Controls** | Admins can activate/deactivate staff accounts without deleting historical records |

---

## 🏗️ System Architecture

**Backend:** Python, Flask (application factory pattern with Blueprints for modular routing — separate modules for auth, products, sales, suppliers, and dashboard/reporting)

**Database:** MySQL, accessed via SQLAlchemy ORM. Schema includes normalized tables for users, categories, products, suppliers, sales, sale line items, and stock transactions, plus **SQL views** for reporting (e.g. `vw_inventory_valuation`, `vw_low_stock`, `vw_sales_summary_daily`, `vw_top_selling_products`, `vw_supplier_performance`) — pushing aggregation logic to the database layer instead of application code.

**Authentication:** Flask-Login for session management, Werkzeug's `scrypt`-based password hashing for credential storage — no plaintext or reversible password storage anywhere in the system.

**Deployment:** Deployed on Railway with a Python buildpack (Railpack), served in production via Gunicorn, with the MySQL instance running as a separate managed Railway service. Environment-based configuration (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `SECRET_KEY`) keeps credentials out of source control.

**Frontend:** Server-rendered templates (Jinja2) with a clean, responsive UI for the login, dashboard, and management screens.

---

## 🔍 Engineering Highlights

A few real problems solved during development, beyond basic CRUD:

- **Database routing bug:** A schema script's embedded `USE` statement silently redirected table creation into a different database than the one the app was configured to read from — diagnosed by comparing `SHOW DATABASES` and `SHOW TABLES` output across both databases, then resolved by aligning the app's `DB_NAME` environment variable to the correct target.
- **Shell-escaping data corruption:** A password hash inserted via a Windows PowerShell one-liner was silently truncated because PowerShell interprets `$` as the start of variable interpolation inside double-quoted strings — the stored hash was cut short, causing every login attempt to fail with no server-side error. Root-caused by inspecting the raw stored value directly in the database, then fixed by writing the SQL to a file and piping it into the MySQL client instead of passing it inline, avoiding shell interpolation entirely.
- **Environment debugging:** Used Railway's deployment console to run the app's own Python/Flask shell context directly against the production database — querying the ORM layer live to confirm exactly where a failure was occurring (query returning no rows vs. hash comparison failing), rather than guessing from logs alone.

---

## 🛠️ Tech Stack Summary

`Python` · `Flask` · `SQLAlchemy` · `MySQL` · `Flask-Login` · `Werkzeug (scrypt password hashing)` · `Gunicorn` · `Jinja2` · `Railway (deployment & CI/CD)`

---

## 👤 About the Developer

**Stephen Kimani** is a CPA(K)-qualified accountant with hands-on experience in the financial services sector, spanning commercial banking-adjacent operations and SACCO back-office accounting, with strong grounding in payables processing, supplier and control account reconciliation, statutory payments, and month-end close support.

Skilled in verifying and processing payment requests and supplier obligations within set deadlines, reconciling control and supplier accounts to resolve open items, and maintaining accurate, audit-ready general ledger records for internal and external audit review. Experienced in computing and remitting statutory payments including PAYE, VAT, and Withholding Tax within deadlines, monitoring internal controls to prevent irregular or wasteful expenditure, and preparing cash flow and management reports that support treasury and leadership decisions.

Proficient in SAGE, Excel (Advanced), Power BI, and SQL, with working knowledge of QuickBooks — and now extending that skill set into full-stack software engineering and data science, currently pursuing ACCA at Strategic Professional level (expected August 2027) and an MSc in Data Science and Machine Learning (Moringa School).

This project reflects a deliberate bridge between two skill sets: understanding the real financial and operational pain that inventory mismanagement causes in a business, and being able to build the system that solves it end-to-end — schema design, backend logic, authentication, deployment, and production debugging..
🔗(https://www.linkedin.com/in/stephen-kimani-cpa-k-5240ab233?utm_source=share_via&utm_content=profile&utm_medium=member_android)
📧 stephenkimaniirungu6542@gmail.com

---

## 📸 Screenshots

*(Add screenshots here: login page, dashboard, product list, reports view)*

```
[ screenshot placeholder ]
[ screenshot placeholder ]
```

---

## 🌐 Live Demo

A live demo may be available on request — reach out via LinkedIn or email above.
