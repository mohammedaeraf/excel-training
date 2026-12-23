# 📘 Excel Tutorial: VLOOKUP() Function
## Practical Example – Product Inventory & Invoice Preparation

### 1. Introduction

VLOOKUP is an Excel function used to search for information in a table and retrieve related information automatically.

For example:

Imagine you own a stationery shop. You maintain a Product Inventory containing:
- Product ID
- Product Name
- Category
- Unit Price

When a customer purchases products, you prepare an invoice.

Instead of manually entering the product name and price every time, you can use **VLOOKUP()** to retrieve them automatically using the Product ID.

This saves time and reduces manual errors.

---

## 2. Understanding VLOOKUP

VLOOKUP stands for **Vertical Lookup**.

It searches for a value in the first column of a table and retrieves information from another column in the same row.

### Syntax

`=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`

Let's understand the arguments:

| Argument | Description |
|---|---|
| lookup_value | The value you want to search for. |
| table_array | The range containing the reference data. |
| col_index_num | The column number from which you want to retrieve information. |
| range_lookup | FALSE for an exact match; TRUE for an approximate match. |

**For beginners, we will use FALSE because we want an exact match.**

---

## 3. Step 1: Create a Product Inventory Table

Open Excel and enter the following data starting from cell A1.

### Product Inventory (Reference Table)

| Product ID | Product Name | Category | Unit Price |
|---|---|---|---:|
| P101 | Notebook | Stationery | 50 |
| P102 | Pen | Stationery | 10 |
| P103 | Pencil | Stationery | 5 |
| P104 | School Bag | Accessories | 750 |
| P105 | Water Bottle | Accessories | 250 |
| P106 | Calculator | Electronics | 450 |
| P107 | Geometry Box | Stationery | 120 |
| P108 | USB Drive | Electronics | 600 |

This table contains the details of all products available in the shop.

**Lookup Range:** `A2:D9`

This is our reference table.

---

## 4. Step 2: Create a Basic Invoice Table

Below the Product Inventory, create another table starting from cell A12.

### Sales Invoice

| Product ID | Product Name | Quantity | Unit Price | Total Amount |
|---|---|---:|---:|---:|
| P101 | | 3 | | |
| P104 | | 2 | | |
| P102 | | 5 | | |
| P106 | | 1 | | |
| P105 | | 2 | | |

In this invoice:
- Product ID is entered manually.
- Product Name is retrieved using VLOOKUP.
- Quantity is entered manually.
- Unit Price is retrieved using VLOOKUP.
- Total Amount is calculated using multiplication.

---

## 5. Step 3: Retrieve Product Name Using VLOOKUP

We want Excel to automatically display the Product Name based on the Product ID.

**Instructions:**

1. Click cell B13 (Product Name for the first invoice item).
2. Enter the following formula:

`=VLOOKUP(A13,$A$2:$D$9,2,FALSE)`

3. Press Enter.

**Understanding the formula:**

| Formula Part | Meaning |
|---|---|
| A13 | Product ID to search for |
| $A$2:$D$9 | Product Inventory lookup range |
| 2 | Return the value from the second column (Product Name) |
| FALSE | Find an exact match |

Excel will display **Notebook** because P101 corresponds to Notebook.

---

## 6. Step 4: Retrieve Unit Price Using VLOOKUP

Now we want Excel to automatically retrieve the Unit Price.

1. Click cell D13.
2. Enter the following formula:

`=VLOOKUP(A13,$A$2:$D$9,4,FALSE)`

3. Press Enter.

Excel will display ₹50 because the unit price of Notebook is ₹50.

---

## 7. Step 5: Calculate Total Amount

We can calculate the total amount by multiplying Quantity by Unit Price.

1. Click cell E13.
2. Enter the following formula:

`=C13*D13`

3. Press Enter.

For Notebook:

Quantity = 3

Unit Price = ₹50

Total Amount = 3 × 50 = ₹150

---

## 8. Step 6: Copy the Formulas Down

Now we need to apply the formulas to the remaining invoice items.

1. Select cell B13.
2. Drag the Fill Handle down to B17.
3. Repeat the same for D13:D17 and E13:E17.

Excel will automatically retrieve the product names, unit prices and calculate the total amounts.

Remember that `$A$2:$D$9` is an absolute cell reference, so the lookup range will remain fixed when copying formulas.

---

## 9. Step 7: Calculate the Invoice Grand Total

To calculate the total invoice amount:

1. Click cell D18.
2. Enter the label **Grand Total**.
3. Click cell E18.
4. Enter the formula:

`=SUM(E13:E17)`

Excel will calculate the total amount payable by the customer.

---

## 10. Expected Invoice Results

After completing all the steps, your invoice should look like this:

| Product ID | Product Name | Quantity | Unit Price | Total Amount |
|---|---|---:|---:|---:|
| P101 | Notebook | 3 | ₹50 | ₹150 |
| P104 | School Bag | 2 | ₹750 | ₹1,500 |
| P102 | Pen | 5 | ₹10 | ₹50 |
| P106 | Calculator | 1 | ₹450 | ₹450 |
| P105 | Water Bottle | 2 | ₹250 | ₹500 |
| | | | **Grand Total** | **₹2,650** |

---

## 11. Important Points to Remember

1. VLOOKUP searches for information vertically in a table.
2. The lookup value must be present in the first column of the lookup range.
3. Column Index Number determines which column's information will be returned.
4. Use FALSE when you need an exact match.
5. Use `$` signs to fix the lookup range.
6. VLOOKUP does not automatically calculate totals; use arithmetic formulas for calculations.
7. If a Product ID is not found, Excel may display `#N/A`.

### Bonus Tip: Handle Missing Product IDs

You can use IFERROR() along with VLOOKUP() to display a friendly message if a product is not found.

Example:

`=IFERROR(VLOOKUP(A13,$A$2:$D$9,2,FALSE),"Product Not Found")`

---

## 12. Practical Exercises

Try completing the following exercises independently.

### Exercise A: Basic VLOOKUP

1. Add a new product P109 – Eraser – Stationery – ₹5 to the Product Inventory.
2. Add P109 to the invoice.
3. Use VLOOKUP to retrieve its Product Name.
4. Use VLOOKUP to retrieve its Unit Price.

### Exercise B: Invoice Preparation

1. Change the quantity of Notebook to 5.
2. Change the quantity of School Bag to 3.
3. Add P107 – Geometry Box – to the invoice with quantity 2.
4. Calculate the new line totals.
5. Calculate the revised Grand Total.

### Exercise C: Understanding VLOOKUP

Answer the following questions:

1. What does VLOOKUP stand for?
2. What is the purpose of the lookup_value?
3. What does the number 2 represent in the formula?
4. Why do we use FALSE?
5. Why do we use `$` signs in the lookup range?
6. What happens when a Product ID does not exist in the Product Inventory?

---

## 13. Conclusion

VLOOKUP is a very useful Excel function for retrieving information from reference tables.

It is commonly used in:
- Product inventory management.
- Invoice preparation.
- Employee records.
- Customer databases.
- Student records.
- Sales and purchase reports.

By combining VLOOKUP with basic mathematical formulas, we can automate many everyday business activities.

**Keep practising and explore how Excel can simplify your daily work!**