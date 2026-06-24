# Insurance Analytics Portfolio
### Raymond A. Ochonogor | MIS Analyst | [Email](mailto:azzyray7@gmail.com)

A three-project portfolio demonstrating data engineering, machine learning, and business intelligence skills applied to the commercial insurance industry.

Built to showcase analytical competency for data and analyst roles at insurance and risk management firms.

---

## Projects

### 1. Insurance Premium Dashboard (Power BI)
**`/powerbi_guide/`**

A 3-page Power BI dashboard providing executive-level visibility into a commercial insurance book of business.

**Covers:**
- Book of Business Overview (total written premium, loss ratios, geographic distribution)
- Renewal Pipeline (at-risk clients, days until expiration, renewal rate by segment)
- Claims & Loss Analysis (loss ratio by line of business, high-claim clients)

**Skills**: Power BI, DAX measures, data modeling, KPI design

---

### 2. Claims Data ETL Pipeline (Python + SQLite)
**`/notebooks/01_ETL_Pipeline.ipynb`**

An end-to-end ETL pipeline that ingests raw insurance policy data, applies data quality transformations, loads a clean dataset into a SQLite relational database, and produces business-ready summary statistics.

**Pipeline steps:**
- **Extract**: Load raw CSV and audit all data quality issues (nulls, casing, outliers)
- **Transform**: Resolve 30 nulls across 3 columns, standardize state codes, parse dates, cap loss ratio outliers, engineer 3 new features (`days_until_expiration`, `high_claim_flag`, `tenure_bucket`)
- **Load**: Write 500 rows × 17 columns to `insurance.db` SQLite, verify with 4 SQL queries
- **Summarize**: Portfolio KPIs, renewal rates by industry and tenure, top-state exposure, correlation matrix

**Skills**: Python (pandas, sqlite3, numpy), SQL, data cleaning, feature engineering, ETL design

---

### 3. Policy Renewal Predictor (Machine Learning)
**`/notebooks/02_Renewal_Predictor.ipynb`**

A machine learning model that predicts the likelihood of a commercial insurance client renewing their policy — enabling brokers to proactively prioritize retention outreach.

**Approach:**
- Exploratory analysis of key renewal drivers (premium increase, loss ratio, tenure)
- Logistic Regression and Random Forest classifiers
- Model evaluation via accuracy, AUC-ROC, and classification report
- Full portfolio scoring with risk flags (HIGH / MEDIUM / LOW)

**Results**: Random Forest achieved ~73% accuracy and 0.79 AUC-ROC

**Skills**: Python (scikit-learn, pandas, matplotlib, seaborn), ML modeling, feature engineering

---

## Dataset

All three projects share a single synthetic dataset of 500 commercial insurance policies, generated to reflect realistic distributions of:
- Lines of business (GL, Workers Comp, Commercial Auto, Property, Cyber)
- Industries (Manufacturing, Healthcare, Retail, Technology, Construction, Hospitality)
- Claims history, loss ratios, premium trends, and renewal outcomes

| File | Description |
|------|-------------|
| `data/insurance_raw.csv` | Raw data with intentional quality issues |
| `data/insurance_cleaned.csv` | Output of ETL pipeline |
| `data/insurance_scored.csv` | Cleaned data + ML renewal probability scores |

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/AzzyRay/insurance-analytics-portfolio.git
cd insurance-analytics-portfolio

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run notebooks in order
jupyter notebook notebooks/01_ETL_Pipeline.ipynb
jupyter notebook notebooks/02_Renewal_Predictor.ipynb

# 4. Load insurance_cleaned.csv into Power BI
# Follow the guide in /powerbi_guide/PowerBI_Dashboard_Guide.md
```

---

## Why This Matters for Insurance

Insurance brokers and analysts deal with these exact problems every day:
- **ETL**: Reconciling data across policy management systems, carrier portals, and client spreadsheets
- **Dashboards**: Giving leadership and clients visibility into portfolio performance
- **Renewal prediction**: Every brokerage wants to know which clients are flight risks before renewal season

These projects reflect that domain understanding, not just technical skill.
