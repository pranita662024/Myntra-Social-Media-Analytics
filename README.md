# Myntra Social Media Analytics for Strategic Branding

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Project Structure](#4-project-structure)
5. [Dataset Description](#5-dataset-description)
6. [Tools & Technologies](#6-tools--technologies)
7. [Project Workflow & Analysis](#7-project-workflow--analysis)
   - [Task 1: Data Preprocessing & Cleaning](#task-1-data-preprocessing--cleaning)
   - [Task 2: Engagement Analysis](#task-2-engagement-analysis)
   - [Task 3: Platform Analysis](#task-3-platform-analysis)
   - [Task 4: Hashtag & Content Strategy](#task-4-hashtag--content-strategy)
   - [Task 5: Campaign Effectiveness](#task-5-campaign-effectiveness)
   - [Task 6: Follower Retention & Loyalty](#task-6-follower-retention--loyalty)
8. [Key Analysis Screenshots](#8-key-analysis-screenshots)
9. [Key Performance Indicators (KPIs)](#9-key-performance-indicators-kpis)
10. [Key Insights & Findings](#10-key-insights--findings)
11. [Business Recommendations](#11-business-recommendations)
12. [How to Explore the Project](#12-how-to-explore-the-project)
13. [Project Limitations](#13-project-limitations)
14. [Author](#14-author)

---

## 1. Project Overview

**Myntra Social Media Analytics for Strategic Branding** is an Excel-based data analytics project focused on evaluating social media performance and developing data-driven branding strategies.

The project analyzes social media posts, platform engagement, hashtags, content types, marketing campaigns, advertising expenditure, and follower growth.

Using Microsoft Excel, the raw datasets are cleaned, organized, analyzed, and transformed into meaningful insights through formulas, PivotTables, charts, and other analytical techniques.

The objective is to understand how different social media platforms and content strategies contribute to audience engagement, campaign performance, and follower growth.

## 2. Business Problem

Social media plays an important role in building brand awareness, engaging audiences, and supporting marketing campaigns.

However, managing multiple platforms and campaigns makes it difficult to identify which strategies are performing effectively.

A business needs to understand:

- Which social media platforms generate the highest engagement?
- Which content formats attract more audience interaction?
- Which hashtags perform better?
- How effective are marketing campaigns relative to their budgets?
- How does advertising expenditure relate to follower growth?
- How can follower growth and audience retention be improved?

This project addresses these questions through structured data analysis and provides insights that can support better social media marketing decisions.

## 3. Project Objectives

- Clean and prepare raw social media datasets for analysis.
- Evaluate engagement performance across different platforms.
- Identify top-performing social media posts.
- Analyze hashtag usage and content-type performance.
- Compare marketing campaign performance and engagement efficiency.
- Examine weekly follower growth and unfollow patterns.
- Understand the relationship between advertising expenditure and follower growth.
- Develop actionable recommendations for improving social media strategy.

## 4. Project Structure

The repository is organized into folders to keep the original dataset, individual analysis workbooks, and important calculation screenshots separate.

```text
Myntra-Social-Media-Analytics/
│
├── Data/
│   └── Myntra_Social_Media_Analytics.xlsx
│
├── Excel_Workbooks/
│   ├── 01_Data_Preprocessing.xlsx
│   ├── 02_Engagement_Analysis.xlsx
│   ├── 03_Platform_Analysis.xlsx
│   ├── 04_Hashtag_Content_Strategy.xlsx
│   ├── 05_Campaign_Effectiveness.xlsx
│   └── 06_Follower_Retention_Loyalty.xlsx
│
├── Screenshots/
│   ├── 01_Data_Preprocessing/
│   ├── 02_Engagement_Analysis/
│   ├── 03_Platform_Analysis/
│   ├── 04_Hashtag_Content_Strategy/
│   ├── 05_Campaign_Effectiveness/
│   └── 06_Follower_Retention_Loyalty/
│
└── README.md
```

## 5. Dataset Description

The project uses a social media analytics dataset containing three main data tables.

| Dataset | Description |
|---|---|
| Post | Contains social media post details, engagement metrics, content types, hashtags, and campaign information. |
| Engagement Summary | Contains weekly platform-level follower information, engagement rates, and advertising expenditure. |
| Campaign Data | Contains campaign details, objectives, budgets, dates, and target platforms. |

### Dataset Details

**1. Post Dataset**

Contains 300 social media post records with 13 columns.

Important fields include:
- Post ID
- Platform
- Date
- Content Type
- Post Text
- Likes, Shares, Comments
- Impressions and Reach
- Clicks
- Hashtags Used
- Campaign Name

**2. Engagement Summary Dataset**

Contains 200 weekly platform-level records with 7 columns.

Important fields include:
- Week Start Date
- Platform
- New Followers
- Unfollows
- Total Followers
- Engagement Rate
- Ad Spend

**3. Campaign Data Dataset**

Contains 4 marketing campaign records with 6 columns.

Important fields include:
- Campaign Name
- Start Date and End Date
- Objective
- Total Budget
- Target Platforms

## 6. Tools & Technologies

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, analysis, and reporting |
| Excel Formulas | Calculating engagement metrics and KPIs |
| PivotTables | Summarizing and comparing social media performance |
| PivotCharts | Visualizing analytical results |
| Power Query | Splitting and transforming hashtag data |
| Conditional Formatting | Highlighting important values and performance |
| Excel Charts | Comparing trends and relationships |

## 7. Project Workflow & Analysis

The project is divided into six tasks, each focusing on a different aspect of social media performance.

### Task 1: Data Preprocessing & Cleaning

**Objective:** Prepare raw datasets for accurate analysis.

Activities performed:
- Checked and removed duplicate records.
- Standardized date formats.
- Reviewed and standardized platform values.
- Applied appropriate numeric and currency formats.
- Split hashtags into individual records for hashtag-level analysis.
- Prepared separate cleaned datasets for further analysis.

**Outcome:** Organized and structured datasets suitable for analytical operations.

### Task 2: Engagement Analysis

**Objective:** Evaluate audience interaction across social media posts.

Activities performed:
- Calculated total engagement using Likes, Shares, and Comments.
- Calculated engagement rate for individual posts.
- Compared average engagement rates across platforms.
- Identified the top 10 posts based on engagement.
- Analyzed Likes, Shares, and Comments by content type and platform.
- Evaluated average clicks and post frequency for individual hashtags.
- Used conditional formatting to highlight top-performing hashtags.

**Outcome:** Identified patterns in audience interaction and evaluated which posts, platforms, and hashtags performed better.

### Task 3: Platform Analysis

**Objective:** Compare social media platform performance.

Activities performed:
- Compared engagement performance across platforms.
- Identified platforms generating higher engagement.
- Analyzed follower growth across platforms.
- Examined the relationship between engagement and advertising expenditure.
- Evaluated the effectiveness of focusing on selected platforms versus a multi-platform strategy.

**Outcome:** Developed a comparative understanding of platform performance to support resource allocation decisions.

### Task 4: Hashtag & Content Strategy

**Objective:** Identify effective hashtags and content formats.

Activities performed:
- Identified the most frequently used hashtags.
- Calculated average engagement performance by hashtag.
- Compared Videos, Images, and Carousels.
- Evaluated content performance using engagement metrics.
- Identified content and hashtag patterns that can support future social media planning.

**Outcome:** Established a data-driven basis for hashtag selection and content strategy.

### Task 5: Campaign Effectiveness

**Objective:** Evaluate marketing campaign performance and engagement efficiency.

Activities performed:
- Calculated total engagement for individual campaigns.
- Compared campaign engagement against allocated budgets.
- Calculated engagement generated per ₹100 of campaign budget.
- Compared campaign performance using engagement-related metrics.
- Examined campaign objectives and target platforms.

**Outcome:** Evaluated campaign engagement efficiency and identified how campaign budgets can be assessed against audience interaction.

**Note:** The calculated engagement ROI is an engagement-efficiency measure, not financial ROI, because revenue and profit data are not available in the dataset.

### Task 6: Follower Retention & Loyalty

**Objective:** Analyze audience growth and follower retention patterns over time.

Activities performed:
- Calculated Net Follower Growth using New Followers minus Unfollows.
- Analyzed weekly net follower growth across platforms.
- Created a line chart to compare weekly follower growth.
- Identified peak follower-growth periods.
- Calculated a 4-week moving average to examine growth trends.
- Created a scatter plot comparing advertising expenditure with net follower growth.

**Outcome:** Evaluated follower growth patterns, audience retention, and the relationship between advertising expenditure and follower acquisition.

## 8. Key Analysis Screenshots

This section showcases selected Excel calculations, PivotTables, and visualizations created during the project. These screenshots provide a visual overview of the analytical work performed across all six tasks.

### Task 1: Data Preprocessing & Cleaning

**Cleaned Dataset**

<img width="1195" height="525" alt="image" src="https://github.com/user-attachments/assets/ea361d2d-9b4d-43ae-a900-f69aa8f5ea06" />

### Task 2: Engagement Analysis

**Engagement Rate Calculation**

<img width="1055" height="361" alt="image" src="https://github.com/user-attachments/assets/8de76d64-5049-4e4a-8bc3-e0d78c2dd4de" />

**Top 10 Performing Posts**

<img width="1050" height="243" alt="image" src="https://github.com/user-attachments/assets/58ffa1d1-c380-4cb6-823f-b929cdd7824a" />

### Task 3: Platform Analysis

**Platform Performance Comparison**

<img width="927" height="242" alt="image" src="https://github.com/user-attachments/assets/3c614e80-6395-47b9-9668-b265981327d6" />

**Follower Growth Comparison**

<img width="932" height="243" alt="image" src="https://github.com/user-attachments/assets/34d5417e-317e-436d-84d8-2c1b38d21712" />

### Task 4: Hashtag & Content Strategy

**Hashtag Performance Analysis**

<img width="1046" height="216" alt="image" src="https://github.com/user-attachments/assets/571f8c9e-52a1-4b8b-973b-3ff915577db3" />

**Content Type Comparison**

<img width="1044" height="306" alt="image" src="https://github.com/user-attachments/assets/bb4b10c3-e84b-4d87-a47d-96f51bdecf13" />

### Task 5: Campaign Effectiveness

**Campaign Total Engagement Calculation**

<img width="1296" height="116" alt="image" src="https://github.com/user-attachments/assets/b60e92d7-7404-4a3d-937a-fe5ac3a7cd54" />

**Campaign Engagement ROI Calculation**

<img width="1240" height="167" alt="image" src="https://github.com/user-attachments/assets/3658c1dd-9680-49d9-870a-cf013052abfa" />

### Task 6: Follower Retention & Loyalty

**Weekly Net Follower Growth**

<img width="1303" height="286" alt="image" src="https://github.com/user-attachments/assets/5a5046e2-4a82-49c7-94bb-c9fc177a2b01" />

**4-Week Moving Average Calculation**

<img width="1112" height="429" alt="image" src="https://github.com/user-attachments/assets/2689627f-35dd-467d-b591-f47a5a8b4458" />

**Advertising Spend vs Net Follower Growth**

<img width="1136" height="302" alt="image" src="https://github.com/user-attachments/assets/c544450b-2424-45a7-85cb-79b8e74c3bb7" />

## 9. Key Performance Indicators (KPIs)

The following metrics were used to evaluate social media performance.

| KPI | Calculation | Purpose |
|---|---|---|
| Total Engagement | Likes + Shares + Comments | Measures total audience interaction |
| Engagement Rate | (Total Engagement / Impressions) × 100 | Measures engagement relative to impressions |
| Average Engagement Rate | Average of post engagement rates | Compares engagement performance |
| Net Follower Growth | New Followers − Unfollows | Measures net audience growth |
| Average Follower Growth | Average Net Follower Growth | Evaluates typical weekly growth |
| Campaign Engagement | Sum of engagement for campaign posts | Measures campaign interaction |
| Engagement per ₹100 | (Total Engagement / Campaign Budget) × 100 | Evaluates engagement efficiency |
| 4-Week Moving Average | Average net growth over the current and previous three weeks | Smooths weekly growth fluctuations |

## 10. Key Insights & Findings

The analysis focuses on identifying patterns across six major areas:

- **Engagement Performance:** Understanding how audience interaction differs across platforms and individual posts.
- **Platform Performance:** Comparing platform engagement and follower growth to identify stronger-performing channels.
- **Content Performance:** Evaluating how different content formats contribute to audience engagement.
- **Hashtag Performance:** Understanding the frequency and engagement performance of individual hashtags.
- **Campaign Efficiency:** Comparing campaign engagement with allocated advertising budgets.
- **Follower Growth:** Identifying weekly growth patterns, peak periods, and the relationship between advertising spend and follower acquisition.

The individual Excel workbooks contain the supporting calculations, summaries, and visualizations used to evaluate these areas.

## 11. Business Recommendations

Based on the analytical areas covered in this project, the following recommendations can guide social media strategy:

1. **Prioritize High-Performing Platforms:** Allocate resources based on engagement and follower-growth performance rather than relying on platform popularity alone.
2. **Optimize Content Strategy:** Focus on content formats that demonstrate stronger audience interaction.
3. **Use Hashtags Strategically:** Prioritize relevant hashtags that show better engagement performance instead of relying only on frequently used tags.
4. **Monitor Campaign Efficiency:** Compare campaign engagement against spending to identify more efficient marketing activities.
5. **Track Follower Growth Regularly:** Monitor new followers, unfollows, and net growth to understand audience retention.
6. **Evaluate Advertising Spend:** Use follower-growth trends alongside advertising expenditure when planning future campaigns.

These recommendations should be validated against the actual results in the analysis workbooks before being used for real marketing decisions.

## 12. How to Explore the Project

To explore the project:

1. Clone or download this GitHub repository.
2. Open the `Data` folder to access the original dataset.
3. Open the `Excel_Workbooks` folder.
4. Start with `01_Data_Preprocessing.xlsx` to understand the cleaning process.
5. Explore the remaining workbooks in numerical order to follow the complete analysis workflow.
6. Review the PivotTables, formulas, charts, and calculated metrics in each workbook.
7. Visit the `Screenshots` folder or the Key Analysis Screenshots section above to view selected calculations and visualizations.

**Recommended:** Use Microsoft Excel to view the workbooks and interact with the PivotTables and charts.

## 13. Project Limitations

- The analysis is limited to the fields and records available in the provided dataset.
- The dataset does not contain actual sales revenue, profit, or conversion value information; therefore, financial campaign ROI cannot be calculated.
- Engagement generated per ₹100 spent is used as an engagement-efficiency indicator.
- The relationship between advertising expenditure and follower growth does not establish causation.
- The analysis reflects the available reporting period and may not represent long-term social media performance.
- Campaign performance comparisons are limited by the available campaign and post-level information.

## 14. Author

**Pranita Shirsekar**

Aspiring Data Analyst | Business Analyst

- GitHub: [pranita662024](https://github.com/pranita662024)
- LinkedIn: [Pranita Shirsekar](https://www.linkedin.com/in/pranita-shirsekar-9a8a4128b/)

---

*This project was completed as part of a practical social media analytics exercise, applying Microsoft Excel techniques to transform raw data into meaningful business insights.*
