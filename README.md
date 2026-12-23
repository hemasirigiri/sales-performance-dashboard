# Sales Performance Dashboard

An interactive, single-page dashboard analyzing SuperStore sales data for 2019–2020.

![Dashboard](dashboard.png)

## Process
1. **Data collection:** Used the SuperStore sales dataset (5,901 rows, 2019–2020) in CSV and Excel formats.
2. **Data cleaning:** Checked for duplicates (none found), filled blank `Returns` with 0, removed two empty columns and converted date formats.
3. **Feature creation:** Added `Delivery Days` (ship date minus order date).
4. **Analysis:** Studied trends over time and compared regions, categories, segments, products and states.
5. **KPIs:** Calculated revenue, profit, profit margin, growth rate, orders and average delivery days.
6. **Dashboard:** Built an interactive single-page dashboard with HTML, JavaScript and SVG, with filters for year, region, category and segment.

## Key Insights

### Overall performance
- Revenue was **$1.57M** and profit **$175K**, a margin of 11.2%.
- There were 3,003 orders, with an average delivery time of 3.9 days.

### Growth and trends
- Revenue grew **77.3%**, from $565K in 2019 to $1.00M in 2020.
- Profit grew only 14.2%, so margin fell from 14.5% to 9.3%.
- Q4 was the strongest sales quarter in both years.

### Region and segment
- West led with $522K in sales; South was lowest at $252K.
- Consumers contributed 48% of sales.

### Category and product
- Office Supplies had the highest sales ($644K).
- Technology earned the most profit ($90K).
- Furniture sold $452K but earned only $10K.
- The top product by sales was the 3D Systems Cube Printer ($14K).
- A Cubify CubeX 3D Printer model had the largest product loss ($6K).

### Loss areas
- Tables lost about $11K.
- Texas had the largest state loss ($14K), followed by Illinois, Ohio and Pennsylvania.

## Recommendations
- Review pricing and costs for Tables and loss-making states.
- Plan inventory ahead of Q4.
- Track profit margin alongside sales growth.

