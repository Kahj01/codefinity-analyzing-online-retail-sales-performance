This file is a merged representation of the entire codebase, combined into a single document

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block or first three lines for files with .csv extensions

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- This file includes only .ipynb and .csv file contents in full or partial form
- All other file types are represented only through the directory structure
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files

# Directory Structure

````
./
fs_report.md
main.py
online_retail.csv
````

# Files

## File: online_retail.csv
````
,InvoiceNo,StockCode,Description,Quantity,InvoiceDate,UnitPrice,CustomerID,Country
0,536370,22728,ALARM CLOCK BAKELIKE PINK,24,01.12.2010 08:45,3.75,12583.0,France
1,536370,22727,ALARM CLOCK BAKELIKE RED ,24,01.12.2010 08:45,3.75,12583.0,France
````

## File: main.py
````
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load subset for performance
df = pd.read_csv("online_retail.csv")

# Your code starts here

# 1. Calculate revenue for each row
df['Revenue'] = df['Quantity'] * df['UnitPrice']

# 2. Group by Country and sum the revenue
revenue_by_country = df.groupby('Country')['Revenue'].sum().sort_values(ascending=False)

# 3. Print a text-based representation of the data
print("Revenue by Country (GBP):")
for country, revenue in revenue_by_country.items():
    print(f"- {country}: {revenue:.2f}")

# 4. Plot the total revenue by country
plt.figure(figsize=(12, 6))
sns.barplot(x=revenue_by_country.values, y=revenue_by_country.index, palette="viridis")
plt.title("Total Revenue by Country")
plt.xlabel("Revenue (GBP)")
plt.ylabel("Country")
plt.tight_layout()
plt.show()

# 5. Identify top 10 most frequently purchased products
product_counts = df['Description'].value_counts().head(10)

# 6. Print the exact data values for the top 10 products
print("\nTop 10 Most Frequently Purchased Products:")
for desc, count in product_counts.items():
    print(f"- {desc}: {count}")

# 7. Plot the purchase counts for the top 10 products
plt.figure(figsize=(12, 6))
sns.barplot(x=product_counts.values, y=product_counts.index, palette="magma")
plt.title("Top 10 Most Frequently Purchased Products")
plt.xlabel("Purchase Count")
plt.ylabel("Product Description")
plt.tight_layout()
plt.show()

# 8. Extract invoice month and calculate monthly revenue
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'], dayfirst=True)
df['InvoiceMonth'] = df['InvoiceDate'].dt.to_period('M')
monthly_revenue = df.groupby('InvoiceMonth')['Revenue'].sum().sort_index()

# 9. Print the exact data values for monthly revenue
print("\nTotal Revenue by Month (GBP):")
for month, revenue in monthly_revenue.items():
    print(f"- {month}: {revenue:.2f}")

# 10. Plot the total revenue by month
plt.figure(figsize=(10, 5))
sns.lineplot(x=monthly_revenue.index.astype(str), y=monthly_revenue.values, marker='o')
plt.title("Monthly Revenue Trend")
plt.xlabel("Month")
plt.ylabel("Revenue (GBP)")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# 11. Calculate average order value per customer
orders = df.groupby(['CustomerID', 'InvoiceNo'])['Revenue'] \
           .sum() \
           .reset_index(name='OrderValue')
avg_order_value = orders.groupby('CustomerID')['OrderValue'] \
                        .mean() \
                        .sort_values(ascending=False)
print("\nAverage Order Value per Customer (GBP):")
for cid, aov in avg_order_value.items():
    customer_label = f"{int(cid)}" if not pd.isna(cid) else "Unknown"
    print(f"- Customer {customer_label}: {aov:.2f}")

# 12. Calculate proportion of orders with Quantity > 10 per Country
order_quantities = df.groupby(['Country', 'InvoiceNo'])['Quantity'] \
                     .sum() \
                     .reset_index(name='TotalQuantity')
order_quantities['IsLargeOrder'] = order_quantities['TotalQuantity'] > 10
proportion_large_orders = order_quantities.groupby('Country')['IsLargeOrder'] \
                                          .mean() \
                                          .sort_values(ascending=False)

# 13. Print the proportion of large orders by country
print("\nProportion of Orders with >10 Items by Country:")
for country, prop in proportion_large_orders.items():
    print(f"- {country}: {prop:.2%}")

# 14. Plot the proportions
plt.figure(figsize=(12, 6))
sns.barplot(x=proportion_large_orders.values, y=proportion_large_orders.index, palette="coolwarm")
plt.title("Proportion of Orders >10 Items by Country")
plt.xlabel("Proportion of Orders")
plt.ylabel("Country")
plt.tight_layout()
plt.show()

# 15. List top 5 customers by total spend
customer_spend = df.groupby('CustomerID')['Revenue'].sum().sort_values(ascending=False).head(5)

# 16. Print the top 5 customers with their total revenue
print("\nTop 5 Customers by Total Spend (GBP):")
for cid, total in customer_spend.items():
    customer_label = f"{int(cid)}" if not pd.isna(cid) else "Unknown"
    print(f"- Customer {customer_label}: {total:.2f}")````
