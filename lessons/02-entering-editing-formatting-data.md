# Lesson 02: Entering, Editing & Formatting Data

[⬅️ Previous: Getting Started](01-getting-started.md) | [🏠 Home](../README.md) | [Next: Formulas & Cell References ➡️](03-formulas-and-cell-references.md)

---

## 🎯 What you will learn

- The 4 kinds of data Excel understands
- How to enter, edit, delete, undo and redo
- Time savers: **AutoFill**, the **Fill Handle** and **Flash Fill**
- Copy, cut, paste and **Paste Special**
- Changing column width / row height, inserting and deleting rows and columns
- Formatting: fonts, colours, borders, alignment and **number formats**
- **Format Painter**, **Freeze Panes** and **Excel Tables**

---

## 1. Types of data

| Type | Examples | Default alignment |
|------|----------|-------------------|
| **Text** | `Rahul`, `Mumbai`, `Order-101` | Left |
| **Number** | `250`, `3.75`, `-40`, `18%` | Right |
| **Date / Time** | `15-08-2026`, `10:30 AM` | Right (dates are numbers inside Excel) |
| **Formula** | `=A1+B1`, `=SUM(B2:B10)` | Shows the *result* |

> 💡 **Quick test:** If you type a number and it sits on the **left** side of the cell, Excel thinks it is **text**. You cannot do maths with it. This often happens when data is copied from websites or software. (Lesson 06 shows how to fix it.)

**Typing a number that must stay as text** (for example a phone number or PIN code that starts with 0):
type an apostrophe first: `'0123456789`. The apostrophe is not shown in the cell.

---

## 2. Entering and editing data

| Task | How |
|------|-----|
| Enter data | Click a cell, type, press `Enter` (or `Tab`) |
| Replace the content | Click the cell and just start typing |
| Edit part of the content | Double-click the cell, **or** press `F2`, **or** click in the Formula Bar |
| Cancel while typing | Press `Esc` |
| Delete content | Select cell(s) and press `Delete` |
| Undo / Redo | `Ctrl + Z` / `Ctrl + Y` |
| New line inside one cell | `Alt + Enter` while typing |
| Type the same value in many cells | Select the cells, type the value, press `Ctrl + Enter` |
| Insert today's date | `Ctrl + ;` |
| Insert current time | `Ctrl + Shift + ;` |

---

## 3. AutoFill and the Fill Handle

The **Fill Handle** is the small square at the **bottom-right corner** of the selected cell.
Drag it down or across to fill cells automatically.

| Type this in the first cell(s) | Drag the fill handle → you get |
|--------------------------------|--------------------------------|
| `Jan` | Feb, Mar, Apr, ... |
| `Monday` | Tuesday, Wednesday, ... |
| `1` then `2` (select both) | 3, 4, 5, ... |
| `5` then `10` (select both) | 15, 20, 25, ... |
| `Item 1` | Item 2, Item 3, ... |
| `01-01-2026` | 02-01-2026, 03-01-2026, ... |
| A formula like `=B2*C2` | The formula is copied and adjusted for each row (Lesson 03) |

> 💡 **Double-click the Fill Handle** to fill a formula all the way down to the last row of your data automatically. No dragging needed!

After filling, a small **Auto Fill Options** button appears. Use it to choose *Copy Cells*, *Fill Series*, *Fill Formatting Only*, etc.

**Fill a long series quickly:** Home → **Fill** → **Series...** lets you choose the step value and stop value (for example 1 to 1000 in steps of 1).

---

## 4. Flash Fill (`Ctrl + E`): Excel learns from your example

Flash Fill looks at one or two examples that you type and copies the **pattern** for the rest of the column.

**Example: split full names into first names**

| | A | B |
|---|---|---|
| 1 | **Full Name** | **First Name** |
| 2 | Amit Sharma | Amit |
| 3 | Neha Gupta | |
| 4 | Ravi Kumar | |

1. Type `Amit` in `B2` (your example).
2. Click `B3` and press `Ctrl + E`.
3. Excel fills **Neha** and **Ravi** automatically.

It also works for joining (`Amit` + `Sharma` → `Amit.Sharma@company.com`), changing case, extracting numbers, formatting phone numbers, and more.

> ⚠️ Flash Fill gives **fixed values**, not formulas. If the original data changes, Flash Fill results **do not update**. Use text functions (Lesson 06) when you need live results.

---

## 5. Copy, cut, paste and Paste Special

| Action | Shortcut |
|--------|----------|
| Copy | `Ctrl + C` |
| Cut (move) | `Ctrl + X` |
| Paste | `Ctrl + V` |
| Paste Special | `Ctrl + Alt + V` |

**Paste Special**: the most useful options:

| Option | What it does | When to use it |
|--------|--------------|----------------|
| **Values** | Pastes only results, not formulas | To "freeze" calculated numbers before sending a file |
| **Formats** | Pastes only formatting | To copy a look to another area |
| **Formulas** | Pastes formulas without formatting | |
| **Transpose** | Turns rows into columns (and columns into rows) | When data is in the wrong direction |
| **Column widths** | Copies column widths | To make a new table look the same |
| **Multiply / Add** | Does maths on the target cells | e.g. increase all prices by 10%: copy `1.1`, select prices, Paste Special → Multiply |

---

## 6. Rows, columns, width and height

| Task | How |
|------|-----|
| Insert a row | Right-click a row number → **Insert** (a new row appears *above*) |
| Insert a column | Right-click a column letter → **Insert** (a new column appears *to the left*) |
| Delete a row/column | Right-click → **Delete** |
| Shortcut insert / delete | Select row/column, then `Ctrl + +` (insert) / `Ctrl + -` (delete) |
| Change column width | Drag the line between column letters |
| **AutoFit** column width | **Double-click** the line between column letters |
| Set exact width | Right-click column letter → **Column Width** |
| Hide a column/row | Right-click → **Hide**. To unhide: select the columns on both sides → right-click → **Unhide** |

> 💡 If a cell shows `#######`, the column is **too narrow** to show the number or date. Just widen the column.

---

## 7. Formatting cells

Most formatting buttons are on the **Home** tab. For all options, press `Ctrl + 1` (**Format Cells** dialog).

### 7.1 Font

| Format | Shortcut |
|--------|----------|
| **Bold** | `Ctrl + B` |
| *Italic* | `Ctrl + I` |
| Underline | `Ctrl + U` |
| Font, size, font colour, fill (background) colour | Home → Font group |

### 7.2 Alignment

- **Left / Center / Right** horizontal alignment
- **Top / Middle / Bottom** vertical alignment
- **Wrap Text**: shows long text on multiple lines inside the cell
- **Merge & Center**: joins cells into one and centres the text (good for titles)
- **Orientation**: rotate text (useful for narrow column headers)

> ⚠️ **Merge & Center** can cause problems with sorting, filtering and copying. For headings across a table, a better option is: select the cells → `Ctrl + 1` → Alignment → Horizontal: **Center Across Selection**. It looks the same but does not merge cells.

### 7.3 Borders

Select cells → Home → **Borders** ▼ → choose *All Borders*, *Outside Borders*, *Thick Box Border*, etc.

### 7.4 Number formats (very important!)

Number formatting changes **how a number looks**, not its real value. The Formula Bar always shows the real value.

| Format | Real value | How it looks | Shortcut |
|--------|------------|--------------|----------|
| General | `1234.5` | 1234.5 | `Ctrl + Shift + ~` |
| Number (2 decimals, with comma) | `1234.5` | 1,234.50 | `Ctrl + Shift + !` |
| Currency (₹) | `1234.5` | ₹1,234.50 | `Ctrl + Shift + $` gives your system's currency |
| Accounting | `1234.5` | ₹ 1,234.50 (symbol lined up at the left) | |
| Percentage | `0.18` | 18% | `Ctrl + Shift + %` |
| Short Date | `46249` | 15-08-2026 (depends on your regional settings) | `Ctrl + Shift + #` gives 15-Aug-26 |
| Long Date | `46249` | Saturday, 15 August 2026 | |
| Time | `0.5` | 12:00:00 PM | `Ctrl + Shift + @` gives 12:00 PM |
| Text | `00123` | 00123 (kept exactly as typed) | |

**Increase/Decrease Decimal** buttons (Home → Number group) quickly show more or fewer decimal places.

> 💡 **Indian number style (lakhs/crores):** Select cells → `Ctrl + 1` → **Custom** → type `[>=10000000]##\,##\,##\,##0;[>=100000]##\,##\,##0;##,##0` → OK.
> `12345678` will show as **1,23,45,678**.
> (Or set your Windows region to *English (India)* so Excel uses this style automatically.)

**Custom formats: a few useful ones** (`Ctrl + 1` → Custom):

| Custom code | Value | Result |
|-------------|-------|--------|
| `0.00` | 5 | 5.00 |
| `#,##0` | 1234567 | 1,234,567 |
| `"₹"#,##0` | 2500 | ₹2,500 |
| `0" kg"` | 25 | 25 kg |
| `00000` | 42 | 00042 |
| `dd-mmm-yyyy` | a date | 15-Aug-2026 |
| `dddd` | a date | Saturday |

### 7.5 Cell Styles and themes

Home → **Cell Styles** gives ready-made looks (Good, Bad, Heading 1, Total ...). Quick and consistent!

---

## 8. Format Painter

**Format Painter** (the paintbrush on the Home tab) copies formatting from one cell to others.

1. Click a cell that has the formatting you like.
2. Click **Format Painter** once.
3. Click (or drag over) the cells you want to format.

> 💡 **Double-click** Format Painter to keep it "on" so you can paint many areas. Press `Esc` to stop.

---

## 9. Freeze Panes: keep headings visible while scrolling

When you have many rows, the headings disappear as you scroll down. Fix it with Freeze Panes:

- **View → Freeze Panes → Freeze Top Row**: row 1 always stays visible.
- **View → Freeze Panes → Freeze First Column**: column A always stays visible.
- **Freeze both:** click cell `B2` → View → Freeze Panes → **Freeze Panes**. Everything above and to the left of B2 stays fixed.
- To remove: View → Freeze Panes → **Unfreeze Panes**.

---

## 10. Excel Tables (`Ctrl + T`)

Turning a data range into an **Excel Table** is one of the best habits you can learn.

1. Click any cell inside your data.
2. Press `Ctrl + T` (or Insert → **Table**).
3. Make sure **"My table has headers"** is ticked → **OK**.

**What you get for free:**

- Banded (striped) rows that are easy to read
- Filter buttons on every heading
- Headings stay visible when you scroll (they replace the column letters)
- New rows typed below the table are **automatically included** in formulas, charts and pivot tables
- A formula typed in one row is **filled down automatically**
- A **Total Row** (Table Design → tick *Total Row*) with Sum/Average/Count drop-downs
- Easy-to-read formulas called **structured references**, for example `=[@Quantity]*[@[Unit Price]]`

Give your table a name in **Table Design → Table Name** (e.g. `SalesTable`).

---

## 11. Example: Format a student marks sheet

Open [`practice-data/students-marks.csv`](../practice-data/students-marks.csv) and save it as `.xlsx`.

**Goal:** make it look like a clean, professional report.

1. **Insert a title row:** right-click row 1 → Insert. In `A1` type `Class 10 – Half-Yearly Marks 2026`.
2. Select `A1:H1` → `Ctrl + 1` → Alignment → **Center Across Selection**. Make it bold, size 14.
3. Select the headings (`A2:H2`): bold, fill colour dark blue, font colour white, **Wrap Text**, centre.
4. Select the marks (`D3:H17`) → centre align.
5. Select the whole table `A2:H17` → Borders → **All Borders**.
6. AutoFit all columns: select columns A:H and double-click any column border.
7. Click `A3` → View → Freeze Panes → **Freeze Panes** (keeps title, headings and roll numbers visible).
8. **Bonus:** remove the title row again, click inside the data and press `Ctrl + T` to turn it into a Table. Compare both looks.

---

## ✅ Summary

- Text is left-aligned, numbers are right-aligned by default.
- Use the **Fill Handle** and **Flash Fill (`Ctrl + E`)** to save typing.
- **Paste Special → Values** keeps results and removes formulas.
- **Number formats** change how a value looks, not the value itself. `Ctrl + 1` opens all format options.
- **Freeze Panes** keeps headings visible; **Excel Tables (`Ctrl + T`)** make data easier to manage.

---

## 📝 Practice

1. In column A, use AutoFill to create the months **Jan to Dec**. In column B, create the numbers **100, 200, 300 ... 1200**.
2. Type `0.075` in a cell and format it as a percentage with 1 decimal place. What do you see? *(7.5%)*
3. Type `9876543` and show it as `98,76,543` using the Indian custom format above.
4. Type five full names in column A and use **Flash Fill** to get the last names in column B.
5. Copy a small table and use **Paste Special → Transpose** to turn it sideways.
6. Convert the sales data ([`sales-data.csv`](../practice-data/sales-data.csv)) into an Excel Table named `SalesTable` and turn on the **Total Row**.

---

[⬅️ Previous: Getting Started](01-getting-started.md) | [🏠 Home](../README.md) | [Next: Formulas & Cell References ➡️](03-formulas-and-cell-references.md)
