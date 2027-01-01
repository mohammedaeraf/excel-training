# Microsoft Excel Assignment
## Data Consolidation Using Named Ranges and 3D Formulas

**Business Scenario:** Retail Store – Quarterly Sales Report  
**Difficulty:** Intermediate

### Learning Objectives

By completing this assignment, students will learn to:

- Organise data across multiple worksheets.
- Create and use Named Ranges.
- Consolidate data from multiple worksheets.
- Use 3D Formulas to calculate totals across worksheets.
- Prepare a quarterly sales summary.

---

## Part 1: Create Monthly Sales Worksheets

Create an Excel workbook with the following three worksheets:

1. Jan
2. Feb
3. Mar

Enter the following sales data in each worksheet.

### Worksheet 1: Jan

| Product | North | South | East | West |
|---|---:|---:|---:|---:|
| Laptop | 45000 | 38000 | 42000 | 35000 |
| Mobile | 30000 | 25000 | 28000 | 22000 |
| Keyboard | 12000 | 10000 | 9000 | 11000 |
| Monitor | 25000 | 22000 | 24000 | 20000 |
| Printer | 18000 | 15000 | 17000 | 14000 |

### Worksheet 2: Feb

| Product | North | South | East | West |
|---|---:|---:|---:|---:|
| Laptop | 50000 | 42000 | 46000 | 39000 |
| Mobile | 35000 | 28000 | 32000 | 25000 |
| Keyboard | 14000 | 11000 | 10000 | 12000 |
| Monitor | 28000 | 24000 | 26000 | 22000 |
| Printer | 20000 | 17000 | 19000 | 16000 |

### Worksheet 3: Mar

| Product | North | South | East | West |
|---|---:|---:|---:|---:|
| Laptop | 55000 | 48000 | 50000 | 42000 |
| Mobile | 38000 | 32000 | 35000 | 29000 |
| Keyboard | 15000 | 13000 | 12000 | 14000 |
| Monitor | 30000 | 27000 | 29000 | 25000 |
| Printer | 22000 | 19000 | 21000 | 18000 |

**Formatting Instructions:**

- Enter the headings in Row 1.
- Product names should be in Column A.
- Sales data should be in Columns B to E.
- Format all sales amounts as currency.
- Apply suitable borders and heading formatting.
- Keep the same structure in all three worksheets.

---

## Part 2: Consolidation Using Named Ranges

### Task 1: Create Named Ranges

Create named ranges for the sales data in each worksheet.

| Worksheet | Range | Named Range |
|---|---|---|
| Jan | B2:E6 | Jan_Sales |
| Feb | B2:E6 | Feb_Sales |
| Mar | B2:E6 | Mar_Sales |

**Steps to create a Named Range:**

1. Open the Jan worksheet.
2. Select cells B2:E6.
3. Click the Name Box (left of the Formula Bar).
4. Type `Jan_Sales`.
5. Press Enter.
6. Repeat for Feb and Mar using their respective names.

### Task 2: Calculate Quarterly Sales Using Named Ranges

Create a new worksheet named **Quarterly Summary**.

Enter the following formula to calculate total quarterly sales for the entire business:

```excel
=SUM(Jan_Sales,Feb_Sales,Mar_Sales)
```

The result should represent total sales across all products and regions for the three months.

### Task 3: Calculate Region-wise Quarterly Sales

In the Quarterly Summary worksheet, create the following table:

| Region | Quarterly Sales |
|---|---:|
| North | |
| South | |
| East | |
| West | |
| Grand Total | |

Use the following formulas:

North:

```excel
=SUM(Jan!B2:B6,Feb!B2:B6,Mar!B2:B6)
```

South: Use Column C from all three monthly worksheets.

East: Use Column D from all three monthly worksheets.

West: Use Column E from all three monthly worksheets.

Grand Total: Use SUM on the quarterly regional totals.

---

## Part 3: Consolidation Using 3D Formulas

A 3D Formula allows us to calculate values from the same cell or range across multiple worksheets.

### Task 4: Create a Quarterly Product Sales Summary

In the Quarterly Summary worksheet, create this table:

| Product | Jan | Feb | Mar | Quarterly Total |
|---|---:|---:|---:|---:|
| Laptop | | | | |
| Mobile | | | | |
| Keyboard | | | | |
| Monitor | | | | |
| Printer | | | | |
| Grand Total | | | | |

### Task 5: Calculate Quarterly Sales Using 3D SUM Formula

For Laptop, enter the following formula in the Quarterly Total column:

```excel
=SUM(Jan:Mar!B2:E2)
```

**Note:** This formula totals the sales for Laptop across all four regions and all three worksheets.

For the remaining products, use the corresponding rows.

For example:

- Mobile: `=SUM(Jan:Mar!B3:E3)`
- Keyboard: `=SUM(Jan:Mar!B4:E4)`
- Monitor: `=SUM(Jan:Mar!B5:E5)`
- Printer: `=SUM(Jan:Mar!B6:E6)`

### Task 6: Calculate Grand Totals

Calculate:

1. Total Jan sales.
2. Total Feb sales.
3. Total Mar sales.
4. Total quarterly sales.


