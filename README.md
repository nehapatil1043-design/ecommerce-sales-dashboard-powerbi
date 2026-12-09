# E-Commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses a full year (2018) of Indian e-commerce orders: sales, profit, quantity, product categories, states, customers and payment methods.

![Dashboard](dashboard.png)

## Objective
To show a business **what sells, where it sells, how customers pay, and where it makes or loses money**, so it can improve profit.

## Dataset
Two CSV files, linked on **Order ID** (one order has many line items):

| File | Rows | Columns |
|---|---|---|
| `Orders.csv` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

- **Period:** 1 Jan 2018 to 31 Dec 2018
- **Coverage:** 336 customers, 19 states, 25 cities, 3 categories, 17 sub-categories
- **Data quality:** no missing values, no duplicate orders, every line item matches an order

## Tools Used
- **Power BI Desktop** for data modelling, calculated fields (AOV) and visuals
- **Power Query** for loading data and formatting dates

## Dashboard Contents
| Visual | What it shows |
|---|---|
| KPI cards | Total Amount, Total Profit, Total Quantity, AOV |
| Profit by Month | Column chart; loss-making months are shown in orange |
| Amount by State | Top 4 states by sales |
| Quantity by Category | Donut chart: Clothing, Electronics, Furniture |
| Quantity by Payment Mode | Donut chart: COD, UPI, Debit Card, Credit Card, EMI |
| Profit by Sub-Category | Top 5 sub-categories by profit |
| AOV by Customer | Customers with the highest AOV |
| Slicers | **Quarter** (Qtr 1 to Qtr 4) and **State** filter the whole page |

## Key Numbers
| Metric | Value |
|---|---|
| Total Sales | ₹4,37,771 |
| Total Profit | ₹36,963 |
| Profit Margin | 8.4% |
| Quantity Sold | 5,615 |
| Orders | 500 |

## Key Insights
1. **Electronics earns the most sales (₹1.66 lakh), but Clothing sells the most units.** Clothing is 62.6% of quantity and also earns the highest profit (₹13,325).
2. **Printers is the most profitable sub-category (₹8,606)**, followed by Bookcases (₹6,516), Saree (₹4,057), Accessories (₹3,353) and Tables (₹3,139).
3. **5 sub-categories lose money:** Furnishings (-₹806), Electronic Games (-₹644), Kurti (-₹401), Skirt (-₹315) and Leggings (-₹130).
4. **Maharashtra (₹1.02 lakh) and Madhya Pradesh (₹87,463) bring 43% of all sales.** Rajasthan (-₹323) and Andhra Pradesh (-₹280) make a small loss.
5. **Cash on Delivery is the most-used payment method (44% of quantity).** Credit Card orders have the best margin (about 14.5%), while COD (8.1%) and UPI (4.8%) are lower.
6. **Profit is not steady through the year.** Q1 earns ₹25,942, about 70% of the full year's profit. May, July, September and December make a loss, and November is the strongest month after January.
7. **35% of line items (529 of 1,500) have negative profit**, which is the main reason the margin is only 8.4%.

## Recommendations
- Review pricing and discounts on loss-making sub-categories (Furnishings, Electronic Games, Kurti, Skirt, Leggings).
- Push the profitable products, such as Printers and Bookcases, in marketing.
- Offer small incentives for credit-card and prepaid payments to reduce dependence on low-margin COD and UPI orders.
- Plan promotions and stock for weak months (April to July and September to December) to avoid losses.
- Grow sales in Maharashtra and Madhya Pradesh, and check why Rajasthan and Andhra Pradesh lose money.

## How to Open the Project
1. Download `Madhav_E-commerce_Sales_Dashboard.pbix` and open it in **Power BI Desktop**.
2. If Power BI asks for the data, point it to `Orders.csv` and `Details.csv`.
3. Use the **Quarter** and **State** slicers to explore.

## Author
**Neha Patil**: Data Analyst | SQL, Python, Excel, Power BI
GitHub: [nehapatil1043-design](https://github.com/nehapatil1043-design)
