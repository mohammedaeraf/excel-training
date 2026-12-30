# Excel Tutorial: Data Validation

**Topic:** Controlling and Restricting Data Entry in Excel  
**Difficulty:** Beginner  
**Objective:** Learn how to control what users can enter into Excel cells using Data Validation.

## 1. What is Data Validation?

Data Validation is an Excel feature that allows us to control the type of information users can enter into a cell.

It helps prevent incorrect or unwanted data entry.

### Real-life examples

- Allow users to select a department from a dropdown list.
- Restrict the number of leave days to between 1 and 10.
- Allow dates only within a specific period.
- Ensure Employee IDs contain exactly four characters.
- Prevent users from entering an end date earlier than the start date.

## 2. Where Can You Find Data Validation?

Follow these steps:

1. Select the cell or range of cells.
2. Go to the **Data** tab.
3. Click **Data Validation**.
4. Select Data Validation from the dropdown menu.
5. Configure the required validation rules.

You will see a dialog box containing three tabs:

- Settings
- Input Message
- Error Alert

## 3. Sample Employee Leave Data

Enter the following data in Excel starting from Cell A1.

| Employee ID | Employee Name | Department | Leave Type | From Date | To Date | Days | Status |
|---|---|---|---|---|---|---:|---|
| E101 | Ahmed | IT | Casual Leave | 05-Jan-2027 | 06-Jan-2027 | 2 | Pending |
| E102 | Fatima | HR | Sick Leave | 08-Jan-2027 | 08-Jan-2027 | 1 | Approved |
| E103 | John | Finance | Earned Leave | 10-Jan-2027 | 12-Jan-2027 | 3 | Pending |
| E104 | Sara | Marketing | Casual Leave | 15-Jan-2027 | 16-Jan-2027 | 2 | Rejected |
| E105 | David | IT | Sick Leave | 18-Jan-2027 | 19-Jan-2027 | 2 | Approved |
| E106 | Ayesha | HR | Earned Leave | 20-Jan-2027 | 22-Jan-2027 | 3 | Pending |
| E107 | Peter | Finance | Casual Leave | 25-Jan-2027 | 25-Jan-2027 | 1 | Approved |
| E108 | Zain | Marketing | Sick Leave | 27-Jan-2027 | 28-Jan-2027 | 2 | Pending |

We will use this dataset to demonstrate different types of Data Validation.

---

## 4. List Validation – Creating a Dropdown List

A dropdown list allows users to select an option instead of typing it manually.

### Example 1: Department Dropdown

Suppose employees can belong to only four departments:

- IT
- HR
- Finance
- Marketing

**Steps:**

1. Select cells `C2:C20`.
2. Go to Data → Data Validation.
3. Under Allow, select **List**.
4. In the Source field, enter:

```text
IT,HR,Finance,Marketing
```

5. Ensure In-cell dropdown is enabled.
6. Click OK.

**Result:** Each selected cell will display a dropdown arrow. Users can select a department from the available options.

### Example 2: Leave Type Dropdown

Create another dropdown for Leave Type.

1. Select `D2:D20`.
2. Open Data Validation.
3. Select Allow: List.
4. Enter the following in Source:

```text
Casual Leave,Sick Leave,Earned Leave
```

5. Click OK.

**Result:** Users can select only one of the three leave types from the dropdown.

### Example 3: Status Dropdown

Apply List validation to `H2:H20`.

Source:

```text
Pending,Approved,Rejected
```

This ensures that users enter only the permitted status values.

---

## 5. Whole Number Validation

Whole Number validation allows us to restrict entries to integers within a specified range.

### Example: Number of Leave Days

Suppose employees can apply for a minimum of 1 day and a maximum of 10 days of leave.

**Steps:**

1. Select `G2:G20`.
2. Go to Data → Data Validation.
3. Under Allow, select **Whole Number**.
4. Under Data, select **between**.
5. Enter:
   - Minimum: `1`
   - Maximum: `10`
6. Click OK.

**Try entering the following values:**

| Value | Expected Result |
|---:|---|
| 0 | Not Allowed |
| 1 | Allowed |
| 5 | Allowed |
| 10 | Allowed |
| 11 | Not Allowed |
| 2.5 | Not Allowed |

Excel will reject values that do not meet the specified conditions.

---

## 6. Decimal Validation

Decimal validation allows users to enter numbers containing decimal places within a specified range.

### Example: Salary Entry

Suppose an employee's salary must be between ₹10,000 and ₹1,00,000.

**Steps:**

1. Select the salary entry cells.
2. Open Data Validation.
3. Under Allow, select **Decimal**.
4. Under Data, select **between**.
5. Enter:
   - Minimum: `10000`
   - Maximum: `100000`
6. Click OK.

**Result:** Only decimal or whole-number values within the specified range will be accepted.

---

## 7. Date Validation

Date validation allows users to enter dates within a specified period.

### Example: Leave Dates

Suppose employees can apply for leave only during January 2027.

**Steps:**

1. Select `E2:F20`.
2. Open Data Validation.
3. Under Allow, select **Date**.
4. Under Data, select **between**.
5. Enter:
   - Start Date: `01-01-2027`
   - End Date: `31-01-2027`
6. Click OK.

**Result:** Dates outside January 2027 will be rejected.

---

## 8. Text Length Validation

Text Length validation allows us to restrict the number of characters entered into a cell.

### Example: Employee ID

Suppose every Employee ID must contain exactly four characters, such as E101.

**Steps:**

1. Select `A2:A20`.
2. Open Data Validation.
3. Under Allow, select **Text Length**.
4. Under Data, select **equal to**.
5. Enter `4`.
6. Click OK.

**Try entering:**

| Entry | Expected Result |
|---|---|
| E10 | Not Allowed |
| E101 | Allowed |
| E1011 | Not Allowed |

---

## 9. Custom Validation Using Formulas

Custom validation allows us to create our own rules using Excel formulas.

### Example: To Date Must Not Be Earlier Than From Date

Suppose the employee's To Date must always be on or after the From Date.

**Steps:**

1. Select `F2:F20`.
2. Open Data Validation.
3. Under Allow, select **Custom**.
4. Enter the following formula:

```excel
=F2>=E2
```

5. Click OK.

**How does this formula work?**

- `F2` represents the To Date.
- `E2` represents the From Date.
- `>=` means greater than or equal to.

The formula checks whether the To Date is on or after the From Date.

**Example:**

| From Date | To Date | Result |
|---|---|---|
| 05-Jan-2027 | 06-Jan-2027 | Allowed |
| 08-Jan-2027 | 08-Jan-2027 | Allowed |
| 10-Jan-2027 | 09-Jan-2027 | Not Allowed |

**Important:** When applying custom validation to a range, the formula should refer to the first row of the selected range. Excel adjusts the references for subsequent rows automatically.

---

## 10. Input Message

Input Message displays a helpful instruction whenever a user selects a cell.

### Example: Employee ID

1. Select `A2:A20`.
2. Open Data Validation.
3. Click the **Input Message** tab.
4. Enable Show input message when cell is selected.
5. Enter:

**Title:** Employee ID

**Input Message:** Please enter an Employee ID containing exactly four characters, e.g. E101.

6. Click OK.

**Result:** When users select an Employee ID cell, Excel displays the instruction.

---

## 11. Error Alert

Error Alert displays a warning when a user enters data that does not satisfy the validation rule.

### Example: Leave Days

1. Select `G2:G20`.
2. Open Data Validation.
3. Click the **Error Alert** tab.
4. Enable Show error alert after invalid data is entered.
5. Enter:

**Style:** Stop

**Title:** Invalid Leave Days

**Error Message:** Please enter leave days between 1 and 10.

6. Click OK.

Now try entering 15 in a validated cell.

Excel will display an error message and prevent the invalid entry.

### Types of Error Alerts

| Alert Type | Description |
|---|---|
| Stop | Prevents the user from entering invalid data |
| Warning | Warns the user but allows them to continue |
| Information | Displays information but allows the user to continue |

---

## 12. Circle Invalid Data

Excel also provides a feature to identify existing data that does not satisfy the applied validation rules.

**Steps:**

1. Go to the Data tab.
2. Click the Data Validation dropdown.
3. Select **Circle Invalid Data**.

Excel will highlight invalid entries with circles.

This is particularly useful when working with existing datasets that may contain incorrect values.

To remove the circles, select **Clear Validation Circles** from the same menu.

---

## 13. Removing Data Validation

To remove validation rules from cells:

1. Select the cells.
2. Go to Data → Data Validation.
3. Click **Clear All**.
4. Click OK.

The validation rules will be removed from the selected cells.

---

## 14. Practice Exercises

Create the following validations independently using the Employee Leave Application dataset.

| No. | Column | Requirement | Validation Type |
|---:|---|---|---|
| 1 | Department | IT, HR, Finance, Marketing | List |
| 2 | Leave Type | Casual, Sick, Earned Leave | List |
| 3 | Status | Pending, Approved, Rejected | List |
| 4 | Days | Between 1 and 15 | Whole Number |
| 5 | Employee ID | Exactly 4 characters | Text Length |
| 6 | From Date | January 2027 only | Date |
| 7 | To Date | January 2027 only | Date |
| 8 | To Date | Must not be earlier than From Date | Custom |

### Challenge Exercises

1. Create a dropdown list for Gender with Male and Female as options.
2. Restrict Age to values between 18 and 60.
3. Allow working hours only between 9:00 AM and 6:00 PM using Time validation.
4. Create a custom validation rule to prevent duplicate Employee IDs.

**Hint for Exercise 4:**

If Employee IDs are entered in A2:A20, select that range and use Custom validation with:

```excel
=COUNTIF($A$2:$A$20,A2)=1
```

This checks that the entered Employee ID appears only once in the selected range.

---

## 15. Quick Revision

| Validation Type | Example |
|---|---|
| List | Department dropdown |
| Whole Number | Leave days between 1 and 10 |
| Decimal | Salary between ₹10,000 and ₹1,00,000 |
| Date | Dates within January 2027 |
| Time | Working hours between 9 AM and 6 PM |
| Text Length | Employee ID exactly 4 characters |
| Custom | To Date must be on or after From Date |

**Conclusion:** Data Validation helps maintain accuracy, consistency and reliability in Excel worksheets. It is particularly useful when creating forms, attendance sheets, employee records, invoices and other data-entry systems.