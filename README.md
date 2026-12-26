# Superstore Sales Analysis

An analysis of four years of US retail sales (2014–2017) to see what drives profit, and where the store loses money.

**Tools:** Python (pandas, NumPy, Matplotlib, Seaborn), Power BI

**Data:** 9,994 order lines, 5,009 orders, $2.30M in sales, $286K in profit

## Key findings

**1. Discounts above 20% lose money.** They appear on 1,393 order lines, which lost $135K in total.

| Discount | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| None | $1,088K | $321K | 29.5% |
| Up to 20% | $847K | $101K | 11.9% |
| Above 20% | $363K | -$135K | -37.3% |

**2. Furniture sells well but earns very little.** Tables lost $17.7K and bookcases lost $3.5K.

| Category | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Technology | $836K | $145K | 17.4% |
| Furniture | $742K | $18K | 2.5% |
| Office Supplies | $719K | $122K | 17.0% |

**3. The West leads and the Central region lags.** The West has the highest sales ($725K) and a 14.9% margin. Central sells more than the South, but its margin is only 7.9%.

**4. Sales are growing and seasonal.** Sales rose from $484K in 2014 to $733K in 2017. November, December and September are the strongest months.

## Recommendations

- Keep discounts at 20% or below, and review any product that only sells at a deeper discount.
- Review pricing and discounts on tables and bookcases, which lose money overall.
- Look into why the Central region earns less from its sales than the others.

## Dashboard

![Sales and profit over time](1.png)
![Sales by region, category and product](2.png)
![Sales by state and customer](3.png)

## Files

- `exploratory-data-analysis-for-superstore.ipynb`: the Python analysis, also on [Kaggle](https://www.kaggle.com/code/offwitt0/exploratory-data-analysis-for-superstore)
- `Superstore.csv`: the dataset
- `1.png`, `2.png`, `3.png`: Power BI dashboard pages

## Data source

Sample Superstore dataset from Tableau, used for educational purposes. All credit goes to its original authors.
