# 📝 Excel Practice Exercises

[🏠 Home](../README.md) | [✅ Solutions](solutions.md)

Test everything you learned. The exercises use the files in [`practice-data/`](../practice-data/).
Try each one **on your own first**, then compare with the [solutions](solutions.md).

**Levels:** 🟢 Easy · 🟡 Medium · 🔴 Challenging

---

## Part A: Student Marks (`students-marks.csv`)

Columns: `A` Roll No · `B` Student Name · `C` Class · `D` Maths · `E` Science · `F` English · `G` Hindi · `H` Computer (rows 2–16)

| # | Level | Task |
|---|-------|------|
| A1 | 🟢 | Add a **Total** column (I) and an **Average** column (J) rounded to 1 decimal. What is Meera Pillai's total and Kabir Ansari's average? |
| A2 | 🟢 | Find the class average for **English**, rounded to 2 decimals. |
| A3 | 🟢 | Find the **highest total** in the class. |
| A4 | 🟡 | Show the **name** of the student with the highest total, using a formula (not by looking!). |
| A5 | 🟡 | How many students have an **average of 60 or more**? |
| A6 | 🟡 | Add a **Result** column: "Pass" if the student has at least 35 in **every** subject, otherwise "Fail". How many passed? |
| A7 | 🟡 | Add a **Grade** column using a **lookup table** (0 → D, 50 → C, 60 → B, 70 → A) based on the average. How many students got each grade? |
| A8 | 🟡 | Add a **Rank** column based on Total. Who is ranked 2nd? |
| A9 | 🟡 | What is the average **Computer** mark of class **10-B**, rounded to 2 decimals? |
| A10 | 🔴 | Using conditional formatting, highlight in red the **entire row** of any student who failed. Highlight the **top 3 totals** in green. |

---

## Part B: Sales Data (`sales-data.csv`)

Columns: `A` Order ID · `B` Order Date · `C` Region · `D` Salesperson · `E` Product · `F` Category · `G` Quantity · `H` Unit Price (rows 2–41)

| # | Level | Task |
|---|-------|------|
| B1 | 🟢 | Add a **Total** column (I) = Quantity × Unit Price. What is the **grand total** of sales? |
| B2 | 🟢 | What is the **total quantity** of items sold? |
| B3 | 🟢 | What are the **highest** and **lowest** order values? |
| B4 | 🟡 | Create a summary table with **total sales for each region** using `SUMIF`. |
| B5 | 🟡 | How many orders did **Sneha Joshi** handle, and what is her total sales value? |
| B6 | 🟡 | What were the total **Accessories** sales in the **North** region? |
| B7 | 🟡 | What is the **average order value** for **Laptop** orders? (round to 2 decimals) |
| B8 | 🟡 | Add a **Month** column with `TEXT`. What were the total sales in **Quarter 2** (April, May, June)? |
| B9 | 🟡 | Add an **Order Size** column: "Large" (≥ 50,000), "Medium" (≥ 10,000), "Small" (below 10,000). Count each size. |
| B10 | 🔴 | Using a **pivot table**, find which product sold the **most units** and which region had the **highest sales in April**. |
| B11 | 🔴 | Create a **combo chart** showing monthly sales (columns) and monthly quantity (line on a secondary axis). |

---

## Part C: Employees (`employees.csv`)

Columns: `A` Emp ID · `B` Full Name · `C` Department · `D` City · `E` Joining Date · `F` Monthly Salary (rows 2–16)

| # | Level | Task |
|---|-------|------|
| C1 | 🟢 | What is the **total monthly salary** bill, and the **annual** salary bill? |
| C2 | 🟡 | Add **First Name** and **Email** columns. Emails should look like `firstname.lastname@company.com` in lower case. |
| C3 | 🟡 | Calculate **Years of Service** as on **31-12-2026**. How many employees have **5 or more** years? |
| C4 | 🟡 | Make a table with the **number of employees** and **average salary** for each department. |
| C5 | 🟡 | Build a **search box**: typing an Emp ID shows the name, department and salary. What do you get for **E110**? |
| C6 | 🟡 | Which **city** does the highest-paid employee work in? Who joined the company **first**? |
| C7 | 🔴 | **Increment:** employees with 5+ years of service get a 10% raise, others get 5%. Add a **New Salary** column. What is the new total monthly salary bill, and by how much did it increase? |
| C8 | 🔴 | Add a **Department** drop-down (data validation) in a new row, so that HR can add a new employee without typos. |

---

## Part D: Mini Project: Personal Monthly Budget 🏠

Build your own budget workbook from scratch:

1. **Sheet "Transactions"** with columns: Date, Description, Category, Type (Income/Expense), Amount.
   - Use a **drop-down** for Category (Rent, Food, Transport, Bills, Shopping, Entertainment, Salary, Other) and Type.
   - Enter at least 20 transactions for one month.
   - Convert it to an **Excel Table**.
2. **Sheet "Summary"**:
   - Total Income, Total Expenses and **Savings** (`Income − Expenses`) using `SUMIF`.
   - **Savings %** = Savings ÷ Income.
   - Expense total by category using `SUMIFS`.
   - A message: "Great job!" if savings are 20% or more, otherwise "Try to save more".
3. **Visuals**:
   - A pie or bar chart of expenses by category.
   - Conditional formatting: highlight any single expense above ₹5,000.
4. **Finishing**: freeze headers, format amounts as ₹ currency, protect the Summary sheet, and save as `.xlsx` and `.pdf`.

---

[🏠 Home](../README.md) | [✅ Solutions](solutions.md)
