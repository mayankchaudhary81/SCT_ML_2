# Customer Segmentation Analysis using K-Means Clustering

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.1%2B-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Internship Information

- **Intern:** Mayank Chaudhary
- **Intern ID:** SCT/AUG25/5568
- **Email:** chaudharymayank8928@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/-mayank-chaudhary
- **Company:** SkillCraft Technology
- **Repository:** SCT_ML_2
- **Task:** ML Internship Task 2

## 🎯 Project Overview

This project implements a **K-means clustering algorithm** to segment customers of a retail store based on their purchase history and demographics. The analysis is provided as a complete Jupyter notebook that helps identify distinct customer groups that can be targeted with specific marketing strategies to maximize business value.

## 📊 Dataset Information

- **Source:** `Mall_Customers.csv`
- **Size:** 200 customer records
- **Features:**
  - `CustomerID`: Unique identifier for each customer
  - `Gender`: Customer gender (Male/Female)
  - `Age`: Customer age in years
  - `Annual Income (k$)`: Annual income in thousands of dollars
  - `Spending Score (1-100)`: Score assigned based on customer behavior and purchasing data

## 🔬 Methodology

### 1. Data Exploration & Visualization
- Statistical analysis of customer demographics and spending patterns
- Correlation analysis between different features
- Distribution analysis of key metrics

### 2. Data Preprocessing
- Feature selection and standardization
- Data scaling using StandardScaler
- Handling of categorical variables

### 3. Optimal Cluster Selection
- **Elbow Method**: Determining the optimal number of clusters using Within-Cluster Sum of Squares (WCSS)
- **Silhouette Score**: Evaluating cluster quality and separation
- Comparative analysis of different k values

### 4. K-Means Clustering Implementation
- Application of K-means algorithm with optimal parameters
- Cluster assignment and validation
- Performance evaluation using silhouette score

### 5. Cluster Visualization & Analysis
- 2D and 3D visualizations of customer segments
- Cluster characteristics and distribution analysis
- Centroid analysis and interpretation

### 6. Business Insights & Marketing Recommendations
- Detailed analysis of each customer segment
- Actionable marketing strategies for each cluster
- ROI optimization recommendations

## 🔧 Technical Implementation

### Data Preprocessing
```python
# Feature selection
features = ['Age', 'Annual Income (k$)', 'Spending Score (1-100)']

# Standardization
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

### Optimal Cluster Selection
```python
# Elbow Method + Silhouette Score
for k in range(2, 11):
    kmeans = KMeans(n_clusters=k, random_state=42, n_init=10)
    labels = kmeans.fit_predict(X_scaled)
    silhouette_scores.append(silhouette_score(X_scaled, labels))
```

### K-Means Implementation
```python
# Final clustering with optimal k
kmeans_final = KMeans(n_clusters=optimal_k, random_state=42, n_init=10)
cluster_labels = kmeans_final.fit_predict(X_scaled)
```

## 🚀 Quick Start

### Prerequisites

```bash
# Install required packages
pip install -r requirements.txt
```

### Running the Analysis

```bash
# Start Jupyter Notebook
jupyter notebook customer_segmentation_analysis.ipynb
```

Then run all cells in the notebook to execute the complete customer segmentation analysis.

## 📁 Project Structure

```
SCT_ML_2/
│
├── Mall_Customers.csv                          # Raw dataset
├── customer_segmentation_analysis.ipynb       # Complete analysis notebook
├── requirements.txt                           # Dependencies
├── README.md                                  # Project documentation
└── customer_segments.csv                     # Output with cluster assignments
```

## 📊 Expected Customer Segments

Based on the analysis, customers are typically segmented into:

### 🌟 High Value Customers
- **Profile:** High income, high spending score
- **Strategy:** Premium products, loyalty programs, personalized service

### 💰 High Income, Low Spending
- **Profile:** High income, low spending score
- **Strategy:** Targeted promotions, incentives to increase spending

### 🛍️ High Spending, Low Income
- **Profile:** Low income, high spending score
- **Strategy:** Budget-friendly options, value deals, frequent promotions

### �� Budget Conscious
- **Profile:** Low income, low spending score
- **Strategy:** Affordable products, discounts, basic service packages

### 🎯 Moderate Customers
- **Profile:** Average income and spending
- **Strategy:** Balanced approach, seasonal promotions, mid-range products

## 🎨 Visualizations Included

1. **Data Distribution Analysis**
   - Age, Income, and Spending Score histograms
   - Gender distribution pie chart
   - Correlation heatmap

2. **Cluster Optimization**
   - Elbow method plot
   - Silhouette score analysis

3. **Customer Segmentation**
   - 2D scatter plots (Income vs Spending, Age vs Spending)
   - 3D visualization of all features
   - Cluster centroids and boundaries

4. **Business Analysis**
   - Cluster size distribution
   - Average metrics per segment

## 📈 Business Impact

### Marketing Strategy Optimization
- **Segment-specific campaigns**: Tailored marketing messages for each customer group
- **Resource allocation**: Efficient budget distribution across segments
- **Customer retention**: Targeted retention strategies based on segment characteristics

### Revenue Growth Opportunities
- **Personalization**: Customized product recommendations
- **Pricing strategies**: Differentiated pricing based on segment willingness to pay
- **Cross-selling**: Targeted cross-selling opportunities within segments

## 🔧 Technical Features

### Algorithm Characteristics
- **Clustering Algorithm:** K-means with K-means++ initialization
- **Optimization:** Elbow method + Silhouette score
- **Preprocessing:** StandardScaler normalization
- **Reproducibility:** Random state set to 42

### Code Quality
- **Object-oriented design:** Clean, modular architecture
- **Error handling:** Comprehensive exception handling
- **Documentation:** Detailed docstrings and comments
- **Flexibility:** Configurable parameters and methods

### Libraries Used
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **scikit-learn**: Machine learning algorithms
- **jupyter**: Interactive development environment

## 📊 Expected Outputs

1. **customer_segments.csv** - Main results with cluster assignments
2. **Multiple visualizations** - Data distributions, cluster plots, 3D visualizations
3. **Notebook output** - Detailed analysis results and business insights displayed in notebook cells

## 🎯 Project Success Metrics

✅ **Complete Implementation:** All required functionality implemented  
✅ **Data Analysis:** Comprehensive exploration and preprocessing  
✅ **Optimal Clustering:** Scientific approach to cluster selection  
✅ **Visualization:** Multiple chart types for insights  
✅ **Business Value:** Actionable marketing recommendations  
✅ **Documentation:** Thorough project documentation  
✅ **Code Quality:** Professional, maintainable codebase  

## 📝 Key Insights

1. **Successful Implementation:** Complete K-means clustering solution
2. **Business-Ready:** Actionable insights for marketing teams
3. **Scalable:** Easily adaptable for larger datasets
4. **Educational:** Well-documented for learning purposes
5. **Professional:** Production-ready code structure

## 🎯 Future Enhancements

1. **Advanced Features**: Include purchase frequency, seasonality, product categories
2. **Real-time Analysis**: Implement streaming data processing
3. **Predictive Modeling**: Build models to predict customer segment transitions
4. **A/B Testing**: Framework for testing marketing strategies
5. **Interactive Dashboard**: Web-based visualization interface

## 📝 Conclusion

This customer segmentation analysis provides actionable insights for:
- **Marketing Teams**: Targeted campaign development
- **Sales Teams**: Lead prioritization and approach strategies
- **Product Teams**: Product development aligned with customer needs
- **Management**: Strategic decision-making based on customer insights

The K-means clustering approach effectively identifies distinct customer segments, enabling data-driven marketing strategies that can significantly improve customer engagement and business profitability.

## 🤝 Contributing

Feel free to contribute to this project by:
1. Reporting bugs or issues
2. Suggesting new features
3. Improving documentation
4. Optimizing algorithms

**✅ Customer Segmentation Analysis Successfully Implemented**  
**📊 Ready for deployment and business use**  
**🎯 All internship requirements fulfilled**