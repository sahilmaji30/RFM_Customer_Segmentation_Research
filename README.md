# RFM-Based Customer Segmentation Analysis

## Project Overview

This project focuses on customer segmentation using the Recency, Frequency, and Monetary (RFM) analysis technique. The objective is to identify different customer groups based on their purchasing behaviour and provide actionable business insights that can help improve customer retention, engagement, and revenue generation.

The analysis uses Python for data cleaning and customer segmentation, followed by Power BI for interactive dashboard development and business insights.

## Objectives

- Analyze customer purchasing behaviour using RFM metrics.
- Identify meaningful customer segments using K-Means clustering.
- Understand customer retention and purchasing patterns.
- Build an interactive Power BI dashboard.
- Generate actionable business recommendations.

## Tools & Technologies

- **Python:** Data analysis and preprocessing
- **Pandas & NumPy:** Data manipulation and numerical operations
- **Matplotlib:** Data visualization
- **Scikit-learn:** K-Means clustering
- **Google Colab:** Development environment
- **Power BI:** Interactive dashboard and business insights

## Dataset

The project uses an Online Retail transactional dataset containing information about customer purchases, invoices, products, quantities, prices, and transaction dates.

The dataset was cleaned and prepared before calculating customer-level RFM metrics.

## Project Workflow

1. **Data Loading:** Imported the retail dataset into Google Colab.
2. **Data Cleaning:** Handled missing values, cancelled transactions, negative quantities, and invalid prices.
3. **RFM Calculation:** Calculated Recency, Frequency, and Monetary values for each customer.
4. **Customer Segmentation:** Applied K-Means clustering to group customers based on their purchasing behaviour.
5. **Segment Analysis:** Interpreted customer groups and identified business opportunities.
6. **Dashboard Development:** Created an interactive Power BI dashboard to visualize customer segments and business insights.

## Customer Segments

The analysis identifies nine customer segments:

| Customer Segment | Customers |
|---|---:|
| Hibernating | 1,074 |
| Champions | 942 |
| Loyal Customers | 508 |
| At Risk | 486 |
| Potential Loyalists | 477 |
| Promising | 351 |
| Need Attention | 188 |
| Can't Lose Them | 175 |
| New Customers | 137 |
| **Total** | **4,338** |

## Dashboard

### Customer Segmentation Dashboard

![Customer Segmentation Dashboard](images/dashboard_overview.png)

### Business Insights & Recommendations

![Business Insights Dashboard](images/business_insights.png)

Add screenshots of both dashboard pages here.

## Key Business Insights

- Champions represent an important group of high-value customers.
- Loyal Customers provide opportunities for repeat purchases and long-term engagement.
- At Risk customers may require targeted retention campaigns.
- Hibernating customers may need re-engagement strategies.
- Potential Loyalists can be encouraged to become loyal customers through personalized offers.

## Business Recommendations

- Reward Champions through loyalty programs and exclusive benefits.
- Encourage repeat purchases among Loyal Customers.
- Use personalized offers and follow-up campaigns for At Risk customers.
- Re-engage Hibernating customers through targeted marketing.
- Nurture Potential Loyalists with recommendations and incentives.

## Repository Structure

```text
Customer-Segmentation-Analysis/
│
├── README.md
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── dashboard/
│   ├── Customer_Segmentation.pbix
│   └── Customer_Segmentation_Analysis_Dashboard.pdf
│
├── screenshots/
│   ├── dashboard_overview.png
│   └── business_insights.png
│
└── requirements.txt
```

## Conclusion

This project demonstrates how RFM analysis and K-Means clustering can be used to understand customer purchasing behaviour and identify meaningful customer segments. The Power BI dashboard translates analytical findings into actionable business insights that can support customer retention and marketing decisions.

---

**Project Category:** Data Analytics | Customer Segmentation | Business Intelligence