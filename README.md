# Analytics Portfolio

Welcome. This repository collects end-to-end analytics, machine learning, NLP, recommendation systems, pricing, and generative / retrieval work applied to realistic business problems: retention, targeting, support automation, e-commerce personalization, vendor risk, market strategy, price optimization, and conversational product discovery.

Each project lives in its own folder with a dedicated README, artifacts (where applicable), and reproducible notebooks or application code.

## About the portfolio
The work spans the full analytics lifecycle where it matters for hiring and collaboration:

- **Problem framing** — business objectives, constraints, and success metrics
- **Data engineering** — loading, cleaning, feature design, and train/validation discipline
- **Modeling** — classical ML, text pipelines, matrix factorization, demand estimation, and modern embedding-based retrieval
- **Interpretation** — lift curves, confusion matrices, feature importance, elasticities, scenario analysis, and qualitative review
- **Delivery** — Flask prototypes, Power BI dashboards, and deployment-oriented structure

If you are reviewing this for recruiting or collaboration, start with any project that aligns with your stack; each README summarizes methods, stack, and how to run or extend the work.

## Projects at a glance

| Project | Focus | Highlights |
|---|---|---|
| [Telecom Churn Prediction](https://github.com/SR160/analytics-portfolio/blob/main/Telecom%20Churn%20Prediction/README.md) | Classification, retention analytics | High-value customer definition, SMOTE, RFE + interpretable models, churn drivers |
| [Automatic Ticket Classification](https://github.com/SR160/analytics-portfolio/blob/main/Automatic%20Ticket%20Classification/README.md) | NLP, topic modeling, multi-class classification | NMF-derived labels → supervised routing (~93% test accuracy reported in notebook) |
| [H&M Customer Analytics](https://github.com/SR160/analytics-portfolio/blob/main/H&M%20Customer%20Analytics/README.md) | Customer analytics, CLV-style targeting, recsys | RFM, lift/gain, churn/value models, hybrid recommendations (MAP@12) |
| [Sentiment-Based Product Recommendation (Capstone)](https://github.com/SR160/analytics-portfolio/blob/main/Sentiment-Based%20Product%20Recommendation%20System%20%28Capstone%29/README.md) | NLP + collaborative filtering + web app | Sentiment model reranks CF candidates; Flask UI; Heroku-oriented layout |
| [Chatbot-Based Recommendation System (Fashion Search AI)](https://github.com/SR160/analytics-portfolio/blob/main/Chatbot-Based%20Recommendation%20System/README.md) | RAG, vector search, reranking | OpenAI embeddings, ChromaDB, cross-encoder rerank, generative answers |
| [Cloud Risk Assessment (Microsoft Capstone)](https://github.com/SR160/analytics-portfolio/blob/main/Cloud%20Risk%20Assessment%20%28Microsoft%20Capstone%29/README.md) | Vendor risk scoring, anomaly detection, Power BI | Open-source security data pipeline; 5-model benchmark; XGBoost + Isolation Forest; configurable weights and thresholds |
| [Airbnb Market & Guest Sentiment Analysis (California)](https://github.com/SR160/analytics-portfolio/blob/main/Airbnb%20Analysis%20%28California%29/README.md) | Market analytics, feature engineering, review sentiment | 64.9K listings and 3.67M reviews across 8 cities; host-behavior and amenity levers |
| [Nescafé Pricing Strategy](https://github.com/SR160/analytics-portfolio/blob/main/Nescafe%20Pricing%20Strategy/README.md) | Price elasticity, promotion ROI, scenario analysis | Log-log demand models; promo vs. cannibalization economics; margin-maximizing scenarios |

## Final outcomes (portfolio snapshot)

| Project | What shipped | Headline result |
|---|---|---|
| [Telecom Churn](https://github.com/SR160/analytics-portfolio/blob/main/Telecom%20Churn%20Prediction/README.md) | HVC-scoped churn pipeline + interpretable models | ~8.14% churn among high-value customers (notebook); risk ranking + drivers for retention |
| [Ticket classification](https://github.com/SR160/analytics-portfolio/blob/main/Automatic%20Ticket%20Classification/README.md) | NMF pseudo-labels → supervised routers | ~93% test accuracy (multi-class, notebook execution) |
| [H&M analytics](https://github.com/SR160/analytics-portfolio/blob/main/H&M%20Customer%20Analytics/README.md) | RFM, lift/gain, value/churn models, hybrid recsys | ~2× targeting lift; high-value model ~93% acc / ~98% ROC-AUC; MAP@12 ≈ 0.20 |
| [Sentiment recommendations](https://github.com/SR160/analytics-portfolio/blob/main/Sentiment-Based%20Product%20Recommendation%20System%20%28Capstone%29/README.md) | Sentiment + CF + Flask demo | Best sentiment run ~89% accuracy; user-based CF RMSE 2.46 vs item 3.58; top-5 reranked recommendations |
| [Fashion Search AI](https://github.com/SR160/analytics-portfolio/blob/main/Chatbot-Based%20Recommendation%20System/README.md) | Embeddings + ChromaDB + rerank + RAG answers | End-to-end semantic catalog Q&A with images (API-dependent quality) |
| [Cloud Risk Assessment](https://github.com/SR160/analytics-portfolio/blob/main/Microsoft%20Cloud%20Risk%20Capstone%29/README.md) | Data pipeline + weighted risk model + Power BI scorecard | 2,733 services scored from 33K+ CVEs; XGBoost CV AUC ~0.71; configurable weights and thresholds |
| [Airbnb California](https://github.com/SR160/analytics-portfolio/blob/main/Airbnb%20Analysis%29/README.md) | Cleaning, feature engineering, review sentiment, host playbook | 64,897 listings and 3.67M reviews analyzed; responsiveness and cleanliness emerge as key review drivers |
| [Nescafé Pricing Strategy](https://github.com/SR160/analytics-portfolio/blob/main/Nescafe%20Pricing%20Strategy/README.md) | Demand models, promo ROI, scenario comparison | Combined strategy +$8.6K/yr on category margin (33.0% → 35.9%); synthetic data, validate before rollout |

Each project README has a dedicated Final outcomes section with more detail and caveats.

## Tech stack (across projects)

**Languages & core libraries:** Python, pandas, NumPy, scikit-learn, statsmodels

**Modeling & ML:** logistic regression, tree ensembles (Random Forest, XGBoost), Isolation Forest, SMOTE / imbalanced learning, RFE, NMF, collaborative filtering, log-log demand estimation

**NLP & text:** NLTK, spaCy, TF-IDF, lemmatization, topic modeling, sentiment analysis

**Modern retrieval & LLMs:** text embeddings, vector stores (ChromaDB), cross-encoders, retrieval-augmented generation patterns

**Analytics & decision science:** RFM, lift/gain analysis, price elasticity, promotion ROI, scenario analysis, customer lifetime value

**Data platforms & delivery:** Azure (MySQL, Container Apps), Docker, Power BI, Flask, Gunicorn

**Visualization:** Matplotlib, Seaborn, Plotly, Power BI

---

## Portfolio author

**Shivani Raut**  
[LinkedIn](https://www.linkedin.com/in/raut-shivani/)
