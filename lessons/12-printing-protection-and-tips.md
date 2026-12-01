# Lesson 12: Printing, Protection & Good Habits

[⬅️ Previous: Pivot Tables](11-pivot-tables.md) | [🏠 Home](../README.md) | [⌨️ Keyboard Shortcuts](../keyboard-shortcuts.md)

---

## 🎯 What you will learn

- Setting up a sheet to print neatly (orientation, margins, fit to page, print titles)
- Headers, footers and page numbers
- Saving as PDF
- **Protecting** sheets and workbooks
- Comments and notes
- Find & Replace, Go To Special
- Good habits that make your spreadsheets reliable and professional

---

## 1. Printing

### 1.1 Preview first
**File → Print** (`Ctrl + P`) shows a preview on the right. Always check it before printing!

### 1.2 Page Layout settings

| Setting | Where | Tip |
|---------|-------|-----|
| **Orientation** | Page Layout → Orientation | **Landscape** for wide tables, Portrait for long lists |
| **Size** | Page Layout → Size | A4 is standard in India |
| **Margins** | Page Layout → Margins | *Narrow* fits more on a page |
| **Print Area** | Select cells → Page Layout → Print Area → **Set Print Area** | Print only part of a sheet |
| **Fit to page** | File → Print → *No Scaling* ▼ → **Fit All Columns on One Page** | Stops 1–2 columns spilling onto a separate page |
| **Center on page** | Page Setup dialog → Margins tab → tick Horizontally | Looks neater |
| **Gridlines / headings** | Page Layout → Sheet Options → Print | Gridlines are *not* printed by default; add borders instead |

### 1.3 Print Titles: repeat the header row on every page

For long lists, page 2 onwards has no headings, which is confusing. Fix it:

1. **Page Layout → Print Titles**.
2. *Rows to repeat at top*: click the box, then click row 1 (it shows `$1:$1`).
3. OK. Now every printed page shows the headings.

### 1.4 Page Break Preview
**View → Page Break Preview** shows blue lines where pages break. **Drag the blue lines** to control what goes on each page. Go back with **View → Normal**.

### 1.5 Headers and footers
**Insert → Header & Footer** (or Page Layout view). Add:
- Page numbers: **Page 1 of 5** (Header & Footer → *Page Number*, *Number of Pages*)
- File name, sheet name, date
- Company name or report title

### 1.6 Save as PDF
**File → Save As → PDF**, or **File → Export → Create PDF/XPS**. PDF is the best way to send a read-only report.

---

## 2. Protecting your work

### 2.1 Protect a sheet (stop changes to formulas)

By default, **all cells are "Locked"**, but locking only works once the sheet is protected. So:

1. Select the cells people **should** be able to edit (input cells).
2. `Ctrl + 1` → **Protection** tab → **untick Locked** → OK.
3. **Review → Protect Sheet** → (optional) type a password → choose what users may do → OK.

Now users can type only in the unlocked cells; formulas are safe. To change things later: **Review → Unprotect Sheet**.

> 💡 To **hide formulas** (so they don't appear in the Formula Bar), tick **Hidden** in the same Protection tab before protecting.

### 2.2 Protect the workbook structure
**Review → Protect Workbook** stops people from adding, deleting, renaming, hiding or moving sheets.

### 2.3 Password to open the file
**File → Info → Protect Workbook → Encrypt with Password**.

> ⚠️ **If you forget this password, the file cannot be recovered.** Write it down somewhere safe.
> Sheet protection is meant to prevent *accidental* changes; it is not strong security. For confidential data, use file encryption.

---

## 3. Comments and notes

| Type | How | Use |
|------|-----|-----|
| **Note** | Right-click a cell → **New Note** (`Shift + F2`) | A simple yellow sticky note: explanation of a number |
| **Comment** (Excel 365) | Right-click → **New Comment** (`Ctrl + Shift + F2`) | A conversation: others can reply; you can @mention people |

Cells with a note show a **red triangle**; comments show a **purple** marker. Hover to read them.

---

## 4. Find & Replace and Go To Special

### Find & Replace
- **Find:** `Ctrl + F`
- **Replace:** `Ctrl + H`

Click **Options >>** for more control:
- *Within*: Sheet or **Workbook**
- *Match case*, *Match entire cell contents*
- *Look in*: Formulas, Values, Comments
- Wildcards: `*` (any characters) and `?` (one character). To find a real `*`, type `~*`.

**Example:** replace `Bombay` with `Mumbai` everywhere: `Ctrl + H` → Find: `Bombay` → Replace: `Mumbai` → **Replace All**.

### Go To Special (`F5` → **Special...**)
Select special kinds of cells at once:
- **Blanks**: select all empty cells (then type something and press `Ctrl + Enter` to fill them all)
- **Formulas**: see which cells contain formulas
- **Constants**: typed values only
- **Visible cells only** (`Alt + ;`): copy only the filtered/visible rows

---

## 5. Good habits for reliable spreadsheets

### Structure
- ✅ **One table per sheet**, starting at `A1`, with **one header row**.
- ✅ **One type of data per column** (don't mix numbers and text).
- ✅ No blank rows/columns inside data. No merged cells inside data.
- ✅ Keep **raw data**, **calculations** and **reports** on separate sheets.
- ✅ Use **Excel Tables** (`Ctrl + T`) for data lists.

### Formulas
- ✅ **Never type numbers that may change into formulas.** Put rates, targets and limits in labelled **input cells** and refer to them (`$B$1` or a named range).
- ✅ Use `$` references and fill formulas down instead of writing each one.
- ✅ Keep formulas **simple**. Split long formulas into helper columns.
- ✅ Check totals in two ways (e.g. `SUM` of rows = `SUM` of columns).
- ❌ Don't mix formulas and typed numbers in the same column.

### Presentation
- ✅ Consistent fonts and number formats; currency with a thousands separator.
- ✅ Colour code: e.g. **blue font** for inputs, **black** for formulas.
- ✅ Freeze the header row; give sheets meaningful names.
- ✅ Add a short **"Read Me"** sheet that explains what the file does.

### Safety
- ✅ Save often (`Ctrl + S`); turn on **AutoSave** with OneDrive.
- ✅ Keep a backup before big changes (or use **File → Info → Version History**).
- ✅ Use **Paste Special → Values** before sharing numbers that should not change.

---

## 6. What to learn next

Congratulations on finishing the basics! 🎉 When you are comfortable, explore:

| Topic | Why |
|-------|-----|
| **Power Query** (Data → Get Data) | Import and clean data automatically, repeatable with one click |
| **Advanced functions**: `LET`, `LAMBDA`, `FILTER`, `SORTBY`, `SEQUENCE` | Modern dynamic-array formulas |
| **Dashboards** | Combine pivot tables, charts and slicers |
| **What-If Analysis**: Goal Seek, Scenario Manager, Data Tables | "What sales do I need to reach my target?" |
| **Macros & VBA** | Automate repetitive tasks |
| **Power Pivot & DAX** | Analyse millions of rows from multiple tables |

---

## ✅ Summary

- Always **Print Preview**; use **Landscape**, **Fit All Columns on One Page** and **Print Titles** for clean prints.
- Unlock input cells, then **Protect Sheet** to keep formulas safe.
- `Ctrl + H` replaces text everywhere; **Go To Special** selects blanks, formulas and visible cells.
- Good structure (one header row, Tables, input cells, no hard-coded numbers) prevents most mistakes.

---

## 📝 Practice

1. Set up the 40-row sales sheet to print on **A4 landscape**, with all columns on one page, the header row repeated, and "Page X of Y" in the footer. Save it as a PDF.
2. In the GST invoice from Lesson 03, unlock only the **Qty**, **Price** and **GST rate** cells, then protect the sheet. Try to type over a formula. What happens?
3. In the employees file, use `Ctrl + H` to replace `Mumbai` with `Mumbai (HQ)`. How many replacements are made? *(2: Anil Mehra and Komal Desai)*
4. Delete a few values in a column, then use **Go To Special → Blanks** to select all empty cells and fill them with `0` at once using `Ctrl + Enter`.
5. Add a note to a cell explaining how the GST is calculated.

---

**🎓 You have completed the course!** Now test yourself with the [Practice Exercises](../exercises/exercises.md).

[⬅️ Previous: Pivot Tables](11-pivot-tables.md) | [🏠 Home](../README.md) | [⌨️ Keyboard Shortcuts](../keyboard-shortcuts.md)
