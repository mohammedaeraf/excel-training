**Assignment 01: Create an Invoice with Discount & GST Calculation in Excel**.

The objective is to help students understand how Excel formulas can automate calculations in a real-world business invoice.

## **Assignment 01 – Excel Invoice Preparation**

Beginner Level

Practical Exercise

30–45 Minutes

**What you will learn:**

- Basic arithmetic operations in Excel.
- Cell references in formulas.
- SUM() function.
- Percentage calculations.
- Currency formatting and professional table design.

## **Step 1: Create the invoice table**

Open Excel and create a blank worksheet.

Enter the following column headings starting from cell A1.

| Cell | Heading          |
| ---- | ---------------- |
| A1   | Sr. No           |
| B1   | Item Name        |
| C1   | Unit Price       |
| D1   | Discount         |
| E1   | Discounted Price |
| F1   | Quantity         |
| G1   | Line Total       |

Now enter the four product records in rows 2 to 5.

## **Step 2: Calculate Discounted Price**

**Business Rule:**

Discounted Price = Unit Price − Discount

For the first product:

- Unit Price = ₹55,000
- Discount = ₹5,000
- Discounted Price = ₹50,000

**Excel Formula:**

Click cell E2 and enter:

```
=C2-D2
```

Press Enter.

You should get ₹50,000.

Now copy the formula from E2 down to E5 using the fill handle (small square at the bottom-right corner of the selected cell).

**Remember:** Excel automatically adjusts cell references when you copy formulas down.

## **Step 3: Calculate Line Total**

**Business Rule:**

Line Total = Discounted Price × Quantity

For the first product:

- Discounted Price = ₹50,000
- Quantity = 1
- Line Total = ₹50,000

**Excel Formula:**

Click cell G2 and enter:

```
=E2*F2
```

Press Enter and copy the formula down to G5.

Check the calculations:

| Product           | Discounted Price | Quantity | Line Total |
| ----------------- | ---------------- | -------- | ---------- |
| Dell Laptop       | 50,000           | 1        | 50,000     |
| HP Printer        | 10,000           | 2        | 20,000     |
| Logitech Keyboard | 1,000            | 3        | 3,000      |
| JBL Speaker       | 3,000            | 2        | 6,000      |

## **Step 4: Calculate Net Total**

Net Total is the sum of all Line Totals.

Click cell G6 and enter:

```
=SUM(G2:G5)
```

This adds all values from G2 to G5.

Expected Result: ₹79,000

**Learning point:** `SUM()` is an Excel function used to add multiple numbers or a range of cells.

## **Step 5: Calculate GST (18%)**

GST is calculated on the Net Total.

**Business Rule:**

GST = Net Total × 18%

Click cell G7 and enter:

```
=G6*18%
```

Expected Result: ₹14,220

**Alternative formula:**

```
=G6*0.18
```

Both formulas produce the same result.

## **Step 6: Calculate Grand Total**

Grand Total is the final amount payable by the customer.

**Business Rule:**

Grand Total = Net Total + GST

Click cell G8 and enter:

```
=G6+G7
```

Expected Result: ₹93,220

## **Step 7: Apply Professional Formatting**

Make your invoice look like a professional business document.

Apply the following formatting:

1. Make the column headings bold.
2. Apply a background colour to the heading row.
3. Apply borders to the entire invoice table.
4. Format Unit Price, Discount, Discounted Price and Line Total as Indian currency (₹).
5. Make Net Total, GST and Grand Total bold.
6. Highlight Grand Total with a suitable background colour.
7. Adjust column widths so that all text is visible.
8. Align numerical values appropriately.

## **8. Formula Reference Sheet**

Students can refer to this table while completing the assignment.

| Cell | Purpose          | Formula       |
| ---- | ---------------- | ------------- |
| E2   | Discounted Price | `=C2-D2`      |
| G2   | Line Total       | `=E2*F2`      |
| G6   | Net Total        | `=SUM(G2:G5)` |
| G7   | GST              | `=G6*18%`     |
| G8   | Grand Total      | `=G6+G7`      |

Remember to copy the formulas in E2 and G2 down to the remaining product rows.

## **9. Final Verification**

Before submitting your assignment, verify that your results match the following:

## **Expected Invoice Summary**

Net Total

**₹79,000**

GST (18%)

**₹14,220**

**Grand Total**

# **₹93,220**

All calculations verified

## **10. Submission Guidelines**

- Complete the invoice using Excel formulas.
- Do not manually type calculated values.
- Ensure that all formulas are working correctly.
- Apply the required formatting.
- Save the file as `Invoice_YourName.xlsx`.
- Share a screenshot of the completed invoice.
- If you need additional time, inform the trainer and specify how much extra time you require.
