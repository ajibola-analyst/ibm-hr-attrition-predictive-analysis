# Enterprise Employee Attrition & Retention Analytics

## 📌 Executive Summary
A comprehensive inferential analysis of human resources data to identify the statistical drivers of voluntary employee turnover. By translating complex behavioral and demographic data into actionable business narratives, this project provides a data-driven framework for reducing attrition-related operational friction. The baseline voluntary turnover rate was identified as 16.1%, requiring immediate strategic intervention.

![Baseline Attrition](assets/Slide4.PNG)

## 🛠️ Technical Stack
* **Analytical Engine:** IBM SPSS Statistics (Independent-Samples T-Tests, Chi-Square Analysis, Descriptive Modeling)
* **Data Transformation:** Excel (Power Query, Matrix Aggregations/Pivot Tables)
* **Visualization & Reporting:** PowerPoint, Word

## 🔬 Methodology: Preprocessing & Feature Engineering
Prior to executing inferential statistics in SPSS, the raw 1,470-row dataset underwent rigorous preprocessing to ensure statistical validity and optimize the signal-to-noise ratio.

* **Dimensionality & Integrity Checks:** Evaluated the dataset for structural anomalies, treating null vectors and eliminating zero-variance columns that provide no predictive power.
* **Data Type Casting & Normalization:** Reclassified categorical string variables into nominal and ordinal numeric identifiers optimized for SPSS parametric testing.
* **Feature Engineering & Aggregation:** Constructed cross-tabular matrix transformations (Pivot Tables) to execute multi-dimensional aggregations. This allowed for the early detection of baseline variance across departmental compensation and job roles before formal hypothesis testing.
* **Outlier Handling:** Examined continuous variables for significant positive skewness, applying thresholding techniques where necessary to prevent leverage points from skewing the independent t-tests.

## 📊 Strategic Insights & Statistical Findings

### 1. Departmental Variance
Not all departments are affected equally. The Sales team is experiencing disproportionate turnover compared to Research & Development, signaling a need for department-specific cultural or structural interventions.

![Departmental Turnover](assets/Slide5.PNG)

### 2. The Compensation Gap
Independent T-Test analysis revealed a massive, statistically significant variance in monthly income between retained and exiting employees. Pay disparity is a primary driver of exit behavior.

![Compensation Variance](assets/Slide6.PNG)

### 3. Tenure Instability
The highest flight risk occurs within the 0-2 year tenure window. This massive spike indicates a critical onboarding and early-career engagement gap.

![Tenure Risk](assets/Slide7.PNG)

## 💡 Commercial Recommendations

1. **Restructure Early-Tenure Development:** Young talent (0-2 years) often exit early due to perceived stagnation. Implement a transparent 24-month roadmap with defined KPIs so junior employees know exactly what metrics they must hit to advance.
2. **Targeted Compensation Adjustments:** Transition from flat base salary inflation to high-yield commission or tier-based bonus structures, specifically within the high-turnover Sales department.
3. **Commute Mitigation:** Commuting >10 miles causes severe fatigue. Introduce staggered resumption times (e.g., 8 AM-4 PM or 10 AM-6 PM) to beat rush hour traffic, or standardize hybrid workflows to offset the fatigue.