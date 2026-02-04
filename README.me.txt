# Task 12: Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on customer segmentation using the **K-Means clustering algorithm**.  
The objective is to group customers based on their purchasing behavior so businesses can better understand customer patterns and improve marketing strategies.

---

## 📂 Dataset Information
- **Dataset Name:** Mall Customer Segmentation Dataset
- **Source:** Kaggle
- **File Name:** Mall_Customers.csv

### Dataset Features
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## 🛠️ Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## ⚙️ Methodology
1. Loaded the dataset using Pandas.
2. Performed basic data exploration and cleaning.
3. Removed the `CustomerID` column as it is not useful for clustering.
4. Selected **Annual Income** and **Spending Score** as features.
5. Standardized the data using `StandardScaler`.
6. Applied the **Elbow Method** to find the optimal number of clusters.
7. Built the K-Means clustering model.
8. Assigned cluster labels to customers.
9. Visualized the clusters using scatter plots.
10. Saved the final segmented data to a new CSV file.

---

## 📊 Deliverables
- Elbow Method visualization
- Customer segmentation scatter plot
- Segmented dataset (`segmented_customers.csv`)
- Jupyter Notebook implementation

---


---

## 🎯 Results
The K-Means algorithm successfully segmented customers into distinct groups based on income and spending behavior. These insights can help businesses target customers more effectively.

---

## 🧾 Conclusion
Customer segmentation using K-Means clustering is an effective unsupervised learning approach for identifying patterns within customer data and supporting data-driven business decisions.

---

### Presented by  
**Celein Mathew**
