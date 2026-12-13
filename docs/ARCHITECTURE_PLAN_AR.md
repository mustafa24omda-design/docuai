# M.D AI Intelligence — Architecture & Execution Plan

## 1. Product direction

Evolve the existing Flask application in this repository into a web-based, multi-tenant analytics platform with two domain products sharing one secure data and AI foundation:

- **Business Intelligence:** sales, revenue, costs, inventory, customers, branches, and employee KPIs.
- **Football Intelligence:** clubs, teams, players, matches, event statistics, player/team performance, errors, and tactical indicators.
- **Shared AI layer:** natural-language analysis, anomaly detection, forecasting, explanations, and recommendations.
- **Existing document platform:** preserve document management, OCR, search, workflows, and Excel export as a supported module.

The product is an analytics platform, not a new programming language. Neuralese is not a project dependency.

## 2. Current repository baseline (reviewed)

The current `main` branch contains a Flask application centered on a large `app.py` (about 1,370 lines), OCR/document extraction, SQLite tables for companies/users/projects/documents/workflows, and an operational document analytics page.

Current strengths to preserve:
- Flask web application and existing routes.
- PDF/DOCX/TXT extraction and Arabic/English OCR support.
- Existing company/user roles, project/document records, audit trail, notifications, and exports.
- Docker deployment foundation.

Current gaps to address:
- Business analytics are not yet a complete sales/revenue/cost engine.
- No football data model or football analytics engine exists yet.
- Most application logic and HTML are embedded in one Python file.
- SQLite is suitable for local development/demo, but PostgreSQL is preferred for production multi-tenant use.
- Add automated tests, migrations, explicit tenant scoping, secure configuration, and durable object storage before commercial rollout.

Do not delete or replace the current `app.py` during the first migration steps. Keep the existing app runnable until the modular replacement passes regression tests.

## 3. Target repository structure

```text
docuai/
├── app.py                         # compatibility entry point during migration
├── wsgi.py                        # production WSGI entry point
├── config.py
├── requirements.txt
├── Dockerfile
├── .env.example
├── README.md
├── app_core/
│   ├── __init__.py                # application factory
│   ├── extensions.py              # db, migration, login, cache
│   ├── security.py                # authentication and password policy
│   ├── permissions.py             # role and permission checks
│   ├── tenant.py                  # tenant context and isolation
│   ├── audit.py
│   └── errors.py
├── modules/
│   ├── auth/
│   ├── tenants/
│   ├── data_hub/
│   │   ├── upload.py
│   │   ├── readers/
│   │   ├── profiling.py
│   │   ├── cleaning.py
│   │   ├── validation.py
│   │   └── mapping.py
│   ├── business/
│   │   ├── routes.py
│   │   ├── sales_engine.py
│   │   ├── revenue_engine.py
│   │   ├── cost_engine.py
│   │   ├── inventory_engine.py
│   │   ├── customer_engine.py
│   │   ├── employee_kpis.py
│   │   └── forecasting.py
│   ├── football/
│   │   ├── routes.py
│   │   ├── clubs.py
│   │   ├── teams.py
│   │   ├── players.py
│   │   ├── matches.py
│   │   ├── event_metrics.py
│   │   ├── passing.py
│   │   ├── shooting.py
│   │   ├── defending.py
│   │   ├── player_rating.py
│   │   ├── error_detection.py
│   │   └── video/
│   ├── ai/
│   │   ├── analyst.py
│   │   ├── anomaly_detection.py
│   │   ├── forecasting.py
│   │   ├── recommendations.py
│   │   ├── retrieval.py
│   │   └── agents.py
│   ├── documents/                  # migrate existing OCR/document functions here
│   ├── reporting/
│   └── admin/
├── database/
│   ├── models/
│   ├── repositories/
│   └── migrations/
├── templates/
│   ├── layouts/
│   ├── dashboard/
│   ├── business/
│   ├── football/
│   ├── ai/
│   └── reports/
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── storage/                        # local development only; not source-controlled
└── docs/
    ├── ARCHITECTURE_PLAN_AR.md
    └── DATA_DICTIONARY.md
```

## 4. Architecture principles

1. **Modular monolith first:** one deployable web application with well-separated modules. Avoid premature microservices.
2. **Shared platform, separate domains:** business and football use common authentication, tenant isolation, data ingestion, reporting, and AI interfaces, but keep domain calculations separate.
3. **Data provenance:** every KPI and AI finding should link to its source file, imported dataset, match, event, or record.
4. **Explainable results:** display formulas, filters, sample size, data coverage, and confidence/limitations. Do not present a model estimate as a fact.
5. **Tenant isolation:** every business-owned record must be scoped by tenant/company. Add cross-tenant access tests.
6. **Reproducible analysis:** store dataset version, selected date range, metric definitions, and model version for each report.
7. **Human review:** flag questionable records and allow corrections; do not silently rewrite source data.

## 5. Data ingestion and quality pipeline

All sources follow this pipeline:

`Upload / API / Database → File & Schema Detection → Preview → Column Mapping → Validation → Cleaning → Dataset Version → Domain Engine → Dashboard / Report / AI`

Initial formats:
- CSV and XLSX for business and football event data.
- PDF and DOCX for existing document/OCR module and later supported structured reports.
- JSON/API integrations after the core import pipeline is stable.
- Video analysis is a later phase and requires suitable match footage, player/event tracking, and validation; ordinary video alone does not guarantee reliable player identity or tactical metrics.

Quality checks:
- Missing values, duplicate rows, invalid dates, negative or impossible quantities.
- Currency, timezone, unit, and percentage normalization.
- Referential integrity (player/team/match IDs; product/branch/customer IDs).
- Outlier flags and reconciliation totals.
- Import error report with row number, field, reason, and suggested correction.

## 6. Business Intelligence domain

Initial canonical entities:
- tenants, business_units, branches, products, categories, customers, employees
- sales, sale_items, returns, expenses, inventory_movements, suppliers
- imported_datasets, dataset_versions, column_mappings, data_quality_issues
- metric_definitions, analysis_runs, forecasts, alerts, reports

Core KPIs:
- Gross sales, net sales, returns, discounts, tax, cost of goods sold, gross profit, gross margin.
- Average order value, units sold, repeat customer rate, customer concentration.
- Stock on hand, stock turnover, days of inventory, low-stock alerts.
- Branch and employee performance with comparable date ranges.

Important calculation rules:
- Keep revenue, tax, discounts, returns, and costs as separate fields.
- Do not treat cash collected as revenue without a defined accounting basis.
- Do not label gross profit as net profit unless operating expenses and other required costs are included.
- Support configurable currency and tax treatment; do not hard-code VAT assumptions.

## 7. Football Intelligence domain

Initial canonical entities:
- clubs, teams, competitions, seasons, venues
- players, player_team_memberships, matches, lineups, substitutions
- match_events, player_match_stats, team_match_stats
- metric_definitions, player_ratings, performance_flags, analysis_runs

Start with structured event/statistics data (CSV/XLSX/API). Define metric formulas and data-source requirements before building ratings.

Initial player/team indicators:
- Minutes played, goals, assists, shots, shots on target, xG (only when supplied or calculated from a validated shot model).
- Pass attempts/completions and pass completion rate.
- Tackles, interceptions, clearances, blocks, duels, fouls, cards.
- Turnovers/possession losses, progressive passes/carries where the data supports them.
- Team possession, shots, chances, defensive actions, and match trends.

Error taxonomy must distinguish:
- Passing error / possession loss.
- Defensive positioning or marking error.
- Failed clearance / missed interception.
- Shot/decision error only when event data supports the classification.
- Goalkeeper error only with a documented coding rule.

Do not score a player from raw totals alone. Normalize for minutes, position, role, match context, and opportunity where possible. Show the formula and data coverage beside every composite rating. Avoid comparing goalkeepers, defenders, midfielders, and forwards using one unadjusted score.

Video phase:
- Begin only after event-data analytics works.
- Use computer vision for pitch/player detection and tracking, with manual review and calibration.
- Treat identity matching, occlusion, camera angle, and tracking confidence as explicit limitations.
- Do not claim precise distance, speed, or positioning without calibrated tracking data.

## 8. Shared AI layer

AI should sit above validated domain services, not replace them.

- Natural-language question → identify tenant, domain, dataset, filters → call approved metric functions → produce answer with source references.
- Anomaly detection: flag unusual values for human review, with baseline and reason.
- Forecasting: backtest against historical periods and show error metrics.
- Recommendations: tie each suggestion to observed evidence and expected impact; label assumptions.
- Retrieval/embeddings: index authorized business documents and reports with tenant-level access controls.
- AI agents: read-only analysis first. Any write/action requires explicit permission and audit logging.

## 9. Web application navigation

- Overview
- Data Hub
- Business Intelligence
  - Sales, Revenue & Margin, Expenses, Inventory, Customers, Branches, Employees
- Football Intelligence
  - Clubs, Teams, Players, Matches, Player Comparison, Team Analysis, Errors & Trends
- AI Analyst
- Reports & Exports
- Document Management (existing)
- Users, Roles & Tenant Settings
- Audit & Data Quality

Arabic and English UI, responsive web layout, and light/dark themes should be retained or introduced without duplicating domain logic.

## 10. Database and security migration

- Preserve current SQLite data and existing document tables.
- Introduce SQLAlchemy models and Alembic/Flask-Migrate incrementally.
- Add PostgreSQL support before production multi-tenant launch.
- Add tenant_id/company_id consistently to every new domain table and enforce it in repository/service queries.
- Store uploaded files in object storage for production; local disk only for development.
- Use environment variables for secrets; never commit API keys or production passwords.
- Replace the current demo administrator credential flow with a forced password change / secure bootstrap process.
- Add CSRF protection, secure session cookies, upload size/type limits, safe filenames, rate limiting, and authorization checks.
- Back up database and uploaded data; document restore testing.

## 11. Delivery roadmap and acceptance criteria

### Phase 0 — Stabilize and protect existing app
- Tag/backup the current working version.
- Add smoke tests for login, document upload, OCR, download, projects, and analytics.
- Move configuration/secrets out of source code.
- Confirm the actual deployment entry point and persistent storage settings.
**Acceptance:** current document workflows continue to work and existing data remains intact.

### Phase 1 — Modular foundation
- Introduce application factory and blueprints.
- Extract authentication, tenant, document, and reporting services.
- Add migration framework and database repository layer.
- Add tenant-isolation tests.
**Acceptance:** old URLs remain available and the modular app passes regression tests.

### Phase 2 — Data Hub
- CSV/XLSX upload, preview, mapping, validation, cleaning, and dataset versioning.
- Import history and downloadable error report.
**Acceptance:** a user can import a sample dataset, correct errors, and reproduce the same result.

### Phase 3 — Business Intelligence MVP
- Sales, returns, discounts, tax, costs, gross profit/margin, branch and product analysis.
- Date filters, charts, comparison periods, Excel/PDF reports.
**Acceptance:** totals reconcile to the imported source and KPI formulas are documented.

### Phase 4 — Football Intelligence MVP
- Clubs, teams, players, matches, event imports, player profiles and comparisons.
- Position-aware performance indicators and transparent error taxonomy.
**Acceptance:** metrics match a manually verified sample match and ratings show their formula and coverage.

### Phase 5 — AI Analyst and predictive layer
- Natural-language analytics, anomaly flags, forecasting and evidence-backed recommendations.
- Model evaluation and audit trail.
**Acceptance:** AI answers use verified metric results and cite the underlying dataset/time period.

### Phase 6 — Production SaaS
- PostgreSQL, object storage, subscription/billing integration, tenant administration, monitoring, backups, and API.
**Acceptance:** tenant isolation, restore test, security checks, and load tests pass before paid rollout.

### Phase 7 — Video analytics
- Tracking pipeline, pitch calibration, event tagging, player tracking, and review tools.
**Acceptance:** validated against manually annotated clips with documented accuracy and limitations.

## 12. First implementation sequence

1. Confirm the current Render service entry point and whether the deployed app is `app.py` or `app_ocr.py`.
2. Add smoke tests and a protected migration branch before touching the existing production path.
3. Extract the Flask application factory and existing modules without changing behavior.
4. Add the Data Hub and canonical dataset model.
5. Build Business Intelligence and Football Intelligence as separate blueprints and services.
6. Connect the shared AI Analyst only after the domain calculations are tested.

## 13. Initial test datasets

Use synthetic/demo data first:
- Business: daily sales, sale items, returns, products, branches, expenses, and stock movements.
- Football: one complete sample match with lineups, minutes, passes, shots, tackles, interceptions, fouls, and event timestamps.

Clearly mark synthetic data as demo data. Do not mix it with real customer or club data.
