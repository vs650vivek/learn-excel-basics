# Lesson 03: Formulas & Cell References

[⬅️ Previous: Entering, Editing & Formatting Data](02-entering-editing-formatting-data.md) | [🏠 Home](../README.md) | [Next: Basic & Conditional Math Functions ➡️](04-basic-functions.md)

---

## 🎯 What you will learn

- How to write a formula
- Arithmetic, comparison and text operators
- The **order of operations** (BODMAS in Excel)
- **Relative**, **absolute** and **mixed** cell references (the most important idea in Excel!)
- Referring to other sheets and using **named ranges**
- Understanding common error messages

---

## 1. What is a formula?

A **formula** is an instruction that tells Excel to calculate something.

**Rule #1: Every formula starts with an equals sign `=`.**

| You type | Excel shows |
|----------|-------------|
| `5+3` | 5+3 (just text!) |
| `=5+3` | 8 |
| `=A1+B1` | the sum of the values in A1 and B1 |

It is much better to use **cell references** (`=A1+B1`) than typed numbers (`=5+3`), because when A1 or B1 changes, the answer updates automatically.

**Ways to enter a cell reference in a formula:**
- Type it: `=A1+B1`
- Or **click** the cells: type `=`, click A1, type `+`, click B1, press `Enter`. (Fewer typing mistakes!)

---

## 2. Operators

### 2.1 Arithmetic operators

| Operator | Meaning | Example | Result (if A1 = 10, B1 = 4) |
|----------|---------|---------|-----------------------------|
| `+` | Add | `=A1+B1` | 14 |
| `-` | Subtract | `=A1-B1` | 6 |
| `*` | Multiply | `=A1*B1` | 40 |
| `/` | Divide | `=A1/B1` | 2.5 |
| `^` | Power (exponent) | `=A1^2` | 100 |
| `%` | Percent | `=A1*20%` | 2 |

### 2.2 Comparison operators (the answer is `TRUE` or `FALSE`)

| Operator | Meaning | Example (A1 = 10, B1 = 4) | Result |
|----------|---------|---------------------------|--------|
| `=` | Equal to | `=A1=B1` | FALSE |
| `<>` | Not equal to | `=A1<>B1` | TRUE |
| `>` | Greater than | `=A1>B1` | TRUE |
| `<` | Less than | `=A1<B1` | FALSE |
| `>=` | Greater than or equal to | `=A1>=10` | TRUE |
| `<=` | Less than or equal to | `=B1<=3` | FALSE |

These become very useful with the `IF` function (Lesson 05).

### 2.3 Text operator `&` (join text)

| Formula (A1 = "Amit", B1 = "Sharma") | Result |
|--------------------------------------|--------|
| `=A1&B1` | AmitSharma |
| `=A1&" "&B1` | Amit Sharma |
| `="Hello, "&A1&"!"` | Hello, Amit! |

---

## 3. Order of operations (BODMAS / PEMDAS)

Excel does not always calculate left to right. It follows this order:

| Priority | Operation | Symbol |
|----------|-----------|--------|
| 1 | Brackets (parentheses) | `( )` |
| 2 | Negative sign | `-` (as in `-5`) |
| 3 | Percent | `%` |
| 4 | Power | `^` |
| 5 | Multiply and divide (left to right) | `*` `/` |
| 6 | Add and subtract (left to right) | `+` `-` |
| 7 | Join text | `&` |
| 8 | Comparison | `=` `<>` `<` `>` `<=` `>=` |

**Examples**

| Formula | Result | Why |
|---------|--------|-----|
| `=10+5*2` | 20 | `5*2` first, then `+10` |
| `=(10+5)*2` | 30 | Brackets first |
| `=20-10/5` | 18 | `10/5 = 2`, then `20-2` |
| `=10/2*5` | 25 | `/` and `*` are equal priority → left to right |
| `=2^3+1` | 9 | Power first |
| `=-2^2` | **4** | ⚠️ In Excel the negative sign comes *before* the power, so it is `(-2)^2`. Write `=-(2^2)` to get -4 |

> 💡 **When in doubt, use brackets.** They make formulas easier to read and avoid mistakes.

**Common real-life formulas**

| Purpose | Formula |
|---------|---------|
| Percentage of a total | `=Part/Total` → format as % |
| Increase a price by 10% | `=Price*(1+10%)` or `=Price*1.1` |
| Discount of 15% | `=Price*(1-15%)` |
| Percentage change | `=(New-Old)/Old` → format as % |
| Average of 3 cells (manual) | `=(A1+B1+C1)/3` |

---

## 4. Copying formulas and RELATIVE references

When you copy a formula to another cell, Excel **adjusts the cell references** automatically. These are called **relative references** (normal references like `A1`).

**Example: an invoice**

| | A | B | C | D |
|---|---|---|---|---|
| 1 | **Item** | **Qty** | **Price (₹)** | **Amount (₹)** |
| 2 | Notebook | 5 | 60 | `=B2*C2` |
| 3 | Pen | 10 | 15 | |
| 4 | School Bag | 1 | 850 | |
| 5 | Calculator | 1 | 1200 | |

1. In `D2` type `=B2*C2` → result **300**.
2. Drag the fill handle from `D2` down to `D5` (or double-click it).
3. Click `D3` and look at the Formula Bar: it says `=B3*C3`. Excel moved the references down one row by itself!

| Cell | Formula | Result |
|------|---------|--------|
| D2 | `=B2*C2` | 300 |
| D3 | `=B3*C3` | 150 |
| D4 | `=B4*C4` | 850 |
| D5 | `=B5*C5` | 1200 |

**How relative references think:** the formula in D2 doesn't really mean "B2 times C2". It means *"the cell 2 columns to my left times the cell 1 column to my left, in my own row"*. That is why it works on every row.

---

## 5. ABSOLUTE references: `$A$1`

Sometimes you want a reference **not to change** when copied, for example a tax rate kept in one cell.
Put a **dollar sign `$`** before the column letter and the row number: `$H$1`.

**Example: add 18% GST to the invoice**

Put the GST rate in one cell: `G1` = `GST Rate`, `H1` = `18%`.

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | **Item** | **Qty** | **Price** | **Amount** | **GST** | **Total** |
| 2 | Notebook | 5 | 60 | 300 | `=D2*$H$1` | `=D2+E2` |
| 3 | Pen | 10 | 15 | 150 | | |
| 4 | School Bag | 1 | 850 | 850 | | |
| 5 | Calculator | 1 | 1200 | 1200 | | |

❌ **Wrong:** `=D2*H1`. When copied down, it becomes `=D3*H2`, `=D4*H3` ... and H2, H3 are **empty**, so GST becomes 0.

✅ **Right:** `=D2*$H$1`. When copied down, it becomes `=D3*$H$1`, `=D4*$H$1` ... always pointing to the rate.

| Cell | Formula | Result |
|------|---------|--------|
| E2 | `=D2*$H$1` | 54 |
| E3 | `=D3*$H$1` | 27 |
| E4 | `=D4*$H$1` | 153 |
| E5 | `=D5*$H$1` | 216 |
| F2:F5 | `=D2+E2` ... | 354, 177, 1003, 1416 |
| F6 | `=SUM(F2:F5)` | **2950** |

Now change `H1` to `12%`, and every GST amount updates instantly. 🎉

> 💡 **Shortcut: `F4`.** While typing or editing a formula, put the cursor on a reference and press `F4`. It cycles through:
> `H1` → `$H$1` → `H$1` → `$H1` → `H1`

---

## 6. MIXED references: `$A1` and `A$1`

A **mixed reference** locks only the column or only the row.

| Reference | Column | Row | When copied... |
|-----------|--------|-----|----------------|
| `A1` | changes | changes | both adjust |
| `$A$1` | locked | locked | never changes |
| `$A1` | **locked** | changes | always column A, row adjusts |
| `A$1` | changes | **locked** | always row 1, column adjusts |

**Classic example: a multiplication table**

1. Type `1` to `9` in `B1:J1` (across).
2. Type `1` to `9` in `A2:A10` (down).
3. In `B2` type: `=$A2*B$1`
4. Copy `B2` and paste it into the whole range `B2:J10`.

|   | A | B | C | D | ... |
|---|---|---|---|---|-----|
| 1 |   | 1 | 2 | 3 | ... |
| 2 | 1 | 1 | 2 | 3 | ... |
| 3 | 2 | 2 | 4 | 6 | ... |
| 4 | 3 | 3 | 6 | 9 | ... |

- `$A2`: always take the number from **column A** (the row changes as you go down).
- `B$1`: always take the number from **row 1** (the column changes as you go across).

One formula builds the whole table! Try it with `=A2*B1` (no `$`) and see how wrong it goes.

---

## 7. Referring to other sheets and workbooks

| Reference | Meaning |
|-----------|---------|
| `=Sales!B2` | Cell B2 on the sheet named **Sales** |
| `='Sales Data'!B2` | Use single quotes if the sheet name has spaces |
| `=SUM(Jan:Mar!B7)` | **3D reference**: B7 on every sheet from Jan to Mar |
| `=[Budget.xlsx]Sheet1!A1` | A cell in another (open) workbook |

**Easy way:** type `=`, click the other sheet's tab, click the cell, press `Enter`.

---

## 8. Named ranges: give a cell a meaningful name

Instead of `$H$1`, you can call the cell `GST_Rate`.

1. Click `H1`.
2. Click in the **Name Box** (left of the Formula Bar), type `GST_Rate`, press `Enter`.
3. Now write `=D2*GST_Rate`. It is easier to read, and it is automatically absolute.

Manage names in **Formulas → Name Manager** (`Ctrl + F3`).

**Naming rules:** start with a letter or underscore, no spaces (use `_`), and it must not look like a cell address (e.g. `GST1` is not allowed because there is a cell called GST1).

---

## 9. Common formula errors and how to fix them

| Error | Meaning | Typical cause | Fix |
|-------|---------|---------------|-----|
| `#####` | Column too narrow | Big number or date in a narrow column | Widen the column |
| `#DIV/0!` | Division by zero | `=A1/B1` where B1 is 0 or empty | Check the divisor, or use `IFERROR` (Lesson 05) |
| `#NAME?` | Excel doesn't recognise a name | Misspelt function (`=SUMM(...)`), text without quotes | Check spelling; put text in `"double quotes"` |
| `#VALUE!` | Wrong type of value | Doing maths on text: `="abc"+5` | Make sure cells contain numbers |
| `#REF!` | Invalid reference | You deleted a row/column the formula used | Undo, or rewrite the formula |
| `#N/A` | Value not available | A lookup did not find a match (Lesson 08) | Check the lookup value; use `IFNA`/`IFERROR` |
| `#NUM!` | Invalid number | `=SQRT(-4)` | Check the inputs |
| `#SPILL!` | A dynamic array formula has no space to show results (Excel 365) | Cells below/right are not empty | Clear the blocking cells |
| Circular Reference warning | The formula refers to its own cell | `=SUM(A1:A10)` typed in A10 | Change the range so it doesn't include the formula cell |

**Tools to check formulas** (Formulas tab):
- **Show Formulas** (`` Ctrl + ` ``, the key above Tab): see all formulas instead of results
- **Trace Precedents / Trace Dependents**: arrows that show which cells a formula uses
- **Evaluate Formula**: step through a formula one part at a time

---

## 10. Example: Add calculations to the sales data

Open [`practice-data/sales-data.csv`](../practice-data/sales-data.csv). Columns are:
`A` Order ID, `B` Order Date, `C` Region, `D` Salesperson, `E` Product, `F` Category, `G` Quantity, `H` Unit Price.

1. In `I1` type `Total`. In `I2` type `=G2*H2` and double-click the fill handle. (Order ORD-1001: 6 × 2500 = **15000**.)
2. In `L1` type `Discount`, in `M1` type `5%`.
3. In `J1` type `Discount Amt`. In `J2` type `=I2*$M$1` and fill down. (ORD-1001: **750**.)
4. In `K1` type `Net Amount`. In `K2` type `=I2-J2` and fill down. (ORD-1001: **14250**.)
5. Change `M1` to `10%` and watch all discounts update.

---

## ✅ Summary

- Formulas start with `=`; use cell references instead of typed numbers.
- Excel follows an order of operations; use **brackets** to be clear.
- **Relative** (`A1`) references change when copied. **Absolute** (`$A$1`) references don't. **Mixed** (`$A1`, `A$1`) lock one part.
- Press **`F4`** to add `$` signs quickly.
- Learn the common errors: `#DIV/0!`, `#NAME?`, `#VALUE!`, `#REF!`, `#N/A`.

---

## 📝 Practice

1. Without Excel, work out: `=5+3*2`, `=(5+3)*2`, `=12/4*3`, `=2^2*3`. *(Answers: 11, 16, 9, 12)*
2. A shirt costs ₹800. Write formulas for: price after a 25% discount *(600)*, and price with 5% tax on top of that *(630)*.
3. Make the GST invoice from section 5. Change the GST rate to 5% and check that the grand total becomes **2625**.
4. Build the 9 × 9 multiplication table with **one** formula using mixed references.
5. In a cell, type `=A1/B1` where B1 is empty. Which error appears? *(#DIV/0!)*
6. Create a named range `Discount` for a cell containing 10%, and use it in a formula.

---

[⬅️ Previous: Entering, Editing & Formatting Data](02-entering-editing-formatting-data.md) | [🏠 Home](../README.md) | [Next: Basic & Conditional Math Functions ➡️](04-basic-functions.md)
