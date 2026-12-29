# A/B Testing Project: Button Click-Through Rate (CTR) Analysis

This repository contains an end-to-end A/B testing analysis evaluating whether a newly designed experimental button increases user engagement (measured by Click-Through Rate) compared to the default control button using synthetic data.

## 📌 Project Overview
An A/B test was conducted with 20,000 users randomly divided into two equal groups:
- **Control Group (`con`)**: Users who saw the default button (10,000 users).
- **Experimental Group (`exp`)**: Users who saw the newly designed button (10,000 users).

The goal of this project is to determine if the experimental button leads to a statistically significant increase in clicks compared to the control button.

## 📊 Dataset Description
The dataset (`ab_test_click_data.csv`) contains the following attributes:
- `user_id`: Unique identifier for each user.
- `click`: Binary indicator where `1` represents a click and `0` represents no click.
- `group`: Indicates whether the user belongs to the control (`con`) or experimental (`exp`) group.
- `timestamp`: The date and time of the interaction (if recorded).

## 🔎 Methodology & Statistical Design
1. **Exploratory Data Analysis**: Visualized click distributions and calculated descriptive statistics.
2. **Hypothesis Testing**: Conducted a **Two-Sample Z-Test for Proportions** to compare the Click-Through Rates between the two groups.
   - **Null Hypothesis ($H_0$)**: There is no difference in the click-through rates between the experimental and control groups ($p_{exp} - p_{con} = 0$).
   - **Alternative Hypothesis ($H_1$)**: There is a significant difference in the click-through rates between the experimental and control groups ($p_{exp} - p_{con} \neq 0$).
3. **Parameters Set**:
   - Significance level ($\alpha$): `0.05`

## 🛠️ Statistical significance in A/B Testing
To determine if the difference in click rates between the experimental and control groups is statistically significant, the steps followed are:
1. Calculate total number of clicks (`X_con`, `X_exp`) and click probabilities (`p_con_hat`, `p_exp_hat`) for each group.
2. Compute a pooled click probability (`p_pooled_hat`) and pooled variance.
3. Calculate the standard error (`SE`) to measure the precision of click probability estimates.
4. Perform a two-sample Z-test (test statistic(`Test_stat`), critical value (`Z_ctir`) and p-value)
5. Compare the p-value with significance level to know whether the difference in the groups is statistically significant.

## 💎 Key Findings & Results
- **Control Group CTR**: **19.89%** (1,989 clicks out of 10,000 users)
- **Experimental Group CTR**: **61.16%** (6,116 clicks out of 10,000 users)
- **Observed Difference**: **+41.27%** absolute increase in CTR.
- **Z-Test Statistic**: **-59.44** (Absolute value far exceeds the critical value of `1.96`)
- **P-value**: **< 0.001** (Approaching `0.0`)

## Conclusion
Since the p-value is extremely small and well below our significance threshold of `0.05`, **we reject the null hypothesis**. The experimental button generated a statistically significant and highly substantial increase in click engagement. We highly recommend deploying the new button design to production.

*This case study illustrates the effective use of A/B testing in digital marketing, website optimization, and user experience research for data-driven decision-making.*

<p align="center"><sub><i>MMAX CODES</i></sub></p>
