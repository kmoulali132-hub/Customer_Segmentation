# 📊 Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project focuses on customer segmentation using the **Telco Customer Churn Dataset**. The goal is to group customers into meaningful segments based on their behavior and spending patterns. By applying the **K-Means Clustering** algorithm, businesses can better understand different customer groups and make data-driven decisions for marketing and customer retention.

---

## 🎯 Objective

- Perform customer segmentation using Machine Learning.
- Group customers based on tenure, monthly charges, and total charges.
- Identify different customer profiles.
- Visualize customer clusters for better business insights.

---

## 📂 Dataset

- **Dataset:** Telco Customer Churn Dataset
- **Total Records:** 7,043
- **Features Used:**
  - Tenure
  - MonthlyCharges
  - TotalCharges

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📋 Project Workflow

1. Imported the required libraries.
2. Loaded the dataset.
3. Cleaned and preprocessed the data.
4. Selected important numerical features.
5. Standardized the data using StandardScaler.
6. Applied the Elbow Method to determine the optimal number of clusters.
7. Built a K-Means Clustering model.
8. Assigned customers to clusters.
9. Visualized customer segments.
10. Exported the final segmented dataset.

---

## 📊 Customer Segments

The K-Means algorithm divided customers into **4 distinct clusters**.

| Cluster | Description |
|---------|-------------|
| Cluster 0 | Loyal customers with long tenure and lower monthly charges |
| Cluster 1 | Premium customers with high monthly charges and high total spending |
| Cluster 2 | New customers with low spending |
| Cluster 3 | Customers with shorter tenure and higher monthly charges |

---

## 📈 Visualizations

The project includes the following visualizations:

- Elbow Method
- Cluster Distribution
- Customer Segmentation Scatter Plot

---

## 📁 Project Structure

```
Task3_Customer_Segmentation/
│── customer_segmentation.ipynb
│── Cleaned_Telco_Customer_Churn.csv
│── Customer_Segmentation_Output.csv
│── README.md
```

---

## 📌 Results

- Successfully segmented **7,043 customers** into **4 clusters**.
- Identified customer groups with different spending and subscription behaviors.
- Generated insights that can support targeted marketing strategies and customer retention initiatives.

---

## 🚀 Future Improvements

- Test additional clustering algorithms such as DBSCAN or Hierarchical Clustering.
- Include more customer features for deeper segmentation.
- Build an interactive dashboard using Power BI or Streamlit.

---

## 👨‍💻 Author

**Harsha Taj**

Computer Science Engineering Student | Aspiring Data Analyst

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
