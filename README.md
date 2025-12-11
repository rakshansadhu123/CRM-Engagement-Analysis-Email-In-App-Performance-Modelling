Customer Relationship Management (CRM) Analysis for Marketing
Problem Statement

The recent marketing campaigns have performed below expectations. A uniform, one-size-fits-all strategy fails to address the diverse needs and behaviors of our customers. This leads to:

Inefficient marketing spend

Missed opportunities for retention

Weak personalization

Underutilized customer insights

This project aims to solve these issues by conducting an end-to-end customer analytics and machine learning pipeline to:

Segment customers into meaningful groups to support personalized messaging.

Predict customer behavior, such as campaign acceptance or churn risk.

Identify high-value customers through Customer Lifetime Value (CLV) modeling.

Uncover buying patterns for cross-selling and up-selling opportunities.

Deploy a Feature Store (Feast) to centralize engineered features for scalable ML.

Data Description

The dataset (licensed CC0 Public Domain) is sourced from Kaggle and provided by Dr. Omar Romero-Hernandez. It includes 2,200 customers and 28 demographic, transactional, and behavioral attributes.

Feature Engineering
1. Demographic Features

Age = Current_Year − Year_Birth

Is_Parent = 1 if (Kidhome + Teenhome) > 0

Total_Kids = Kidhome + Teenhome

Marital_Status_Simplified:

"Married" / "Together" → Partnered

Others → Single

2. Purchase Behavior Features

Total_Spent = Sum of spending across all product categories

Category Spend Shares, e.g.,

Wine_Share = MntWines / Total_Spent

Average_Spend_per_Purchase = Total_Spent / Total_Purchases

Deal_Rate = NumDealsPurchase / Total_Purchases

3. Channel Engagement Features

Total_Purchases = Web + Catalog + Store

Web_Purchase_Share = NumWebPurchases / Total_Purchases

Web_Visit_to_Purchase_Ratio = NumWebVisitsMonth / (NumWebPurchases + 1)

Is_Online_Buyer = 1 if Web Purchases > Store Purchases

4. Temporal Features

Customer_Since_Days = Today − Dt_Customer

Is_Active = 1 if Recency < 30 days

Customer_Lifetime_Spend_per_Day = Total_Spent / Customer_Since_Days

5. Campaign Response Features

Total_Accepted_Campaigns = Sum of AcceptedCmp1–5

Campaign_Response_Rate = Total_Accepted_Campaigns / 5

Is_Responder = 1 if Total_Accepted_Campaigns > 0 or Response = 1

Project Components
1. Customer Segmentation (Unsupervised Learning)
Problem

Treating all customers the same restricts personalization and wastes marketing resources. Segmentation allows targeted communication and optimized retention strategies.

Methodology

Feature Selection: Age, Income, Total_Kids, Recency, Total_Spent, Total_Purchases, Deal_Rate, Customer_Since_Days.

Preprocessing: Missing value imputation, scaling.

Clustering: K-Means (k=4) determined via elbow method.

Cluster Profiling → Business Personas:

Segment	Description	Recommended Strategy
Champions	High income, high spend, frequent recent buyers	VIP programs, exclusive launches
At-Risk	Previously active but high recency	Win-back campaigns, personal outreach
Budget-Conscious Parents	Kids at home, moderate spend, deal seekers	Bundles, discount-based messaging
Newcomers	Recently joined, limited purchase history	Onboarding flows, second-purchase incentives
Visualizations

Segment distribution bar charts

PCA scatterplots for cluster separability

2. Predictive Modeling (Supervised Classification)
Goals

Campaign Response Prediction: Identify customers most likely to accept future offers.

Churn Prediction: Flag customers at risk (e.g., Recency > 90 days).

Models Used

Logistic Regression

Random Forest

Gradient Boosting (XGBoost)

Feature Importance (Top Factors)

Average Order Volume

Total Spending

Total Purchases

Wine Spending

Catalog Purchases

Website Visits

Website Purchases

SHAP Insights

Factors increasing store purchases:

Higher total spending

Higher total purchase count

Higher AOV

Higher wine spending

Factors decreasing store purchases:

More website visits

More catalog purchases

More online purchases

Conclusion:

Store-focused customers buy more wine, have higher AOV, and rely less on online channels.

3. Customer Lifetime Value (CLV) Prediction (Regression)
Purpose

Estimate long-term monetary value to prioritize retention and premium service efforts.

Approach

Regression model using Total_Spent as proxy CLV target.
Key drivers include Customer_Since_Days, Purchase Frequency, AOV, and demographics.

Business Value

Helps identify the most profitable customers and justify increased retention investment.

4. Sales & Campaign Analysis (Descriptive Analytics)
Key Analyses

Campaign Effectiveness: Compare responder vs non-responder profiles.

Channel Usage: Analyze web, catalog, and store purchases across segments/demographics.

Insights

Campaign 6 ("Response") performed nearly twice as well as earlier campaigns.

Younger customers lean toward online channels.

Higher-income customers shop less online and buy fewer discounted items.

5. Market Basket Analysis (Association Mining)

Although data is aggregated, category-level correlations offer proxy association rules.

Examples

Wines & Meat Products: Strong positive correlation → good bundle pairing.

Gold Products & Store Purchases:

Pearson r = 0.38

p-value ≈ 0
→ Statistically significant positive relationship.

Fish Products vs Married PhDs

Married PhDs spent less on fish vs the general customer base.

Business Use-Cases

Cross-sell recommendations

Bundled promotions

Improved catalog/website layouts

6. Feature Store Implementation (Feast)
Why a Feature Store?

To ensure consistent, scalable, and reusable ML features across all future campaigns and models.

Implementation Steps

Created event timestamps and unique IDs.

Saved predictors and targets in Parquet format.

Initialized Feast repository.

Registered feature views.

Queried historical features via get_historical_features.

Benefits

Consistency: Eliminates training–serving skew.

Reusability: Single source of truth for features.

Scalability: Smooth production deployment.

Conclusion
Patterns Identified

High-income customers:

Spend and purchase more

Visit the website less

Use fewer discounts

Customers with kids:

Spend less overall

Use discounts more frequently

High-AOV customers:

Prefer wines and meat products

Engage more with catalogs

Use the website less

Anomalies

Complaint data shows almost no correlation with spending due to:

Only 20 complaints out of 2,200 customers

Imbalanced ratios prevent meaningful correlation
