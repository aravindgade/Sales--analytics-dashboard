# Sales Analytics Dashboard - Power BI

## Problem
Businesses can't see which product, region, and category drives sales.

## Solution
3-page Power BI Dashboard:
- Page 1: Sales Overview - Total Sales 138.5K, Top Category Technology, Top Region North
- Page 2: A/B Test - Version B has 5x more Time Spent than Version A
- Page 3: Sales Trend - Peak Day 6, Top Product Laptop

## Flagsmith Feature Flags
Flag: dashboard_version - Controls A/B test.
- If flag = OFF -> Users see Version A
- If flag = ON -> Users see Version B
This allows testing without redeploying code.

## Files
- Aravind_AB_TEST_Dashboard.pbix = Power BI Dashboard

## How to Run
Open .pbix file in Power BI Desktop
