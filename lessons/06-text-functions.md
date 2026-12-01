# Lesson 06: Text Functions

[⬅️ Previous: Logical Functions](05-logical-functions.md) | [🏠 Home](../README.md) | [Next: Date & Time Functions ➡️](07-date-and-time-functions.md)

---

## 🎯 What you will learn

- Joining text with `&`, `CONCAT` and `TEXTJOIN`
- Extracting parts of text with `LEFT`, `RIGHT`, `MID`
- Measuring and finding text with `LEN`, `FIND`, `SEARCH`
- Cleaning text with `TRIM`, `CLEAN`, `UPPER`, `LOWER`, `PROPER`
- Changing text with `SUBSTITUTE` and `REPLACE`
- Converting with `TEXT` and `VALUE`
- Combining functions to solve real problems (first/last names, emails, IDs)

> Text functions are extremely useful for **cleaning data** that comes from software, websites, or other people.

---

## 1. Joining text

| Method | Formula (A2 = "Amit", B2 = "Sharma") | Result |
|--------|--------------------------------------|--------|
| `&` operator | `=A2&" "&B2` | Amit Sharma |
| `CONCAT` *(2019+)* | `=CONCAT(A2, " ", B2)` | Amit Sharma |
| `CONCATENATE` (older versions) | `=CONCATENATE(A2, " ", B2)` | Amit Sharma |
| `TEXTJOIN` *(2019+)* | `=TEXTJOIN(", ", TRUE, A2:D2)` | joins a whole range with a separator, skipping empty cells (TRUE) |

**Example:** make a sentence

```
=B2&" from "&D2&" earns ₹"&TEXT(F2, "#,##0")&" per month."
```
→ `Anil Mehra from Mumbai earns ₹48,000 per month.`

---

## 2. Measuring text: `LEN`

`LEN(text)` counts characters, **including spaces**.

| Formula | Result |
|---------|--------|
| `=LEN("Amit Sharma")` | 11 |
| `=LEN("  Hi  ")` | 6 (spaces count!) |
| `=LEN(A2)=10` | TRUE if A2 has exactly 10 characters (e.g. checking mobile numbers) |

---

## 3. Extracting text: `LEFT`, `RIGHT`, `MID`

```
=LEFT(text, number_of_characters)        ← from the start
=RIGHT(text, number_of_characters)       ← from the end
=MID(text, start_position, number_of_characters)   ← from the middle
```

| Formula | Result |
|---------|--------|
| `=LEFT("Amit Sharma", 4)` | Amit |
| `=RIGHT("Amit Sharma", 6)` | Sharma |
| `=MID("ORD-1001", 5, 4)` | 1001 |
| `=LEFT("400001", 3)` | 400 (first 3 digits of a PIN code) |
| `=RIGHT("9876543210", 4)` | 3210 (last 4 digits of a phone number) |

> ⚠️ The results of `LEFT`, `RIGHT` and `MID` are always **text**, even if they look like numbers. Wrap them in `VALUE()` if you need a real number: `=VALUE(MID("ORD-1001", 5, 4))` → 1001.

---

## 4. Finding text: `FIND` and `SEARCH`

Both return the **position** (a number) where some text begins.

```
=FIND(find_text, within_text, [start_position])
=SEARCH(find_text, within_text, [start_position])
```

| Formula | Result | Note |
|---------|--------|------|
| `=FIND(" ", "Amit Sharma")` | 5 | The space is the 5th character |
| `=FIND("s", "Amit Sharma")` | `#VALUE!` | `FIND` is **case-sensitive**: there is no small "s" |
| `=SEARCH("s", "Amit Sharma")` | 6 | `SEARCH` is **not** case-sensitive |
| `=SEARCH("*@gmail.com", A2)` | a number if A2 ends with @gmail.com | `SEARCH` supports wildcards `*` and `?` |
| `=ISNUMBER(SEARCH("laptop", A2))` | TRUE if A2 contains "laptop" anywhere | Very useful "contains" test |

---

## 5. Combining functions: split a full name

This is one of the most common Excel tasks. Let's split `Amit Sharma` (in `B2`).

**First name** = everything **before** the space:

```
=LEFT(B2, FIND(" ", B2) - 1)
```

How it works:
1. `FIND(" ", B2)` → 5 (position of the space)
2. `5 - 1` → 4
3. `LEFT(B2, 4)` → **Amit**

**Last name** = everything **after** the space:

```
=RIGHT(B2, LEN(B2) - FIND(" ", B2))
```

1. `LEN(B2)` → 11
2. `FIND(" ", B2)` → 5
3. `11 - 5` → 6
4. `RIGHT(B2, 6)` → **Sharma**

An easier alternative for the last name: `=MID(B2, FIND(" ", B2) + 1, 100)` (start after the space and take up to 100 characters).

> 💡 **Excel 365 shortcut:** `=TEXTBEFORE(B2, " ")` → Amit and `=TEXTAFTER(B2, " ")` → Sharma. `=TEXTSPLIT(B2, " ")` splits into separate cells.
>
> 💡 **No formulas needed?** Use **Data → Text to Columns** (choose *Delimited* → *Space*) or **Flash Fill** (`Ctrl + E`, Lesson 02).

---

## 6. Cleaning text

| Function | What it does | Example | Result |
|----------|--------------|---------|--------|
| `TRIM(text)` | Removes extra spaces (keeps single spaces between words) | `=TRIM("  Neha   Gupta ")` | Neha Gupta |
| `CLEAN(text)` | Removes non-printable characters (common in imported data) | `=CLEAN(A2)` | |
| `UPPER(text)` | ALL CAPITALS | `=UPPER("ravi kumar")` | RAVI KUMAR |
| `LOWER(text)` | all small letters | `=LOWER("RAVI Kumar")` | ravi kumar |
| `PROPER(text)` | Capital First Letter Of Each Word | `=PROPER("rAVI kUMAR")` | Ravi Kumar |

**A great all-in-one cleaner for names:**

```
=PROPER(TRIM(A2))
```
`"   sNEHA    joshi "` → `Sneha Joshi`

> 💡 After cleaning with formulas, copy the clean column and use **Paste Special → Values** to replace the messy data. Then delete the helper column.

---

## 7. Changing text: `SUBSTITUTE` and `REPLACE`

```
=SUBSTITUTE(text, old_text, new_text, [which_occurrence])   ← replace by matching text
=REPLACE(old_text, start_position, number_of_chars, new_text) ← replace by position
```

| Formula | Result |
|---------|--------|
| `=SUBSTITUTE("98765-43210", "-", "")` | 9876543210 (remove dashes) |
| `=SUBSTITUTE("Amit Sharma", " ", ".")` | Amit.Sharma |
| `=SUBSTITUTE("a-b-c", "-", "+", 2)` | a-b+c (only the 2nd dash) |
| `=REPLACE("ABCDEF", 2, 3, "xyz")` | AxyzEF |
| `=REPLACE("9876543210", 1, 6, "******")` | ******3210 (mask a phone number) |

**Count how many times a character appears** (a classic trick):

```
=LEN(A2) - LEN(SUBSTITUTE(A2, " ", ""))
```
Counts the spaces in A2. Add 1 to get the number of words (if the text is trimmed).

---

## 8. Converting: `TEXT` and `VALUE`

### `TEXT(value, format_code)`: turn a number or date into formatted text

| Formula | Result |
|---------|--------|
| `=TEXT(1234.5, "#,##0.00")` | 1,234.50 |
| `=TEXT(0.256, "0.0%")` | 25.6% |
| `=TEXT(42, "00000")` | 00042 |
| `=TEXT(DATE(2026,8,15), "dd-mmm-yyyy")` | 15-Aug-2026 |
| `=TEXT(DATE(2026,8,15), "dddd")` | Saturday |
| `=TEXT(DATE(2026,8,15), "mmmm")` | August |

`TEXT` is very useful when **joining** numbers or dates with text:

```
="Report date: "&TODAY()                    → Report date: 46357   ❌ (shows the serial number)
="Report date: "&TEXT(TODAY(), "dd-mm-yyyy") → Report date: 01-12-2026 ✅
```

### `VALUE(text)`: turn "text numbers" into real numbers

| Problem | Fix |
|---------|-----|
| Numbers are left-aligned and `SUM` gives 0 | `=VALUE(A2)` |
| Same, quick trick | `=A2*1` or `=--A2` |
| Without formulas | Select cells → click the yellow ⚠️ warning icon → **Convert to Number** |

---

## 9. Other handy text functions

| Function | Example | Result |
|----------|---------|--------|
| `EXACT(text1, text2)` | `=EXACT("Delhi", "delhi")` | FALSE (case-sensitive comparison) |
| `REPT(text, times)` | `=REPT("★", 4)` | ★★★★ |
| `CHAR(number)` | `=CHAR(10)` | a line break (use with Wrap Text) |
| `ISTEXT(value)` / `ISNUMBER(value)` | `=ISTEXT(A2)` | TRUE/FALSE |

---

## 10. Example: Create email IDs and employee codes

Open [`practice-data/employees.csv`](../practice-data/employees.csv)
(`A` Emp ID, `B` Full Name, `C` Department, `D` City, `E` Joining Date, `F` Monthly Salary).

Add these columns:

| Column | Heading | Formula in row 2 | Result for row 2 (E101, Anil Mehra, Sales) |
|--------|---------|------------------|---------------------------------------------|
| G | First Name | `=LEFT(B2, FIND(" ", B2) - 1)` | Anil |
| H | Last Name | `=MID(B2, FIND(" ", B2) + 1, 100)` | Mehra |
| I | Email | `=LOWER(G2&"."&H2)&"@company.com"` | anil.mehra@company.com |
| J | Initials | `=LEFT(G2, 1)&LEFT(H2, 1)` | AM |
| K | Emp Code | `=UPPER(LEFT(C2, 3))&"-"&A2` | SAL-E101 |
| L | ID Number | `=VALUE(MID(A2, 2, 3))` | 101 |
| M | Name Length | `=LEN(B2)` | 10 |

Fill all formulas down to row 16. Check a few: row 4 (Chetan Bhave, IT) should give `chetan.bhave@company.com`, `CB` and `IT-E103`.

> Notice that `UPPER(LEFT("IT", 3))` gives just `IT`; `LEFT` simply returns the whole text if it is shorter than the number you ask for.

---

## ✅ Summary

- Join text with `&` (add `" "` for spaces), `CONCAT` or `TEXTJOIN`.
- `LEFT` / `RIGHT` / `MID` extract text; combine with `FIND` / `SEARCH` and `LEN` for flexible splitting.
- `TRIM`, `PROPER`, `UPPER`, `LOWER`, `CLEAN` tidy messy data.
- `SUBSTITUTE` replaces by content; `REPLACE` replaces by position.
- Use `TEXT` to format numbers/dates inside text, and `VALUE` to turn text into numbers.

---

## 📝 Practice

1. In A1 type `   pRiYa    NAIR  `. Clean it to `Priya Nair` with one formula. *(`=PROPER(TRIM(A1))`)*
2. From `ORD-1025`, extract the number `1025` as a real number. *(`=VALUE(RIGHT(A1, 4))`)*
3. Turn the mobile number `98765 43210` into `9876543210`. *(`=SUBSTITUTE(A1, " ", "")`)*
4. Show only the last 4 digits of `9876543210` like this: `******3210`. *(`=REPT("*", 6)&RIGHT(A1, 4)`)*
5. In the employees file, create a "username" like `anil_e101` (first name in lower case + `_` + Emp ID in lower case).
   *(`=LOWER(LEFT(B2, FIND(" ", B2) - 1)&"_"&A2)`)*
6. Write a formula that shows `"Yes"` if a product name in A1 contains the word "board" (any case), otherwise `"No"`.
   *(`=IF(ISNUMBER(SEARCH("board", A1)), "Yes", "No")`)*

---

[⬅️ Previous: Logical Functions](05-logical-functions.md) | [🏠 Home](../README.md) | [Next: Date & Time Functions ➡️](07-date-and-time-functions.md)
