# ICMRA Fundraising Analytics | Business Intelligence Case Study

**Excel · Power Query · Data Quality · RFM Segmentation · Campaign Performance · Scenario Analysis**

## Project overview

This project examines a representative medical-research fundraising dataset covering **2019–2025**. Using Microsoft Excel and Power Query, I assessed data quality, investigated donor and campaign behaviour, and translated the findings into practical recommendations for fundraising strategy.

The analysis starts with **45,000 pledge/payment records** linked to campaign, contributor-account, and contribution-type information. It evaluates **22 fundraising campaigns** and explores how donor engagement, campaign timing, budgets, and referral sources relate to fundraising outcomes.

**Core question:** How can a fundraising organisation improve contributor retention and campaign efficiency without assuming that higher budgets automatically lead to better results?

## Business questions

1. How reliable is the fundraising data, and which issues require cleaning or further investigation?
2. Which contributors are most valuable, and how recently and frequently do they donate?
3. How much fundraising activity occurs during versus outside official campaign periods?
4. Which campaigns meet their targets, and how does performance compare with allocated budgets?
5. Which referral channels drive overall fundraising value versus higher individual contribution amounts?
6. What do simple budget-change scenarios imply about campaign efficiency?

## Tools and approach

| Area | Approach |
| --- | --- |
| Data preparation | Excel Power Query: type standardisation, filtering, joins, and derived date fields |
| Data quality | Missing-value checks, duplicate investigation, referential-integrity checks, date consistency rules, and IQR-based outlier review |
| Donor analysis | Recency, Frequency, Monetary (RFM) scoring and contributor segmentation |
| Campaign analysis | Target achievement, funds raised during campaign windows, duration, and raised-to-budget comparisons |
| Channel analysis | Referral-source totals and median contribution comparisons |
| Decision support | A 10% budget-change what-if scenario and business recommendations |
| Communication | Visual analysis and a structured executive report |

### Data preparation decisions

Data cleaning was guided by the meaning of each record rather than removing every unusual value:

- **92 records** with missing payment dates were excluded from payment-based analysis because the data dictionary identified these as unhonoured pledges.
- Duplicate pledge IDs were investigated; matching duplicate payments were removed, while two pledge IDs associated with different payment dates and amounts were retained for further interpretation.
- **5 records** with account IDs missing from the account table were excluded.
- Date inconsistencies—such as payments occurring outside campaign periods—were flagged and examined, rather than automatically discarded.
- **792 high-value payment outliers** identified using the interquartile range (IQR) method were retained because they appeared to represent valid fundraising activity.
- Relevant dates were standardised, payment month/year fields were created, and pledge, campaign, and account information was integrated for analysis.

These choices and their rationale are documented in the report's **Data Quality & Assurance** section and **Appendix A**.

## Key findings

> Figures below are drawn from the accompanying executive report and describe this case-study dataset; they are not independent claims about a real organisation's current performance.

| Finding | What it suggests |
| --- | --- |
| **1,950 of 2,325 contributor accounts** received the lowest RFM recency score; only **203** had donated within the final 30 days of the dataset. | There is an opportunity to investigate donor re-engagement and retention. |
| Approximately **$23.13 million** was recorded during campaign windows and **$9.73 million** outside them. | Substantial contribution activity falls outside formal campaign dates. |
| **18 of 22 campaigns** did not achieve their fundraising targets. | Campaign outcomes are uneven and need to be assessed individually. |
| **Cam-Res-App-242** raised approximately **$13.61 million during its campaign period** against an allocated budget of about **$66,860**. | One campaign strongly influences aggregate results; its execution merits closer investigation. |
| Referral channels varied in total fundraising value and median contribution size. | High-volume channels and channels attracting higher-value individual contributions may require different strategies. |

The report also evaluates a **10% campaign-budget increase scenario**. This is a sensitivity exercise based on historical efficiency assumptions, **not a validated forecast** of additional donations.

## Recommendations

**1. Prioritise donor retention.** Use RFM segments to identify recently inactive and historically high-value contributors, then test targeted follow-up and recurring-giving initiatives.

**2. Improve underperforming campaigns before expanding budgets.** Examine contributor targeting, campaign duration, communication, and operational practices; compare them with the standout campaign without assuming its results can automatically be replicated.

**3. Diversify and test referral strategies.** Evaluate channels using both total contribution value and median payment size, including how behaviour changes inside and outside campaign periods.

## Repository contents

| File | Description |
| --- | --- |
| [`ICMRA Dataset 2019-2025.xlsx`](ICMRA%20Dataset%202019-2025.xlsx) | Excel workbook containing the fundraising dataset and project analysis. |
| [`ICMRA Executive Report.docx`](ICMRA%20Executive%20Report.docx) | Full methodology, charts, findings, recommendations, and Power Query data-quality documentation. |
| [`LICENSE`](LICENSE) | MIT licence file included in the repository. |
| [`README.md`](README.md) | Project overview and navigation. |

## How to explore the project

1. **Start with the executive report** for the business context, methodology, visual evidence, and conclusions.
2. **Open the Excel workbook** in Microsoft Excel to examine the underlying dataset and project work. Some Power Query capabilities may depend on the Excel version and platform.
3. **Review Appendix A** in the report to understand the checks, transformations, and judgment calls used in data preparation.

This is an **Excel/Power Query analytical case study**, not a standalone Python application or SQL pipeline. It does not require a Python environment to read the deliverables.

## Limitations and interpretation

- The dataset was provided for a representative case study; findings should not be generalised to a live fundraising organisation without further validation.
- Campaign timing and appeal dates include inconsistencies. Some records were retained because there was insufficient evidence to label them erroneous.
- Comparing funds raised against an **allocated budget** describes a fundraising-efficiency ratio, **not verified profit, return on investment, or actual spend**.
- RFM recency is measured against **31 December 2025**, the final payment date used in the analysis, not the current date.
- The budget scenario assumes historical relationships persist; a controlled test or stronger predictive model would be needed before making spending decisions.

## Author

**Arsalan Hasan**  
[GitHub profile](https://github.com/Arsalan-M-H) · [LinkedIn](https://www.linkedin.com/in/arsalan-hasan/)

*Developed as a business intelligence and analytical decision-support project.*
