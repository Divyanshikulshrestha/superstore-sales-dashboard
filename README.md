# Superstore Sales Dashboard (Power BI)

**Question:** Where are sales and profit growing or leaking?

**Data:** Superstore dataset (5,899 order lines, Jan 2019 - Dec 2020).
**Tool:** Power BI Desktop (Power Query, DAX).

## Demo video
[Watch the walkthrough]([https://drive.google.com/file/d/xxxxx/view?usp=sharing](https://drive.google.com/file/d/1EVnAo6j9q6Ta7cypvxcF0FIHb2h3avOh/view?usp=sharing))

## Dashboard pages

### Overview
![Overview](screenshots/01-overview-all.png)
![Overview 2020](screenshots/02-overview-2020.png)

### Products
![Products](screenshots/03-products.png)

### Regions
![Regions](screenshots/04-regions.png)

## Key findings
1. **Sales are growing faster than profit.** Sales rose 20.4% in 2020 ($609.21K to $733.22K), but profit rose only 14.2% and margin fell from 13.4% to 12.7%.
2. **Tables is the biggest leak.** Tables lost $11,091.64 and 63.7% of its order lines lose money. Supplies (-$1,654.28) and Bookcases (-$371.16) also lose money.
3. **Furniture earns very little.** Its margin is 2.4%, against 17.4% for Office Supplies and 18.2% for Technology.
4. **Central region and some states are weak.** Central has a 9.3% margin (West 15.5%). Texas, Illinois, Ohio, Pennsylvania and Colorado are loss-making.
5. **Segment is not the problem.** Margins are similar across segments (about 13%).

## Recommendations
- Track margin next to sales growth and set a margin floor.
- Review pricing and supplier cost for Tables.
- Focus growth on Technology and Office Supplies.
- Investigate pricing, shipping and product mix in the loss-making states.

## How it was built
- **Power Query:** fixed a corrupted column header, set data types, removed unused columns.
- **Data model:** a date table linked to Order Date.
- **DAX measures:** Total Sales, Total Profit, Profit Margin, Orders, Avg Order Value, Sales LY, YoY Growth, Loss Share.
- **Pages:** Overview, Products and Regions, with Year, Region and Segment slicers.

## Validation
Totals were checked against the raw Excel file: Sales $1,342,420.85, Profit $175,234.44, Orders 3,002.

## Data notes
- The dataset has no Discount column, so the share of loss-making order lines is used as a proxy for harmful pricing or discounting.
- Data covers 2019 and 2020 only, so YoY growth is available for 2020 only.
- The Returns sheet was not used (its order IDs do not match the Orders sheet).
- 42 rows had a Ship Date earlier than the Order Date, so Ship Date was not used.
