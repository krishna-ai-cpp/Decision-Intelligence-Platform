# Decision Intelligence Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn">
</p>

A full-stack **decision-intelligence web application**: upload a dataset, and the
platform walks it through preparation, exploration, cleaning, feature
engineering, model training & comparison, decision support, explainability,
alerts, and a final report — each stage as its own guided page in the browser.

## ✨ Features

- 🔐 Account registration/login with hashed passwords (`phase1_authentication`)
- 🗄️ MySQL-backed projects & results (Aiven-compatible remote config via `.env`)
- 📊 EDA, cleaning & feature-engineering pipeline steps
- 🤖 Model training & comparison — Logistic Regression, KNN, Decision Trees,
  Random Forest, Linear Regression, K-Means clustering
- 🧭 Decision-support views: recommendations, what-if prediction, explainability
- 🚨 Smart alerts, reports, settings & saved-projects management
- 📈 Visualizations throughout (matplotlib charts per phase)

## 🏗️ How it works

```
backend/phase1_authentication.py   → auth & sessions
backend/phase1_database.py         → schema creation / tables
backend/phase1_config.py           → DB config (env-driven, see .env.example)
backend/phase2.py … phase17.py     → the guided ML pipeline, one file per stage
templates/                         → one HTML page per stage (dashboard, EDA,
                                     clean, features, train, compare, decisions,
                                     recommend, whatif, explain, alerts, report…)
static/                            → CSS + JS
```

Pipeline story: **upload → profile → EDA → clean → features → train →
compare → decide → recommend → what-if → explain → alert → report.**

## 🚀 Quick start

```bash
git clone https://github.com/krishna-ai-cpp/Decision-Intelligence-Platform.git
cd Decision-Intelligence-Platform

python -m venv .venv
# Windows:  .venv\Scripts\activate      |      macOS/Linux: source .venv/bin/activate

pip install flask pandas numpy scikit-learn matplotlib joblib mysql-connector-python

cp .env.example .env   # then fill in DB_PASSWORD / FLASK_SECRET_KEY (never commit .env)
```

Then set your MySQL connection in `.env` (see `.env.example`), make sure
MySQL is reachable, and run the app entry point used by your deployment
(see `Deployment_Report.md`). Open the app in your browser and register an
account to start a project.

> First run auto-creates the database/tables via `phase1_database`.
> Folder note: run from the app root so `charts/`, `models/`, `reports/`,
> `uploads/` resolve correctly.

## 📄 Project documents

- [`Deployment_Report.md`](Deployment_Report.md) — deployment notes
- [`Recovery_Report.md`](Recovery_Report.md) — recovery notes

## 🛠️ Tech stack

Python 3.12 · Flask · MySQL (mysql-connector) · pandas · NumPy ·
scikit-learn · matplotlib · joblib · Werkzeug security

---

Built by [Krishna Agrawal](https://github.com/krishna-ai-cpp) · B.Tech AI, SRM University–AP

## Preview

<p>
  <img src="docs/preview/preview.png" width="49%" alt="Decision Intelligence — Prepare a dataset">
  <img src="docs/preview/demo.gif" width="49%" alt="Decision Intelligence — Compare model results">
</p>

<!-- Replace docs/preview/preview.png with a screenshot and docs/preview/demo.gif with a demo GIF. Keep these filenames to update the preview automatically. -->
