# Banking-Product-Recommendation-Analysis

SQL Server and Power BI analysis of customer interaction logs (400,000 records across 84,375 users, Jan to Mar 2023) using weighted SQL scoring and window functions to rank banking offers without machine learning.

## Overview
This project focuses on analyzing customer interaction logs to rank and recommend personalized banking solutions. By transforming raw behavioral data into a weighted scoring system in SQL Server and visualizing conversion patterns in Power BI, the project identifies relevant products for customers based on their interaction history, time/screen context, and segment profile.

## Problem Statement
The delivery of personalized solutions must be ranked based on customer needs derived through contextual data points. The goal is to generate relevant product recommendations, rank suitable combinations of available offers, and surface them through appropriate interfaces to support customer engagement and long-term relationship value.

## Key Questions Addressed

### 1. How can we use customer behavior and context to rank solutions?
- Score product interactions (`DISPLAY`, `CLICK`, `CHECKOUT`) in SQL Server using clear business weights (for example, weighting `CHECKOUT` higher than `CLICK` and `DISPLAY` on product rows).
- Group and rank offers using `DENSE_RANK()` / `ROW_NUMBER()` across customer segments (`segment`, `beh_segment`), app screen (`page`), and time of day (`tod`).
- Keep raw data quirks documented rather than hidden, including 30,317 duplicate rows and 173,638 `DISPLAY` rows (`43.41%`) where `item` is `NONE` and `item_descrip` is `NULL`.

### 2. Based on previous product choices, what are the top five products for a specific customer?
- Pull a customer's historical interactions and segment context (`income_segment`, `behavioural_segment`, `activity_status`) from `dbo.clean_interactions`.
- Rank candidate products using the weighted score within matching context while excluding products the customer has already checked out.
- Return the top 5 ranked offers per customer/context in SQL and expose the results for filtering and review in Power BI.

### 3. How do we handle new customers or cold-start users with limited history?
- Rely on the `active_ind` status (`Cold Start`, `Semi Active`, `Active`) and segment attributes (`segment` and `beh_segment`).
- Fall back to top-performing products within the same `segment`, `beh_segment`, and `tod` slot rather than relying on individual history.
- Apply basic business guardrails such as avoiding repetitive low-value prompts and surfacing high-conversion entry offers first.

### 4. How do we measure the effectiveness of these recommendations?
- Track funnel volume and conversion rates in Power BI (`DISPLAY` to `CLICK` to `CHECKOUT` and click-to-checkout percentage) across segments and product categories (`LEND`, `INSURE`, `LIFESTYLE`, `CONNECT`, `INVEST`, `TRANSACT`).
- Check recommendation hit rate / top-5 overlap against observed checkouts alongside offer coverage across the product catalog.
- Validate changes in practice using controlled A/B tests and holdout groups before rolling out ranking rules broadly.

## Repository Contents
- `banking_offer_ranking.sql` - SQL Server script for data cleaning, quality checks, KPI views, and rule-based ranking.
- `Banking_Product_Recommendation.pbix` - Power BI report tracking funnel conversion, segment performance, and ranked offers.
- `README.md` - Project summary, methodology, and answers to the core challenge questions.
