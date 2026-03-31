# Cohort Analysis – Customer Retention

## 📊 Objective
Analyze customer retention patterns over time using cohort analysis to understand user behavior and identify churn trends.

---

## 🧠 What is Cohort Analysis?
Cohort analysis groups users based on a shared characteristic (such as first purchase month) and tracks their behavior over time.

---

## 📂 Dataset
- E-commerce transactional dataset
- Contains:
  - CustomerID
  - InvoiceDate
  - Quantity
  - Price

---

## 🔧 Steps Performed

### 1. Data Cleaning
- Removed missing CustomerID
- Filtered out negative quantities (returns)
- Converted InvoiceDate to datetime format

---

### 2. Cohort Creation
- Identified first purchase month for each customer
- Assigned cohort group based on this month

---

### 3. Cohort Index
- Calculated time difference (in months) from first purchase
- Used to track user activity over time

---

### 4. Cohort Table
- Grouped users by CohortMonth and CohortIndex
- Counted unique users

---

### 5. Retention Calculation
- Converted user counts into retention percentages

---

### 6. Visualization
- Created heatmap using Seaborn to visualize retention trends

---

## 📈 Key Insights

- Significant drop observed after the first month
- Retention stabilizes in later months
- Variation across cohorts suggests differences in user behavior or acquisition quality

---

## ✅ Conclusion

Customer retention drops sharply after initial interaction, indicating potential issues in onboarding or early user experience. Improving initial engagement can help reduce churn.

---

## 🚀 Tools Used

- Python (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn)

---

## 📁 Files

- `cohort_analysis.ipynb` → Full analysis
- `online_retail.csv` → Dataset
