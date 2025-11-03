# Amazon Product Sales & Sentiment Analysis

This is a complete, end-to-end data analyst portfolio project. It uses Python for data cleaning and Power BI for interactive visualization to analyze sales trends and customer sentiment from a real-world Amazon dataset.

## 🛠️ Tools Used
* **Python (Pandas):** For data cleaning, transformation, and feature engineering.
* **Power BI:** For building a 2-page interactive dashboard.

---

## 📈 The Process

### Phase 1: Data Cleaning (Python & Pandas)
The raw `amazon.csv` file was messy and unusable for analysis. I used a Python script (in the `.ipynb` notebook) to perform the following cleaning and transformation steps:

1.  **Loaded Data:** Read the raw `amazon.csv` file into a pandas DataFrame.
2.  **Cleaned Numeric Columns:**
    * Removed non-numeric characters (like '₹', ',', and '%') from the `discounted_price`, `actual_price`, and `discount_percentage` columns.
    * Handled and removed non-numeric `|` characters from the `rating` column.
3.  **Converted Data Types:** Converted all cleaned columns (`price`, `rating`, `rating_count`) to proper numeric types (`float` or `int`) for calculations.
4.  **Handled Missing Data:** Filled any `NaN` (missing) values created during cleaning (e.g., filled missing ratings with the median) to ensure a complete dataset.
5.  **Feature Engineering:** Created a new, clean column `main_category` by splitting the original complex `category` string (e.g., "Computers&Accessories|Accessories..." became "Computers&Accessories").
6.  **Saved Clean Data:** Saved the fully cleaned DataFrame to a new file, `clean_amazon_data.csv`, to be used in Power BI.

### Phase 2: Data Visualization (Power BI)
Using the `clean_amazon_data.csv` file, I built a 2-page interactive dashboard (`Amazon_Sales_Dashboard.pbix`) to answer key business questions.

**Page 1: Sales & Product Dashboard**
* Displays **Key KPIs:** Total Products, Average Rating, and Total Reviews.
* Shows the **Top 10 Most-Reviewed Products** to identify top performers.
* Visualizes **Average Rating by Category** in a column chart to find high- and low-performing categories.
* Includes a **Price vs. Rating Scatter Plot** to analyze the relationship between cost and customer satisfaction.

**Page 2: Customer Sentiment Dashboard**
* Features a **Slicer** to filter the entire page by `main_category`.
* Includes a **Donut Chart** showing the breakdown of all ratings (5-star, 4-star, 1-star, etc.).
* Contains a **dynamic table of reviews** that filters when a user clicks on the Donut Chart (e.g., clicking "1-star" shows all 1-star review text), allowing for a deep dive into customer complaints.

---

## 💡 Key Findings
* **(Insight 1):** The 'Electronics' category has the highest average rating, but 'Home&Kitchen' has the most total reviews, indicating it's the largest market.
* **(Insight 2):** After analyzing 1-star reviews using the sentiment dashboard, a common complaint for cables is "stopped working after one week," suggesting a potential quality control issue.
* **(Insight 3):** The scatter plot shows there is **no strong correlation** between a product's price and its rating. Higher-priced items are not guaranteed to have better reviews.

---

