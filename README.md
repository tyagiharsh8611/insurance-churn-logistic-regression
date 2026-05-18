Insurance Churn Analysis
Insurance customer churn prediction using logistic regression on synthetic renewal data with tiered outreach scoring.

Overview
This project analyses a synthetic insurance renewal dataset to identify which customer and policy attributes are most linked to non-renewal. A logistic regression model scores each policy's churn likelihood, and the output is translated into a tiered outreach framework — designed to be actionable for a renewals team, not just technically accurate.

Project Structure
insurance-churn-analysis/
│
├── insurance_churn_analysis.py   # Main script — data, model, evaluation, plots
├── scored_policies.csv           # Output: every policy scored and tiered
├── churn_analysis.png            # Output: 10-panel visual report
├── requirements.txt
└── README.md

Features
Dataset (synthetic, 12,450 policies)

Policy type, customer age, policy tenure
Premium and year-on-year price change
Claims history, NPS score, payment behaviour
Competitor quote obtained, auto-renewal opt-in, agent vs direct channel
Portal engagement and last contact recency

Model

Logistic regression with L2 regularisation
SMOTE oversampling to handle class imbalance (~23% churn rate)
Feature standardisation via StandardScaler
5-fold stratified cross-validation

Evaluation

AUC-ROC, average precision, F1
Confusion matrix at threshold 0.50
Feature coefficient ranking (top churn drivers)

Tiered Outreach Framework
TierChurn ScoreRecommended ActionTier 1 — High Risk≥ 0.65Personal agent call within 7 daysTier 2 — Medium Risk0.35 – 0.65Targeted email + discount offerTier 3 — Low Risk< 0.35Standard renewal notice
Visual Report (10 charts)

Logistic regression coefficients (top churn drivers)
Confusion matrix
ROC curve
Precision-recall curve
Churn score distribution (colour-coded by tier)
Churn rate by policy type
Churn rate by customer age band
Churn rate vs NPS score
Churn rate vs premium increase
Outreach tier breakdown (pie)


Getting Started
1. Clone the repository
bashgit clone https://github.com/yourusername/insurance-churn-analysis.git
cd insurance-churn-analysis
2. Install dependencies
bashpip install -r requirements.txt
3. Run the analysis
bashpython insurance_churn_analysis.py
This generates:

churn_analysis.png — full visual report
scored_policies.csv — every policy with churn score and outreach tier


Requirements
pandas
numpy
scikit-learn
imbalanced-learn
matplotlib
seaborn
Or install directly:
bashpip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn

Key Findings (Synthetic Data)
MetricValueOverall churn rate~23%AUC-ROC0.84Model accuracy~81%Precision (churn class)~73%Recall (churn class)~63%
Strongest churn drivers (positive)

Premium increase vs prior year
Claims in last 2 years
Competitor quote obtained
Auto-renewal opted out
Last contact > 12 months ago

Strongest retention drivers (negative)

Long policy tenure
High NPS score
Multi-policy holder
Agent-sold policy

Highest-risk product lines: Travel Annual (~38%), Motor Comprehensive (~31%)
Most stable product lines: Home Buildings (~14%), Home Contents (~17%)

Methodology Notes

Synthetic data — the dataset is generated programmatically with realistic churn logic; no real customer data is used
Threshold tuning — the default classification threshold is 0.50; lowering it to ~0.40 increases recall at the cost of precision, which may be preferable in a renewals context where missing a churner is more costly than a wasted outreach call
Class imbalance — SMOTE is applied to the training set only; the test set reflects the true class distribution
Focus on usability — the tiered framework was designed so a non-technical renewals team can act on the output directly without interpreting probabilities


Possible Extensions

Swap synthetic data for real renewal data (with appropriate anonymisation)
Experiment with gradient boosting (XGBoost, LightGBM) for higher predictive performance
Add a lift curve and cumulative gains chart to quantify outreach efficiency
Build a Streamlit dashboard for interactive scoring
Automate monthly re-scoring as new renewal cohorts approach


Author
Personal project — 2024
Built to demonstrate end-to-end churn modelling: data generation, feature engineering, model training, evaluation, and translating model output into a business-ready outreach framework.
