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

The project explores different aspects of electronics product pricing.

Analysis areas include:

- Product price distribution.
- Product condition distribution.
- Product availability.
- Brand and manufacturer information.
- Merchant information.
- Product categories.
- Price variation across products.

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
