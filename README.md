# Hi, I'm Nhu (Julie) Nguyen 👋

**Master of Business Analytics graduate (WAM 85) @ University of Wollongong · Wollongong, NSW**

I use data to answer commercial and operational questions: which containers will be returned late, which customers will respond, and which equipment needs attention. My background in B2B export sales means I start from the business decision, not the model, and I check the data before I trust the result.

🔍 **Open to:** Data Analyst · Business Analyst · Graduate analytics roles in Australia

---

## 🛠 Tools & skills

**Languages:** Python (pandas, scikit-learn, statsmodels, XGBoost, SHAP) · R · SQL (MySQL)<br>
**BI & visualisation:** Power BI (Power Query, DAX) · SAS Visual Analytics · Excel (advanced)<br>
**Methods:** Data cleaning & validation · Time-series forecasting (ETS, SARIMA, regression) · Classification · Anomaly detection · Customer segmentation (K-means, RFM) · Model validation & explainability

---

## 📊 Featured projects

### 🚢 [Seeing detention coming: early-warning risk score for container detention](https://github.com/nhunguyen61/container-detention-risk)
*Python · scikit-learn · Industry capstone with an Australian freight forwarder*
- Predicted which of **11,221** import containers would exceed free time, scoring at vessel **departure** (44 days' warning) and again at **arrival** (18 days), versus the forwarder's existing 3–7-day exception report
- Random forest beat the free-time-only benchmark at both points (arrival PR-AUC **0.338 vs 0.231**; random baseline 0.065), with strict leakage control and a time-based holdout
- Built risk tiers where the top **5%** of containers held **36%** of late returns and **62%** of overrun days, and recommended a two-stage plan-then-act process

### ✉️ [Which donors will respond to a direct-mail appeal, and why the first answer was wrong](https://github.com/nhunguyen61/donor-response-prediction)
*Python · scikit-learn · XGBoost · SHAP*
- Caught that every donor was replicated **~11 times**, inflating AUC to **0.98**; after de-duplication and cross-validation the honest AUC is **0.61**
- Mailing the top 20% by predicted response raised the response rate from **50% to 64%**
- Engineered RFM features that ranked as 3 of the top 4 predictors under SHAP

### 🛢️ [Engine oil condition monitoring for a mining fleet](https://github.com/nhunguyen61/engine-oil-monitoring) · [Live dashboard](https://nhunguyen61.github.io/engine-oil-monitoring/)
*Python · Power Query · DAX · Power BI · Simulated lab API data*
- Built a repeatable pipeline that pulls paginated JSON from a mock lab API and cleans **412** raw samples into **395** valid records, logging every fix (unit IDs, wrong units, invalid dates, duplicates) with before/after values
- Combined fixed caution/critical limits with a per-unit rolling robust z-score, catching all **4** simulated equipment faults; coolant-leak and bearing-wear faults were flagged about **2 weeks** before they breached limits
- Generates a monthly condition report listing units needing action and likely causes, feeding a Power BI dashboard

---

## 📁 Other work
- **[Australian metals market prioritisation](https://github.com/nhunguyen61/australian-metals-market-prioritisation) (Python, Power BI):** ranked 8 Asian markets on 138 months of ABS export data; Vietnam led growth (**33.2%** 3-year CAGR), with SARIMA beating naive benchmarks (**14.13%** MAPE)
- **[Toy manufacturer customer intelligence](https://github.com/nhunguyen61/insight-toys-customer-intelligence) (Python, SAS VA):** K-means segmentation of 39,327 customers across 1.6M transactions; **4.6%** of customers generated **29.7%** of revenue; selected forecast model reached **6.02% MAPE**
- **Construction market forecasting (R):** ETS models on 50+ years of ABS building approvals; NSW forecasts proved far more reliable than NT (MAPE 16.9% vs ~48%)
- **Relational database design (MySQL):** 9-table schema and SQL analysis for an electric-vehicle retailer case

---

## 💼 Background
Before analytics, I worked in B2B export sales and partnership development in Vietnam, supporting ~USD 120K in sales with distributors in China and Cambodia and closing sponsorships for a 250+ attendee conference.

🎓 Master of Business Analytics (WAM 85) and Bachelor of Business, International Business (GPA 86, Dean's List 2025), University of Wollongong

🌏 Vietnamese (native) · English (professional)

## 📫 Let's connect
[LinkedIn](https://www.linkedin.com/in/nguyen-nhu-3b1513225/) · chaunhu612004@gmail.com
