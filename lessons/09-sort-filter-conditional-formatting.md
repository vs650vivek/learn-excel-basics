# Lesson 09: Sort, Filter, Conditional Formatting & Data Validation

[⬅️ Previous: Lookup Functions](08-lookup-functions.md) | [🏠 Home](../README.md) | [Next: Charts ➡️](10-charts.md)

---

## 🎯 What you will learn

- Sorting by one or many columns, and custom sort orders
- Filtering data to see only what you need
- Removing duplicates
- **Conditional formatting**: colour cells automatically based on rules
- **Data validation**: drop-down lists and rules that stop wrong data being typed
- Bonus: `SORT`, `FILTER` and `UNIQUE` functions *(Excel 2021 / 365)*

Open [`practice-data/sales-data.csv`](../practice-data/sales-data.csv) and add the **Total** column (`I2` = `=G2*H2`, filled down) before you start.

---

## 1. Sorting data

### Before you sort (important!)

- Make sure your data has **one header row** and **no completely empty rows or columns** in the middle.
- Click **one cell** inside the data. Excel selects the whole table automatically.
- ⚠️ **Never select just one column and sort it.** The other columns will not move with it and your rows will be mixed up. (If Excel shows a "Sort Warning", choose **Expand the selection**.)

### Quick sort (one column)

1. Click any cell in the column you want to sort by (for example `Total`).
2. **Data → A↓Z** (smallest to largest) or **Z↓A** (largest to smallest).

| Data type | A → Z means | Z → A means |
|-----------|-------------|-------------|
| Text | A to Z | Z to A |
| Numbers | Smallest to largest | Largest to smallest |
| Dates | Oldest to newest | Newest to oldest |

👉 Sort the sales data by **Total, largest to smallest**. The top order is **ORD-1039** (Ravi Kumar, 4 laptops, ₹2,20,000).

### Multi-level sort

**Data → Sort** (the big button) lets you sort by several columns.

Example: sort by **Region** (A to Z), then by **Total** (largest to smallest) inside each region:

1. Data → **Sort**.
2. Tick **My data has headers**.
3. *Sort by* **Region**, *Order* **A to Z**.
4. Click **Add Level** → *Then by* **Total**, *Order* **Largest to Smallest**.
5. Click **OK**.

Result: all **East** orders come first (biggest first: ORD-1029 ₹1,10,000), then North, South, West.

### Custom sort order

To sort months or sizes in a logical (not alphabetical) order:
Data → Sort → *Order* → **Custom List...** → choose `Jan, Feb, Mar ...` or type your own list such as `Small, Medium, Large`.

### Other sort options
- **Sort by colour**: Sort on → *Cell Color* or *Font Color*
- **Sort left to right** (columns instead of rows): Sort → **Options...**

---

## 2. Filtering data

A **filter** temporarily **hides** rows that don't match your conditions. Nothing is deleted.

### Turn on filters
Click inside the data → **Data → Filter** (or `Ctrl + Shift + L`). Drop-down arrows appear in each heading.

### Basic filtering
1. Click the arrow in **Region**.
2. Untick **(Select All)**, tick **South** → **OK**.
3. Only South orders are visible (**17** records). The row numbers turn blue and the status bar shows "17 of 40 records found".

Add a second filter: in **Category**, choose only **Accessories** → **8** records (South *and* Accessories).

### Filter types

| Column type | Special filters available |
|-------------|---------------------------|
| **Text** | Equals, Does Not Equal, Begins With, Ends With, **Contains**... |
| **Numbers** | Greater Than, Between, **Top 10...**, Above Average, Below Average |
| **Dates** | Today, This Month, Last Quarter, Between, and grouping by year/month |
| **Colour** | Filter by Cell Color / Font Color |

👉 Try: **Total → Number Filters → Greater Than or Equal To → 50000** → 12 orders.
👉 Try: **Order Date** → untick all, open **2026**, tick only **March** → 8 orders.
👉 Try: **Total → Number Filters → Top 10... → Top 5 Items**.

### Clear filters
- One column: click its arrow → **Clear Filter From "..."**
- All columns: **Data → Clear**
- Remove the filter arrows: **Data → Filter** again (or `Ctrl + Shift + L`)

> 💡 **SUBTOTAL for filtered data:** `=SUM(I2:I41)` always adds **all** rows, even hidden ones.
> `=SUBTOTAL(9, I2:I41)` adds **only the visible** (filtered) rows. (9 = SUM, 1 = AVERAGE, 2 = COUNT, 3 = COUNTA, 4 = MAX, 5 = MIN.)
> With the South filter on, `=SUBTOTAL(9, I2:I41)` shows **7,62,900**.

### Advanced Filter (to copy matching rows elsewhere)
**Data → Advanced** lets you filter with a criteria range and **copy the results to another location**. Useful for creating separate lists.

---

## 3. Removing duplicates

1. Select the data (or click inside it).
2. **Data → Remove Duplicates**.
3. Tick the columns that define a "duplicate" (for example only **Email**, or all columns).
4. Click **OK**. Excel tells you how many duplicates were removed.

> ⚠️ This **deletes** rows permanently. Work on a **copy** of your data, or check first by highlighting duplicates (see Conditional Formatting below).

**Get a list of unique regions:** copy the Region column to an empty area → Remove Duplicates → you get **East, North, South, West**.

---

## 4. Conditional formatting

Conditional formatting **changes the look of cells automatically** depending on their values. When the value changes, the formatting updates.

Find it in **Home → Conditional Formatting**.

### 4.1 Highlight Cells Rules

Open [`students-marks.csv`](../practice-data/students-marks.csv) and select the marks `D2:H16`.

**Highlight fail marks (below 35) in red:**
1. Home → Conditional Formatting → **Highlight Cells Rules → Less Than...**
2. Type `35`, choose **Light Red Fill with Dark Red Text** → OK.

**5 cells** turn red (one in Maths, two in Science, one in English, one in Computer).

Other options: Greater Than, Between, Equal To, **Text that Contains**, **A Date Occurring** (yesterday, next week ...), **Duplicate Values**.

### 4.2 Top/Bottom Rules

- **Top 10 Items** (you can change 10 to any number)
- **Top 10%**, **Bottom 10%**
- **Above Average**, **Below Average**

👉 Select the Total column of the students and apply **Top 10 Items → 3** in green → Sara Thomas (370), Meera Pillai (363), Vikram Chauhan (353) are highlighted.

### 4.3 Data Bars, Color Scales, Icon Sets (mini visuals inside cells)

| Type | What it looks like | Good for |
|------|-------------------|----------|
| **Data Bars** | A bar inside each cell, longer = bigger | Comparing sales amounts |
| **Color Scales** | Green → Yellow → Red shading | Heat maps of marks or performance |
| **Icon Sets** | ▲ ► ▼ arrows, 🟢🟡🔴 traffic lights, ✔ ✖ | Status, targets |

👉 Select the sales **Total** column → Conditional Formatting → **Data Bars → Blue Data Bar**.

### 4.4 Rules with formulas (highlight a whole row)

This is very powerful. Example: highlight every **South** order's **entire row**.

1. Select the whole data range **without headers**: `A2:I41`.
2. Home → Conditional Formatting → **New Rule** → **Use a formula to determine which cells to format**.
3. Type:
   ```
   =$C2="South"
   ```
4. Click **Format...** → Fill → choose light yellow → OK → OK.

**Why `$C2`?** The `$` locks column C (Region) for every column of the row, while the row number (2) adjusts for each row. The formula is written for the **first row** of the selection.

More formula rule ideas:

| Purpose | Formula (selection starts at row 2) |
|---------|-------------------------------------|
| Orders of ₹1,00,000 or more | `=$I2>=100000` |
| Laptop orders in the West | `=AND($E2="Laptop", $C2="West")` |
| Every second row (zebra stripes) | `=MOD(ROW(), 2)=0` |
| Dates in the past (due dates) | `=$B2<TODAY()` |
| Students who failed any subject | `=MIN($D2:$H2)<35` |

### 4.5 Manage and clear rules
- **Conditional Formatting → Manage Rules**: edit, delete, change order
- **Conditional Formatting → Clear Rules → from Selected Cells / Entire Sheet**

---

## 5. Data validation: control what people can type

Data validation is great for forms and templates that **other people** fill in. Find it in **Data → Data Validation**.

### 5.1 Drop-down list

Make a **Region** drop-down in column K:

1. Select `K2:K20`.
2. Data → **Data Validation**.
3. *Allow*: **List**.
4. *Source*: `North,South,East,West` (or select a range of cells that contains the list).
5. OK. Each cell now has a drop-down arrow ▼, and other entries are rejected.

> 💡 If the list is in a range, put it in an **Excel Table**. When you add a new item to the table, the drop-down updates automatically.

### 5.2 Number, date and length rules

| Rule | Settings |
|------|----------|
| Marks must be 0 to 100 | Allow: **Whole number**, between **0** and **100** |
| Price must be positive | Allow: **Decimal**, greater than **0** |
| Date must be in 2026 | Allow: **Date**, between **01-01-2026** and **31-12-2026** |
| Mobile number = 10 characters | Allow: **Text length**, equal to **10** |
| No duplicate IDs in A2:A100 | Allow: **Custom**, Formula: `=COUNTIF($A$2:$A$100, A2)=1` |

### 5.3 Input message and error alert
- **Input Message** tab: shows a helpful note when the cell is selected (e.g. "Enter marks from 0 to 100").
- **Error Alert** tab: the message shown for wrong entries. Styles: **Stop** (blocks it), **Warning** (asks), **Information** (just informs).

### 5.4 Find invalid data that already exists
Data → Data Validation ▼ → **Circle Invalid Data** draws red circles around existing values that break the rule.

---

## 6. Bonus: dynamic array functions *(Excel 2021, 2024, 365, web)*

These functions return **many results** that "spill" into neighbouring cells automatically.

| Formula | What it does |
|---------|--------------|
| `=UNIQUE(C2:C41)` | List of unique regions: North, South, West, East (in order of first appearance) |
| `=SORT(UNIQUE(C2:C41))` | Unique regions, sorted A to Z |
| `=FILTER(A2:I41, C2:C41="South")` | All South orders (a live filtered copy) |
| `=FILTER(A2:I41, (C2:C41="South")*(I2:I41>=50000), "None")` | South **and** ₹50,000+ (`*` means AND) |
| `=SORT(A2:I41, 9, -1)` | The whole table sorted by the 9th column (Total), largest first |

> If you see `#SPILL!`, clear the cells below/right of the formula so the results have room.

---

## ✅ Summary

- Click **one cell** in the data before sorting; use **Data → Sort** for multiple levels.
- **Filters** hide rows temporarily; use `SUBTOTAL` to calculate only visible rows.
- **Remove Duplicates** deletes rows, so work on a copy.
- **Conditional formatting** highlights important values automatically; formula rules like `=$C2="South"` colour entire rows.
- **Data validation** creates drop-downs and blocks wrong entries.

---

## 📝 Practice

1. Sort the students by **Class** (A–Z), then by **Maths** marks (largest to smallest). Who is first in 10-B? *(Sara Thomas, Maths 77)*
2. Filter the sales data to show only **Laptop** orders from the **North** region. How many are there, and what is their total (use `SUBTOTAL`)? *(2 orders, ₹2,20,000)*
3. Highlight all marks of **90 or more** in green.
4. Apply a **3-colour scale** to the students' Total column.
5. Use a formula rule to highlight the full row of every student who **failed** at least one subject (any mark below 35). How many rows are highlighted? *(4)*
6. Create a drop-down in a new column with the options `Paid, Pending, Cancelled`.

---

[⬅️ Previous: Lookup Functions](08-lookup-functions.md) | [🏠 Home](../README.md) | [Next: Charts ➡️](10-charts.md)
