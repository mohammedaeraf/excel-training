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

Create the following table starting from cell A10.

**Salary Month: December 2026**

| Emp ID | Employee Name | Department | Designation | Email ID | Phone Number | Basic Salary | Working Days | Days Worked | Payable Salary |
|:---:|---|---|---|---|---|---:|---:|---:|---:|
| E101 | | | | | | | 26 | 25 | |
| E104 | | | | | | | 26 | 24 | |
| E102 | | | | | | | 26 | 26 | |
| E105 | | | | | | | 26 | 22 | |
| E103 | | | | | | | 26 | 26 | |

The Employee Name, Department, Designation, Email ID, Phone Number and Basic Salary columns must be populated using VLOOKUP.

The Payable Salary must be calculated using an Excel formula.

---

## 🧠 Tasks

### Task 1: Retrieve Employee Information using VLOOKUP

Use VLOOKUP to automatically populate the following columns in the Salary Slip Table:

1. Employee Name
2. Department
3. Designation
4. Email ID
5. Phone Number
6. Basic Salary

### Task 2: Calculate Payable Salary

Calculate the payable salary based on the number of days worked.

**Formula:**

Payable Salary = (Basic Salary / Working Days) × Days Worked

For example:

Arjun Mehta:
- Basic Salary = ₹45,000
- Working Days = 26
- Days Worked = 25

Payable Salary = (45,000 / 26) × 25

Payable Salary = ₹43,269.23

Use an Excel formula to calculate the payable salary automatically.

### Task 3: Apply Formatting

Format your Salary Slip Table as follows:

1. Apply bold formatting to column headings.
2. Format Basic Salary and Payable Salary as Indian Rupee currency.
3. Apply borders to all cells.
4. Adjust column widths appropriately.
5. Apply a suitable heading such as **Monthly Employee Salary Statement – December 2026**.

---

## 🪄 Step-by-Step Instructions

### Step 1: Retrieve Employee Name

Place your cursor in cell B11 and enter:

`=VLOOKUP(A11,$A$2:$G$6,2,FALSE)`

Explanation:
- A11 – Employee ID to search for.
- $A$2:$G$6 – Employee Master Table lookup range.
- 2 – Returns the Employee Name from the second column.
- FALSE – Looks for an exact match.

### Step 2: Retrieve Department

In cell C11, enter:

`=VLOOKUP(A11,$A$2:$G$6,3,FALSE)`

### Step 3: Retrieve Designation

In cell D11, enter:

`=VLOOKUP(A11,$A$2:$G$6,4,FALSE)`

### Step 4: Retrieve Email ID

In cell E11, enter:

`=VLOOKUP(A11,$A$2:$G$6,5,FALSE)`

### Step 5: Retrieve Phone Number

In cell F11, enter:

`=VLOOKUP(A11,$A$2:$G$6,6,FALSE)`

### Step 6: Retrieve Basic Salary

In cell G11, enter:

`=VLOOKUP(A11,$A$2:$G$6,7,FALSE)`

### Step 7: Calculate Payable Salary

In cell J11, enter:

`=(G11/H11)*I11`

This formula calculates the salary payable based on the actual number of days worked.

### Step 8: Copy Formulas Down

Use the Fill Handle to copy all formulas down to the remaining employee rows.

**Important:** Notice the `$` signs used in the lookup range. These are called Absolute Cell References. They ensure that the lookup range remains fixed when formulas are copied down.

---

## 📋 Expected Results

After completing the assignment, your Salary Slip Table should display the following results:

| Employee | Basic Salary | Days Worked | Payable Salary |
|---|---:|---:|---:|
| Arjun Mehta | ₹45,000 | 25 | ₹43,269.23 |
| Farah Sheikh | ₹48,000 | 24 | ₹44,307.69 |
| Bhavna Joshi | ₹52,000 | 26 | ₹52,000.00 |
| Imran Khan | ₹55,000 | 22 | ₹46,538.46 |
| Dinesh Kapoor | ₹60,000 | 26 | ₹60,000.00 |

---
