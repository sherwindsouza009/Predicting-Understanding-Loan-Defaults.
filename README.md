# Predicting-Understanding-Loan-Defaults.
Predicting & Understanding Loan Defaults

Author: Sherwin Darryl Dsouza
Tools Used: SAS Enterprise Miner

🔎 Project Overview

This project focuses on predicting and understanding loan default risk using multiple machine learning and statistical modeling techniques. The objective was to identify key risk drivers and build predictive models that can help financial institutions improve lending decisions and minimize credit losses.

The analysis was performed on a structured loan dataset (maximum loan term ≤ 60 months) and evaluated using validation metrics to ensure model generalizability.

🎯 Business Problem

Loan defaults negatively impact:

Bank profitability

Risk exposure

Capital reserves

Long-term financial stability

The goal was to:

Identify the strongest predictors of default

Compare multiple modeling approaches

Recommend the best model balancing accuracy and interpretability

🛠 Methodology
1️⃣ Data Preparation

50/50 Train-Validation split

No missing values (no imputation required)

Feature recoding experiments performed and evaluated

Model comparison done using Validation ASE and ROC

2️⃣ Models Built
Model Type	Variants	Evaluation Metric
Decision Trees	ASE, MAX, MIS	Validation ASE
Logistic Regression	Full, Forward, Backward, Stepwise	ASE + ROC
Neural Networks	2–8 Hidden Units	ROC + ASE + Misclassification
📈 Key Insights from Exploratory Analysis

Strong indicators of default risk:

🔺 Higher Interest Rates

🔺 Higher Debt-to-Income (DTI) Ratio

🔺 Larger Loan Amount

🔺 Lower Income

🔺 Lower Credit Score

🔺 Shorter Employment Duration

Moderate/Weak predictors:

Age (slight effect)

Loan Term (minimal difference)

Number of credit lines (minimal difference)

🌳 Decision Tree Findings

Best Tree: ASE Tree (49 leaves)

Identified interpretable decision rules

Example:

Low default probability (97.76%) → Age ≥ 39, Interest Rate < 12.89%, Stable Employment

High default probability (50.49%) → Younger borrowers, High Interest, Low Income, Large Loan Amount

✔ Good for business rule generation
❌ Slightly lower predictive power than neural networks

📊 Regression Model Findings

Best performing regression: Forward Logistic Regression

Most influential predictors:

Age

DTI Ratio

Interest Rate

Employment Type

Credit Score

Co-signer status

Dependents

Example interpretation:

Every 1 unit increase in DTI → 36.6% increase in odds of default

Full-time employment → 36.9% lower odds of default

Each additional year of age → 3.9% reduction in default odds

✔ Highly interpretable
✔ Stakeholder-friendly

🤖 Neural Network Results

Best performing model: Neural Network (2 Hidden Units)

Performance:

ROC ≈ 0.755

Lowest ASE among all models

Lowest misclassification rate (~11.3%)

✔ Best predictive accuracy
❌ Lower interpretability

🏆 Final Recommendation
Scenario	Recommended Model
Highest predictive accuracy	Neural Network (2H)
Regulatory transparency	Forward Logistic Regression
Business rule explanation	Decision Tree

In regulated banking environments, Forward Logistic Regression may be preferred due to interpretability requirements.

📌 Key Technical Skills Demonstrated

Model validation using ASE & ROC

Feature engineering & dummy recoding

Bias-variance tradeoff evaluation

Overfitting vs underfitting analysis

Odds ratio interpretation

Business translation of statistical outputs

Multi-model comparison framework

🚀 Business Impact

If implemented in production, this model framework could:

Improve risk-adjusted loan approvals

Reduce default exposure

Optimize interest rate pricing

Enhance underwriting decision frameworks
