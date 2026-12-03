# 📊 SWYNEX – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the Google Play Store Apps dataset to identify trends, patterns, and useful business insights. It was completed as **Task 2** of my internship journey with **SWYNEX Technologies**.

---

## 📂 Dataset

| Detail     | Description                                                                                   |
| ---------- | --------------------------------------------------------------------------------------------- |
| Source     | [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps) |
| Records    | 10,357                                                                                        |
| Columns    | 13                                                                                            |
| Categories | 33                                                                                            |

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🔍 Analysis Performed

1. Dataset overview and descriptive statistics.
2. Category-wise app count and average rating analysis.
3. Total installs by category.
4. Free vs Paid app comparison.
5. Top 10 most installed apps.
6. App rating distribution.
7. Reviews vs Installs correlation analysis.
8. Content rating distribution.

---

## 💡 Key Findings & Business Insights

1. **Most Common Category:** FAMILY has the highest number of apps (1,943).
2. **Highest Average Rating:** EVENTS has the highest average rating (4.40).
3. **Most Installed Category:** GAME leads with approximately 31.54 billion installs.
4. **App Pricing:** 9,592 apps are Free and 765 are Paid.
5. **Rating Comparison:** Paid apps have a slightly higher average rating (4.27) than Free apps (4.20).
6. **Installation Reach:** Free apps have a much higher average install count (approximately 15.28 million) than Paid apps (approximately 90,491).
7. **Reviews & Installs:** A positive correlation of 0.635 indicates that apps with more installs tend to receive more reviews.
8. **Content Rating:** Everyone-rated apps dominate the dataset with 8,382 apps (approximately 80.9%).

---

## 📈 Visualizations

The project includes the following charts:

- Top 10 Categories by Number of Apps
- Top 10 Categories by Average Rating
- Top 10 Categories by Total Installs
- Free vs Paid Apps Average Rating
- Top 10 Most Installed Apps
- App Rating Distribution
- Reviews vs Installs Relationship
- Content Rating Distribution

---

## 🖼️ Dashboard Summary

A single-view summary of all the charts and key insights from this analysis.

![Google Play Store Apps Data Analysis Dashboard](SWYNEX-Exploratory-Data-Analysis/charts/dashboard_summary.png)

---

## 🗂️ Project Structure

```
SWYNEX-Exploratory-Data-Analysis/
├── data/
│   └── googleplaystore_cleaned.csv
├── notebooks/
│   └── exploratory_data_analysis.ipynb
├── charts/
│   ├── dashboard_summary.png
│   ├── top_10_categories.png
│   ├── top_10_category_ratings.png
│   ├── top_10_category_installs.png
│   ├── free_vs_paid_rating.png
│   ├── top_10_most_installed_apps.png
│   ├── app_rating_distribution.png
│   ├── reviews_vs_installs.png
│   └── content_rating_distribution.png
```

---

## ✅ Conclusion

The analysis highlights the dominance of Free apps, the popularity of the FAMILY and GAME categories, and the positive relationship between app installs and reviews. These findings provide a useful overview of the Google Play Store app landscape.

---

## 👤 Author

**Sabbir Hossain**
Aspiring Data Analyst | Python | SQL | Power BI
