[English](README.md) | [Українська](README.uk.md) 

# A/B Testing Analysis

SQL • Python • Pandas • Google Colab • Tableau Public • Data Cleaning • Data Aggregation • Conversion Rate Analysis • A/B Testing • Statistical Analysis • Data Visualization

## 📌 Dashboard Preview

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/AB_Testing_final_work/ABTestingStatisticalAnalysis)

![A/B Testing Results](screenshots/ab_testing_results.png)

![Statistical Analysis](screenshots/ab_testing_analysis.png)

## 📌 Project Overview

The goal of this project is to analyze the results of four A/B tests using statistical methods, compare conversion rates between control and test groups, and determine whether the differences between them are statistically significant.

The analysis uses data on user interactions with a website, including information about sessions and target events at different stages of the user journey.

## 📌 Google Colab

[View the A/B Testing Analysis Notebook](https://colab.research.google.com/drive/1aLIoEi2TWCGBdf7dPXDp8sT2NcWrDb00?usp=sharing)

## 📌 Data

The analysis uses a CSV dataset extracted from a database using an SQL query and prepared for further analysis.

The dataset contains information about four A/B tests, each divided into two groups:

- **Group 1** — control group.
- **Group 2** — test group.

Main dataset fields:

- `date` — date;
- `country` — country;
- `device` — device type;
- `continent` — continent;
- `channel` — acquisition channel;
- `test` — A/B test number;
- `test_group` — test group number;
- `event_name` — event name;
- `value` — number of corresponding events.

## 📌 Data Quality Checks

At the initial stage, the structure and quality of the dataset were checked.

Key validation results:

- 800,996 rows and 9 columns in the original dataset;
- no missing values;
- the `date` column was converted to the date data type;
- unique values in categorical columns were checked;
- the range and distribution of values in the `value` column were examined;
- no zero or negative values were found;
- no fully duplicated rows were found;
- all four A/B tests contain both groups.

## 📌 Data Preparation

For further analysis, records containing information about the total number of sessions and four target events were selected.

After filtering, the resulting dataset contained 161,567 rows and 9 columns.

Using Pandas, the data was aggregated by test number and group. For each group, the total number of sessions and the number of sessions containing each target event were calculated.

To ensure accurate counts, the original SQL query used distinct session IDs.

## 📌 Target Conversion Metrics

The project analyzes four conversion metrics representing different stages of user interaction with an online store.

| Metric | Description |
|---|---|
| `add_payment_info / session` | Percentage of sessions in which users added payment information |
| `add_shipping_info / session` | Percentage of sessions in which users added shipping information |
| `begin_checkout / session` | Percentage of sessions in which users started the checkout process |
| `new_accounts / session` | Percentage of sessions in which a new account was created |

## 📌 Conversion Rate Calculation

Conversion rates were calculated for each of the four tests and each group.

The conversion rate is defined as the ratio of sessions containing a target event to the total number of sessions in the corresponding group:

**Conversion Rate (CR):**

`CR = (Number of sessions with the target event / Total number of sessions) × 100%`

The calculated values are used to compare the control and test groups and for further statistical analysis.

## 📌 Statistical Testing

To evaluate the statistical significance of differences between the control and test groups, a **Two-proportion Z-test** was used.

A separate statistical test was conducted for each of the four A/B tests and each of the four conversion metrics, resulting in 16 tests in total.

The following hypotheses were formulated for each test:

- **Null hypothesis (H₀):** The conversion rates of the two groups are equal.
- **Alternative hypothesis (H₁):** The conversion rates of the two groups are different.

A two-sided test was performed with a significance level of **α = 0.05**.

The Z-statistic and initial p-value were calculated for each test.

Since 16 statistical tests were conducted, the **Holm correction (Holm method)** was applied to account for multiple comparisons. This method adjusts p-values and controls the overall probability of false positive results.

The final statistical significance is determined using the adjusted p-value: a result is considered statistically significant if `p_value_holm < 0.05`.

## 📌 Statistical Analysis Results

The initial statistical testing identified three differences with p-values below 0.05:

- **Test 1:** `add_shipping_info` (p-value = 0.021910) and `begin_checkout` (p-value = 0.023915) — higher conversion rates in the test group (Group 2).
- **Test 4:** `new_accounts` (p-value = 0.017527) — higher conversion rate in the control group (Group 1).

However, after applying the Holm correction, the adjusted p-values for all 16 tests exceeded the significance level of 0.05.

Thus, none of the three initially identified differences remained statistically significant after correcting for multiple comparisons. Therefore, there is insufficient statistical evidence to conclude that the control and test groups differ in any of the analyzed metrics.

The absence of statistical significance does not prove that the groups are identical or that no real effect exists. It only indicates insufficient statistical evidence to confirm differences at the selected significance level.

## 📌 Exporting Results

The statistical testing results were saved in a CSV file for further use in Tableau.

The final dataset includes conversion rates for the test and control groups, relative conversion change, Z-statistic, initial p-value, Holm-adjusted p-value, and statistical significance indicators before and after the correction.

[CSV Results](https://drive.google.com/file/d/1D55XSmFDZSFdWwQapYlzFAUcooXKs2af/view?usp=sharing)

## 📌 Tableau Visualization

An interactive dashboard was created in Tableau Public to present the analysis results. It consists of two pages.

**1. A/B Testing Results — Overview**

The first page provides an overview of the A/B testing data, including distributions by device, traffic channel, continent, country, and test group.

It also presents a comparison of event counts between the control and test groups, along with the relative percentage change in event counts.

**2. A/B Testing — Statistical Analysis**

The second page focuses on comparing conversion rates between the control and test groups and evaluating statistical significance while accounting for multiple comparisons.

It includes:

- Conversion rate comparisons between Groups 1 and 2 across four metrics;
- Relative conversion change in the test group compared to the control group;
- Initial p-values with the 0.05 significance threshold, before applying the Holm correction;
- A detailed heatmap showing statistical results, including initial and Holm-adjusted p-values;
- A filter by A/B test number;
- An explanation of the statistical methodology used.

Initial p-values show the results of the original statistical tests, while adjusted p-values help evaluate statistical significance after accounting for multiple comparisons.

**Note:** The first dashboard page presents event counts, whereas the second is based on conversion rates calculated using unique sessions. These are different approaches to data analysis, serving different purposes.

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/AB_Testing_final_work/ABTestingStatisticalAnalysis)

## 📌 Conclusions

This project involved analyzing four A/B tests across four conversion metrics. Differences between the control and test groups were evaluated using a two-sided two-proportion Z-test with a significance level of 0.05, followed by the Holm correction to account for multiple comparisons.

The initial testing identified three differences with p-values below 0.05. However, none of them remained statistically significant after applying the Holm correction. Therefore, the available data do not provide sufficient evidence to confirm statistically significant differences between the groups across the analyzed metrics.

**Business Recommendations:**

- Further investigate the results of Test 1, where the test group initially showed higher conversion rates for `add_shipping_info` and `begin_checkout` before correction.
- Analyze the result of Test 4, where the control group initially showed a higher conversion rate for `new_accounts` before correction.
- Evaluate sample size adequacy and statistical power to determine whether further experiments are needed.
- When evaluating results, consider not only individual conversion metrics but also key business metrics, such as completed orders and revenue.

Since descriptions of the changes tested in each experiment are not available, it is not possible to determine the causes of the observed differences or recommend implementing a specific variant. The recommendations outline directions for further analysis and validation.

The project covers the complete A/B testing analysis workflow: data extraction and validation using SQL, data processing and statistical analysis in Python, multiple-comparison correction, results export, and interactive visualization in Tableau.
