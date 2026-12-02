# Cloud Risk Assessment Model (Microsoft MSBA Capstone)

## Overview
End-to-end vendor cybersecurity risk scoring for a cloud-adoption use case: collect open-source security data on third-party cloud services, engineer service-level risk features, score every service with a supervised model plus an unsupervised anomaly detector, and surface the results in an interactive Power BI dashboard.

This was a team capstone for the University of Washington Foster School of Business MSBA program, sponsored by Microsoft. It used only publicly available data (no vendor-internal telemetry), so scores are reproducible and explainable to procurement, security operations and engineering stakeholders.

## Business problem
Rapid cloud and SaaS adoption leaves organizations exposed to security and governance risk from vendors they do not control. Traditional vendor risk assessments are manual, subjective and hard to compare across vendors.

The central question:

**Can public vulnerability, exploit, incident and repository-health data be turned into a transparent, configurable risk score that ranks services consistently and flags unusual ones?**

## Objectives
- Build an automated pipeline that collects public security signals per cloud service
- Engineer service-level features across six risk categories
- Let each security team set its own category weights, high-risk thresholds and risk bands without code changes
- Benchmark five models and run two in parallel: a supervised scorer for known risk patterns and an unsupervised detector for unusual ones
- Deliver scores and drill-downs in Power BI

## Data
Data was collected from public APIs and web sources into Azure MySQL (structured) and ChromaDB (unstructured text).

| Source | What it provides |
|---|---|
| NIST NVD | CVE records, CVSS v3 scores, CWE IDs |
| GitHub Advisory Database (GHSA) | Package-level advisories and advisory text |
| OSV.dev + FIRST.org | Open-source package vulnerabilities, EPSS exploit probabilities |
| CISA KEV | Known actively exploited vulnerabilities |
| Statuspage.io, AWS Health, Azure RSS, GCP status | Incident history, severity, duration |
| GitHub API | Commits, contributors, open and security issues, release age, `SECURITY.md` |
| Vendor trust centers and docs | SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, FedRAMP mentions and security documentation |

The modeling notebook reads four Azure MySQL tables:

| Table | Rows | Contents |
|---|---|---|
| `vulnerabilities` | ~33K | CVE/CWE, CVSS v3, EPSS, KEV flag, ecosystem |
| `service_incidents` | 263 | Severity, status, downtime (8 services have history) |
| `repo_health` | 24 | Repository activity and security hygiene snapshots |
| `services` | rebuilt | Empty in production, so rebuilt from distinct service names in `vulnerabilities` (2,733 services) |

The data is not included in this repository. The collection pipeline is in the team repository (see Project files), and database credentials must be supplied by you.

## Approach
1. **Collection**: Container-based collectors for NVD, GHSA, OSV, KEV, status pages, docs and trust centers, covering 33 canonical cloud vendors (CRM/SaaS, cloud infrastructure, security tools, data/AI, developer tools).
2. **EDA**: CVSS and severity distributions, CWE and KEV concentration, text word clouds. Nearly 80% of vulnerabilities fall in the medium-to-high range, and XSS and SQL injection dominate CWE counts.
3. **Feature engineering**: Aggregate to one row per service across six categories: vulnerability severity, vulnerability volume, active exploitation, incident history, repository health and the 20 most frequent CWE attack types (one-hot). Derived features include `vuln_density` and `patch_debt` (days since last release × open security issues).
4. **Configurable risk label**: A service is `high_risk = 1` if **any** threshold is crossed (defaults: mean CVSS ≥ 7.0, KEV count ≥ 1, mean EPSS ≥ 0.10, incidents ≥ 3).
5. **Leakage control**: Features used to define the label (and anything derived from them) are removed before training. Eight features were dropped, including `mean_cvss`, `exploit_count`, `mean_epss` and `incident_count`.
6. **Weighted features**: Each feature is scaled by its category weight (defaults 40 / 25 / 15 / 10 / 5 / 5%) so the models treat higher-weight categories as stronger signal.
7. **Modeling**: Stratified train/test split with 5-fold CV AUC as the primary selection metric. Compared logistic regression, random forest, XGBoost, a neural network and Isolation Forest.
8. **Delivery**: Scores, anomaly flags and the active configuration are exported to Power BI, with a notebook drill-down that breaks a single service's score into weighted categories and top risk drivers.

### Companion platform: VulnIQ scoring pipeline
The team also built a separate data platform (collectors → MySQL/ChromaDB → ETL → scoring → Power BI) that computes a 0–100 composite score per vendor:

```
raw_score = (W_security × security_posture + W_maturity × operational_maturity
           + W_reliability × reliability + W_governance × governance) × 100
final     = raw_score × Π(1 − control_discount)   (× 0.75 if data is insufficient)
```

Default weights are 40 / 25 / 20 / 15%. An Org Security Posture Config (OSPC) file shifts weights for regulatory frameworks (PCI-DSS, FedRAMP, HIPAA, GDPR, SOC 2, ISO 27001) and applies discounts for compensating controls such as MFA or a WAF. NLP features (keyword density in documentation, VADER sentiment on incident postmortems) feed the governance dimension.

## Final outcomes
- **Working end-to-end pipeline:** Live Azure MySQL ingestion through feature engineering, model training and a Power BI scorecard, scoring 2,733 services built from 33,000+ CVE records.
- **Model selection:** XGBoost and Random Forest tie on 5-fold CV AUC (~0.71 each), well ahead of logistic regression (~0.60) and the neural network (~0.56). XGBoost is selected for feature-importance interpretability and SHAP compatibility. The XGBoost test run reached ~0.71 AUC, ~0.72 precision and ~0.87 recall on the high-risk class.
- **What drives risk:** Cross-Site Scripting is the largest single driver (~21% of XGBoost gain), followed by OS command injection and total vulnerability count. Injection-type CWEs stack near the top, consistent with a web-facing vendor population.
- **Parallel anomaly detection:** Isolation Forest scores how statistically unusual a service's attribute mix is, independent of the threshold label (46 services flagged in the dashboard).
- **Configurable by design:** Category weights, label thresholds and risk bands are Power BI parameters (`W_*`, `T_*`). Changing one and refreshing re-runs the Python model.
- **Drill-down:** A per-service breakdown shows weighted category scores and the top ten risk drivers (for example, the Salesforce profile in the notebook).
- **Deployable pipeline:** The companion platform runs all collectors, ETL and scoring from a single Docker image selected by an environment variable.

Figures come from the executed notebook and the capstone presentation. Re-run the notebook to reproduce on your own data snapshot; counts differ slightly between the notebook (2,733 services) and earlier presentation slides because the database was refreshed.

### Limitations
- **Moderate predictive power:** CV AUC of ~0.71 is a useful ranking signal, not a precise classifier. The label is threshold-derived, so the model learns to approximate rules from correlated features rather than ground-truth breach outcomes.
- **Sparse supporting data:** Only 8 services have incident history and 24 have repository snapshots, so most services default to zero for those categories.
- **Band collapse:** The heavily regularized logistic regression used for banding clusters scores mid-range, so 2,711 of 2,733 services land in "Medium" (19 High, 3 Low). Bands need recalibration before they are used for decisions.
- **Dataset-relative encodings:** Only the top 20 CWEs are encoded, so rare but dangerous classes (for example Use After Free) can be excluded. Anomaly scores are relative to the population being scored.
- **No temporal modeling or live feeds:** All history is weighted equally, and KEV/EPSS are only as current as the last database refresh. (The companion platform applies temporal decay in its ETL.)
- **Power BI export:** The Power BI script exports `lr_risk_score` and `anomaly_score`. `xgb_risk_score` is computed in the notebook only.

## Tech stack
Python · pandas · NumPy · scikit-learn · XGBoost · Isolation Forest · Power BI (Python scripting, M parameters) · Azure Database for MySQL · ChromaDB · Azure Container Apps / Container Instances · Docker · Bicep · NLTK/VADER · NVD, GHSA, OSV, EPSS and CISA KEV APIs

## Project files (this repository)
| File | Description |
|---|---|
| `CloudRisk_Model.ipynb` | Main pipeline: config, feature engineering, five-model benchmark, scoring, drill-down |
| `cloudrisk_model.py` | Script export of the notebook |
| `cloud_risk_model_powerbi.py` | Power BI version: receives tables from Power BI and returns the scored `dataset` |
| `MSFT Cloud - Risk Score Dashboard.pbix` | Power BI dashboard (data overview and risk model scorecard) |
| `Cloud Risk Assessment Capstone Presentation.pdf` | Final presentation |
| `MidpointPresentation-MSFT-Cloud.pdf` | Midpoint presentation: scope, data sources, EDA |
| `PROJECT_STATUS.pdf` | Pipeline reference: schema, scoring model, OSPC, setup guide |

The collection and scoring pipeline (collectors, ETL, Docker, Bicep) lives in the team repository: [capstone-cloudrisk](https://github.com/NeMuTaNK/capstone-cloudrisk).

## Running the project

**Notebook (Colab or local)**
1. Install dependencies: `pip install xgboost scikit-learn pandas numpy matplotlib pymysql sqlalchemy`
2. Replace the database connection in Section 1 with your own connection string. Load it from an environment variable rather than hardcoding credentials.
3. Run the configuration cell (weights, thresholds, risk bands), then the remaining cells in order.

**Power BI**
1. Load the `Vulnerabilities`, `RepoHealth` and `ServiceIncidents` tables.
2. Create parameters `W_VulnSeverity`, `W_VulnVolume`, `W_ActiveExploit`, `W_IncidentHistory`, `W_RepoHealth`, `W_CWE` and `T_CVSSMin`, `T_KEVMin`, `T_EPSSMin`, `T_IncidentMin`.
3. Paste `cloud_risk_model_powerbi.py` into a blank query via Advanced Editor (not "Get data → Python script") so Power BI passes the tables in as DataFrames.
4. Change any parameter under Transform data → Manage Parameters and Apply to re-score.

## Future work
- Nightly scheduled runs writing scores back to MySQL for automatic Power BI refresh
- SHAP explanations per service
- Time-decay weighting for incidents and CVEs
- Curated high-severity CWE list in addition to the top-20 frequency cut
- Larger training population with more incident history; recalibrated risk bands and anomaly scores
- Alerting on new KEV matches and high-risk score changes

## Team
UW Foster School of Business MSBA capstone, sponsored by Microsoft
