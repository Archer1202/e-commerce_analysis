# Global E-commerce Sales Analysis

Exploratory and descriptive analysis project on global e-commerce sales, developed in Python using a transactional dataset with information on orders, customers, regions, products, discounts, shipping costs, payment methods, and profitability.

The main objective of the project is to transform business data into useful insights for decision-making, identifying which markets, categories, products, and segments contribute the most value to the business, as well as potential areas for improvement related to discounts, logistics, and profit margin.

## Project Objective

Analyze the sales performance of a global e-commerce operation to answer business questions such as:

- Which regions and countries have the highest sales?

- Which categories and products generate the most revenue and profitability?

- How do sales behave over time?

- Which customer segments represent the greatest commercial value?

- What payment methods predominate in purchases?

- How do discounts impact profit?

Where are there opportunities to optimize inventory, promotions, and shipping costs?

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- HTML for exploratory dashboard
- CSV as output format for reports and external tools

## Dataset

The base file used is `global_ecommerce_sales.csv`, which contains 2,000 orders registered between January 2, 2023, and December 31, 2025.

The main variables include:

- Order date
- Customer segment
- Country and region
- Product category and name
- Quantity sold
- Unit price
- Discount percentage
- Total sales
- Shipping cost
- Profit
- Payment method

## Data Preparation

Before the analysis, a cleaning and transformation process was performed to ensure that the calculations were consistent:

- Conversion of `Order_Date` to date format.

- Validation of monetary columns as numeric variables.

- Creation of time variables such as year, month, and quarter.

- Calculation of gross sales before discounts.

- Estimation of the discounted amount.

- Calculation of net profit after shipping costs.

- Calculation of profit margin per sale.

- Export of clean files and aggregated tables for further analysis.

## Key Indicators

| Indicator | Result |

---|---:|

| Period analyzed | January 2, 2023 to December 31, 2025 |

| Orders analyzed | 2,000 |

| Total sales | $484,559.34 |

| Total profit | $158,872.32 |

| Overall profit margin | 32.8% |

| Average ticket | $242.28 |

Average Discount | 8.57% |

## Analysis Findings

### Performance by Region

Europe was the region with the highest sales volume, reaching $137,006.20. However, when considering the Americas as a single bloc comprised of North and South America, the American continent significantly surpasses European performance.

North America stands out in particular for maintaining a profit margin of 33.8%, slightly higher than that of Europe. This indicates that, in addition to having a high sales volume, it maintains healthy profitability.

### Performance by Country

Mexico was the country with the highest sales, followed by Canada and the United States. All three countries have margins close to 33.8%, suggesting solid and profitable business performance.

A relevant point is that Mexico also appears among the countries with the highest average discount percentage. This may indicate that the Mexican market responds favorably to promotions, so it is advisable to evaluate sales strategies that maintain sales volume without eroding margins.

### Performance by Category

The category with the highest cumulative sales was Furniture, with $256,274.68. Its performance far surpasses Technology, the second-highest selling category.

Although Furniture leads in revenue, Clothing & Accessories has the highest profit margin, at 37.6%. On the other hand, Office Supplies has the lowest margin, at 17.1%, making it a category that requires review of costs, prices, or discounts.

### Performance by Product

The highest-grossing product was the Standing Desk Converter, with $46,614.22 in sales. This product registered 215 units sold across 57 orders, but its profit margin was 31.5%, lower than other leading products.

The Ergonomic Office Chair also stands out, as it was the second-highest selling product and achieved a margin of 33.3% with fewer orders and fewer units sold. This makes it an attractive product from a commercial standpoint, as it combines high revenue with improved profitability efficiency.

### Time Trends

The monthly analysis shows significant peaks in October 2023 and October 2024, while in 2025 the strongest performance occurred in July. This trend can serve as a benchmark for planning.
