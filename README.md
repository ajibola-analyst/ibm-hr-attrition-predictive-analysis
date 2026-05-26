# Enterprise Employee Attrition & Retention Analytics
![Project Title](assets/Slide1.PNG)

## Executive Summary
Employee attrition is a critical operational challenge that drains company resources and disrupts workflows. As a Data and Business Analyst, my objective with this project was to move beyond simple headcounts and uncover the true statistical drivers of voluntary turnover using IBM's HR data (1,470 employee records). 

The initial analysis revealed a baseline voluntary turnover rate of 16.1%, signaling a critical retention challenge that requires immediate, data-driven intervention.

![Baseline Attrition](assets/Slide2.PNG)

## 🛠️ Technical Stack & Methodology
* **Analytical Engine:** IBM SPSS Statistics (Independent-Samples T-Tests, Chi-Square Analysis, Descriptive Modeling)
* **Data Transformation:** Excel (Power Query, Matrix Aggregations/Pivot Tables)
* **Reporting:** PowerPoint, Word

**Data Architecture & Preprocessing**
Prior to executing inferential statistics in SPSS, the raw dataset underwent rigorous preprocessing to optimize the signal-to-noise ratio. This included treating null vectors, eliminating zero-variance columns, reclassifying categorical string variables into numeric identifiers for parametric testing, and utilizing pivot tables for early baseline variance detection.

---

## Strategic Insights & Statistical Findings

### 1. Departmental Variance
The analysis immediately showed that the attrition leak is not distributed evenly across the organization. The Sales team is experiencing disproportionate turnover compared to Research & Development, indicating that broad, company-wide retention policies will be ineffective. 

![Departmental Turnover](assets/Slide3.PNG)

### 2. The Compensation Gap
To understand *why* certain groups were leaving, I ran an Independent T-Test on monthly income. The test revealed a massive, statistically significant gap in monthly compensation between retained employees and those who exited. Pay disparity is a primary driver of exit behavior.

![Compensation Variance](assets/Slide4.PNG)

### 3. Tenure Instability
Looking at the timeline of exits, the data shows a severe spike in attrition during the first two years of employment. This pinpoints exactly *when* employees are deciding to leave, highlighting a massive gap in early-career engagement and onboarding.

![Tenure Risk](assets/Slide5.PNG)

---

## Commercial Recommendations

Based on the statistical evidence, I developed three targeted, commercial solutions to plug the attrition leak:

![Recommendations Overview](assets/Slide6.PNG)

1. **Restructure Early-Tenure Development:** Because young talent (0-2 years) often exits early due to perceived stagnation, the company must implement a transparent 24-month roadmap. When junior employees know exactly what KPIs they must hit to earn their next title, flight risk drops drastically.
2. **Targeted Compensation Adjustments:** Instead of inflating fixed base salaries globally, introduce high-yield commission or tier-based bonus structures specifically within the high-turnover Sales department.
3. **Commute Mitigation:** Commuting >10 miles causes severe fatigue. If hybrid work isn't feasible, introduce staggered resumption times (e.g., 8 AM-4 PM or 10 AM-6 PM) to help employees beat rush hour traffic.

---

## 🗣️ Let's Discuss
Data is only as valuable as the conversations it starts. Based on these findings, what do you think pushes employees out the door faster? 

![Discussion Prompt](assets/Slide7.PNG)