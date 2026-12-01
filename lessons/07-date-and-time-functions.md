# Lesson 07: Date & Time Functions

[⬅️ Previous: Text Functions](06-text-functions.md) | [🏠 Home](../README.md) | [Next: Lookup Functions ➡️](08-lookup-functions.md)

---

## 🎯 What you will learn

- How Excel stores dates and times (the secret: they are numbers!)
- Entering dates correctly and formatting them
- `TODAY`, `NOW`, `DATE`, `YEAR`, `MONTH`, `DAY`, `WEEKDAY`
- Date maths: days between dates, adding days/months, age and experience with `DATEDIF`
- `EDATE`, `EOMONTH`, `NETWORKDAYS`, `WORKDAY`
- Working with time: hours worked, overtime

---

## 1. The secret: dates are numbers

Excel stores every date as a **serial number**, the number of days since **1 January 1900**.

| Date | Serial number |
|------|---------------|
| 01-01-1900 | 1 |
| 01-01-2000 | 36526 |
| 26-01-2026 | 46048 |
| 15-08-2026 | 46249 |

**Try it:** type `15-08-2026` in a cell, then change the format to **General** (`Ctrl + Shift + ~`). You will see `46249`.

**Times** are **fractions of a day**:

| Time | Value |
|------|-------|
| 12:00 PM (noon) | 0.5 |
| 6:00 AM | 0.25 |
| 6:00 PM | 0.75 |
| 15-08-2026 6:00 PM | 46249.75 |

**Why this matters:** because dates are numbers, you can **add and subtract** them!
`=B2-A2` gives the number of days between two dates; `=A2+30` gives the date 30 days later.

---

## 2. Entering dates correctly

- Type dates in the format your computer uses. In India this is usually **DD-MM-YYYY** (e.g. `15-08-2026` or `15/08/2026`). In the USA it is MM-DD-YYYY.
- Safer formats that Excel understands everywhere: `15-Aug-2026` or `2026-08-15`.
- A correctly entered date is **right-aligned**. If it is left-aligned, Excel saw it as **text**, and date formulas will fail.

| Shortcut | Inserts |
|----------|---------|
| `Ctrl + ;` | Today's date (fixed, does not change) |
| `Ctrl + Shift + ;` | Current time (fixed) |

**Formatting dates:** `Ctrl + 1` → Number → Date, or Custom:

| Custom format | Shows |
|---------------|-------|
| `dd-mm-yyyy` | 15-08-2026 |
| `dd-mmm-yyyy` | 15-Aug-2026 |
| `dd mmmm yyyy` | 15 August 2026 |
| `ddd` | Sat |
| `dddd, dd mmmm yyyy` | Saturday, 15 August 2026 |
| `mmm-yy` | Aug-26 |
| `hh:mm AM/PM` | 06:00 PM |

---

## 3. Basic date functions

| Function | What it does | Example | Result |
|----------|--------------|---------|--------|
| `TODAY()` | Today's date (updates every day) | `=TODAY()` | today's date |
| `NOW()` | Today's date **and** current time | `=NOW()` | date + time |
| `DATE(year, month, day)` | Builds a date from parts | `=DATE(2026, 8, 15)` | 15-08-2026 |
| `YEAR(date)` | The year | `=YEAR("15-Aug-2026")` | 2026 |
| `MONTH(date)` | The month number | `=MONTH(DATE(2026,8,15))` | 8 |
| `DAY(date)` | The day of the month | `=DAY(DATE(2026,8,15))` | 15 |
| `WEEKDAY(date, [type])` | Day of the week as a number | `=WEEKDAY(DATE(2026,8,15))` | 7 (Sun = 1 ... Sat = 7) |
| | type 2: Mon = 1 ... Sun = 7 | `=WEEKDAY(DATE(2026,8,15), 2)` | 6 |
| `TEXT(date, "dddd")` | Day name | `=TEXT(DATE(2026,8,15), "dddd")` | Saturday |
| `TEXT(date, "mmmm")` | Month name | `=TEXT(DATE(2026,8,15), "mmmm")` | August |

> 💡 `TODAY()` and `NOW()` have **no arguments**, but you still need the empty brackets `()`.

> 💡 `DATE` is the safest way to write a date inside a formula, because it works the same on every computer, whatever the regional settings.

---

## 4. Date maths

| Task | Formula | Example result |
|------|---------|----------------|
| Days between two dates | `=B2-A2` (format result as **General**) | `=DATE(2026,12,31)-DATE(2026,1,1)` → 364 |
| Date after N days | `=A2+30` | 30 days later |
| Date before N days | `=A2-7` | one week earlier |
| Days left until a deadline | `=B2-TODAY()` | |
| Is the date in the past? | `=A2<TODAY()` | TRUE/FALSE |
| Days between, inclusive of both | `=B2-A2+1` | |

> ⚠️ If the answer to `=B2-A2` looks like a date (e.g. `29-12-1900`), just change the cell format to **General** or **Number**.

---

## 5. Age and experience: `DATEDIF`

```
=DATEDIF(start_date, end_date, unit)
```

| Unit | Returns |
|------|---------|
| `"Y"` | Complete **years** |
| `"M"` | Complete **months** |
| `"D"` | **Days** |
| `"YM"` | Months left over after complete years |
| `"MD"` | Days left over after complete months |

> ℹ️ `DATEDIF` is a "hidden" function: Excel does not suggest it while typing, but it works in all versions. The start date must be **earlier** than the end date, otherwise you get `#NUM!`.

**Example: age of a person born on 15-08-2000, calculated on 01-12-2026**

| Formula (A2 = 15-08-2000, B2 = 01-12-2026) | Result |
|--------------------------------------------|--------|
| `=DATEDIF(A2, B2, "Y")` | 26 |
| `=DATEDIF(A2, B2, "YM")` | 3 |
| `=DATEDIF(A2, B2, "MD")` | 16 |
| `=DATEDIF(A2,B2,"Y")&" years, "&DATEDIF(A2,B2,"YM")&" months, "&DATEDIF(A2,B2,"MD")&" days"` | 26 years, 3 months, 16 days |

For someone's **current** age, use `TODAY()` as the end date: `=DATEDIF(A2, TODAY(), "Y")`.

---

## 6. Months and month-ends: `EDATE` and `EOMONTH`

| Function | What it does | Example | Result |
|----------|--------------|---------|--------|
| `EDATE(start, months)` | Same day, N months later (or earlier with a negative number) | `=EDATE(DATE(2026,1,15), 6)` | 15-07-2026 |
| | Handles short months correctly | `=EDATE(DATE(2026,1,31), 1)` | 28-02-2026 |
| `EOMONTH(start, months)` | **Last day** of the month, N months away | `=EOMONTH(DATE(2026,2,10), 0)` | 28-02-2026 |
| | | `=EOMONTH(DATE(2026,2,10), 1)` | 31-03-2026 |
| First day of a month | `=EOMONTH(A2, -1) + 1` | | 1st of A2's month |

**Uses:** probation end dates (`EDATE(joining, 6)`), EMI due dates, warranty expiry, month-end reports.

---

## 7. Working days: `NETWORKDAYS` and `WORKDAY`

These skip **Saturdays and Sundays** (and any holidays you list).

```
=NETWORKDAYS(start_date, end_date, [holidays])   ← number of working days between two dates
=WORKDAY(start_date, days, [holidays])            ← the date after N working days
```

| Formula | Result |
|---------|--------|
| `=NETWORKDAYS(DATE(2026,12,1), DATE(2026,12,31))` | 23 working days in December 2026 |
| `=NETWORKDAYS(DATE(2026,12,1), DATE(2026,12,31), H2:H3)` where H2 = 25-12-2026 | 22 (Christmas, a Friday, is excluded) |
| `=WORKDAY(DATE(2026,12,1), 10)` | 15-12-2026 (10 working days after 1 Dec) |

> 💡 If your weekend is different (for example only Sunday), use `NETWORKDAYS.INTL` and `WORKDAY.INTL`.
> `=NETWORKDAYS.INTL(A2, B2, 11)` treats **only Sunday** as the weekend.

---

## 8. Working with time

| Task | Formula | Example |
|------|---------|---------|
| Hours worked | `=(B2-A2)*24` | In 9:30 AM, Out 6:00 PM → **8.5** |
| Hours worked shown as time | `=B2-A2` formatted `h:mm` | 8:30 |
| Night shift (crosses midnight) | `=MOD(B2-A2, 1)*24` | In 10:00 PM, Out 6:00 AM → **8** |
| Overtime above 8 hours | `=MAX(0, (B2-A2)*24 - 8)` | 8.5 hours → 0.5 |
| Pay for the day | `=(B2-A2)*24 * hourly_rate` | |
| Build a time | `=TIME(9, 30, 0)` | 9:30 AM |
| Get parts of a time | `=HOUR(A2)`, `=MINUTE(A2)` | |

> ⚠️ When adding up many hours, format the total as `[h]:mm` (with square brackets). Otherwise Excel restarts from 0 after 24 hours.

---

## 9. Example: Employee service report

Open [`practice-data/employees.csv`](../practice-data/employees.csv): Joining Date is in column `E`.

So that everyone gets the same answers, we calculate as on a fixed date. Type in `O1`: `As on` and in `P1`: `31-12-2026`.
*(In real life you would use `=TODAY()` in P1.)*

| Col | Heading | Formula in row 2 | E101 Anil Mehra (joined 23-12-2018) |
|-----|---------|------------------|-------------------------------------|
| G | Join Year | `=YEAR(E2)` | 2018 |
| H | Join Month | `=TEXT(E2, "mmmm")` | December |
| I | Join Day | `=TEXT(E2, "dddd")` | Sunday |
| J | Years of Service | `=DATEDIF(E2, $P$1, "Y")` | 8 |
| K | + Months | `=DATEDIF(E2, $P$1, "YM")` | 0 |
| L | Probation End (6 months) | `=EDATE(E2, 6)` | 23-06-2019 |
| M | Long Service Award? | `=IF(J2>=5, "Yes", "No")` | Yes |

**Some answers to check:**

| Employee | Joined | Years | + Months |
|----------|--------|-------|----------|
| Bhavna Shah | 20-06-2017 | 9 | 6 |
| Chetan Bhave | 15-02-2021 | 5 | 10 |
| Deepa Nair | 06-06-2024 | 2 | 6 |
| Esha Goel | 08-02-2016 | 10 | 10 |
| Naveen Reddy | 08-05-2025 | 1 | 7 |

Then answer with formulas:
- How many employees get the Long Service Award? `=COUNTIF(M2:M16, "Yes")` → **10**
- How many joined in 2017? `=COUNTIF(G2:G16, 2017)` → **4**

---

## ✅ Summary

- Dates are **numbers** (days since 1-1-1900); times are **fractions** of a day.
- Use `DATE(y, m, d)` inside formulas; use `TODAY()` for the current date.
- Subtract dates to get days; use `DATEDIF` for years/months, `EDATE` / `EOMONTH` for months.
- `NETWORKDAYS` and `WORKDAY` skip weekends and holidays.
- Multiply a time difference by 24 to get hours; use `[h]:mm` for totals above 24 hours.

---

## 📝 Practice

1. What day of the week was **26 January 2026**? *(`=TEXT(DATE(2026,1,26), "dddd")` → Monday)*
2. How many days are there from 1 Jan 2026 to 15 Aug 2026 (not counting the start day)? *(226)*
3. A loan EMI is paid on the 5th of every month starting 05-01-2027. What is the date of the 12th EMI? *(`=EDATE(DATE(2027,1,5), 11)` → 05-12-2027)*
4. A product with a 90-day warranty was bought on 20-10-2026. On what date does the warranty end? *(18-01-2027)*
5. An employee works from 8:45 AM to 5:15 PM. How many hours is that? *(8.5)*
6. In the sales data, add a `Month` column with `=TEXT(B2, "mmm")` and find the total sales of **May** with `SUMIF`. *(₹4,89,900)*

---

[⬅️ Previous: Text Functions](06-text-functions.md) | [🏠 Home](../README.md) | [Next: Lookup Functions ➡️](08-lookup-functions.md)
