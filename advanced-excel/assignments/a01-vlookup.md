# 🧮 Assignment 01: VLOOKUP using Cell Range
## Employee Master & Monthly Salary Slip Preparation

### 🎯 Objective

Learn how to use the **VLOOKUP() function with a cell range** to retrieve employee information automatically from a Master Table and prepare monthly salary slips.

Students will also practise basic Excel formulas for calculating:
- Number of days worked.
- Payable salary.
- Salary deductions.
- Net salary payable.

---

## 📊 Scenario

You are working as an HR Executive in a company. The company maintains an Employee Master Table containing employee details and a separate Salary Slip Table for monthly salary processing.

Your task is to use VLOOKUP to retrieve employee information and calculate their monthly payable salary.

### 1️⃣ Employee Master Table (Reference Table)

Enter the following data in Excel starting from cell A1.

| Emp ID | Employee Name | Department | Designation | Email ID | Phone Number | Basic Salary |
|:---:|---|---|---|---|---|---:|
| E101 | Arjun Mehta | HR | HR Executive | arjun@example.com | 9876543210 | 45,000 |
| E102 | Bhavna Joshi | Finance | Accountant | bhavna@example.com | 9876543211 | 52,000 |
| E103 | Dinesh Kapoor | IT | Software Developer | dinesh@example.com | 9876543212 | 60,000 |
| E104 | Farah Sheikh | Marketing | Marketing Executive | farah@example.com | 9876543213 | 48,000 |
| E105 | Imran Khan | IT | System Administrator | imran@example.com | 9876543214 | 55,000 |

This table acts as your **Reference Table or Lookup Table**.

**Lookup Range:** `A2:G6`

### 2️⃣ Salary Slip Table (Main Table)

**Salary Month: December 2026**

| Emp ID | Employee Name | Basic Salary | Working Days | Days Worked | Payable Salary |
|:---:|---|---:|---:|---:|---:|
| E101 | | | 26 | 25 | |
| E104 | | | 26 | 24 | |
| E102 | | | 26 | 26 | |
| E105 | | | 26 | 22 | |
| E103 | | | 26 | 26 | |

### VLOOKUP Formulas

**Employee Name (B11):**

`=VLOOKUP(A11,$A$2:$G$6,2,FALSE)`

**Basic Salary (C11):**

`=VLOOKUP(A11,$A$2:$G$6,7,FALSE)`

### Payable Salary Formula

In cell F11, enter:

`=(C11/D11)*E11

This calculates the salary payable based on the number of days worked.

Copy all three formulas down to the remaining employee rows.

### Expected Results

| Employee | Basic Salary | Working Days | Days Worked | Payable Salary |
|---|---:|---:|---:|---:|
| Arjun Mehta | ₹45,000 | 26 | 25 | ₹43,269.23 |
| Farah Sheikh | ₹48,000 | 26 | 24 | ₹44,307.69 |
| Bhavna Joshi | ₹52,000 | 26 | 26 | ₹52,000.00 |
| Imran Khan | ₹55,000 | 26 | 22 | ₹46,538.46 |
| Dinesh Kapoor | ₹60,000 | 26 | 26 | ₹60,000.00 |
