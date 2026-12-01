# Lesson 11: Pivot Tables

[⬅️ Previous: Charts](10-charts.md) | [🏠 Home](../README.md) | [Next: Printing, Protection & Good Habits ➡️](12-printing-protection-and-tips.md)

---

## 🎯 What you will learn

- What a pivot table is and why it is Excel's most powerful summary tool
- How to prepare your data
- Creating a pivot table and using the four areas: **Rows, Columns, Values, Filters**
- Changing calculations (Sum, Count, Average, % of total)
- Sorting, grouping dates, and refreshing
- **Slicers** and **Pivot Charts**

---

## 1. What is a pivot table?

A **pivot table** summarises a large table **in seconds**, without writing a single formula.

With 40 rows (or 40,000 rows!) of sales data, a pivot table can instantly answer questions like:
- What are the total sales **by region**?
- Which **product** sold the most units in each region?
- How did sales change **month by month**?
- Who is the **top salesperson**?

You "pivot" (turn) the data by dragging fields around, and the summary rearranges itself.

---

## 2. Prepare your data

Pivot tables need **clean, tabular data**:

✅ One header row, with a **unique name** for each column
✅ Every column holds **one type of data** (dates in a date column, numbers in a number column)
✅ **No blank rows or blank columns** in the middle
✅ No merged cells, no subtotal rows inside the data

> 💡 **Best practice:** convert the data to an **Excel Table** first (`Ctrl + T`). When you add new rows, the pivot table includes them on the next refresh.

👉 Open [`practice-data/sales-data.csv`](../practice-data/sales-data.csv), add the **Total** column (`I1` = `Total`, `I2` = `=G2*H2`, fill down), and press `Ctrl + T` to make it a table.

---

## 3. Create your first pivot table

1. Click any cell inside the data.
2. **Insert → PivotTable** → **From Table/Range**.
3. Check the range (or table name) and choose **New Worksheet** → **OK**.
4. A new sheet opens with an empty pivot table on the left and the **PivotTable Fields** pane on the right.

```
PivotTable Fields
┌─────────────────────────────┐
│ ☐ Order ID                  │
│ ☐ Order Date                │
│ ☐ Region                    │   ← list of your columns (fields)
│ ☐ Salesperson               │
│ ☐ Product                   │
│ ☐ Category                  │
│ ☐ Quantity                  │
│ ☐ Unit Price                │
│ ☐ Total                     │
├──────────────┬──────────────┤
│ ▼ Filters    │ ||| Columns  │   ← the four areas:
│              │              │     drag fields here
├──────────────┼──────────────┤
│ ≡ Rows       │ Σ Values     │
│              │              │
└──────────────┴──────────────┘
```

| Area | What it does |
|------|--------------|
| **Rows** | Each unique item becomes a **row** (e.g. each Region) |
| **Columns** | Each unique item becomes a **column** (e.g. each Category) |
| **Values** | The numbers to **calculate** (Sum, Count, Average...) |
| **Filters** | A drop-down above the pivot table to filter the whole report |

### Example 1: Total sales by region

Drag **Region** → **Rows**, and **Total** → **Values**.

| Row Labels | Sum of Total |
|------------|--------------|
| East | 234300 |
| North | 318800 |
| South | 762900 |
| West | 426600 |
| **Grand Total** | **1742600** |

That's it! The same result as the `SUMIF` table in Lesson 04, in about 5 seconds.

### Example 2: Add a column field

Drag **Category** → **Columns**.

| Sum of Total | Accessories | Electronics | Grand Total |
|--------------|-------------|-------------|-------------|
| East | 9300 | 225000 | 234300 |
| North | 70300 | 248500 | 318800 |
| South | 74400 | 688500 | 762900 |
| West | 39600 | 387000 | 426600 |
| **Grand Total** | **193600** | **1549000** | **1742600** |

### Example 3: Quantity by product and region

Clear the pivot (PivotTable Analyze → **Clear → Clear All**), then: **Product** → Rows, **Region** → Columns, **Quantity** → Values.

| Sum of Quantity | East | North | South | West | Grand Total |
|-----------------|------|-------|-------|------|-------------|
| Headphones | 3 | 25 | 12 | | 40 |
| Keyboard | | | 30 | 30 | 60 |
| Laptop | 3 | 4 | 10 | 6 | 23 |
| Monitor | 5 | | 6 | | 11 |
| Mouse | 3 | 13 | 14 | 6 | 36 |
| Printer | | 3 | 7 | 6 | 16 |
| **Grand Total** | **14** | **45** | **79** | **48** | **186** |

> 💡 To show `0` instead of blank cells: right-click the pivot → **PivotTable Options** → tick **For empty cells show:** and type `0`.

### Example 4: Use a filter

Drag **Region** → **Filters** and **Product** → Rows, **Total** → Values. Select **South** in the filter drop-down above the pivot:

| Row Labels (Region = South) | Sum of Total |
|-----------------------------|--------------|
| Headphones | 30000 |
| Keyboard | 36000 |
| Laptop | 550000 |
| Monitor | 72000 |
| Mouse | 8400 |
| Printer | 66500 |
| **Grand Total** | **762900** |

---

## 4. Change the calculation

By default, number fields are **summed** and text fields are **counted**. To change it:
click the field in the **Values** area → **Value Field Settings...** (or right-click a number in the pivot → *Summarize Values By*).

| Summarize by | Question it answers |
|--------------|---------------------|
| **Sum** | What is the total? |
| **Count** | How many orders? |
| **Average** | What is the average order value? |
| **Max / Min** | Biggest / smallest order? |

**Example: number of orders and average order value per region**

Drag **Total** into Values **twice**. Set the first to **Count** and the second to **Average**:

| Region | Count of Total | Average of Total |
|--------|----------------|------------------|
| East | 6 | 39,050 |
| North | 7 | 45,543 |
| South | 17 | 44,876 |
| West | 10 | 42,660 |
| **Grand Total** | **40** | **43,565** |

### Show values as a percentage

Value Field Settings → **Show Values As** tab → **% of Grand Total**:

| Region | % of total sales |
|--------|------------------|
| East | 13.45% |
| North | 18.29% |
| South | 43.78% |
| West | 24.48% |
| **Grand Total** | **100.00%** |

Other useful options: **% of Column Total**, **% of Row Total**, **Running Total In**, **Rank Largest to Smallest**.

### Number format
Value Field Settings → **Number Format** button → choose Number with thousands separator or Currency. (This format stays even after refreshing; formatting cells directly may be lost.)

### Rename headings
Click a heading like "Sum of Total" and type a new name, e.g. "Total Sales (₹)". (It can't be exactly the same as a field name: add a space at the end if needed: `Total `.)

---

## 5. Sorting and Top 10

- **Sort:** right-click any value → **Sort → Sort Largest to Smallest**.
- **Top N:** click the Row Labels drop-down → **Value Filters → Top 10...** → change to Top **3**.

**Example: top salespeople.** Salesperson → Rows, Total → Values, sort largest to smallest:

| Salesperson | Sum of Total |
|-------------|--------------|
| Ravi Kumar | 414500 |
| Priya Nair | 348400 |
| Sneha Joshi | 275000 |
| Neha Gupta | 266000 |
| Rahul Patil | 151600 |
| Sourav Das | 131300 |
| Ananya Roy | 103000 |
| Amit Sharma | 52800 |

Notice: Priya Nair has the most orders (12), but **Ravi Kumar** has the highest sales because he sold more laptops.

---

## 6. Grouping dates

Drag **Order Date** → **Rows**. Excel usually groups dates automatically into **Years, Quarters and Months**. If not:
right-click any date in the pivot → **Group...** → select **Months** (and **Years** if your data covers more than one year) → OK.

With **Total** in Values, you get the monthly summary used in the Charts lesson:

| Month | Sum of Total |
|-------|--------------|
| Jan | 196100 |
| Feb | 162300 |
| Mar | 243400 |
| Apr | 364900 |
| May | 489900 |
| Jun | 286000 |
| **Grand Total** | **1742600** |

You can also group **numbers** into ranges: right-click a number field in Rows → Group → *Starting at* 0, *By* 10000.

---

## 7. Refreshing: very important!

Pivot tables **do not update automatically** when the source data changes.

- Right-click the pivot → **Refresh** (or PivotTable Analyze → **Refresh**, or `Alt + F5`).
- **Refresh All** (`Ctrl + Alt + F5`) refreshes every pivot in the workbook.
- If you added rows **below a normal range** (not a Table), use PivotTable Analyze → **Change Data Source** to include them. (Another reason to use Excel Tables!)

> 💡 PivotTable Options → Data tab → tick **Refresh data when opening the file**.

---

## 8. Slicers and Timelines: clickable filters

**Slicers** are buttons that filter the pivot table, which is great for dashboards.

1. Click the pivot → **PivotTable Analyze → Insert Slicer**.
2. Tick **Region** and **Category** → OK.
3. Click a button (e.g. **South**) to filter. Hold `Ctrl` to select several. Click the ✖ filter icon on the slicer to clear.

**Timelines** are slicers for dates: PivotTable Analyze → **Insert Timeline** → tick **Order Date**. Drag across months to filter a period.

> 💡 One slicer can control **several pivot tables**: right-click the slicer → **Report Connections**.

---

## 9. Pivot Charts

A **Pivot Chart** is a chart linked to a pivot table. It changes when you filter or rearrange the pivot.

1. Click the pivot → **PivotTable Analyze → PivotChart**.
2. Choose a chart type (e.g. Clustered Column) → OK.
3. Use the field buttons on the chart, or slicers, to filter it.

**Mini dashboard idea:** one sheet with 2–3 pivot charts (sales by region, monthly trend, top products) and Region/Category slicers connected to all of them.

---

## 10. Pivot table design

- **Design → Report Layout → Show in Tabular Form**: puts each row field in its own column (good for copying data out).
- **Design → Grand Totals / Subtotals**: turn them on or off.
- **Design → PivotTable Styles**: pick a colour style.
- **Double-click any value** in the pivot to see the **detailed rows behind it** on a new sheet (called *drill down*).

---

## ✅ Summary

- Pivot tables summarise big data **without formulas**: drag fields into **Rows, Columns, Values, Filters**.
- Change **Sum** to **Count / Average / Max** and use **Show Values As** for percentages.
- Group dates by **months / quarters / years**.
- Always **Refresh** after the data changes.
- **Slicers**, **Timelines** and **Pivot Charts** turn pivots into interactive dashboards.

---

## 📝 Practice

Using `sales-data.csv` (with the Total column):
1. Make a pivot showing **total sales by product**, sorted largest to smallest. Which product is 2nd? *(Printer, ₹1,52,000)*
2. Show the **number of orders** per salesperson. Who has the most orders? *(Priya Nair, 12)*
3. Show **monthly sales** with **Region** as columns. Which region had the highest sales in **April**? *(East, ₹2,14,800)*
4. Show each category's sales as **% of Grand Total**. *(Electronics 88.89%, Accessories 11.11%)*
5. Add a **Region** slicer and a **Pivot Chart** (column) of sales by product. Click "West" on the slicer and read the chart.
6. Double-click the Grand Total cell of your pivot. What happens? *(Excel creates a new sheet with all the rows behind that number.)*

---

[⬅️ Previous: Charts](10-charts.md) | [🏠 Home](../README.md) | [Next: Printing, Protection & Good Habits ➡️](12-printing-protection-and-tips.md)
