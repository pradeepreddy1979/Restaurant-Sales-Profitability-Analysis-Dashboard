# Restaurant Orders Profitability Analysis

An analysis of food orders across 4 cities and 4 ordering channels (January 2025 to June 2026), focused on which channels and dishes make money. It includes a Power BI dashboard and a Python notebook that reproduces its cleaning and measures.

## Files

| File | Description |
|---|---|
| `Restaurant_Analytics.csv` | Raw data: 1,500 rows, 17 columns |
| `Restaurant_Orders.pbix` | Power BI dashboard |
| `restaurant_analysis.ipynb` | Python version of the analysis (pandas, matplotlib) |

## Dataset

- **Order:** `Order_ID`, `Order_Date`, `City`, `Category`, `Food_Item`, `Quantity`, `Ordering_Channel`, `Order_Status`, `Customer_Type`
- **Money (₹):** `Order_Value`, `Discount`, `Platform_Commission`, `Food_Cost`, `Packaging_Cost`, `Refund_Amount`
- **Service:** `Delivery_Time_Min`, `Rating` (1-5)

## Data cleaning

- Removed 8 duplicate `Order_ID` rows.
- Removed 1 row with zero quantity and 1 with a negative order value (1,490 orders remain).
- Blanked the invalid delivery time of -12 minutes.
- Added status columns in Power Query to mark missing delivery times, ratings and discounts. Blank delivery times are expected for dine-in.

## Measures

- **Net revenue** = Order value - Discount - Refund
- **Variable cost** = Platform commission + Food cost + Packaging cost
- **Contribution profit** = Net revenue - Variable cost
- **Contribution margin** = Contribution profit / Net revenue

## Dashboard pages

1. **Page 1:** summary table, cards and slicers.
2. **Executive Overview:** KPIs, monthly trends and profit by channel.
3. **Profitability Investigation:** channel comparison, discount pressure and profit bridge.
4. **Menu & Operations:** top and bottom dishes, ratings, delivery time and order status.

## Key findings

| Metric | Value |
|---|---|
| Orders | 1,490 |
| Order value | ₹5,37,423 |
| Net revenue | ₹4,63,786 |
| Variable cost | ₹3,72,782 |
| Contribution profit | ₹91,005 |
| Contribution margin | 19.6% |

| Channel | Orders | Profit (₹) | Margin |
|---|---|---|---|
| Dine-in | 274 | 41,032 | 46.7% |
| Direct | 230 | 23,278 | 31.5% |
| Swiggy | 555 | 18,373 | 10.5% |
| Zomato | 431 | 8,322 | 6.6% |

- Swiggy and Zomato bring 66% of orders but only 29% of contribution profit.
- Delivered orders alone earn ₹94,559. Refunded orders lose ₹3,578.
- Family Chicken Biryani, Mini Meals and Paneer Biryani earn the most. Butter Naan, Gajar Halwa and Masala Chai earn the least in total.
- Bengaluru contributes the most profit (₹39,621).

## How to run

```bash
pip install pandas matplotlib notebook
jupyter notebook restaurant_analysis.ipynb
```

Keep `Restaurant_Analytics.csv` in the same folder.

For Power BI, open the `.pbix` file and, before refreshing, use **Transform data > Data source settings > Change Source** to select your CSV.

## Limitations

- Net revenue and profit include cancelled and refunded orders.
- A few very large orders (up to ₹6,200) are kept as they are.
- Fixed costs such as rent and salaries are not in the data, so contribution profit is not net profit.
