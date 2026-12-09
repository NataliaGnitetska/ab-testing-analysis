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

To test the statistical significance of differences between the control and test groups, a **Two-proportion Z-test** was used.

A separate statistical test was performed for each of the four A/B tests and each of the four conversion metrics, resulting in 16 tests in total.

The following hypotheses were formulated for each test:

- **Null hypothesis (H₀):** the conversion rates of the two groups are equal.
- **Alternative hypothesis (H₁):** the conversion rates of the two groups are different.

A two-sided test was used with a statistical significance level of **α = 0.05**.

The Z-statistic and p-value were calculated for each pair of metrics.

A result is considered statistically significant if `p-value < 0.05`.

## 📌 Statistical Analysis Results

The results of the 16 statistical tests revealed three statistically significant differences:

- **Test 1:** `add_shipping_info` and `begin_checkout` — higher conversion rates in the test group (Group 2).
- **Test 4:** `new_accounts` — higher conversion rate in the control group (Group 1).

No statistically significant differences were found for the remaining metrics.

Thus, the results indicate statistically significant differences for specific metrics but do not provide grounds for claiming an overall advantage of one group across all analyzed metrics.

The absence of statistical significance does not prove that the groups are identical; it only indicates insufficient statistical evidence to confirm a difference.

## 📌 Exporting Results

The statistical testing results were saved in a separate CSV file for further use in Tableau.

The summary table includes the conversion rates of the test and control groups, the relative change in conversion rate, the Z-statistic, p-value, and statistical significance indicator.

[CSV Results](https://drive.google.com/file/d/1D55XSmFDZSFdWwQapYlzFAUcooXKs2af/view?usp=sharing)

## 📌 Tableau Results Visualization

An interactive dashboard was created in Tableau Public to present the results. It consists of two pages.

**1. A/B Testing Results — Overview**

The first page provides an overview of the A/B testing data, including its distribution by devices, traffic channels, continents, countries, and test groups.

It also presents a comparison of the number of events in the control and test groups, as well as the relative percentage change in the number of events.

**2. A/B Testing — Statistical Analysis**

The second page focuses on comparing conversion rates between the control and test groups and evaluating the statistical significance of the differences.

It includes:

- comparison of conversion rates between Groups 1 and 2 across four metrics;
- relative change in the test group's conversion rate compared to the control group;
- p-values and the statistical significance threshold of 0.05;
- a detailed table with statistical testing results;
- a filter by A/B test number;
- an explanation of the statistical methodology used.

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/AB_Testing_final_work/ABTestingStatisticalAnalysis)

## 📌 Conclusions

This project analyzes four A/B tests across four conversion metrics. A two-sided Two-proportion Z-test with a significance level of 0.05 was used to evaluate differences between the control and test groups.

The analysis revealed three statistically significant differences: two in Test 1, where the test group showed higher conversion rates for `add_shipping_info` and `begin_checkout`, and one in Test 4, where the control group had a higher conversion rate for `new_accounts`. However, the results do not indicate an overall advantage of either group across all analyzed metrics.

**Business Recommendations:**

- Investigate the positive results of Test 1 and check whether improvements in intermediate funnel stages are accompanied by an increase in completed orders.
- Analyze the reasons for the lower conversion rate of the test group for `new_accounts` in Test 4 to identify possible obstacles during account creation.
- Avoid drawing premature conclusions about the superiority of either variant for metrics without statistically significant differences. If necessary, continue the investigation or conduct repeat tests.
- Evaluate experiment results not only through individual conversion metrics but also through key business metrics, such as the number of completed orders and revenue.

Since descriptions of the changes tested in each experiment are not available, it is impossible to determine the causes of the observed differences or recommend implementing a specific variant. The recommendations outline directions for further analysis and validation of the results.

The project covers the full A/B testing analysis workflow: data extraction and validation using SQL, data processing and statistical analysis in Python, results export, and interactive visualization in Tableau.
