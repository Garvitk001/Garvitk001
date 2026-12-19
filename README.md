# Garvit Khuteta

**Data, Applied ML & Grounded AI Systems** — building end-to-end analytics platforms, calibrated risk models, and tested decision applications on real multi-million-row datasets.

B.Tech in Artificial Intelligence & Data Science (2027 Batch) · Arya College of Engineering & IT (CGPA: 8.33) · India · Open to entry-level full-time roles & immediate joining

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/garvit-khuteta)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:garvit2005k@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-475569?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Garvitk001)

---

## Featured Systems

### MarginLens — Profit Leakage, Experimentation & Grounded Root-Cause Platform

[![Live App](https://img.shields.io/badge/Live%20App-059669?style=flat-square&logo=vercel&logoColor=white)](https://margin-lens-nine.vercel.app)
[![Repository](https://img.shields.io/badge/GitHub%20Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/MarginLens)

- **Multi-domain warehouse at scale:** Ingested 6 real e-commerce, clickstream, logistics, and RCT datasets (~18M+ raw rows) into isolated DuckDB/Parquet schemas with runtime cross-schema isolation guards (`assert_no_cross_schema_sql`) and `14.0x–74.0x` mart query speedups.
- **Experimentation & causal rigor:** Implemented 6-gate A/B validation, CUPED variance reduction (`-51.21%` on repeat-buyer spend), and DR-Learner promo uplift on 250K ad records (`AUUC = 0.09350`, `+7.37σ`, placebo passed) while honestly flagging `-0.79σ` where CATE is near-constant.
- **Grounded AI explanations:** Exact `Rate + Mix + Interaction` decomposition (`0.0000 bps` reconciliation error) paired with a verifier that rejects invented numbers, entity swaps, and stale filters; backed by a 24-test suite and GitHub Actions CI.

### CreditPulse — Retail Credit Risk & PD-Cutoff Decision Workbench

[![Live Web App](https://img.shields.io/badge/Live%20Web%20App-059669?style=flat-square&logo=vercel&logoColor=white)](https://credit-pulse-tawny.vercel.app)
[![Streamlit Workbench](https://img.shields.io/badge/Streamlit%20App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://creditpulseapp.streamlit.app/)
[![Repository](https://img.shields.io/badge/GitHub%20Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/CreditPulse)

- **Relational data engineering:** Processed the Home Credit dataset (`307,511` applications, `19.47M` raw rows across 4 tables) in ~20s via vectorized DuckDB SQL with verified 1:1 grain integrity (`0` duplicate keys) and explicit sentinel/missing-history handling.
- **Calibrated holdout performance (`n = 46,127`):** Champion LightGBM with 5-fold CV Platt calibration achieved `AUC 0.7802`, `Gini 0.5604`, `KS 0.4335`, `Brier 0.06632` (`8.028%` mean PD vs. `8.073%` observed); top-20% captures `56.34%` of defaults (`3.59x` decile-1 lift).
- **Production posture:** Exported native model artifacts without `pickle.load` in the serving API (`0.0` online-vs-batch parity diff), added automated tests and CI, and documented modeling limitations (no out-of-time split, reject inference, proxy features).

### MarketMind AI — Retail Sales Intelligence & Demand Forecasting

[![Live App](https://img.shields.io/badge/Live%20App-059669?style=flat-square&logo=vercel&logoColor=white)](https://market-mind-ai-sales.vercel.app)
[![Repository](https://img.shields.io/badge/GitHub%20Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/MarketMind-AI-Sales)

- Full-stack retail analytics platform covering multi-store sales monitoring, time-series demand forecasting, churn-risk detection, and natural-language query workflows.
- Backed by an automated test suite covering auth, RBAC, forecasting, churn, anomaly detection, file-upload safety, rate limiting, and model monitoring.

### Sports Analytics & Prediction Platform

[![Live App](https://img.shields.io/badge/Streamlit%20App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://ipl-2026-pro.streamlit.app/)
[![Repository](https://img.shields.io/badge/GitHub%20Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/ipl-intelligence-predictor-platform)

- Phase-specific win-probability models spanning Powerplay, Middle, and Death overs driven by streaming ball-by-ball cricket telemetry.
- Adds context-aware live match commentary and constraint-based 11-player lineup optimization on top of real-time match state.

---

## Core Stack

**ML, Statistics & AI**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2563EB?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-0F766E?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-4F6BED?style=for-the-badge&logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-1E40AF?style=for-the-badge)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

**Data & Analytics**  
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-005F8C?style=for-the-badge&logo=sqlite&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-4338CA?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**APIs, Web & Testing**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-475569?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0284C7?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

## More Shipped Work

| Project | Summary | Links |
| :--- | :--- | :--- |
| **expenseflow-analytics** | Multi-tenant corporate expense & spend analytics platform with 4-tier RBAC, isolated per-organization databases, automated policy checks, and budget-vs-actual dashboards. | [![Repo](https://img.shields.io/badge/Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/expenseflow-analytics) |
| **atlantic-france-analytics** | Business intelligence dashboard analyzing 27,000+ playlist records for release strategy, explicit-content sensitivity, and single vs. album performance. | [![Live](https://img.shields.io/badge/Live-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://atlantic-france-analytics-4ypdl2xsqb8trh2j2vktyl.streamlit.app/) [![Repo](https://img.shields.io/badge/Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/atlantic-france-analytics) |
| **restaurant-analytics** | Geospatial dining market analysis with pricing-tier filters and predictive rating models. | [![Live](https://img.shields.io/badge/Live-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://restaurantanalytics.streamlit.app/) [![Repo](https://img.shields.io/badge/Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/restaurant-analytics) |
| **Accountant_Mis** | Statutory compliance and practice management system tracking GST, ITR, TDS, and ROC workflows with role-based sign-off pipelines. | [![Live](https://img.shields.io/badge/Live-059669?style=flat-square&logo=vercel&logoColor=white)](https://accountant-mis.vercel.app) [![Repo](https://img.shields.io/badge/Repo-475569?style=flat-square&logo=github&logoColor=white)](https://github.com/Garvitk001/Accountant_Mis) |

---

## How I Build

- **Live by default:** Every major project is publicly deployed so reviewers can test behavior directly rather than scrolling screenshots.
- **Verified over assumed:** CI checks, schema/grain invariants, probability calibration, placebo refutations, and runtime grounding checks catch silent failures before demo day.
- **Honest about limits:** Flagship repositories document modeled vs. observed figures, negative results, and where data assumptions stop.

---

## Foundations

[python-grind](https://github.com/Garvitk001/python-grind) · [sql-grind](https://github.com/Garvitk001/sql-grind) — structured drills covering OOP, core algorithms, relational modeling, joins, CTEs, and window functions.

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/garvit-khuteta)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:garvit2005k@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-475569?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Garvitk001)
