# 📘 Excel Tutorial: SUMIF() Function

## 1. Introduction

The **SUMIF() function** in Excel is used to add numbers based on a specific condition.

For example:

A shop sells different products such as Notebook, Pen, Pencil and School Bag.

You want to calculate the total sales generated from Notebooks only.

Instead of manually selecting and adding the Notebook sales, you can use the SUMIF() function.

---

## 2. Syntax of SUMIF()

The syntax is:

`=SUMIF(range, criteria, sum_range)`

Let's understand the three arguments:

| Argument | Description |
|---|---|
| range | The cells where Excel checks the condition. |
| criteria | The condition that must be satisfied. |
| sum_range | The cells containing the numbers to be added. |

### Example

`=SUMIF(A2:A10,"Notebook",C2:C10)`

Explanation:
- A2:A10 – Checks the Product Name.
- "Notebook" – Selects only Notebook records.
- C2:C10 – Adds the corresponding sales amounts.

---

## 3. Practical Demonstration: Sales Report

Let's consider the following sales data.

### Sales Data

Enter the following data in Excel starting from cell A1.

| Date | Product Name | Sales Amount |
|---|---|---:|
| 01-Dec-2026 | Notebook | 500 |
| 02-Dec-2026 | Pen | 200 |
| 03-Dec-2026 | Pencil | 100 |
| 04-Dec-2026 | Notebook | 750 |
| 05-Dec-2026 | School Bag | 1500 |
| 06-Dec-2026 | Pen | 300 |
| 07-Dec-2026 | Notebook | 600 |
| 08-Dec-2026 | Pencil | 150 |
| 09-Dec-2026 | School Bag | 2000 |
| 10-Dec-2026 | Pen | 250 |

Our objective is to calculate the total sales for each product.

---

## 4. Example 1: Calculate Total Sales of Notebook

**Requirement:** Find the total sales amount generated from Notebook.

### Steps:

1. Click on an empty cell, for example E2.
2. Enter the following formula:

`=SUMIF(B2:B11,"Notebook",C2:C11)`

3. Press Enter.

### Explanation:

| Formula Part | Meaning |
|---|---|
| B2:B11 | Checks the Product Name column. |
| "Notebook" | Adds only Notebook sales. |
| C2:C11 | Adds the corresponding Sales Amount. |

**Result: ₹1,850**

Excel adds:
- ₹500
- ₹750
- ₹600

Total = ₹1,850

---

## 5. Example 2: Calculate Total Sales of Pen

To calculate the total sales of Pen, enter:

`=SUMIF(B2:B11,"Pen",C2:C11)`

**Result: ₹750**

Excel adds:
- ₹200
- ₹300
- ₹250

Total = ₹750

---

## 6. Example 4: Using Cell Reference as Criteria

Instead of typing the product name directly into the formula, we can use a cell reference.

Create the following summary table:

| Product Name | Total Sales |
|---|---:|
| Notebook | |
| Pen | |
| Pencil | |
| School Bag | |

Suppose the summary table starts from E1.

In cell F2, enter:

`=SUMIF($B$2:$B$11,E2,$C$2:$C$11)`

Copy the formula down to F5.

Excel will automatically calculate the total sales for each product.

**Why use `$` signs?**

They make the data ranges fixed when copying the formula to other cells.

---

## 7. Expected Results

Your summary table should look like this:

| Product Name | Total Sales |
|---|---:|
| Notebook | ₹1,850 |
| Pen | ₹750 |
| Pencil | ₹250 |
| School Bag | ₹3,500 |
| **Grand Total** | **₹6,350** |
