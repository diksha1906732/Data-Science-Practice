# 🛒 Supermarket Sales Analysis using Python

## 📌 Project Overview

This project focuses on analyzing supermarket sales data using Python and Pandas to identify sales trends, customer purchasing behavior, product performance, and business opportunities.

The objective is to transform raw sales data into meaningful insights that can help businesses make better data-driven decisions.

## 🎯 Project Objectives

- Explore and understand supermarket sales data.
- Clean and preprocess the dataset.
- Analyze overall sales and revenue.
- Compare sales performance across cities and branches.
- Understand customer spending behavior.
- Identify popular products and payment methods.
- Analyze shopping patterns based on date and time.
- Generate business insights and recommendations.

## 📂 Dataset Information

- **Dataset:** Supermarket Sales
- **Total Records:** 1,000 transactions
- **Total Columns:** 17 (before preprocessing)
- **Data Type:** Structured CSV dataset

### Important Features

| Column | Description |
|---|---|
| Invoice ID | Unique transaction identifier |
| Branch | Supermarket branch |
| City | City where the branch is located |
| Customer Type | Member or Normal customer |
| Gender | Customer gender |
| Product Line | Product category |
| Unit Price | Price per unit |
| Quantity | Number of products purchased |
| Total | Total transaction amount |
| Date | Transaction date |
| Time | Transaction time |
| Payment | Payment method |
| Gross Income | Gross income from transaction |
| Rating | Customer rating |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 📊 Project Workflow

### 1. Data Exploration
- Displayed dataset records.
- Checked dataset dimensions.
- Examined column names and data types.
- Identified missing values and duplicate records.
- Generated descriptive statistics.
- Explored unique product categories.

### 2. Data Cleaning
- Checked and handled missing values.
- Removed duplicate records.
- Converted Date into datetime format.
- Converted Time into an appropriate time format.
- Checked invalid quantities and unit prices.
- Renamed columns using lowercase and underscores.

### 3. Sales Analysis
- Calculated total sales and quantity sold.
- Identified highest- and lowest-selling categories.
- Calculated average transaction value.
- Identified top transactions.
- Analyzed gross income.
- Examined payment preferences.
- Compared customer ratings across categories.

### 4. GroupBy Analysis
- City-wise sales analysis.
- Branch-wise average sales.
- Product category performance.
- Gender-wise sales analysis.
- Member vs Normal customer spending.
- Branch-wise gross income.
- Payment method sales analysis.

### 5. Pivot Table Analysis
- City-wise sales by product category.
- Gender-wise sales by customer type.
- Branch-wise quantity by product category.
- Average ratings by city and product category.

### 6. Advanced Analysis
- Extracted month, day, and weekday.
- Analyzed daily sales.
- Identified the highest-sales date.
- Analyzed hourly sales.
- Identified the busiest shopping hour.
- Calculated category-wise sales contribution.
- Ranked product categories by revenue.
- Identified above-average transactions.

## 📈 Key Business Findings

The analysis focuses on answering the following business questions:

1. Which city generates the highest revenue?
2. Which branch performs best?
3. Which product category generates the highest revenue?
4. Which payment method is most popular?
5. Do members spend more than normal customers?
6. Which shopping hour is busiest?
7. Which product category receives the highest ratings?
8. What business improvements can be recommended?

### Key Results

| Business Question | Finding |
|---|---|
| Highest revenue city | Naypyitaw |
| Best-performing branch | Branch C |
| Highest-revenue category | Food and Beverages |
| Most popular payment method | E-wallet |
| Higher average spending | Members |
| Busiest shopping hour | 7 PM |
| Highest-rated category | Food and Beverages |

*Note: These findings should be checked against the final outputs of the notebook before publication.*

## 💡 Business Recommendations

1. Focus on improving sales in lower-performing cities and branches.
2. Maintain sufficient inventory for high-revenue product categories.
3. Introduce loyalty rewards to encourage customer membership.
4. Schedule sufficient staff during peak shopping hours.
5. Continue supporting popular digital payment methods.
6. Collect customer feedback to improve product quality and satisfaction.

## 📁 Project Structure

```text
Supermarket-Sales-Analysis/
│
├── Dataset/
│   └── supermarket_sales.csv
│
├── Supermarket_Sales_Analysis.ipynb
│
└── README.md
```

## ⚙️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-url>
```

**Step 2:** Navigate to the project folder.

```bash
cd Supermarket-Sales-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Supermarket_Sales_Analysis.ipynb` and run the cells.

## 📚 Skills Gained

- Data Exploration
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Pandas GroupBy Operations
- Pivot Table Analysis
- Date and Time Analysis
- Statistical Analysis
- Business Insight Generation

## 🏁 Conclusion

This project provided practical experience in analyzing real-world supermarket sales data using Python and Pandas.

Through data exploration, cleaning, aggregation, pivot tables, and advanced analysis, I identified meaningful patterns in sales performance, customer behavior, product categories, and shopping trends.

The project strengthened my understanding of data analysis and demonstrated how data can be used to support business decision-making.

---

**Project Category:** Data Analytics  
**Tools:** Python | Pandas | NumPy | Jupyter Notebook
