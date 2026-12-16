Below is a student-friendly, step-by-step guide to completing the **Sales Performance Analysis assignment**. It explains the IF() function using the business scenario and guides students through both calculations.

## **Excel Assignment – Sales Performance Analysis**

Beginner Level

Practical Exercise

30–45 Minutes

**What you will learn:**

- Using the IF() function.
- Applying logical conditions (greater than or equal to).
- Performing conditional calculations.
- Copying formulas using the Fill Handle.
- Applying Conditional Formatting.

## **Step 1: Create the Sales Performance Table**

Open Microsoft Excel and create a blank worksheet.

Enter the following column headings starting from cell A1.

| Cell | Heading            |
| ---- | ------------------ |
| A1   | Sales Executive    |
| B1   | Target Sales       |
| C1   | Actual Sales       |
| D1   | Performance Status |
| E1   | Sales Bonus        |

Now enter the sales data in rows 2 to 11.

**Important:** Enter only the first three columns initially. Columns D and E will be calculated using formulas.

## **Step 2: Understand the IF() Function**

Before starting the calculations, let's understand the IF() function.

**Syntax:**

```
=IF(logical_test, value_if_true, value_if_false)
```

The IF() function checks a condition and returns one result if the condition is TRUE and another result if it is FALSE.

For example:

```
=IF(100>=80,"Pass","Fail")
```

Result: `Pass`

Why? Because 100 is greater than 80, so the condition is TRUE.

The same concept will be used to evaluate sales performance.

## **Step 3: Calculate Performance Status**

**Business Rule:**

- If Actual Sales are greater than or equal to Target Sales → "Achieved".
- Otherwise → "Not Achieved".

Let's consider Ahmed:

| Particulars  | Amount  |
| ------------ | ------- |
| Target Sales | ₹80,000 |
| Actual Sales | ₹95,000 |

Since Ahmed's actual sales are greater than his target, his status should be **Achieved**.

**Excel Formula:**

Click cell D2 and enter:

```
=IF(C2>=B2,"Achieved","Not Achieved")
```

Press Enter.

Expected Result: Achieved

**Understanding the formula:**

- `C2>=B2` checks whether Actual Sales are greater than or equal to Target Sales.
- `"Achieved"` is displayed if the condition is TRUE.
- `"Not Achieved"` is displayed if the condition is FALSE.

**Now copy the formula to the remaining rows:**

1. Select cell D2.
2. Move your cursor to the small square at the bottom-right corner of the cell.
3. When the cursor changes to a small plus (+), drag it down to D11.

This is called the **Fill Handle**.

Excel will automatically adjust the cell references for each row.

## **Step 4: Calculate Sales Bonus**

Now let's calculate the bonus payable to each sales executive.

**Business Rule:**

- If Actual Sales are greater than or equal to Target Sales → 5% bonus on Actual Sales.
- Otherwise → ₹0 bonus.

Let's consider Ahmed again:

- Actual Sales = ₹95,000
- Bonus Percentage = 5%
- Bonus = ₹95,000 × 5% = ₹4,750

**Excel Formula:**

Click cell E2 and enter:

```
=IF(C2>=B2,C2*5%,0)
```

Press Enter.

Expected Result: ₹4,750

**Understanding the formula:**

- `C2>=B2` checks whether the sales target has been achieved.
- `C2*5%` calculates 5% of actual sales if TRUE.
- `0` returns zero bonus if FALSE.

Now use the Fill Handle to copy the formula from E2 down to E11.

## **Step 5: Check Your Calculations**

After applying both formulas, your worksheet should produce the following results.

| Sales Executive | Status       | Sales Bonus |
| --------------- | ------------ | ----------- |
| Ahmed           | Achieved     | ₹4,750      |
| Fatima          | Not Achieved | ₹0          |
| John            | Achieved     | ₹3,750      |
| Sara            | Achieved     | ₹7,250      |
| David           | Not Achieved | ₹0          |
| Ayesha          | Achieved     | ₹5,750      |
| Peter           | Achieved     | ₹4,500      |
| Zain            | Not Achieved | ₹0          |
| Maria           | Achieved     | ₹6,250      |
| Ali             | Achieved     | ₹5,250      |

These are reference results for checking your formulas.

## **Step 6: Apply Professional Formatting**

Your final worksheet should look neat and professional.

Apply the following formatting:

1. Make all column headings bold.
2. Apply a suitable background colour to the heading row.
3. Format Target Sales, Actual Sales and Sales Bonus as Indian currency (₹).
4. Apply borders to the entire dataset.
5. Adjust column widths so all headings and values are visible.
6. Align numerical values appropriately.

### **Apply Conditional Formatting**

We want to visually distinguish employees who achieved their targets from those who did not.

Follow these steps:

1. Select cells D2 to D11.
2. Go to **Home → Conditional Formatting**.
3. Choose **Highlight Cells Rules → Text That Contains**.
4. Enter `Achieved`.
5. Select a green formatting style and click OK.

Repeat the process for `Not Achieved` and select a red formatting style.

Note: If the red rule also highlights Achieved cells, use a formula-based conditional formatting rule or adjust the text matching rule to match the complete status.

## **Step 7: Formula Reference Sheet**

Keep this table handy while completing the assignment.

| Cell | Purpose            | Formula                                 |
| ---- | ------------------ | --------------------------------------- |
| D2   | Performance Status | `=IF(C2>=B2,"Achieved","Not Achieved")` |
| E2   | Sales Bonus        | `=IF(C2>=B2,C2*5%,0)`                   |

Remember to copy both formulas down to row 11.
