# Microsoft Excel – Lesson: Flash Fill

## 1. What is Flash Fill?

Flash Fill is a useful feature in Microsoft Excel that automatically fills data by recognising a pattern from examples entered by the user.

It helps us combine, separate, rearrange or reformat data without writing formulas.

**Example:**

Suppose we have First Name and Last Name in separate columns.

| First Name | Last Name |
|---|---|
| Ahmed | Khan |
| Fatima | Sheikh |
| John | Mathew |

We want to combine them into a Full Name column.

Instead of manually typing every name, we can use Flash Fill.

**Shortcut:** `Ctrl + E`

**Menu:** Data → Flash Fill

---

## 2. Sample Dataset

Enter the following employee records in Excel starting from Cell A1.

| Employee ID | First Name | Last Name |
|---|---|---|
| E101 | Ahmed | Khan |
| E102 | Fatima | Sheikh |
| E103 | John | Mathew |
| E104 | Sara | Joseph |
| E105 | David | DSouza |
| E106 | Ayesha | Rahman |
| E107 | Peter | Fernandes |
| E108 | Zain | Ahmed |
| E109 | Grace | Thomas |
| E110 | Imran | Ali |
| E111 | Omar | Abdullah |
| E112 | Maria | Dias |
| E113 | Daniel | Wilson |
| E114 | Sana | Patel |
| E115 | Rahul | Sharma |
| E116 | Noor | Hussain |
| E117 | Kevin | Martins |
| E118 | Anaya | Verma |
| E119 | Yusuf | Ibrahim |
| E120 | Emily | Robertson |

We will use this dataset to demonstrate different Flash Fill operations.

---

## 3. Demonstration 1: Combine First Name and Last Name

**Objective:** Create a Full Name column.

Steps:

1. Create a new column D named Full Name.
2. In D2, manually type `Ahmed Khan`.
3. Move to D3.
4. Press `Ctrl + E`.

Excel identifies the pattern and fills the remaining employee names.

**Expected Result:**

| Full Name |
|---|
| Ahmed Khan |
| Fatima Sheikh |
| John Mathew |
| Sara Joseph |
| David DSouza |
| Ayesha Rahman |
| Peter Fernandes |
| Zain Ahmed |
| Grace Thomas |
| Imran Ali |

---

## 4. Demonstration 2: Extract First Name

**Objective:** Extract only the first name from the Full Name column.

Steps:

1. Create a new column E named First Name Only.
2. In E2, type `Ahmed`.
3. Press `Ctrl + E`.

Excel automatically extracts the first name from the remaining records.

---

## 5. Demonstration 3: Generate Email IDs

**Objective:** Create email addresses using employee names.

Steps:

1. Create a new column F named Email ID.
2. In F2, type `ahmed.khan@company.com`.
3. Press `Ctrl + E`.

Excel recognises the pattern and generates email addresses for the remaining employees.

**Expected examples:**

- fatima.sheikh@company.com
- john.mathew@company.com
- sara.joseph@company.com
- david.dsouza@company.com

---

## 6. Demonstration 4: Extract Employee ID Number

**Objective:** Extract only the numeric portion of the Employee ID.

Steps:

1. Create a new column G named ID Number.
2. In G2, type `101`.
3. Press `Ctrl + E`.

**Expected Result:**

| Employee ID | ID Number |
|---|---:|
| E101 | 101 |
| E102 | 102 |
| E103 | 103 |
| E104 | 104 |
| E105 | 105 |

---

## 7. Demonstration 5: Convert Names to Uppercase

**Objective:** Convert employee names into uppercase.

Steps:

1. Create a new column H named Uppercase Name.
2. In H2, type `AHMED KHAN`.
3. Press `Ctrl + E`.

Excel applies the same uppercase pattern to the remaining employee names.

**Expected examples:**

- FATIMA SHEIKH
- JOHN MATHEW
- SARA JOSEPH
- DAVID DSOUZA

---

## 8. Demonstration 6: Create Initials

**Objective:** Generate initials using the first letters of First Name and Last Name.

Steps:

1. Create a new column I named Initials.
2. In I2, type `AK`.
3. Press `Ctrl + E`.

**Expected Result:**

| Full Name | Initials |
|---|---|
| Ahmed Khan | AK |
| Fatima Sheikh | FS |
| John Mathew | JM |
| Sara Joseph | SJ |
| David DSouza | DD |

---

## 9. Additional Flash Fill Practice

Try completing the following tasks independently.

1. Generate email usernames without the domain name. Example: `ahmed.khan`.
2. Extract only the last names.
3. Convert full names into lowercase.
4. Rearrange names into the format `Khan, Ahmed`.
5. Generate employee IDs without the letter E.
6. Create initials in lowercase.
7. Generate names in the format `AHMED - KHAN`.

---

## 10. Important Points to Remember

- Flash Fill identifies patterns from examples entered by the user.
- The shortcut is `Ctrl + E`.
- Flash Fill is available under Data → Flash Fill.
- It can combine, separate, rearrange and reformat data.
- Flash Fill does not create formulas.
- Flash Fill results are static values.
- If the original data changes, Flash Fill results do not automatically update.
- Always verify the generated results, especially when source data has inconsistent formats.

---

## 11. Flash Fill vs Formulas

| Flash Fill | Excel Formulas |
|---|---|
| Recognises patterns automatically. | Uses predefined expressions. |
| Does not require writing formulas. | Requires writing formulas. |
| Produces static values. | Results can update when source data changes. |
| Useful for quick data transformations. | Useful for dynamic calculations and transformations. |

**Conclusion:** Flash Fill is a time-saving Excel feature that makes data cleaning and formatting easier, especially when working with names, email addresses, employee IDs and other text-based information.