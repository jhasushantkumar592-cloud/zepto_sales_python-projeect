📊 Project Overview
This project performs an end-to-end data analysis of Zepto, a leading quick-commerce platform. By merging transactional data (zepto_sales.csv) with product metadata (zepto_products.csv), the analysis uncovers purchasing patterns, delivery efficiencies, and regional sales performance.

🛠️ Data Engineering & Cleaning
Dataset Merging: Performed relational joins between sales and product tables using product_id.

Integrity Checks: Cleaned the dataset by identifying and removing duplicates and handling missing values in the delivery_time_mins and total_amount columns.

Time-Series Transformation: Converted raw strings into datetime objects to extract hourly, daily, and monthly trends.

Feature Calculation: Derived a Total Revenue metric by combining quantity and base_price.

📈 Analytical Insights (What I Discovered)
Regional Dominance: Compared sales volume across major cities (Bangalore, Mumbai, Delhi, Kolkata, Hyderabad) to identify the highest-grossing market.

Operational Efficiency: Analyzed delivery_status distribution to calculate the ratio of successful deliveries versus cancellations and returns.

Product Performance: Ranked top-performing categories (e.g., Fruits & Vegetables vs. Dairy & Eggs) based on total units sold.

Temporal Trends: Visualized sales fluctuations over months to identify peak shopping seasons in the quick-commerce space.

🧪 Technical Stack
Pandas & NumPy: For high-performance data manipulation and multi-dimensional aggregations.

Matplotlib: For the structural layout of complex multi-plot visualizations.

Seaborn: Used for advanced statistical plotting, including Heatmaps (to show sales density by city/month) and Histograms (to analyze delivery time distribution).

📁 Dataset Description
order_id: Unique identifier for each transaction.

product_id: Links to the catalog containing prices and categories.

delivery_time_mins: Key metric used to analyze Zepto’s "10-minute delivery" promise.

city: Categorical data used for regional performance benchmarking.
<img width="1746" height="876" alt="image" src="https://github.com/user-attachments/assets/f6512ffe-ead7-4f18-a0c4-31464413721c" />
