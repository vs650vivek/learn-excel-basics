# ✅ Excel Exercise Solutions

[🏠 Home](../README.md) | [📝 Exercises](exercises.md)

> There is often **more than one correct formula**. If your formula gives the same answer, it is correct!
> Formulas assume the data starts in row 2 with headers in row 1.

---

## Part A: Student Marks

**A1.** Total and Average
```
I2:  =SUM(D2:H2)
J2:  =ROUND(AVERAGE(D2:H2), 1)
```
Fill both down to row 16.
**Answer:** Meera Pillai's total = **363**; Kabir Ansari's average = **65.6**

**A2.** English average
```
=ROUND(AVERAGE(F2:F16), 2)
```
**Answer: 66.40** (format to 2 decimals to see the trailing zero)

**A3.** Highest total
```
=MAX(I2:I16)
```
**Answer: 370**

**A4.** Name of the top student
```
=INDEX(B2:B16, MATCH(MAX(I2:I16), I2:I16, 0))
or (Excel 365):
=XLOOKUP(MAX(I2:I16), I2:I16, B2:B16)
```
**Answer: Sara Thomas**

**A5.** Average of 60 or more
```
=COUNTIF(J2:J16, ">=60")
```
**Answer: 9**

**A6.** Result column
```
K2:  =IF(MIN(D2:H2)>=35, "Pass", "Fail")
or:  =IF(AND(D2>=35, E2>=35, F2>=35, G2>=35, H2>=35), "Pass", "Fail")

Count:  =COUNTIF(K2:K16, "Pass")
```
**Answer: 11 passed** (Fail: Rohan Iyer, Arjun Naidu, Karan Malhotra, Kavya Menon)

**A7.** Grade with a lookup table. Put the table in `N2:O5`:

| N | O |
|---|---|
| 0 | D |
| 50 | C |
| 60 | B |
| 70 | A |

```
L2:  =VLOOKUP(J2, $N$2:$O$5, 2, TRUE)
Count A:  =COUNTIF(L2:L16, "A")
```
**Answer:** A = **3** (Meera Pillai, Sara Thomas, Vikram Chauhan), B = **6**, C = **6**, D = **0**

**A8.** Rank
```
M2:  =RANK.EQ(I2, $I$2:$I$16)
```
**Answer:** Rank 2 = **Meera Pillai** (363)

**A9.** Average Computer mark of 10-B
```
=ROUND(AVERAGEIF(C2:C16, "10-B", H2:H16), 2)
```
**Answer: 67.86**

**A10.** Conditional formatting
- Select `A2:M16` → Conditional Formatting → New Rule → *Use a formula* → `=MIN($D2:$H2)<35` → red fill. (4 rows highlighted.)
- Select `I2:I16` → Top/Bottom Rules → Top 10 Items → change to **3** → green fill. (Sara 370, Meera 363, Vikram 353.)

---

## Part B: Sales Data

**B1.** Total column and grand total
```
I2:  =G2*H2      (fill down)
=SUM(I2:I41)
```
**Answer: ₹17,42,600**

**B2.** Total quantity
```
=SUM(G2:G41)
```
**Answer: 186 items**

**B3.** Highest and lowest order
```
=MAX(I2:I41)     → 220000  (ORD-1039, Ravi Kumar, 4 laptops)
=MIN(I2:I41)     → 1800    (two orders: ORD-1022 and ORD-1026, 3 mice each)
```

**B4.** Region summary (region names in `K2:K5`)
```
L2:  =SUMIF($C$2:$C$41, K2, $I$2:$I$41)
```

| Region | Sales |
|--------|-------|
| North | 3,18,800 |
| South | 7,62,900 |
| East | 2,34,300 |
| West | 4,26,600 |
| **Total** | **17,42,600** |

**B5.** Sneha Joshi
```
=COUNTIF(D2:D41, "Sneha Joshi")              → 6
=SUMIF(D2:D41, "Sneha Joshi", I2:I41)        → 275000
```

**B6.** North Accessories
```
=SUMIFS(I2:I41, C2:C41, "North", F2:F41, "Accessories")
```
**Answer: ₹70,300**

**B7.** Average laptop order
```
=ROUND(AVERAGEIF(E2:E41, "Laptop", I2:I41), 2)
```
**Answer: ₹1,05,416.67**

**B8.** Month column and Q2 sales
```
J2:  =TEXT(B2, "mmm")      (fill down)

Q2:  =SUMIF(J2:J41, "Apr", I2:I41) + SUMIF(J2:J41, "May", I2:I41) + SUMIF(J2:J41, "Jun", I2:I41)
or:  =SUMIFS(I2:I41, B2:B41, ">="&DATE(2026,4,1), B2:B41, "<="&DATE(2026,6,30))
```
**Answer: ₹11,40,800** (April 3,64,900 + May 4,89,900 + June 2,86,000)

**B9.** Order Size
```
K2:  =IF(I2>=50000, "Large", IF(I2>=10000, "Medium", "Small"))
or:  =IFS(I2>=50000, "Large", I2>=10000, "Medium", TRUE, "Small")

=COUNTIF(K2:K41, "Large")   etc.
```
**Answer:** Large **12**, Medium **18**, Small **10**

**B10.** Pivot table
- Product → Rows, Quantity → Values, sort largest to smallest → **Keyboard (60 units)** is first.
- Order Date → Rows (grouped by Months), Region → Columns, Total → Values → in **April**, **East** has the highest sales (**₹2,14,800**).

**B11.** Combo chart
1. Make a pivot (or a SUMIF table) of monthly Total and Quantity:

| Month | Sales | Quantity |
|-------|-------|----------|
| Jan | 196100 | 28 |
| Feb | 162300 | 35 |
| Mar | 243400 | 29 |
| Apr | 364900 | 27 |
| May | 489900 | 44 |
| Jun | 286000 | 23 |

2. Select it → Insert → Combo Chart → Sales = Clustered Column, Quantity = Line, tick **Secondary Axis** for Quantity.

---

## Part C: Employees

**C1.** Salary bill
```
=SUM(F2:F16)        → 813000   (monthly)
=SUM(F2:F16)*12     → 9756000  (annual: ₹97,56,000)
```

**C2.** First name and email
```
G2:  =LEFT(B2, FIND(" ", B2) - 1)
H2:  =LOWER(SUBSTITUTE(B2, " ", ".")) & "@company.com"
```
Example: `anil.mehra@company.com`

**C3.** Years of service (put `31-12-2026` in `P1`)
```
I2:  =DATEDIF(E2, $P$1, "Y")
=COUNTIF(I2:I16, ">=5")
```
**Answer: 10 employees**

**C4.** Department summary (department names in `K2:K6`)
```
L2:  =COUNTIF($C$2:$C$16, K2)
M2:  =AVERAGEIF($C$2:$C$16, K2, $F$2:$F$16)
```

| Department | Employees | Average Salary |
|------------|-----------|----------------|
| Finance | 3 | 54,000 |
| HR | 2 | 39,000 |
| IT | 4 | 71,000 |
| Marketing | 2 | 43,000 |
| Sales | 4 | 50,750 |

(A pivot table with Department in Rows and Monthly Salary in Values twice, as Count and Average, gives the same result.)

**C5.** Search box (Emp ID typed in `S2`)
```
=VLOOKUP(S2, $A$2:$F$16, 2, FALSE)     → name
=VLOOKUP(S2, $A$2:$F$16, 3, FALSE)     → department
=VLOOKUP(S2, $A$2:$F$16, 6, FALSE)     → salary
```
**Answer for E110:** Jatin Arora, Sales, ₹46,000

**C6.**
```
=INDEX(D2:D16, MATCH(MAX(F2:F16), F2:F16, 0))     → Pune   (Esha Goel, ₹80,000)
=INDEX(B2:B16, MATCH(MIN(E2:E16), E2:E16, 0))     → Esha Goel (joined 08-02-2016)
```

**C7.** Increment (Years of Service in column I)
```
J2:  =IF(I2>=5, F2*1.10, F2*1.05)
=SUM(J2:J16)                 → 880400
=SUM(J2:J16) - SUM(F2:F16)   → 67400
```
**Answer:** new monthly bill **₹8,80,400**, an increase of **₹67,400**.

Better practice: put `10%` and `5%` in input cells and use `=F2*(1+IF(I2>=5, $Q$1, $Q$2))`.

**C8.** Department drop-down
Select the cell(s) → Data → Data Validation → Allow: **List** → Source: `Sales,HR,IT,Finance,Marketing` → OK.

---

## Part D: Mini Project

There is no single answer: every budget is different! Check your work:

- [ ] Income − Expenses = Savings, and Savings % is formatted as a percentage
- [ ] Category totals add up to Total Expenses (`=SUM(category totals)` should equal the expense total)
- [ ] Drop-downs reject wrong categories
- [ ] The chart updates when you add a new transaction (it will, if your data is an Excel Table)
- [ ] The summary formulas use `SUMIF`/`SUMIFS` with ranges that include the whole table

Example formulas (Table named `Transactions`):
```
Total Income:    =SUMIF(Transactions[Type], "Income", Transactions[Amount])
Total Expenses:  =SUMIF(Transactions[Type], "Expense", Transactions[Amount])
Savings:         =B2-B3
Savings %:       =IFERROR(B4/B2, 0)
Food expenses:   =SUMIFS(Transactions[Amount], Transactions[Category], "Food", Transactions[Type], "Expense")
Message:         =IF(B5>=20%, "Great job!", "Try to save more")
```

---

[🏠 Home](../README.md) | [📝 Exercises](exercises.md)
