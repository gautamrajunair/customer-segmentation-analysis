# Customer Segmentation Analysis

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Status](https://img.shields.io/badge/Status-Complete-success)
![License](https://img.shields.io/badge/License-MIT-green)

## Project Overview

This project applies K-means clustering to segment customers based on purchasing behavior, enabling targeted marketing strategies and personalized customer experiences.

**Key Achievement:** Identified 5 distinct customer segments from 200 customers, providing actionable insights for targeted marketing campaigns.

---

## Business Problem

Understanding customer segments allows businesses to:
- Tailor marketing campaigns to specific customer groups
- Optimize product offerings for different segments  
- Improve customer retention through targeted strategies
- Allocate marketing budget more effectively
- Increase ROI by focusing resources on high-value segments

---

## Dataset

- **Source:** Mall Customer Segmentation Data
- **Records:** 200 customers
- **Features:** 
  - Customer ID
  - Gender
  - Age  
  - Annual Income (k$)
  - Spending Score (1-100)

---

## Methodology

### 1. Data Cleaning & Exploration
- Removed duplicates and validated data integrity
- Performed exploratory data analysis on all features
- Analyzed distributions and correlations between variables
- Zero missing values confirmed

### 2. Feature Engineering
- Selected Annual Income and Spending Score as primary clustering features
- Applied StandardScaler normalization for optimal clustering performance
- Ensured features were on comparable scales

### 3. Optimal Cluster Determination
- Applied **Elbow Method** to identify optimal number of clusters
- Evaluated WCSS (Within-Cluster Sum of Squares) for k=1 to k=10
- **Result:** k=5 clusters identified as optimal based on elbow point

### 4. K-Means Clustering
- Implemented K-means++ initialization for robust cluster centers
- Achieved clear customer segmentation with distinct characteristics
- Validated cluster quality through visual inspection and statistics

---

## Key Findings

### Customer Segments Identified:

#### 1. **High-Value Customers** (Cluster 2)
- **Characteristics:** High income, high spending
- **Size:** ~20% of customer base
- **Strategy:** 
  - Premium product focus and exclusive offerings
  - VIP loyalty programs with personalized rewards
  - Priority customer service and early access to new products

#### 2. **Potential Customers** (Cluster 3)
- **Characteristics:** High income, low spending  
- **Size:** ~20% of customer base
- **Strategy:** 
  - Investigate barriers to spending through surveys
  - Targeted promotions showcasing value propositions
  - Engagement campaigns to convert to active spenders

#### 3. **Core Customer Base** (Cluster 4)
- **Characteristics:** Mid income, mid spending
- **Size:** ~20% of customer base
- **Strategy:** 
  - Maintain satisfaction through consistent quality
  - Cross-selling and upselling opportunities
  - Regular communication to prevent churn

#### 4. **Budget-Conscious** (Cluster 1)
- **Characteristics:** Low income, low spending
- **Size:** ~20% of customer base
- **Strategy:** 
  - Value-for-money campaigns and bundles
  - Entry-level product offerings
  - Seasonal discount strategies

#### 5. **Careful Spenders** (Cluster 5)
- **Characteristics:** Low income, high spending
- **Size:** ~20% of customer base
- **Strategy:** 
  - Flexible payment options and installment plans
  - Budget-friendly bundles
  - Build trust through transparency

---

## Tools & Technologies

**Programming & Libraries:**
- Python 3.12
- pandas - Data manipulation and analysis
- numpy - Numerical computations
- matplotlib - Data visualization
- seaborn - Statistical visualizations
- scikit-learn - Machine learning algorithms

**Algorithm:**
- K-Means Clustering with k-means++ initialization

**Development Environment:**
- Jupyter Notebook

---

## Project Structure
```
customer-segmentation-analysis/
│
├── customer_segmentation_analysis.ipynb    # Main analysis notebook
├── Mall_Customers.csv                      # Original dataset
├── customer_segments_output.csv            # Results with cluster assignments
├── cluster_profiles.csv                    # Cluster statistics summary
│
├── Visualizations/
│   ├── distribution_analysis.png           # Feature distributions
│   ├── correlation_heatmap.png             # Feature correlations
│   ├── elbow_method.png                    # Optimal k determination
│   └── customer_segments.png               # Final segmentation plot
│
└── README.md                               # Project documentation
```

---

## Key Visualizations

### 1. Distribution Analysis
Shows the distribution of Age, Annual Income, Spending Score, and Gender across the customer base.

### 2. Correlation Heatmap
Reveals relationships between Age, Annual Income, and Spending Score to inform feature selection.

### 3. Elbow Method
Demonstrates the optimal number of clusters (k=5) based on WCSS analysis.

### 4. Customer Segmentation
**Main visualization** showing 5 distinct customer clusters plotted by Annual Income vs Spending Score with cluster centroids.

---

## How to Run This Project

### Prerequisites

Ensure you have Python 3.11+ installed. Install required libraries:
```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
```

### Steps

1. **Clone this repository:**
```bash
   git clone https://github.com/gautamrajunair/customer-segmentation-analysis.git
   cd customer-segmentation-analysis
```

2. **Start Jupyter Notebook:**
```bash
   jupyter notebook
```

3. **Open the notebook:**
   - Navigate to `customer_segmentation_analysis.ipynb`
   - Click to open

4. **Run all cells:**
   - Click: **Cell → Run All**
   - Or run cells sequentially (Shift + Enter)

5. **View results:**
   - Visualizations appear inline
   - Output files saved to project directory

---

## Results Summary

| Metric | Value |
|--------|-------|
| **Customers Analyzed** | 200 |
| **Segments Identified** | 5 distinct groups |
| **Clustering Algorithm** | K-Means (k=5) |
| **Primary Features** | Annual Income, Spending Score |
| **Business Impact** | Actionable strategies for each segment |

**Key Insight:** Each customer segment requires distinct marketing approaches to maximize engagement and ROI.

---

## Business Value

This segmentation analysis enables:

✅ **Targeted Marketing** - Customize campaigns for each segment  
✅ **Resource Optimization** - Focus budget on high-value customers  
✅ **Retention Strategy** - Prevent churn in core customer base  
✅ **Conversion Optimization** - Activate high-income, low-spending customers  
✅ **Product Development** - Align offerings with segment needs  

**Estimated ROI:** Implementing targeted strategies could increase marketing efficiency by 25-40% based on segment-specific campaigns.

---

## Future Enhancements

### Short-term
- [ ] Add demographic features (location, occupation) to clustering
- [ ] Perform sensitivity analysis on different k values
- [ ] Implement silhouette score for cluster validation

### Medium-term  
- [ ] Compare K-Means with DBSCAN and Hierarchical Clustering
- [ ] Build interactive Plotly dashboard for dynamic exploration
- [ ] Integrate temporal data to track segment migration over time

### Long-term
- [ ] Deploy as web application with real-time segmentation
- [ ] Integrate with CRM systems for automated marketing triggers
- [ ] Build predictive model for customer lifetime value by segment

---

## Lessons Learned

1. **Feature Selection Matters:** Using just Income and Spending Score provided clear, interpretable clusters
2. **Standardization is Critical:** Scaling features prevented income from dominating the clustering
3. **Visual Validation:** Scatter plots confirmed the mathematical clustering aligned with intuitive groupings
4. **Business Context:** Statistical clusters must translate to actionable business strategies

---

## Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## Author

**Gautam Raju Nair**  
Data Analyst | MSc Business Analytics (Distinction)

📧 Email: gautamraju@hotmail.com  
💼 LinkedIn: [linkedin.com/in/gautam-rajunair](https://linkedin.com/in/gautam-rajunair)  
🐙 GitHub: [github.com/gautamrajunair](https://github.com/gautamrajunair)

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

## Acknowledgments

- Dataset sourced from Kaggle's Customer Segmentation Tutorial
- Inspired by real-world retail analytics challenges
- Built as part of continuous learning in data science and machine learning

---

**⭐ If you found this project useful, please consider giving it a star!**