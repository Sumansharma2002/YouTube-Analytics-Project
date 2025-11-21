📊 YouTube Analytics Dashboard Project

This project analyzes YouTube channel performance using two interactive Tableau dashboards. It focuses on views, revenue, engagement, CTR, retention, and RPM distribution to give deep insights into content performance and audience behavior.

## 🚀 Project Overview

This project visually breaks down how different videos on the channel perform in terms of:

Thumbnail CTR

Engagement rate

Audience retention

Views & revenue patterns

RPM distribution

Content discovery performance

Video quality vs audience response

The analysis is divided into two dashboards, each with a specific purpose.

🎛️ Dashboard 1 — YouTube Channel Performance Dashboard

Goal: Understand the overall performance of the YouTube channel.

✔️ Contents:

Total views

Total revenue

Total new subscribers

Average engagement rate (%)

Average RPM

Trend chart: Monthly views vs revenue

Top 10 Revenue Videos

This dashboard gives a high-level overview of how the channel is performing over time.

🎛️ Dashboard 2 — Content Discovery & Deep Dive

This dashboard is split into 2 sections for better storytelling.

Section A — Content Discovery & Thumbnail Performance

Includes:

Top 10 Videos by Thumbnail CTR

CTR Heatmap by Engagement Level × View Level

CTR vs Views Bubble Plot

Goal: Help identify why some videos get more clicks and which thumbnails attract higher traffic.

Section B — Content Quality & Revenue Insights

Includes:

Engagement vs Views Scatter Plot

Top Videos by Audience Retention

RPM Distribution (Box Plot)

Goal: Analyze audience behavior, retention quality, and how well videos convert views into revenue.

🧹 Data Cleaning & Preparation (Done in Google Colab)

The data cleaning steps included:

Removing duplicates

Fixing inconsistent column names

Handling missing values

Converting metrics to numeric formats

Calculating additional fields such as:

Engagement categories

CTR categories

Retention categories

View buckets (Low, Medium, High)

Exported the cleaned dataset into CSV format for Tableau.

📊 Tools Used

Python (Google Colab)

Pandas

NumPy

Tableau Public for interactive dashboard creation

GitHub for project hosting