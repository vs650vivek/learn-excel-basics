# Lesson 10: Charts

[⬅️ Previous: Sort, Filter, Conditional Formatting & Data Validation](09-sort-filter-conditional-formatting.md) | [🏠 Home](../README.md) | [Next: Pivot Tables ➡️](11-pivot-tables.md)

---

## 🎯 What you will learn

- Which chart to use for which kind of data
- How to create, move and resize a chart
- Chart elements: titles, axis titles, data labels, legend, gridlines
- Changing chart type, switching rows/columns and editing the data range
- **Combo charts** with a secondary axis
- **Sparklines**: tiny charts inside cells
- Tips for clean, professional charts

---

## 1. Why charts?

Numbers in a table are hard to compare quickly. A chart shows **patterns, trends and comparisons at a glance**.

Look at this table of monthly sales. Can you see the trend immediately?

| Month | Sales (₹) | Quantity |
|-------|-----------|----------|
| Jan | 1,96,100 | 28 |
| Feb | 1,62,300 | 35 |
| Mar | 2,43,400 | 29 |
| Apr | 3,64,900 | 27 |
| May | 4,89,900 | 44 |
| Jun | 2,86,000 | 23 |

A line chart makes it obvious: sales **grew from February to a peak in May**, then dropped in June.

👉 Type this table into a new sheet (`A1:C7`). We will use it throughout this lesson.
*(These are the real monthly totals from [`sales-data.csv`](../practice-data/sales-data.csv). In Lesson 11 you will calculate them with a pivot table.)*

---

## 2. Choosing the right chart

| Chart | Best for | Example |
|-------|----------|---------|
| **Column** (vertical bars) | Comparing values across categories or a few time periods | Sales by region |
| **Bar** (horizontal bars) | Comparing categories with **long names**, or rankings | Sales by salesperson, sorted |
| **Line** | **Trends over time** (many time periods) | Monthly sales, daily temperature |
| **Pie / Doughnut** | **Parts of a whole** (shares that add up to 100%), with **few** categories (2–5) | Electronics vs Accessories share |
| **Stacked Column** | Totals **and** their parts | Monthly sales split by region |
| **Scatter (XY)** | Relationship between two numbers | Advertising spend vs sales |
| **Combo** | Two different measures together (e.g. ₹ and quantity) | Sales (columns) + Quantity (line) |
| **Area** | Trend with emphasis on volume | Cumulative sales |

> 💡 **Not sure?** Select your data and click **Insert → Recommended Charts**. Excel suggests charts that fit your data.

---

## 3. Creating a chart (step by step)

1. **Select the data** including headings: `A1:B7` (Month and Sales).
2. Go to **Insert** → **Charts** group → click **Insert Column or Bar Chart** → **Clustered Column**.
3. The chart appears on the sheet. 🎉

**Shortcuts:**
- `Alt + F1`: instantly creates a default chart on the same sheet
- `F11`: creates a chart on a **new chart sheet**

**Move and resize:**
- Drag the chart border to **move** it.
- Drag a corner handle to **resize** it (hold `Alt` to snap to cell gridlines).
- To move it to another sheet: **Chart Design → Move Chart**.

When a chart is selected, two extra tabs appear on the Ribbon: **Chart Design** and **Format**.

---

## 4. Chart elements

```
                  Monthly Sales – Jan to Jun 2026      ← Chart Title
  ₹ 5,00,000 ┤                        ┌──┐ 4,89,900   ← Data Label
  ₹ 4,00,000 ┤                  ┌──┐  │  │
  ₹ 3,00,000 ┤           ┌──┐   │  │  │  │  ┌──┐       ← Gridlines
  ₹ 2,00,000 ┤ ┌──┐      │  │   │  │  │  │  │  │
  ₹ 1,00,000 ┤ │  │ ┌──┐ │  │   │  │  │  │  │  │       ← Data Series (columns)
           0 ┼─┴──┴─┴──┴─┴──┴───┴──┴──┴──┴──┴──┴─
               Jan   Feb  Mar   Apr   May   Jun        ← Horizontal (Category) Axis
   ↑ Vertical (Value) Axis                  ■ Sales    ← Legend
```

**Add or remove elements:** click the chart → click the green **+** button (Chart Elements) next to it → tick/untick:

| Element | Tip |
|---------|-----|
| **Chart Title** | Always give a clear title, e.g. "Monthly Sales – Jan to Jun 2026" |
| **Axis Titles** | Say what the numbers mean: "Sales (₹)", "Month" |
| **Data Labels** | Show the exact value on each column/point |
| **Legend** | Needed when there are 2+ series; remove it when there is only one |
| **Gridlines** | Light gridlines help reading; too many look cluttered |
| **Data Table** | Shows the data table below the chart |
| **Trendline** | Shows the general direction (right-click a series → Add Trendline) |

**Quick styling:** Chart Design → **Quick Layout** and **Chart Styles**, or the paintbrush button next to the chart. Change colours with **Change Colors**.

**Detailed formatting:** double-click any element (axis, column, title) to open the **Format pane** on the right. For example, double-click the vertical axis to change its minimum/maximum or number format.

---

## 5. Editing a chart

| Task | How |
|------|-----|
| Change the chart type | Chart Design → **Change Chart Type** |
| Swap what is on the axis vs the legend | Chart Design → **Switch Row/Column** |
| Add/remove data or change the range | Chart Design → **Select Data**, or drag the coloured range borders on the sheet |
| Change the title text | Click the title and type. Or link it to a cell: click the title, type `=` in the Formula Bar, click a cell, press `Enter` |
| Save a chart design for reuse | Right-click the chart → **Save as Template** |
| Copy the chart into Word/PowerPoint | Select it → `Ctrl + C` → paste in the other app |

> 💡 Charts are **linked to the data**. Change a number in the table and the chart updates immediately.

---

## 6. Examples to build

### 6.1 Column chart: sales by region

Type this table:

| Region | Sales (₹) |
|--------|-----------|
| North | 318800 |
| South | 762900 |
| East | 234300 |
| West | 426600 |

1. Select it → Insert → **Clustered Column**.
2. Title: `Sales by Region (Jan–Jun 2026)`.
3. Add **Data Labels**. Remove the legend (only one series).
4. **Sort the data** largest to smallest first (Lesson 09), so the chart reads South → West → North → East. Sorted charts are much easier to read!

### 6.2 Line chart: monthly trend

1. Select `A1:B7` of the monthly table → Insert → **Line with Markers**.
2. Title: `Monthly Sales Trend`. Add the vertical axis title `Sales (₹)`.
3. Right-click the line → **Add Trendline** → Linear. It shows the overall upward direction.

### 6.3 Pie chart: category share

| Category | Sales (₹) |
|----------|-----------|
| Electronics | 1549000 |
| Accessories | 193600 |

1. Select → Insert → **Pie** (or Doughnut).
2. Add Data Labels → click the labels → Format pane → tick **Percentage** and **Category Name**, untick Value.
3. The chart shows **Electronics 89%** and **Accessories 11%**.

> ⚠️ Use pie charts only for **a few categories** that make up a **whole**. With many slices, use a bar chart instead.

### 6.4 Combo chart with a secondary axis: sales and quantity

Sales (lakhs of ₹) and Quantity (tens of units) have very different sizes. On one axis, the quantity line would be flat along the bottom. A **secondary axis** fixes this.

1. Select `A1:C7` (Month, Sales, Quantity).
2. Insert → **Combo Chart** (Insert → Recommended Charts → All Charts → Combo).
3. Set **Sales** = Clustered Column; **Quantity** = Line with Markers, and tick **Secondary Axis** for Quantity.
4. Add axis titles: left `Sales (₹)`, right `Quantity (units)`.

Now you can see that **May** was the best month for both sales and quantity, while **February** had more units than January but lower sales (cheaper items were sold).

### 6.5 Stacked column: monthly sales by region

| Month | East | North | South | West |
|-------|------|-------|-------|------|
| Jan | 0 | 43500 | 97600 | 55000 |
| Feb | 7500 | 7800 | 129000 | 18000 |
| Mar | 12000 | 0 | 47400 | 184000 |
| Apr | 214800 | 127500 | 19000 | 3600 |
| May | 0 | 140000 | 201900 | 148000 |
| Jun | 0 | 0 | 268000 | 18000 |

Select it → Insert → **Stacked Column**. Each column shows the month's total, split into regions.

---

## 7. Sparklines: tiny charts inside a cell

Sparklines show a trend in a single cell, perfect for dashboards and reports.

1. Put monthly figures in a row, e.g. `B2:G2`.
2. Click the cell where you want the sparkline, e.g. `H2`.
3. **Insert → Sparklines → Line** (or Column / Win-Loss).
4. *Data Range*: `B2:G2` → OK.
5. Use the **Sparkline** tab to show the **High Point** and **Low Point** markers.

Fill the sparkline down to create one for each row (each region, each student, etc.).

---

## 8. Tips for professional charts

✅ **Do**
- Give every chart a **clear, specific title**.
- **Sort** bar/column charts by value.
- Start the value axis at **zero** for column/bar charts.
- Use **one colour** for one series; highlight just the important bar in a different colour.
- Format numbers on the axis (e.g. `₹#,##0`, or show in lakhs).
- Keep it simple: remove anything that doesn't help.

❌ **Avoid**
- 3D charts: they distort values and are hard to read.
- Pie charts with many slices.
- Too many colours, heavy gridlines, or shadows.
- Line charts for categories that are not in time order.

---

## ✅ Summary

- Column/bar = compare; line = trend over time; pie = parts of a whole (few slices).
- Select data → **Insert** → choose a chart (or `Alt + F1`).
- Use the **+** button for elements, **Chart Design** for type/data, double-click for detailed formatting.
- Combo charts with a **secondary axis** show two different measures together.
- **Sparklines** put mini trend charts inside cells.

---

## 📝 Practice

1. Create a **bar chart** of total sales by **product**, sorted from largest (Laptop ₹12,65,000) to smallest (Mouse ₹21,600).
2. Create a **line chart** of the monthly sales and add data labels. Which month was the lowest? *(February, ₹1,62,300)*
3. Using `students-marks.csv`, make a **clustered column chart** comparing the five subject marks of the first 5 students. Then try **Switch Row/Column**. What changes?
4. Create a **pie chart** of the Electronics vs Accessories share with percentage labels.
5. Add **sparklines** next to each student showing their 5 subject marks (Column type), with the high point marked.

---

[⬅️ Previous: Sort, Filter, Conditional Formatting & Data Validation](09-sort-filter-conditional-formatting.md) | [🏠 Home](../README.md) | [Next: Pivot Tables ➡️](11-pivot-tables.md)
