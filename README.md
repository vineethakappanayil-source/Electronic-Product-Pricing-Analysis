# Electronics_Product_Pricing

### An Exploratory Analysis of Electronics Products, Brands & Pricing

**Product Pricing | Brand Analysis | Merchant Insights**

## 📌 Project Overview

This project focuses on cleaning and analyzing an electronics product pricing dataset containing **5,436 product records and 25 original columns**.

The primary objective is to transform raw and inconsistent electronics product data into a structured and reliable dataset using Python. The project involves identifying missing values, handling duplicates, standardizing inconsistent data, correcting data types, and exploring product pricing patterns.

The analysis helps understand product characteristics, brand information, merchant details, product availability, and pricing distributions.

## 🎯 Project Objectives

- Understand the structure and characteristics of electronics product data.
- Clean and preprocess raw product information.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Standardize inconsistent column names and categorical values.
- Correct date and numerical data types.
- Analyze product pricing distributions.
- Explore product brands, categories, and manufacturers.
- Identify potential price outliers.
- Export the cleaned dataset for further analysis.

## 🗂️ Dataset Description

**Dataset Name:** Electronics Product Pricing

**Original Dataset Information:**

- Total Records: 5,436
- Total Columns: 25
- Data Domain: E-commerce / Electronics
- Target Variable: `price`

### Column Description

| Column | Description |
|---|---|
| id | Unique identification number of the product |
| prices.availability | Availability status of the product |
| prices.condition | Condition of the product, such as new or used |
| prices.currency | Currency in which the product price is listed |
| prices.dateSeen | Date when the product price was observed |
| prices.isSale | Indicates whether the product is available on sale |
| prices.merchant | Name of the merchant or seller |
| prices.shipping | Shipping details and charges |
| prices.sourceURLs | Source URLs of product information |
| asins | Amazon Standard Identification Number |
| brand | Brand name of the electronic product |
| categories | Categories associated with the product |
| dateAdded | Date when the product was added to the dataset |
| dateUpdated | Date when product information was last updated |
| ean | European Article Number |
| imageURLs | URLs of product images |
| keys | Product identification keys |
| manufacturer | Name of the product manufacturer |
| manufacturerNumber | Manufacturer's product identification number |
| name | Name or title of the electronic product |
| primaryCategories | Main category of the product |
| sourceURLs | Product source URLs |
| upc | Universal Product Code |
| weight | Weight of the electronic product |
| price | Selling price of the electronic product |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🧹 Data Cleaning & Preprocessing

The following data-cleaning techniques are applied in the project:

### 1. Handling Missing Values

- Identified missing values across dataset columns.
- Examined missing values in shipping information.
- Checked missing EAN product identifiers.
- Handled missing manufacturer information.
- Standardized missing and undefined values where appropriate.

### 2. Removing Duplicates

- Identified duplicate records.
- Removed duplicate rows using Pandas `drop_duplicates()` where appropriate.

### 3. Standardizing Column Names

- Converted column names into a consistent format.
- Removed unnecessary spaces and special characters.
- Standardized column naming conventions.

### 4. Cleaning Categorical Data

- Standardized product condition values.
- Cleaned product availability information.
- Standardized merchant and manufacturer text where appropriate.
- Removed unwanted spaces and inconsistent text formats.

### 5. Correcting Data Types

- Converted date columns into datetime format.
- Checked numerical data types.
- Preserved UPC and EAN identifiers as strings to avoid losing leading zeros.
- Checked Boolean values in the sale indicator column.

### 6. Outlier Detection

- Used the Interquartile Range (IQR) method to identify potential price outliers.
- Examined unusually high and low product prices.
- Considered currency differences before comparing prices.

## 📊 Exploratory Data Analysis (EDA)

EDA was performed on the cleaned dataset to understand product pricing and the distribution of product attributes.

### Dataset Summary

- **Records analyzed:** 5,425
- **Columns analyzed:** 21
- **Currencies:** 5,424 USD records and 1 CAD record
- **Exact duplicate rows:** 0
- **Missing values detected:** 0


### 6.1 Univariate Analysis

Univariate analysis examines individual variables to understand their distribution and frequency.

**Analysis performed:** Descriptive statistics, frequency tables, histogram, boxplot, count plot and pie chart.

### 6.2 Bivariate Analysis

Bivariate analysis examines relationships between two variables.

**Analysis performed:** Product Condition vs Price, Brand vs Price, Sale Status vs Price and Condition vs Sale Status.

**Visualizations used:** Bar chart, boxplot, count plot, stacked bar chart and violin plot.

### 6.3 Multivariate Analysis

Multivariate analysis examines relationships among multiple variables.

**Analysis performed:** Brand, Condition and Price; Average Price by Product Condition and Sale Status; and Numerical Correlation Analysis.

**Visualizations used:** Grouped bar chart, grouped boxplot and correlation heatmap.
### EDA Observations

1. **Price distribution:** Prices range from **$1.00 to $6,999.99**. The median is **$192.25**, while the mean is **$487.81**, indicating a right-skewed distribution where a smaller number of high-priced products raise the average.
2. **Price range:** The middle 50% of prices fall between **$79.95 and $479.99**.
3. **Potential outliers:** The IQR method flags **721 USD prices** as potential outliers. These records should be reviewed in context before removal.
4. **Brands:** Sony (**578 listings**) and Samsung (**559 listings**) are the most frequently represented brands, followed by Apple, Yamaha, and Pioneer.
5. **Availability:** **5,144 products** are marked “In Stock.”
6. **Condition:** **5,171 products** are listed as “New.”
7. **Sale status:** **1,319 products** are marked as sale listings. Sale listings have a higher mean listed price in this dataset, but product mix may explain the difference.
8. **Shipping:** Shipping labels vary, and **2,234 records** have shipping marked as “Unknown.”
9. **Date coverage:** Price observations span 2014–2018, so the dataset represents historical listings rather than current market prices.

### Visualizations

The notebook includes these visualizations:

- **Price Distribution Histogram** — shows the frequency and shape of product prices.
- **Price Distribution Histogram with KDE** — adds a smoothed density curve to the price distribution.
- **Price Box Plot** — highlights the median, spread, and potential extreme values.
- **USD Price Box Plot** — focuses the outlier view on USD-denominated records.

### Interpretation Notes

- Price comparisons should use a consistent currency. The single CAD record should be excluded from USD comparisons or converted first.
- Potential outliers are not automatically errors; expensive products may have valid high prices.
- Brand and manufacturer names contain some capitalization variations, which can split counts across labels.
- Availability, condition, and sale groups have different sample sizes and product mixes, so their average prices should be interpreted carefully.

### Key Insights

- Product Condition: New products dominate the dataset, with 5,171 listings (approximately 95.3%).
- Brand Distribution: Sony has the highest number of listings (578), followed by Samsung (559).
- Product Availability: Most products (5,144) are listed as In Stock.
- Price Distribution: The mean price is approximately $487.81, while the median is $192.25, indicating a right-skewed distribution.
- Pricing Patterns: LG has the highest average price among the top 10 brands, while Logitech has the lowest. Sale-tagged products also show a higher average listed price than non-sale products.

### Recommendations

- Pricing Strategy: Compare average and median prices across brands before setting product prices.

- Brand Strategy: Analyse popular brands such as Sony and Samsung to support inventory planning.

- Product Condition: Analyse new, used and refurbished products separately.

- Discount Strategy: Compare regular and sale prices of similar products before offering discounts.

- Inventory Management: Monitor product availability and investigate high-priced outliers.

### Limitations

- The dataset contains multiple currencies, which may affect direct price comparisons.

- Some product information was missing or inconsistent in the original dataset.

- The analysis is based on available product listings, not actual sales transactions.

- Customer demand, sales volume and customer ratings are not fully available.

- High-priced outliers may influence average price calculations.

- Correlation indicates relationships between variables but does not establish causation.

## 📁 Project Structure

```text
Electronics-Product-Pricing-Analysis/
│
├── Electronics_Product_Pricing.ipynb
├── electronics_products_pricing.csv
├── electronics_products_pricing_cleaned.csv
├── requirements.txt
└── README.md
```

*Note: The cleaned CSV file is generated after running the notebook. The original dataset should be placed in the project directory before executing the notebook.*

## ⚙️ How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/electronics-product-pricing-analysis.git
```

**Step 2: Navigate to the project folder**

```bash
cd electronics-product-pricing-analysis
```

**Step 3: Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `Electronics_Product_Pricing.ipynb` and run all cells.

Make sure the original dataset CSV is available in the project directory and update the dataset file path in the notebook if necessary.

## Conclusion

This project demonstrates the use of Python for data cleaning, preprocessing, statistical analysis and data visualisation.

The analysis identifies important patterns in electronics product pricing across brands, product conditions, availability and sale status.

Overall, this project provides practical experience in Exploratory Data Analysis and demonstrates how data-driven insights can support better pricing, inventory and business decisions.



## 📤 Output

The project generates a cleaned dataset:

`electronics_products_pricing_cleaned.csv`

This cleaned file can be used for further analysis and visualization using tools such as Excel, Power BI, or Python.

## 💡 Key Learnings

- Practical experience with Pandas and NumPy.
- Understanding real-world electronics product data.
- Handling missing and inconsistent values.
- Data cleaning and standardization.
- Working with date and product identifier columns.
- Detecting potential price outliers using IQR.
- Exploratory data analysis.
- Preparing structured datasets for further analysis.

## 👩‍💻 Author

**Vineetha K**

Aspiring Data Analyst

**Skills:** Python | Pandas | NumPy | Data Cleaning | EDA | Data Visualization



---

⭐ If you find this project useful, feel free to star the repository!
