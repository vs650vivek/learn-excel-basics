# Lesson 04: Basic & Conditional Math Functions

[⬅️ Previous: Formulas & Cell References](03-formulas-and-cell-references.md) | [🏠 Home](../README.md) | [Next: Logical Functions ➡️](05-logical-functions.md)

---

## 🎯 What you will learn

- What a **function** is and how to write one
- Everyday functions: `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA`, `COUNTBLANK`
- Rounding: `ROUND`, `ROUNDUP`, `ROUNDDOWN`, plus `INT`, `MOD`, `ABS`
- Ranking: `LARGE`, `SMALL`, `RANK.EQ`
- **Conditional** functions: `COUNTIF`, `SUMIF`, `AVERAGEIF`, `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`

---

## 1. What is a function?

A **function** is a ready-made formula. Instead of writing `=A1+A2+A3+...+A100`, you write `=SUM(A1:A100)`.

**Structure of a function:**

```
=FUNCTION_NAME(argument1, argument2, ...)
   │              └── the inputs (also called arguments), separated by commas
   └── the name of the function
```

- Arguments can be numbers, text in quotes, cell references, ranges, or other functions.
- Some Excel setups (for example many European regional settings) use a **semicolon `;`** instead of a comma.

**Ways to insert a function**
1. Type `=` and start typing the name. Excel shows a list; press `Tab` to choose.
2. Click the **fx** button next to the Formula Bar to open the **Insert Function** wizard (it explains each argument).
3. Use **Formulas → Function Library**.
4. **AutoSum** (`Alt + =`): instantly inserts `=SUM(...)` for the numbers above or to the left.

---

## 2. Practice data for this lesson

Open [`practice-data/students-marks.csv`](../practice-data/students-marks.csv). The layout is:

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 1 | Roll No | Student Name | Class | Maths | Science | English | Hindi | Computer |
| 2 | 101 | Aarav Mehta | 10-A | 40 | 35 | 79 | 71 | 41 |
| 3 | 102 | Diya Singh | 10-B | 59 | 52 | 52 | 96 | 85 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 16 | 115 | Nikhil Jain | 10-A | 68 | 61 | 54 | 68 | 58 |

Add two headings: `I1` = `Total`, `J1` = `Average`.

---

## 3. The everyday functions

### `SUM`: add numbers

```
=SUM(number1, [number2], ...)
```

| Formula | Meaning |
|---------|---------|
| `=SUM(D2:H2)` | Total of Aarav's 5 subjects → **266** |
| `=SUM(D2:D16)` | Total of all Maths marks |
| `=SUM(A1:A5, C1:C5)` | Two ranges together |
| `=SUM(B2:B10, 100)` | A range plus a number |

👉 In `I2` type `=SUM(D2:H2)` and double-click the fill handle to fill down.

### `AVERAGE`: the mean

```
=AVERAGE(number1, [number2], ...)
```

👉 In `J2` type `=AVERAGE(D2:H2)` → **53.2**. Fill down.

> 💡 `AVERAGE` ignores empty cells and text, but **includes zeros**. An absent student marked `0` lowers the average; an empty cell does not.

### `MAX` and `MIN`: highest and lowest

| Formula | Result |
|---------|--------|
| `=MAX(D2:D16)` | Highest Maths mark → **99** |
| `=MIN(D2:D16)` | Lowest Maths mark → **34** |
| `=MAX(I2:I16)` | Highest total → **370** (Sara Thomas) |

### `COUNT`, `COUNTA`, `COUNTBLANK`: how many?

| Function | Counts | Example | Result |
|----------|--------|---------|--------|
| `COUNT` | Cells with **numbers** | `=COUNT(D2:D16)` | 15 |
| `COUNTA` | Cells that are **not empty** (numbers, text, anything) | `=COUNTA(B2:B16)` | 15 |
| `COUNTBLANK` | **Empty** cells | `=COUNTBLANK(D2:D16)` | 0 |

> ⚠️ `=COUNT(B2:B16)` returns **0** because names are text, not numbers. Use `COUNTA` for text.

### Quick summary block

Below the data, build this summary (rows 18–21):

| | C | D (Maths) |
|---|---|---|
| 18 | Highest | `=MAX(D2:D16)` → 99 |
| 19 | Lowest | `=MIN(D2:D16)` → 34 |
| 20 | Average | `=AVERAGE(D2:D16)` → 56.1333... |
| 21 | Students | `=COUNT(D2:D16)` → 15 |

Select `D18:D21` and drag the fill handle to the right up to column H. You get the same summary for every subject. (Relative references at work!)

---

## 4. Rounding and other maths functions

| Function | What it does | Example | Result |
|----------|--------------|---------|--------|
| `ROUND(number, digits)` | Normal rounding | `=ROUND(3.14159, 2)` | 3.14 |
| | | `=ROUND(56.1333, 1)` | 56.1 |
| | Negative digits round to tens, hundreds... | `=ROUND(1234.5, -2)` | 1200 |
| `ROUNDUP(number, digits)` | Always rounds **up** | `=ROUNDUP(2.301, 1)` | 2.4 |
| `ROUNDDOWN(number, digits)` | Always rounds **down** | `=ROUNDDOWN(2.399, 1)` | 2.3 |
| `INT(number)` | Removes decimals (rounds down to a whole number) | `=INT(7.9)` | 7 |
| `MOD(number, divisor)` | Remainder after division | `=MOD(17, 5)` | 2 |
| `ABS(number)` | Removes the minus sign | `=ABS(-25)` | 25 |
| `SQRT(number)` | Square root | `=SQRT(144)` | 12 |
| `POWER(number, power)` | Same as `^` | `=POWER(5, 3)` | 125 |
| `PRODUCT(...)` | Multiplies all arguments | `=PRODUCT(2, 3, 4)` | 24 |
| `SUMPRODUCT(range1, range2)` | Multiplies pairs, then adds them | `=SUMPRODUCT(B2:B5, C2:C5)` | Invoice total in one step |

> ⚠️ **Formatting vs ROUND:** Formatting a cell to show 2 decimals only *hides* the extra decimals; the full value is still used in calculations. `ROUND` actually *changes* the value. For money, use `ROUND` when exact paise matter.

👉 Change `J2` to `=ROUND(AVERAGE(D2:H2), 1)` and fill down.

---

## 5. Ranking: `LARGE`, `SMALL`, `RANK.EQ`

| Formula | Meaning | Result |
|---------|---------|--------|
| `=LARGE(D2:D16, 1)` | 1st highest Maths mark (same as MAX) | 99 |
| `=LARGE(D2:D16, 2)` | 2nd highest Maths mark | 79 |
| `=SMALL(D2:D16, 1)` | Lowest Maths mark (same as MIN) | 34 |
| `=RANK.EQ(I2, $I$2:$I$16)` | Aarav's rank by total (1 = highest) | 12 |

👉 Add `K1` = `Rank`, and in `K2` type `=RANK.EQ(I2, $I$2:$I$16)`. Fill down.
Notice the `$` signs: the list must stay fixed while the student changes. Sara Thomas (370) gets rank **1**.

---

## 6. Conditional functions: count/add only what matches

These functions are used **every day** in offices.

### Writing criteria (conditions)

| Criteria | Meaning |
|----------|---------|
| `"South"` | equal to South (not case-sensitive) |
| `">=50"` | greater than or equal to 50 |
| `"<>South"` | not equal to South |
| `"<"&K1` | less than the value in cell K1 (join operator with a cell) |
| `"Lap*"` | text that **starts with** "Lap" (`*` = any number of characters) |
| `"*top*"` | text that **contains** "top" |
| `"?ouse"` | `?` = exactly one character (Mouse, House ...) |
| `""` | empty cells |

> 💡 Criteria with operators must be in **double quotes**.

### `COUNTIF`: count cells that meet one condition

```
=COUNTIF(range, criteria)
```

| Formula (students sheet) | Meaning | Result |
|--------------------------|---------|--------|
| `=COUNTIF(D2:D16, ">=50")` | Students with 50+ in Maths | **8** |
| `=COUNTIF(C2:C16, "10-A")` | Students in class 10-A | **8** |
| `=COUNTIF(E2:E16, "<35")` | Students who failed Science (below 35) | **2** |

### `SUMIF`: add values that meet one condition

```
=SUMIF(range_to_check, criteria, [range_to_add])
```

Now open [`practice-data/sales-data.csv`](../practice-data/sales-data.csv) and add the **Total** column `I` (`=G2*H2`) from Lesson 03.
Columns: `C` Region, `D` Salesperson, `E` Product, `F` Category, `G` Quantity, `H` Unit Price, `I` Total (rows 2–41).

| Formula | Meaning | Result |
|---------|---------|--------|
| `=SUM(I2:I41)` | Total sales | **₹17,42,600** |
| `=SUMIF(C2:C41, "South", I2:I41)` | Sales in the South region | **₹7,62,900** |
| `=SUMIF(F2:F41, "Accessories", I2:I41)` | Sales of accessories | **₹1,93,600** |
| `=SUMIF(I2:I41, ">=50000")` | Add only big orders (range and sum range are the same) | ₹12,65,000 |

### `AVERAGEIF`

```
=AVERAGEIF(range_to_check, criteria, [range_to_average])
```

| Formula | Meaning | Result |
|---------|---------|--------|
| `=AVERAGEIF(C2:C41, "East", I2:I41)` | Average order value in East | **₹39,050** |
| `=AVERAGEIF(C2:C16, "10-A", D2:D16)` (students) | Average Maths mark of 10-A | **54.5** |

### `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`: many conditions (all must be true)

```
=SUMIFS(sum_range, criteria_range1, criteria1, criteria_range2, criteria2, ...)
=COUNTIFS(criteria_range1, criteria1, criteria_range2, criteria2, ...)
```

> ⚠️ **Watch the order!** In `SUMIF` the sum range comes **last**; in `SUMIFS` the sum range comes **first**.

| Formula | Meaning | Result |
|---------|---------|--------|
| `=SUMIFS(I2:I41, C2:C41, "South", E2:E41, "Laptop")` | Laptop sales in South | **₹5,50,000** |
| `=COUNTIFS(C2:C41, "South", E2:E41, "Laptop")` | Number of laptop orders in South | **4** |
| `=COUNTIFS(C2:C16, "10-A", D2:D16, ">=50")` (students) | 10-A students with 50+ in Maths | **3** |
| `=SUMIFS(I2:I41, B2:B41, ">="&DATE(2026,4,1), B2:B41, "<="&DATE(2026,4,30))` | Sales in April 2026 | **₹3,64,900** |

---

## 7. Example: Region-wise sales summary

Build this small report next to the sales data (for example in columns L:N):

| | L | M | N |
|---|---|---|---|
| 1 | **Region** | **Total Sales** | **No. of Orders** |
| 2 | North | `=SUMIF($C$2:$C$41, L2, $I$2:$I$41)` | `=COUNTIF($C$2:$C$41, L2)` |
| 3 | South | *(fill down)* | *(fill down)* |
| 4 | East | | |
| 5 | West | | |
| 6 | **Total** | `=SUM(M2:M5)` | `=SUM(N2:N5)` |

**Expected results:**

| Region | Total Sales | No. of Orders |
|--------|-------------|---------------|
| North | 3,18,800 | 7 |
| South | 7,62,900 | 17 |
| East | 2,34,300 | 6 |
| West | 4,26,600 | 10 |
| **Total** | **17,42,600** | **40** |

**Why this is good practice:**
- The criteria come from a **cell** (`L2`), not typed into the formula, so one formula works for every row.
- The data ranges are **absolute** (`$C$2:$C$41`), so they don't move when you fill down.
- The total of the summary (17,42,600) matches `=SUM(I2:I41)`, a quick way to check your work.

---

## ✅ Summary

- Functions are ready-made formulas: `=NAME(arguments)`.
- `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA` cover most daily needs. `Alt + =` is AutoSum.
- `ROUND` really changes a value; formatting only changes how it looks.
- `COUNTIF` / `SUMIF` / `AVERAGEIF` work with **one** condition; the `...IFS` versions handle **many**.
- Put criteria in cells and lock data ranges with `$` to build reusable summary tables.

---

## 📝 Practice

Use `students-marks.csv`:
1. Find the average Science mark, rounded to 2 decimals. *(53.53)*
2. Find the highest Hindi mark *(98)* and the lowest Computer mark *(28)*.
3. How many students scored **less than 40** in Maths? *(3)*
4. What is the average **Total** of class 10-B, rounded to 2 decimals? *(322.14)*

Use `sales-data.csv` (with the Total column):
5. How many orders were for **Laptop**? *(12)*
6. Total quantity of **Keyboards** sold? *(60)*
7. Total sales made by **Priya Nair**? *(₹3,48,400)*
8. Total **Electronics** sales in the **West** region? *(₹3,87,000)*

---

[⬅️ Previous: Formulas & Cell References](03-formulas-and-cell-references.md) | [🏠 Home](../README.md) | [Next: Logical Functions ➡️](05-logical-functions.md)
