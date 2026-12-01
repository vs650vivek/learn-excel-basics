# Lesson 08: Lookup Functions

[⬅️ Previous: Date & Time Functions](07-date-and-time-functions.md) | [🏠 Home](../README.md) | [Next: Sort, Filter, Conditional Formatting & Data Validation ➡️](09-sort-filter-conditional-formatting.md)

---

## 🎯 What you will learn

- What a "lookup" is and why it is so important
- `VLOOKUP`: exact match and approximate match
- `HLOOKUP` for horizontal tables
- `INDEX` + `MATCH`: the flexible combination
- `XLOOKUP`: the modern, easiest lookup *(Excel 2021 / 365)*
- How to fix the most common lookup problems

---

## 1. What is a lookup?

A lookup means: **"Find this value in a table and bring back related information."**

Real-life examples:
- Type an **Employee ID** → get the employee's **name and salary**
- Type a **product code** → get its **price**
- Type **marks** → get the **grade** from a grade table
- Match two lists: which customers from list A are also in list B?

For this lesson open [`practice-data/employees.csv`](../practice-data/employees.csv):

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | Emp ID | Full Name | Department | City | Joining Date | Monthly Salary |
| 2 | E101 | Anil Mehra | Sales | Mumbai | 23-12-2018 | 48000 |
| 3 | E102 | Bhavna Shah | HR | Ahmedabad | 20-06-2017 | 40000 |
| ... | | | | | | |
| 9 | E108 | Harsh Vyas | IT | Hyderabad | 11-01-2022 | 64000 |
| ... | | | | | | |
| 16 | E115 | Ojas Bhatt | Sales | Jaipur | 10-11-2022 | 56000 |

Build a small **search box** on the right:

| | H | I |
|---|---|---|
| 2 | Enter Emp ID: | `E108` |
| 3 | Name: | *(formula)* |
| 4 | Department: | *(formula)* |
| 5 | Salary: | *(formula)* |

---

## 2. `VLOOKUP` (Vertical Lookup)

```
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

| Argument | Meaning | In our example |
|----------|---------|----------------|
| `lookup_value` | What you are searching for | `I2` (E108) |
| `table_array` | The table to search. **The lookup value must be in its FIRST column** | `$A$2:$F$16` |
| `col_index_num` | Which column of the table to return (1 = first column of the table) | 2 = Name, 3 = Department, 6 = Salary |
| `range_lookup` | `FALSE` = **exact match**, `TRUE` = approximate match | `FALSE` |

**Formulas for the search box:**

| Cell | Formula | Result |
|------|---------|--------|
| I3 | `=VLOOKUP(I2, $A$2:$F$16, 2, FALSE)` | Harsh Vyas |
| I4 | `=VLOOKUP(I2, $A$2:$F$16, 3, FALSE)` | IT |
| I5 | `=VLOOKUP(I2, $A$2:$F$16, 6, FALSE)` | 64000 |

Change `I2` to `E103` and all three answers change to Chetan Bhave, IT, 71000. 🎉

> ⚠️ **Always use `FALSE` (or `0`) for exact matches** like IDs, names and codes. If you leave it out, Excel uses `TRUE` (approximate) and may return a **wrong answer without any error**.

**How VLOOKUP searches:**

```
Looks DOWN the first column ...         ... then goes RIGHT to the column number you asked for
   A        B            C        D         E         F
 E101   Anil Mehra     Sales    ...
 E102   Bhavna Shah    HR       ...
  ⋮
 E108 → Harsh Vyas  →  IT    →  ...  →  ...  →   64000   (col 6)
```

### Limitations of VLOOKUP

1. It can only look to the **right**. It cannot find the Emp ID (column A) from a name (column B).
2. The column number is "hard-coded". If someone inserts a column in the table, `6` may now point to the wrong column.
3. It only returns the **first** match.

`INDEX + MATCH` and `XLOOKUP` solve these problems.

---

## 3. VLOOKUP with approximate match: slabs and grade tables

Approximate match (`TRUE`) is perfect for **ranges**: tax slabs, commission slabs, grades, discounts.

**Rules:**
- The first column must contain the **lower limit** of each range.
- It must be sorted in **ascending** (smallest to largest) order.
- Excel finds the **largest value that is less than or equal to** the lookup value.

**Example: grade table** (put it in `L1:M5`)

| | L | M |
|---|---|---|
| 1 | **Min Avg** | **Grade** |
| 2 | 0 | D |
| 3 | 50 | C |
| 4 | 60 | B |
| 5 | 70 | A |

```
=VLOOKUP(J2, $L$2:$M$5, 2, TRUE)
```

| Average (J2) | Grade | Why |
|--------------|-------|-----|
| 53.2 | C | Largest limit ≤ 53.2 is 50 |
| 68.8 | B | Largest limit ≤ 68.8 is 60 |
| 74.0 | A | Largest limit ≤ 74 is 70 |
| 45 | D | Largest limit ≤ 45 is 0 |

This gives the same result as the nested IF in Lesson 05, but it is **much easier to change**: just edit the table!

**Example: commission slabs**

| Sales from (₹) | Commission |
|----------------|------------|
| 0 | 1% |
| 25,000 | 2% |
| 50,000 | 3% |
| 1,00,000 | 5% |

`=VLOOKUP(60000, slab_table, 2, TRUE)` → **3%**; `=VLOOKUP(15000, slab_table, 2, TRUE)` → **1%**; `=VLOOKUP(220000, slab_table, 2, TRUE)` → **5%**.

---

## 4. `HLOOKUP` (Horizontal Lookup)

Same as VLOOKUP, but for tables where the data runs **across** rows.

```
=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])
```

| | A | B | C | D |
|---|---|---|---|---|
| 1 | **Month** | Jan | Feb | Mar |
| 2 | **Sales** | 1,96,100 | 1,62,300 | 2,43,400 |

`=HLOOKUP("Feb", $A$1:$D$2, 2, FALSE)` → **162300**

---

## 5. `INDEX` + `MATCH`: the flexible lookup

### `MATCH`: finds the **position** of a value in a list

```
=MATCH(lookup_value, lookup_array, [match_type])     ← use 0 for exact match
```

`=MATCH("E108", A2:A16, 0)` → **8** (E108 is the 8th item in the list)

### `INDEX`: returns the value at a given **position**

```
=INDEX(array, row_num, [column_num])
```

`=INDEX(B2:B16, 8)` → **Harsh Vyas** (the 8th name)

### Together: MATCH finds the row, INDEX gets the value

```
=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))
```

| Task | Formula | Result |
|------|---------|--------|
| Name from Emp ID | `=INDEX($B$2:$B$16, MATCH(I2, $A$2:$A$16, 0))` | Harsh Vyas |
| **Emp ID from name (look LEFT!)** | `=INDEX($A$2:$A$16, MATCH("Ishita Sen", $B$2:$B$16, 0))` | E109 |
| City of the highest-paid employee | `=INDEX($D$2:$D$16, MATCH(MAX($F$2:$F$16), $F$2:$F$16, 0))` | Pune (Esha Goel, ₹80,000) |

**Two-way lookup** (find a row AND a column):

```
=INDEX($A$1:$F$16, MATCH("E105", $A$1:$A$16, 0), MATCH("City", $A$1:$F$1, 0))
```
→ **Pune**. Both the row and the column are found by name, so inserting columns never breaks it.

---

## 6. `XLOOKUP`: the modern lookup *(Excel 2021, Excel 2024, Microsoft 365, Excel for the web)*

```
=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode])
```

It is simpler and more powerful than VLOOKUP:

| Task | Formula | Result |
|------|---------|--------|
| Name from Emp ID | `=XLOOKUP(I2, A2:A16, B2:B16)` | Harsh Vyas |
| Emp ID from name (look left: no problem) | `=XLOOKUP("Ishita Sen", B2:B16, A2:A16)` | E109 |
| Friendly message if not found | `=XLOOKUP("E999", A2:A16, B2:B16, "Not found")` | Not found |
| Return **several columns at once** | `=XLOOKUP(I2, A2:A16, B2:D16)` | Harsh Vyas, IT, Hyderabad (spills into 3 cells) |
| Approximate match (next smaller) | `=XLOOKUP(J2, L2:L5, M2:M5, , -1)` | grade from the grade table |
| Find the **last** match | `=XLOOKUP("Sales", C2:C16, B2:B16, , 0, -1)` | Ojas Bhatt (last Sales person in the list) |

**Why XLOOKUP is better:**
- Exact match is the default: no more forgetting `FALSE`
- Looks in any direction
- No column numbers to count
- Built-in "not found" message
- Doesn't break when columns are inserted

> If your colleagues use Excel 2016/2019, they will see `#NAME?` for XLOOKUP. Use `INDEX + MATCH` for files that must work everywhere.

---

## 7. Fixing common lookup problems

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `#N/A` but the value is clearly there | Extra spaces: `"E108 "` ≠ `"E108"` | Clean with `TRIM`; or look up `TRIM(I2)` |
| `#N/A` with numbers | One side is a number, the other is **text** that looks like a number | Convert with `VALUE()` or `TEXT()`; check alignment (text is left-aligned) |
| Wrong answer, no error | `range_lookup` left out → approximate match on unsorted data | Add `FALSE` |
| Results go wrong after filling down | Table range not locked | Use `$A$2:$F$16` (press `F4`) or an Excel Table |
| `#REF!` | `col_index_num` larger than the number of columns in the table | Check the table range and column number |
| `#N/A` you want to hide | Value genuinely not in the list | `=IFNA(VLOOKUP(...), "Not found")` |

> 💡 **Best habit:** turn your lookup table into an **Excel Table** (`Ctrl + T`, Lesson 02). New rows are included automatically, and formulas look like `=XLOOKUP(I2, Employees[Emp ID], Employees[Full Name])`, which is easy to read.

---

## 8. Example: Compare two lists

You receive a list of employees who attended a training. Which attendees are in our employee list, and what department are they from?

| | K | L |
|---|---|---|
| 1 | **Attendee** | **Department** |
| 2 | Farhan Ali | `=IFNA(INDEX($C$2:$C$16, MATCH(K2, $B$2:$B$16, 0)), "Not an employee")` |
| 3 | Gauri Kulkarni | |
| 4 | Rahul Verma | |
| 5 | Lokesh Rao | |

**Results:** Sales, Marketing, *Not an employee*, IT.

To just check yes/no: `=IF(COUNTIF($B$2:$B$16, K2) > 0, "Yes", "No")`.

---

## ✅ Summary

- `VLOOKUP(value, table, col, FALSE)` finds a value in the **first column** and returns a column to the **right**.
- Use **approximate match** (`TRUE`) with a **sorted** table for slabs and grades.
- `INDEX + MATCH` can look in any direction and survives inserted columns.
- `XLOOKUP` is the easiest and most powerful (Excel 2021/365).
- Most `#N/A` problems come from extra spaces or numbers stored as text.

---

## 📝 Practice

Use `employees.csv`:
1. Build a search box: type an Emp ID and show the employee's **City** and **Joining Date** using `VLOOKUP`. For E112 you should get *Chennai* and *22-02-2020*.
2. Find the **department** of "Manisha Tiwari" using `INDEX + MATCH`. *(Marketing)*
3. Find the **Emp ID** of "Komal Desai". *(E111)*
4. Find the name of the employee with the **lowest** salary. *(Gauri Kulkarni, ₹37,000)*
5. Create a "Bonus %" table: Sales 10%, IT 8%, Finance 6%, HR 5%, Marketing 7%. Use a lookup to show each employee's bonus amount. What is Esha Goel's bonus? *(₹6,400)*

---

[⬅️ Previous: Date & Time Functions](07-date-and-time-functions.md) | [🏠 Home](../README.md) | [Next: Sort, Filter, Conditional Formatting & Data Validation ➡️](09-sort-filter-conditional-formatting.md)
