# 📈Marketing Campaigns A/B Testing

# 📖 Project Overview
Marketing campaigns require continuous evaluation to determine whether advertisements truly influence customer purchasing behavior.
This project analyzes a real-world marketing dataset to compare users exposed to advertisements against users.

# 🎯 Problem Statement

Businesses invest heavily in digital advertising, but not every campaign delivers measurable results.

This project aims to answer the following business questions:

- Does advertising improve customer conversion compared to PSA?
- Is the difference in conversion statistically significant?
- Which weekdays generate the highest conversions?
- Which hours are most effective for displaying advertisements?
- How can marketing campaigns be optimized for better performance?

---

# 🎯 Project Objectives

- Perform data cleaning and preprocessing.
- Understand customer behavior through EDA.
- Compare advertisement and PSA groups.
- Identify the best-performing weekdays and hours.
- Validate results using statistical hypothesis testing.
- Provide actionable business recommendations.

  ---
  # 📂 Dataset Information

The dataset contains customer interactions during a marketing campaign.
Dataset link :
Csv file :https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing

---
# 📚 Data Dictionary

| Column | Description |
|---------|-------------|
| **test_group** | Indicates whether the customer viewed an Advertisement (`ad`) or Public Service Announcement (`psa`). |
| **converted** | Customer conversion status (`True` = Purchased, `False` = Not Purchased). |
| **total_ads** | Total number of advertisements viewed by the customer. |
| **most_ads_day** | Weekday on which the customer viewed the highest number of advertisements. |
| **most_ads_hour** | Hour during which the customer viewed the highest number of advertisements. |

----
# 🛠 Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook


---

# 📁 Project Structure

```
Marketing-Campaign-Analysis/
│
├── Dataset/
│   └── marketing_campaign.csv
│
├── Notebook/
│   └── Marketing_ABTesting.ipynb
│
├── Images/
│
├── README.md
│
└── requirements.txt
```


# 🧹 Data Cleaning

The dataset was prepared before analysis by performing the following preprocessing steps:

- Removed unnecessary columns.
- Checked for duplicate records.
- Verified missing values.
- Validated data types.
- Examined categorical variables.
- Prepared the dataset for visualization and statistical analysis.

---
# 📊 Exploratory Data Analysis

EDA was conducted to understand customer behavior and campaign performance.

The analysis focused on:

- Distribution of advertisement vs PSA groups
- Conversion rates
- Advertisement frequency
- Customer engagement
- Weekday-wise performance
- Hour-wise performance# 📈 Visualizations

The project includes multiple visualizations to communicate business insights effectively.

### Visuals Created

- 📊 Count Plots
- 📊 Bar Charts
- 📈 Conversion Rate Comparison
- 📅 Weekday Analysis
- 🕒 Hourly Conversion Analysis

The exploratory analysis helped identify important trends before applying statistical tests.

---
### Key Insights

- Advertisement group achieved significantly higher conversions than PSA.
- Nearly all customer engagement came from advertisement exposure.
- Monday and Tuesday recorded the highest conversion rates.
- Peak engagement occurred during **3–4 PM** and **8–9 PM**.

# 🧪 A/B Testing

A/B Testing was performed to compare conversion rates between the Advertisement and PSA groups.**

### Hypotheses

**Null Hypothesis (H₀)**

There is no significant difference in conversion rates between Advertisement and PSA groups.

**Alternative Hypothesis (H₁)**

There is a significant difference in conversion rates between Advertisement and PSA groups.

### Conclusion

The statistical test showed that customers exposed to advertisements converted at a significantly higher rate than customers who viewed PSA, indicating that the advertising campaign was effective.

---

# 📉 ANOVA Testing

ANOVA (Analysis of Variance) was conducted to evaluate whether conversion rates differ across multiple groups.

### Tests Performed

### 📅 Weekday ANOVA

Purpose:

Determine whether conversion rates vary significantly across different days of the week.

### 🕒 Hourly ANOVA

Purpose:

Determine whether conversion rates vary significantly across different hours of the day.

### Conclusion

The ANOVA results indicate that both the **day** and **hour** of advertisement exposure have a statistically significant impact on customer conversions.

---

# 💡 Key Findings

- Advertisement campaigns outperform Public Service Announcements.
- Advertisement exposure significantly increases customer conversions.
- Monday and Tuesday generate the strongest campaign performance.
- Peak conversion hours are around **3–4 PM** and **8–9 PM**.
- Customer engagement varies significantly based on advertisement timing.

---

# 🚀 Recommendations

Based on the statistical analysis:

- ✅ Prioritize Advertisement campaigns over PSA campaigns.
- ✅ Increase ad delivery during high-converting hours (3–4 PM and 8–9 PM).
- ✅ Allocate more advertising budget on Mondays and Tuesdays.
- ✅ Optimize advertisement frequency without overwhelming customers.
- ✅ Continuously validate campaign performance using statistical testing before making marketing decisions.
---

# 👩‍💻 Author


