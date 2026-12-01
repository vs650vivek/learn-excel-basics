# Lesson 05: Logical Functions

[⬅️ Previous: Basic & Conditional Math Functions](04-basic-functions.md) | [🏠 Home](../README.md) | [Next: Text Functions ➡️](06-text-functions.md)

---

## 🎯 What you will learn

- How Excel makes decisions with `IF`
- Testing many conditions with `AND`, `OR`, `NOT`
- Choosing between many results with **nested IF** and `IFS`
- Hiding errors nicely with `IFERROR` and `IFNA`
- Bonus: `SWITCH`

---

## 1. Logical tests: TRUE or FALSE

A **logical test** is a question with a yes/no answer. Excel answers with `TRUE` or `FALSE`.

| Logical test (A1 = 75) | Answer |
|------------------------|--------|
| `=A1>=40` | TRUE |
| `=A1=100` | FALSE |
| `=A1<>75` | FALSE |
| `=B1="Delhi"` (B1 contains "delhi") | TRUE (text comparison is **not** case-sensitive) |

All logical functions are built on these tests.

---

## 2. The `IF` function

```
=IF(logical_test, value_if_true, value_if_false)
```

In plain English: **"IF this is true, THEN show this, OTHERWISE show that."**

### Example 1: Pass or Fail

| | A | B | C |
|---|---|---|---|
| 1 | **Student** | **Marks** | **Result** |
| 2 | Aarav | 72 | `=IF(B2>=40, "Pass", "Fail")` → Pass |
| 3 | Diya | 35 | → Fail |
| 4 | Kabir | 40 | → Pass |

> 💡 Text results must be inside **double quotes**: `"Pass"`. Numbers don't need quotes.

### Example 2: IF can return numbers or calculations

| Purpose | Formula |
|---------|---------|
| Commission: 5% on orders of ₹50,000 or more, otherwise 2% | `=IF(I2>=50000, I2*5%, I2*2%)` |
| Free delivery above ₹500, else ₹40 | `=IF(B2>500, 0, 40)` |
| Show nothing if a cell is empty | `=IF(A2="", "", A2*2)` |
| Late fee if the return date is after the due date | `=IF(C2>B2, (C2-B2)*10, 0)` |

---

## 3. `AND`, `OR`, `NOT`: test more than one thing

| Function | Returns TRUE when... | Example | Result (D2 = 80, E2 = 30) |
|----------|----------------------|---------|---------------------------|
| `AND(test1, test2, ...)` | **all** tests are true | `=AND(D2>=35, E2>=35)` | FALSE |
| `OR(test1, test2, ...)` | **at least one** test is true | `=OR(D2>=90, E2>=90)` | FALSE |
| `NOT(test)` | the test is false (reverses it) | `=NOT(E2>=35)` | TRUE |

You usually put them **inside IF**:

```
=IF(AND(test1, test2), "Yes", "No")
```

### Example: Student results with real data

Open [`practice-data/students-marks.csv`](../practice-data/students-marks.csv) (Maths in `D` ... Computer in `H`, rows 2–16) and add `I` = Total, `J` = Average as in Lesson 04.

**Rule 1: A student passes only if they score at least 35 in every subject.**

```
=IF(AND(D2>=35, E2>=35, F2>=35, G2>=35, H2>=35), "Pass", "Fail")
```

A shorter version that does the same thing: if the **lowest** mark is 35 or more, every mark is.

```
=IF(MIN(D2:H2)>=35, "Pass", "Fail")
```

Put this in `K2` and fill down. Results: **11 Pass, 4 Fail** (Rohan, Arjun, Karan and Kavya failed one subject each).
Count them with `=COUNTIF(K2:K16, "Pass")`.

**Rule 2: A student gets a "Star" badge if they score 90+ in Maths OR Computer.**

```
=IF(OR(D2>=90, H2>=90), "⭐ Star", "")
```

Result: **3 students** get a star: Vikram (Maths 99), Karan (Computer 95) and Kavya (Computer 94).

**Rule 3: Mark students who are NOT in 10-A.**

```
=IF(NOT(C2="10-A"), "Other section", "10-A")
```

(Same as `=IF(C2<>"10-A", ...)`.)

---

## 4. Nested IF: more than two possible results

To choose between 3 or more results, put an `IF` inside another `IF`.

**Grade rule (based on Average):**

| Average | Grade |
|---------|-------|
| 70 and above | A |
| 60 – 69.9 | B |
| 50 – 59.9 | C |
| below 50 | D |

```
=IF(J2>=70, "A", IF(J2>=60, "B", IF(J2>=50, "C", "D")))
```

**How Excel reads it:**

```
Is J2 >= 70? ── yes → "A"
     │ no
Is J2 >= 60? ── yes → "B"
     │ no
Is J2 >= 50? ── yes → "C"
     │ no
            → "D"
```

> ⚠️ **Order matters!** Always test from the highest value down (or lowest up). If you test `J2>=50` first, a student with 85 would get "C" because 85 is also ≥ 50.

> ⚠️ Count your brackets: 3 IFs need 3 closing brackets `)))`. Excel colours matching brackets to help you.

**Result with the practice data:** A = 3 students (Meera, Sara, Vikram), B = 6, C = 6, D = 0.

---

## 5. `IFS`: a cleaner way to write many conditions *(Excel 2019 / 2021 / 365)*

```
=IFS(test1, value1, test2, value2, test3, value3, ...)
```

The grade formula becomes:

```
=IFS(J2>=70, "A", J2>=60, "B", J2>=50, "C", TRUE, "D")
```

- Excel checks the tests **in order** and returns the value of the **first** true test.
- The last pair `TRUE, "D"` works like "otherwise". Without it, a value that matches nothing gives `#N/A`.

---

## 6. `IFERROR` and `IFNA`: show something nicer than an error

```
=IFERROR(value, value_if_error)
=IFNA(value, value_if_na)          ← only catches #N/A
```

| Without | With | Result when there is a problem |
|---------|------|--------------------------------|
| `=B2/C2` | `=IFERROR(B2/C2, 0)` | 0 instead of `#DIV/0!` |
| `=B2/C2` | `=IFERROR(B2/C2, "-")` | a dash |
| `=VLOOKUP(...)` | `=IFNA(VLOOKUP(...), "Not found")` | "Not found" instead of `#N/A` (Lesson 08) |

> ⚠️ Don't use `IFERROR` to hide mistakes you don't understand. First make sure the formula is correct; then use `IFERROR` for *expected* problems (like an empty divisor or a missing ID).

---

## 7. Bonus: `SWITCH` *(Excel 2019 / 2021 / 365)*

`SWITCH` compares one value with a list of exact matches.

```
=SWITCH(value, match1, result1, match2, result2, ..., [default])
```

| Formula | A2 = "N" | A2 = "X" |
|---------|----------|----------|
| `=SWITCH(A2, "N", "North", "S", "South", "E", "East", "W", "West", "Unknown")` | North | Unknown |

Use `SWITCH` for **exact matches**, and `IFS` for **ranges** like `>=70`.

---

## 8. Example: Employee bonus calculator

Open [`practice-data/employees.csv`](../practice-data/employees.csv):
`A` Emp ID, `B` Full Name, `C` Department, `D` City, `E` Joining Date, `F` Monthly Salary.

**Bonus policy:**
- Sales department → 10% of salary
- IT department with salary above ₹70,000 → 8%
- Everyone else → 5%

In `G1` type `Bonus`, in `G2`:

```
=IF(C2="Sales", F2*10%, IF(AND(C2="IT", F2>70000), F2*8%, F2*5%))
```

| Emp | Department | Salary | Bonus | Why |
|-----|------------|--------|-------|-----|
| Anil Mehra | Sales | 48,000 | 4,800 | Sales → 10% |
| Bhavna Shah | HR | 40,000 | 2,000 | Others → 5% |
| Chetan Bhave | IT | 71,000 | 5,680 | IT and > 70,000 → 8% |
| Harsh Vyas | IT | 64,000 | 3,200 | IT but not > 70,000 → 5% |

**Better practice:** put the percentages in cells (e.g. `J2` = 10%, `J3` = 8%, `J4` = 5%) and use `$J$2`, `$J$3`, `$J$4` in the formula. Then a policy change needs no formula editing.

---

## ✅ Summary

- `IF(test, if_true, if_false)` lets Excel make decisions.
- `AND` = all must be true; `OR` = at least one; `NOT` = reverse.
- Use **nested IF** or `IFS` for 3+ outcomes, and test in the right order.
- `IFERROR` / `IFNA` replace error messages with friendly values.

---

## 📝 Practice

Use `students-marks.csv`:
1. In a new column, show `"Excellent"` if a student's English mark is 85 or more, otherwise `"Keep going"`. How many are Excellent? *(5)*
2. Show `"Both strong"` if Maths **and** Science are both 60 or more. Which students qualify? *(Sara Thomas, Vikram Chauhan, Nikhil Jain)*
3. Write the grade formula using `IFS` instead of nested IF and check that you get the same results.

Use `sales-data.csv` (with Total in column I):
4. Add a column `Order Size`: `"Large"` if Total ≥ 50,000, `"Medium"` if Total ≥ 10,000, otherwise `"Small"`. How many orders of each size? *(Large 12, Medium 18, Small 10)*
5. Calculate a commission of 5% for Large orders and 2% for all others. What is the total commission? *(₹72,802)*

---

[⬅️ Previous: Basic & Conditional Math Functions](04-basic-functions.md) | [🏠 Home](../README.md) | [Next: Text Functions ➡️](06-text-functions.md)
