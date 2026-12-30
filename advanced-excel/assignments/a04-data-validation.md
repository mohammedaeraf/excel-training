# Excel Assignment: Data Validation
## Lubricant Sales – Rwanda

**Topic:** Data Validation in Microsoft Excel  
**Difficulty:** Beginner to Intermediate  
**Business Scenario:** Lubricant Distribution and Sales Company, Rwanda

## Objective

You are working as a Sales Administrator for a lubricant distribution company operating in Kigali and other cities of Rwanda.

The company wants to maintain accurate sales records by restricting incorrect data entry.

Your task is to create an Excel Sales Entry System using different Data Validation features.

You will learn to:

- Create dropdown lists for products, cities and sales representatives.
- Restrict quantities and selling prices.
- Apply Date and Text Length validation.
- Prevent duplicate invoice numbers.
- Configure Input Messages and Error Alerts.

---

## Part 1: Lubricant Sales Data

Create a worksheet named **Lubricant Sales**.

Enter the following sample sales records starting from Cell A1.

| Invoice No. | Sales Date | Customer Name | City | Product | Quantity | Unit Price (RWF) | Sales Representative | Payment Status |
|---|---|---|---|---|---:|---:|---|---|
| INV001 | 01-Dec-2026 | ABC Motors | Kigali | Engine Oil 5W-30 | 10 | 25000 | Jean | Paid |
| INV002 | 02-Dec-2026 | Kigali Auto Ltd | Kigali | Engine Oil 10W-40 | 15 | 22000 | Grace | Pending |
| INV003 | 03-Dec-2026 | Huye Transport | Huye | Gear Oil 80W-90 | 8 | 18000 | Peter | Paid |
| INV004 | 04-Dec-2026 | Musanze Garage | Musanze | Hydraulic Oil | 12 | 30000 | Jean | Partial |
| INV005 | 05-Dec-2026 | Rubavu Motors | Rubavu | Engine Oil 5W-30 | 20 | 25000 | Grace | Paid |
| INV006 | 06-Dec-2026 | Muhanga Auto | Muhanga | Brake Fluid | 10 | 12000 | Peter | Pending |
| INV007 | 07-Dec-2026 | Nyagatare Transport | Nyagatare | Gear Oil 80W-90 | 14 | 18000 | Jean | Paid |
| INV008 | 08-Dec-2026 | Kigali Fleet Services | Kigali | Hydraulic Oil | 6 | 30000 | Grace | Pending |

You may add more sales records for testing.

### Task 1: Invoice Number Validation

Every invoice number must contain exactly 6 characters, for example INV001.

- Select the Invoice No. column.
- Apply Text Length validation.
- Condition: Equal to.
- Length: 6.

Configure an Input Message:

**Title:** Invoice Number

**Message:** Enter a six-character invoice number, e.g. INV001.

### Task 2: Sales Date Validation

The company wants to maintain sales records for December 2026.

- Select the Sales Date column.
- Apply Date validation.
- Condition: Between.
- Start Date: 01-Dec-2026.
- End Date: 31-Dec-2026.

Entries outside this period should be rejected.

### Task 3: City Dropdown

The company operates in the following cities of Rwanda:

- Kigali
- Huye
- Musanze
- Rubavu
- Muhanga
- Nyagatare
- Rusizi
- Rwamagana

Apply List validation to the City column.

Source:

```text
Kigali,Huye,Musanze,Rubavu,Muhanga,Nyagatare,Rusizi,Rwamagana
```

Users should select a city from the dropdown instead of typing it manually.

### Task 4: Product Dropdown

Create a dropdown list for the following lubricant products:

- Engine Oil 5W-30
- Engine Oil 10W-40
- Gear Oil 80W-90
- Hydraulic Oil
- Brake Fluid
- Transmission Oil
- Grease

Apply List validation to the Product column.

Source:

```text
Engine Oil 5W-30,Engine Oil 10W-40,Gear Oil 80W-90,Hydraulic Oil,Brake Fluid,Transmission Oil,Grease
```

### Task 5: Quantity Validation

The company does not accept sales quantities below 1 or above 500 units in a single invoice line.

- Select the Quantity column.
- Apply Whole Number validation.
- Condition: Between.
- Minimum: 1.
- Maximum: 500.

Configure an Error Alert:

**Title:** Invalid Quantity

**Message:** Please enter a quantity between 1 and 500.

### Task 6: Unit Price Validation

The selling price must be between RWF 5,000 and RWF 200,000.

- Select the Unit Price column.
- Apply Decimal validation.
- Condition: Between.
- Minimum: 5000.
- Maximum: 200000.

Use RWF as the currency format for the column.

### Task 7: Sales Representative Dropdown

The company has the following sales representatives:

- Jean
- Grace
- Peter
- Emmanuel
- Alice

Apply List validation to the Sales Representative column.

Source:

```text
Jean,Grace,Peter,Emmanuel,Alice
```

### Task 8: Payment Status Dropdown

Create a dropdown list with the following payment statuses:

- Paid
- Pending
- Partial

Apply List validation to the Payment Status column.

Source:

```text
Paid,Pending,Partial
```

---

## Part 2: Input Messages and Error Alerts

### Task 9: Configure Input Messages

Configure suitable Input Messages for the following columns:

| Column | Title | Input Message |
|---|---|---|
| Invoice No. | Invoice Number | Enter a unique invoice number, e.g. INV009. |
| City | Sales City | Select the city where the sale took place. |
| Product | Lubricant Product | Select a product from the dropdown list. |
| Quantity | Sales Quantity | Enter a quantity between 1 and 500. |
| Unit Price | Selling Price | Enter the unit selling price in RWF. |

### Task 10: Configure Error Alerts

Configure Error Alerts for the following:

| Column | Error Alert Title | Error Message |
|---|---|---|
| Quantity | Invalid Quantity | Quantity must be between 1 and 500. |
| Unit Price | Invalid Price | Price must be between RWF 5,000 and RWF 200,000. |
| City | Invalid City | Please select a city from the dropdown list. |

Use the **Stop** alert style wherever invalid entries must be completely prevented.

---

## Part 3: Submission Requirements

1. Create an Excel workbook with one worksheet named **Lubricant Sales**.
2. Enter all the sample sales records.
3. Apply all the specified Data Validation rules.
4. Test each validation using both valid and invalid entries.
5. Format all monetary values in RWF.
6. Use proper headings, borders and column widths.
7. Save your file as:

`YourName_Lubricant_Sales_Data_Validation.xlsx`

8. Submit the completed workbook to your trainer.

**Learning Outcome:** You should be able to create a controlled sales data-entry system for a lubricant distribution business, reducing incorrect entries and improving data accuracy.