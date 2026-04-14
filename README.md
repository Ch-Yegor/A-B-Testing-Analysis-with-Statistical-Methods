#### Readme contains only the A/B test plan. The implementation, results, and comments explaining the choices and decisions are provided in the Jupyter notebook.
#### Certain parts of the work, such as defining the target audience and calculating the sample size, are unused and included to reflect real-world conditions, ensure plan accuracy, and showcase my skills.
#### Data source: [Marketing A/B Testing]( https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing/data)


# Marketing A/B testing

## 1. Business Objective
Increase conversion rate (CR) by at least 0.5 percentage point by showing commercial ads instead of PSA.

## 2. Experiment design
* Metrics and Variables: 1) Primary metric: Conversion Rate (CR); 2) Secondary metrics: None – the dataset contains only CR, other metrics are absent; 3) Guardrail metrics: None – appropriate data are absent; 4) Explanatory factor (treatment): Ad type; 5) Covariate / segmentation variable: Ad count, Day of week, Hour of day.
* Unit of analysis: Individual user
* Target audience: All website visitors / app users
* Randomization: User-level random assignment to ad type (Commercial vs PSA), stratified by day of week and hour of day, with balanced ad frequency across groups
* Stopping Criteria: Minimum of 7 full calendar days, but if the minimum required sample size is not reached during this period, the experiment should continue until the end of the next 7 full calendar days.
* ###  Analysis plan
1) Primary hypothesis
    * Hypotheses: H0: CR(ad) = CR(psa); H1: CR(ad) > CR(psa)
    * Statistical method: Two-sample z-test for proportions
    * MDE: 1 percentage point
    * Significance level: α = 0.05
    * Power (1 - β) = 0.8
    * Sample size: 9825 per sample
    * Robustness check: Bootstrap
2) Daily conversion analysis
    * Hypotheses: H0: For all days of the week, CR(ad) = CR(psa); H1: On at least one day of the week, CR(ad) ≠ CR(psa)
    * Statistical method: Chi-square test of independence 
    * Post-hoc analysis (if H0 is rejected): Pairwise two-sample z-test for proportions comparing CR(ad) vs CR(psa) for each day of week
    * Multiple testing correction: False Discovery Rate (Benjamini–Hochberg)
    * Interaction effect analysis: ANOVA
    * Robustness check: Bootstrap
3) Hourly conversion analysis
    * Hypotheses: H0: Within days where CR(ad) > CR(psa), conversion probability in the ad group is not associated with hour of day; H1: Within days where CR(ad) > CR(psa), conversion probability in the ad group is associated with hour of day. 
    * Statistical method: Logistic regression with a categorical predictor 
    * Model-based interpretation (if H0 is rejected): Computation of predicted conversion probabilities per hour and ranking of hours.
    * Robustness check: Bootstrap

## 3. Data Preparation, Validation and EDA
1) Data Preparation
    * Data structure overview
    * Column cleanup
    * Column renaming
    * Data type correction
    * Duplicate handling
    * Missing values handling  
    * Outliers handling
2) Data Validation
    * Group size validation
    * Randomization check
    * Conversion sanity check
    * Independence assumption check
3) EDA
    * Overall conversion rates
    * Conversion rate by weekday and sample
    * Conversion rate by hour (ad sample)
    * Conversion rate by hour by weekday (ad sample)
    * Distribution of observations by weekday and sample
    * Distribution of observations by hour (ad sample)
    * Variability assessment by weekday and sample
    * Variability assessment by hour (ad sample)

## 4. Statistical Analysis
1) Primary hypothesis
    * Hypothesis testing: Two-sample z-test for proportions
    * Robustness check: Bootstrap
2) Daily conversion analysis
    * Hypothesis testing: Chi-square test of independence
    * Post-hoc analysis: Two-sample z-test for proportions
    * Interaction effect analysis: ANOVA
    * Robustness check: Bootstrap
3) Hourly conversion analysis
    * Hypothesis testing: Logistic regression
    * Model-based interpretation
    * Robustness check: Bootstrap

## 5. Conclusions