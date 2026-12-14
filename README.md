# Retail sales and customer mix | Beatriz Jiménez Herrera

[Explore the interactive report](https://beatrizdelmarj.github.io/power-bi-sales-analytics/) · Power BI Desktop · DAX · HTML and JavaScript

Which stores and products account for the largest shares of sales? This portfolio project adapts a SENA training exercise covering 1,200 sales records from 1 February 2018 to 2 July 2023. Download index.html and open it in a browser to explore the data offline. Select a city to update the KPIs, annual totals, leading products and household segments. Reset returns to the five-city view.

## Findings

- Medellín ranked first with 2,252,270 in sales (22.1%). Santa Marta ranked fifth with 1,854,270 (18.2%). With one store per city, the data cannot separate location effects from individual store performance.
- The three leading products by sales were Laptop Dell, Laptop ASUS and Proyector Epson. Together they accounted for 24.1% of sales. To prioritize inventory, compare units sold, stock availability and margins before ordering more.
- Purchases by customers with one child accounted for 2,072,790 of 10,198,850 in sales (20.32%). This measures sales share, not customer share.

## Method and checks

In Power BI, the sales fact table links to product, store, customer and sales representative dimensions. The report includes a store comparison and a second page exploring how DAX filter context changes a segment’s share. The web companion uses separate aggregates by city and year, city and product, and city and number of children. Each aggregation independently reconciles to the same total. Never add these three totals together.

The following DAX examples use the source model's field names and simplified measure labels.

```dax
Sales = SUMX(Fact_Ventas, Fact_Ventas[Unidades vendidas] * RELATED(Dim_Productos[Precio Unitario]))

OneChildSales = CALCULATE([Sales], Dim_Clientes[Numero de Hijos] = 1)

AllSales = CALCULATE([Sales], REMOVEFILTERS(Fact_Ventas))

OneChildShare = DIVIDE([OneChildSales], [AllSales], 0)
```

The row-by-row price check matched the recorded amount for all 1,200 rows. Total units sold were 47,847. Values use the units in the source file. Currency was not independently confirmed. A row is not necessarily a distinct order. Both 2018 and 2023 are partial years.

## Scope and attribution

The instructor provided a fictional retail dataset for a Power BI course at SENA. This independent portfolio project is based on that classroom exercise. The redesign, independent calculations and offline web companion were prepared with AI assistance. The web version includes grouped figures only. The original dataset, individual identities and Power BI model are excluded from this package.
