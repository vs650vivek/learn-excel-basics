# Lesson 01: Getting Started with Excel

[🏠 Home](../README.md) | [Next: Entering, Editing & Formatting Data ➡️](02-entering-editing-formatting-data.md)

---

## 🎯 What you will learn

- What Excel is and what people use it for
- The difference between a **workbook** and a **worksheet**
- The parts of the Excel screen: Ribbon, Name Box, Formula Bar, and more
- What a **cell**, a **cell address** and a **range** are
- How to move around, select cells, and save your work

---

## 1. What is Excel?

**Microsoft Excel** is a *spreadsheet* program. A spreadsheet is a big grid of boxes where you can type text and numbers, and then **calculate, organise, analyse and visualise** that data.

Think of it as a super-powered notebook with a built-in calculator.

**What people use Excel for:**

| Use | Example |
|-----|---------|
| Personal budgets | Monthly income and expenses |
| Business records | Sales, invoices, stock (inventory) |
| School | Student marks, attendance, report cards |
| Office reports | Salary sheets, project trackers |
| Data analysis | Find totals, averages, trends, and make charts |

---

## 2. Workbook vs worksheet

- A **workbook** is the whole Excel **file** (for example `budget.xlsx`).
- A **worksheet** (or just *sheet*) is **one page** inside the workbook.
- One workbook can contain many worksheets. You see them as **tabs at the bottom**: `Sheet1`, `Sheet2`, ...

```
📘 Workbook: shop-records.xlsx
   ├── 📄 Sheet: January
   ├── 📄 Sheet: February
   └── 📄 Sheet: Summary
```

**Working with sheets**

| Task | How |
|------|-----|
| Add a new sheet | Click the **⊕** button next to the sheet tabs (or press `Shift + F11`) |
| Rename a sheet | Double-click the tab, type a new name, press `Enter` |
| Move a sheet | Drag the tab left or right |
| Delete a sheet | Right-click the tab → **Delete** |
| Change tab colour | Right-click the tab → **Tab Color** |
| Switch between sheets | `Ctrl + Page Down` (next) / `Ctrl + Page Up` (previous) |

---

## 3. The Excel screen

When you open Excel and choose **Blank workbook**, you see this layout:

```
┌──────────────────────────────────────────────────────────────────┐
│ Quick Access Toolbar   Title: Book1 - Excel                      │
├──────────────────────────────────────────────────────────────────┤
│ File  Home  Insert  Page Layout  Formulas  Data  Review  View    │  ← Ribbon tabs
│ [Paste] [B I U] [Font] [Alignment] [Number] [Styles] [Cells] ... │  ← Ribbon commands
├──────────┬───────────────────────────────────────────────────────┤
│ Name Box │ fx  Formula Bar                                       │
├────┬─────┴──┬────────┬────────┬────────┬────────┬────────────────┤
│    │   A    │   B    │   C    │   D    │   E    │ ← Column headers
├────┼────────┼────────┼────────┼────────┼────────┤
│ 1  │ [cell] │        │        │        │        │
│ 2  │        │        │        │        │        │
│ 3  │        │        │        │        │        │
│ ↑ Row headers                                   │
├─────────────────────────────────────────────────┴────────────────┤
│ Sheet1  ⊕                                                        │  ← Sheet tabs
│ Ready                              Average  Count  Sum   [Zoom]  │  ← Status bar
└──────────────────────────────────────────────────────────────────┘
```

| Part | What it does |
|------|--------------|
| **Ribbon** | The menu area at the top. Commands are grouped into **tabs** (Home, Insert, Formulas, ...) |
| **Home tab** | Most-used commands: copy/paste, font, alignment, number format |
| **Insert tab** | Add tables, charts, pictures, pivot tables |
| **Formulas tab** | Function library, named ranges, formula checking tools |
| **Data tab** | Sort, filter, remove duplicates, data validation |
| **View tab** | Freeze panes, zoom, gridlines |
| **Name Box** | Shows the address of the selected cell (e.g. `B3`). You can also type an address here and press `Enter` to jump to it |
| **Formula Bar** | Shows the *real* content of the selected cell: the formula, not just the result |
| **Column headers** | Letters **A, B, C ... Z, AA, AB ... XFD** |
| **Row headers** | Numbers **1, 2, 3 ...** |
| **Sheet tabs** | Switch between worksheets |
| **Status bar** | Shows quick results (Sum, Average, Count) of selected numbers, and the zoom slider |

> 💡 **Tip:** If the Ribbon disappears, press `Ctrl + F1` to show/hide it.

**How big is a worksheet?** Modern Excel has **1,048,576 rows** and **16,384 columns** (the last column is `XFD`). You will never run out of space!

---

## 4. Cells, cell addresses and ranges

### Cell
A **cell** is one box in the grid. It is where a row and a column meet.

### Cell address (cell reference)
Every cell has a name made from its **column letter + row number**.

| Cell address | Meaning |
|--------------|---------|
| `A1` | Column A, row 1 (the top-left cell) |
| `C5` | Column C, row 5 |
| `AB100` | Column AB, row 100 |

The cell with the thick green border is the **active cell**. Its address appears in the Name Box.

### Range
A **range** is a group of cells. We write it as **first cell : last cell**.

| Range | Meaning |
|-------|---------|
| `A1:A5` | Cells A1, A2, A3, A4, A5 (part of one column) |
| `A1:D1` | Cells A1, B1, C1, D1 (part of one row) |
| `A1:C3` | A rectangle of 9 cells (3 rows × 3 columns) |
| `B:B` | The whole of column B |
| `3:3` | The whole of row 3 |

```
     A    B    C
1  [■]  [■]  [■]
2  [■]  [■]  [■]    ← A1:C3 is this whole 3×3 block
3  [■]  [■]  [■]
```

---

## 5. Moving around and selecting

### Moving

| Key | Action |
|-----|--------|
| Arrow keys | Move one cell up/down/left/right |
| `Enter` | Move down one cell |
| `Tab` | Move right one cell |
| `Shift + Enter` / `Shift + Tab` | Move up / left |
| `Ctrl + Arrow key` | Jump to the edge of the data |
| `Ctrl + Home` | Go to cell A1 |
| `Ctrl + End` | Go to the last used cell |
| `F5` or `Ctrl + G` | "Go To": type any address |

### Selecting

| Action | How |
|--------|-----|
| Select a range | Click the first cell and drag, **or** click the first cell then `Shift + click` the last cell |
| Select cells that are not next to each other | Hold `Ctrl` and click each cell/range |
| Select a whole column | Click the column letter (or `Ctrl + Space`) |
| Select a whole row | Click the row number (or `Shift + Space`) |
| Select the whole sheet | Click the triangle at the top-left corner (or `Ctrl + A`) |
| Extend a selection to the end of the data | `Ctrl + Shift + Arrow key` |

---

## 6. Saving your work

1. Click **File → Save As** (or press `F12`).
2. Choose a folder.
3. Type a file name.
4. Choose the file type and click **Save**.
5. After that, press `Ctrl + S` regularly to save changes.

**Common Excel file types**

| Extension | What it is |
|-----------|------------|
| `.xlsx` | Normal Excel workbook. **Use this most of the time** |
| `.xlsm` | Workbook that contains macros (VBA code) |
| `.xls` | Very old Excel format (Excel 2003 and earlier) |
| `.csv` | "Comma-Separated Values": plain text data only. **No formulas, formatting or multiple sheets are saved** |
| `.pdf` | For sharing/printing a read-only copy (File → Save As → PDF) |

> ⚠️ **Common mistake:** You open a `.csv` file, add formulas and colours, then press `Ctrl + S`. Excel saves it as CSV and **your formatting and formulas are lost**. Always use **Save As → Excel Workbook (.xlsx)**.

> 💡 If you use **OneDrive**, turn on **AutoSave** (top-left switch) and Excel saves every change automatically.

---

## 7. Example: Your first worksheet (a monthly expense list)

Let's make a simple expense list. Open a blank workbook and type the following.
Click a cell, type, and press `Enter` to move down.

| | A | B |
|---|---|---|
| **1** | **Item** | **Amount (₹)** |
| **2** | Rent | 12000 |
| **3** | Groceries | 4500 |
| **4** | Electricity | 1350 |
| **5** | Mobile & Internet | 799 |
| **6** | Transport | 2000 |
| **7** | **Total** | |

**Step-by-step:**

1. Click `A1`, type `Item`, press `Tab`, type `Amount (₹)`, press `Enter`.
2. Type the items in column A and the amounts in column B.
3. Click `B7` and type this formula, then press `Enter`:
   ```
   =SUM(B2:B6)
   ```
4. Excel shows **20649**. 🎉 That is your total.
5. Now change `B3` from 4500 to 5000. The total updates to **21149** automatically. This automatic recalculation is the real power of Excel.
6. Make row 1 bold: select `A1:B1` and press `Ctrl + B`.
7. Make column A wider: double-click the line between the **A** and **B** column headers (this is called **AutoFit**).
8. Rename the sheet to `Expenses` and save the file as `my-first-workbook.xlsx`.

> 💡 **Quick check without a formula:** Select `B2:B6` and look at the **status bar** at the bottom. Excel shows the Average, Count and Sum instantly.

---

## ✅ Summary

- A **workbook** is the file; a **worksheet** is a page inside it.
- Columns are letters, rows are numbers, and a **cell address** is column + row (like `B7`).
- A **range** like `B2:B6` means "from B2 to B6".
- The **Formula Bar** shows what is really inside a cell.
- Save as **.xlsx** to keep formulas and formatting.

---

## 📝 Practice

1. Create a workbook with three sheets named `Jan`, `Feb` and `Mar`. Give each tab a different colour.
2. In the `Jan` sheet, list 5 things you spent money on last month with their amounts. Add a total using `=SUM(...)`.
3. Click a few cells and watch the Name Box. Then type `D20` in the Name Box and press `Enter`. Where did the cursor go?
4. How many cells are in the range `B2:E6`? *(Answer: 4 columns × 5 rows = 20 cells)*
5. Save the file as `.xlsx`. Then use **Save As** to also save a `.pdf` copy.

---

[🏠 Home](../README.md) | [Next: Entering, Editing & Formatting Data ➡️](02-entering-editing-formatting-data.md)
