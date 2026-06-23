**Credit Risk Scorecard with Logistic Regression & WoE Calibration**
This repository contains the end-to-end development, optimization, and validation of an industry-standard consumer credit scoring model. Using historical LendingClub loan data, the pipeline processes raw applicant characteristics into an intuitive, highly predictive, and regulatory-compliant credit scorecard.

📊 **Methodology & Core Architecture**
1. The pipeline implements Weight of Evidence (WoE) transformations and Information Value (IV) filtering to engineer robust, monotonic features from raw numerical and categorical variables. Predictive relationships are mapped using scaled Logistic Regression coefficients.
2. To translate continuous statistical probabilities into an actionable business tool, the raw log-odds are calibrated into a production scoring framework using a standard baseline offset and scaling factor (Points to Double the Odds - PDO). The resulting parser assigns integer-based risk points directly to individual applicant attributes, ensuring complete transparency and real-time operational execution.

📈 **Model Performance & Validation**
1. The model was evaluated across strict sequential data splits, including a dedicated Out-of-Time (OOT) holdout window to simulate forward production traffic. It demonstrates strong discriminatory power and structural stability:
2. Discrimination Power: Evaluated across a 10-decile equal-volume grouping, the model achieves a 40.15% Banded Gini Coefficient and an AUC-ROC of 70.07%.
3. Separation Capacity: Yields a 29.57% Kolmogorov-Smirnov (KS) Statistic, demonstrating an optimal mathematical spread between defaulting and non-defaulting applicants.
4. Production Stability: The model displays high resilience against population drift. Evaluated against the development baseline using a score-aligned percentile mapping matrix, the Population Stability Index (PSI) is 0.0071—well below the conservative 0.10 industry threshold for model degradation.

🛠️ **Key Technical Features**
1. Robust Boundary Parsing: Includes a custom, type-safe interval scoring parser built to handle floating-point boundaries, extreme outlier infinities (-inf / inf), and missing value fallbacks without risk of information leakage.
2. Risk Monotonicity: Validates smooth risk slopes across all credit bands, ensuring that increasing credit scores map consistently to decreasing actual default frequencies.
3. Enterprise-Ready Design: Structured for clean integration into core banking risk workflows and automated underwriting engines.
