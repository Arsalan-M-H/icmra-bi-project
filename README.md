# ICMRA Fundraising Analytics | Business Intelligence Case Study

**Power BI · Excel · Power Query · Data Quality · RFM Segmentation · Campaign Performance · Scenario Analysis**

## Project Overview

This project examines a representative medical-research fundraising dataset covering **2019–2025**. Using Microsoft Excel, Power Query and Power BI, I assessed data quality, transformed and analysed transactional data, investigated donor and campaign behaviour, and developed visualisations to communicate findings and practical recommendations for fundraising strategy.

The analysis starts with **45,000 pledge/payment records** linked to campaign, contributor-account and contribution-type information. It evaluates **22 fundraising campaigns** and explores how donor engagement, campaign timing, budgets and referral sources relate to fundraising outcomes.

**Core question:** How can a fundraising organisation improve contributor retention and campaign efficiency without assuming that higher budgets automatically lead to better results?

## Business Questions

1. How reliable is the fundraising data, and which issues require cleaning or further investigation?
2. Which contributors are most valuable, and how recently and frequently do they donate?
3. How much fundraising activity occurs during versus outside official campaign periods?
4. Which campaigns meet their targets, and how does performance compare with allocated budgets?
5. Which referral channels drive overall fundraising value versus higher individual contribution amounts?
6. What do simple budget-change scenarios imply about campaign efficiency?

## Tools and Skills Demonstrated

### Technical Skills

- Microsoft Power BI
- Microsoft Excel
- Power Query
- Data cleaning and transformation
- Data integration and relational joins
- Data quality assessment and validation
- Business intelligence visualisations
- KPI development and reporting
- Financial scenario analysis

### Analytical and Business Skills

- Recency, Frequency and Monetary (RFM) analysis
- Contributor segmentation
- Customer and donor retention analysis
- Campaign performance evaluation
- Referral channel analysis
- Outlier identification and interpretation
- Budget efficiency analysis
- Evidence-based business recommendations
- Management reporting
- Identification of data limitations and analytical assumptions

## Analytical Approach

| Area | Approach |
| --- | --- |
| Data preparation | Excel and Power Query: type standardisation, filtering, joins and derived date fields |
| Data quality | Missing-value checks, duplicate investigation, referential-integrity checks, date consistency rules and IQR-based outlier review |
| Business intelligence | Power BI visualisations supporting fundraising performance, contributor behaviour and campaign analysis |
| Donor analysis | Recency, Frequency, Monetary (RFM) scoring and contributor segmentation |
| Campaign analysis | Target achievement, funds raised during campaign windows, duration and raised-to-budget comparisons |
| Channel analysis | Referral-source totals and median contribution comparisons |
| Decision support | A 10% budget-change what-if scenario and business recommendations |
| Communication | Visual analysis and a structured executive management report |

## Data Preparation and Quality Assurance

Data cleaning was guided by the meaning of each record rather than automatically removing every unusual value.

- **92 records** with missing payment dates were excluded from payment-based analysis because the data dictionary identified these as unhonoured pledges.
- Duplicate pledge IDs were investigated. Matching duplicate payments were removed, while two pledge IDs associated with different payment dates and amounts were retained for further interpretation.
- **5 records** with account IDs missing from the account table were excluded.
- Date inconsistencies, such as payments occurring outside campaign periods, were flagged and examined rather than automatically discarded.
- **792 high-value payment outliers** identified using the interquartile range (IQR) method were retained because they appeared to represent valid fundraising activity.
- Relevant dates were standardised, payment month and year fields were created, and pledge, campaign and account information was integrated for analysis.

These decisions and their rationale are documented in the executive report's **Data Quality & Assurance** section and **Appendix A**.

## Key Findings

The following findings are drawn from the accompanying executive report and describe the case-study dataset. They are not independent claims about a real organisation's current performance.

### 1. Contributor Retention and RFM Segmentation

RFM analysis was used to evaluate contributors based on three dimensions:

- **Recency:** How recently a contributor made a payment.
- **Frequency:** How frequently a contributor made payments.
- **Monetary:** The total financial value of a contributor's payments.

Of the 2,325 contributor accounts analysed, **1,950 received the lowest RFM recency score**, while only **203 had donated within the final 30 days of the dataset**.

These findings highlight an opportunity to investigate contributor re-engagement and retention, particularly among historically valuable contributors who have become inactive.

### 2. Fundraising Within and Outside Campaign Periods

Approximately **$23.13 million** was recorded during official campaign windows, compared with approximately **$9.73 million** outside them.

This demonstrates that a substantial proportion of fundraising activity occurs outside formal campaign periods.

Further investigation into contributor behaviour and campaign engagement could help management develop more effective year-round fundraising strategies.

### 3. Campaign Performance and Budget Efficiency

The analysis identified considerable variation in fundraising campaign performance.

- **18 of 22 campaigns** did not achieve their fundraising targets.
- Campaign performance varied substantially relative to allocated budgets.
- Campaign `Cam-Res-App-242` raised approximately **$13.61 million during its campaign period**, against an allocated budget of approximately **$66,860**.

The standout campaign warrants further investigation to understand which factors may have contributed to its performance.

However, its results should not be assumed to be directly reproducible across other campaigns, as differences in contributor demographics, campaign objectives and execution may influence outcomes.

### 4. Referral Channel Performance

Referral channels varied in both total fundraising value and median individual contribution amounts.

This highlights the importance of evaluating channels using multiple metrics rather than relying solely on total contributions.

A channel generating a high overall fundraising value may perform differently from a channel attracting fewer but higher-value contributors.

Management should consider these differences when evaluating referral strategies and allocating resources.

## Scenario Analysis — Campaign Budget Changes

The project includes an illustrative scenario examining the potential implications of a **10% increase in campaign budgets**.

The analysis uses historical fundraising-efficiency relationships to explore how changes in allocated budgets could affect fundraising outcomes.

However, increasing a campaign's budget does not necessarily produce a proportional increase in contributions. Campaign performance may also depend on contributor engagement, marketing effectiveness, campaign objectives, timing and other factors.

The scenario is therefore intended as a financial sensitivity exercise rather than a validated forecast of additional fundraising revenue.

Further investigation and controlled testing would be required before implementing changes to campaign budgets.

## Power BI and Business Intelligence Visualisations

Microsoft Power BI was used throughout the project to support visual analysis and communicate findings relating to fundraising performance, contributor behaviour, campaign effectiveness and referral channels.

The visualisations complement the underlying Excel and Power Query analysis by presenting key metrics, comparisons and patterns in a format suitable for management review.

Power BI visualisations and screenshots are included throughout the accompanying executive report.

**Note:** A standalone Power BI `.pbix` file is not currently included in the repository. The executive report provides the documented visual outputs alongside their supporting analysis and interpretation.

## Management Recommendations

### Priority 1 — Improve Contributor Retention

Use RFM segmentation to identify recently inactive and historically high-value contributors.

Management should investigate targeted re-engagement campaigns, personalised communications and recurring-giving initiatives to improve contributor retention.

The effectiveness of these initiatives should be monitored using relevant contributor engagement and fundraising metrics.

### Priority 2 — Improve Campaign Performance Before Increasing Budgets

Investigate underperforming campaigns to understand whether contributor targeting, campaign duration, communication strategies or operational practices may be limiting fundraising outcomes.

Compare underperforming campaigns with stronger-performing campaigns to identify potentially transferable practices, without assuming their results can automatically be replicated.

Budget increases should be supported by evidence and appropriate financial forecasts rather than assuming additional spending will necessarily generate additional contributions.

### Priority 3 — Evaluate and Diversify Referral Strategies

Assess referral channels using both total contribution value and median individual contribution amounts.

Management should investigate how contributor behaviour varies across referral sources and between official campaign periods and activity outside those periods.

Alternative referral strategies could then be tested and evaluated against clearly defined fundraising and engagement objectives.

## Limitations and Interpretation

Several limitations affect how the findings should be interpreted.

- The dataset was provided for a representative case study. Findings should not be generalised to a live fundraising organisation without further validation.
- Campaign timing and appeal dates contain inconsistencies. Some records were retained because there was insufficient evidence to classify them as erroneous.
- Comparing funds raised against an allocated budget describes fundraising efficiency rather than verified profit, return on investment or actual expenditure.
- RFM recency is measured against **31 December 2025**, the final payment date used in the analysis, rather than the current date.
- High-value contributions identified as statistical outliers may represent genuine fundraising activity and should not automatically be removed.
- Historical relationships between campaign budgets and fundraising outcomes do not establish causation.
- The budget scenario assumes historical efficiency relationships persist. A controlled test or stronger predictive model would be required before making spending decisions.

The recommendations distinguish between observed findings, potential explanations and areas requiring further investigation.

## Repository Contents

| File | Description |
| --- | --- |
| [ICMRA Dataset 2019-2025.xlsx](ICMRA%20Dataset%202019-2025.xlsx) | Excel workbook containing the fundraising dataset and supporting project analysis |
| [ICMRA Executive Report.docx](ICMRA%20Executive%20Report.docx) | Executive report containing methodology, Power BI visualisations, findings, recommendations and Power Query data-quality documentation |
| [LICENSE](LICENSE) | MIT licence file included in the repository |
| [README.md](README.md) | Project overview, methodology and repository navigation |

## How to Explore the Project

1. **Start with the executive report** for the business context, methodology, Power BI visualisations, findings and recommendations.
2. **Open the Excel workbook** to examine the underlying dataset, supporting calculations and analysis.
3. **Review Appendix A** in the executive report to understand the data-quality checks, Power Query transformations and analytical decisions.

This project demonstrates an end-to-end business intelligence workflow using Excel, Power Query and Power BI, from data preparation and validation through to visual analysis and management reporting.

Power Query functionality may vary depending on the Excel version and operating system.

## Learning Outcomes

This project strengthened my ability to approach complex business problems using structured data analysis and business intelligence techniques.

It provided practical experience in transforming and validating large transactional datasets, developing analytical metrics, segmenting contributors, investigating campaign performance and presenting findings through Power BI visualisations and executive reporting.

A particularly important learning outcome was understanding that unusual data points do not necessarily represent errors and that historical financial relationships do not automatically establish future outcomes or causal relationships.

The project reinforced the importance of combining technical capabilities, analytical reasoning and business understanding to produce defensible management recommendations.

## Author

**Arsalan Hasan**

[GitHub](https://github.com/Arsalan-M-H) · [LinkedIn](https://www.linkedin.com/in/arsalan-hasan/)

---

**Project Type:** Business Intelligence and Analytical Decision-Support Case Study

**Tools:** Microsoft Power BI, Microsoft Excel and Power Query

**Key Techniques:** RFM Segmentation, Data Quality Assurance, Campaign Performance Analysis and Scenario Modelling

*Developed to demonstrate end-to-end business intelligence, analytical problem-solving and evidence-based management reporting.*
