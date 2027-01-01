# Microsoft Excel Assignment
## Topics: Import Data (CSV) and Flash Fill

**Business Scenario:** Customer Orders – Retail Store  
**Difficulty:** Beginner

### Learning Objectives

- Import customer order records from a CSV file.
- Use Flash Fill to combine and rearrange text.
- Generate email addresses and customer initials.
- Extract and reformat information automatically.

---

## Part 1: Create and Import a CSV File

1. Open Notepad.
2. Copy the following data.

```csv
Order ID,Customer First Name,Customer Last Name,Product,City
O101,Ahmed,Khan,Laptop,Mangalore
O102,Fatima,Sheikh,Mobile,Bhatkal
O103,John,Mathew,Keyboard,Udupi
O104,Sara,Joseph,Monitor,Mangalore
O105,David,Fernandes,Mouse,Kundapura
O106,Ayesha,Rahman,Laptop,Bhatkal
O107,Peter,Dias,Printer,Udupi
O108,Zain,Ahmed,Mobile,Mangalore
O109,Grace,Thomas,Keyboard,Kundapura
O110,Imran,Ali,Monitor,Bhatkal
O111,Omar,Abdullah,Mouse,Udupi
O112,Maria,Dsouza,Laptop,Mangalore
O113,Daniel,Wilson,Printer,Bhatkal
O114,Sana,Patel,Mobile,Kundapura
O115,Rahul,Sharma,Monitor,Udupi
```

3. Save the file as `CustomerOrders.csv`.
4. Open Microsoft Excel.
5. Go to **Data → From Text/CSV**.
6. Select the CSV file and click **Load**.

### Initial Formatting

- Rename the worksheet to `Customer Orders`.
- Make the heading row bold.
- Apply borders to the data.
- Adjust column widths.

---

## Part 2: Flash Fill Exercises

Using the imported customer order data, complete the following tasks.

### Task 1: Generate Customer Full Name

Create a new column named **Customer Full Name**.

Combine the first name and last name.

Example:
- Ahmed Khan
- Fatima Sheikh
- John Mathew

Use Flash Fill (`Ctrl + E`) to complete the remaining records.

### Task 2: Generate Customer Email

Create a column named **Customer Email**.

Use the following format:

`firstname.lastname@shop.com`

Examples:
- ahmed.khan@shop.com
- fatima.sheikh@shop.com
- john.mathew@shop.com

Use Flash Fill to generate the remaining email addresses.

### Task 3: Generate Customer Initials

Create a column named **Initials**.

Generate initials using the first letter of the first name and last name.

Examples:

| Customer Full Name | Initials |
|---|---|
| Ahmed Khan | AK |
| Fatima Sheikh | FS |
| John Mathew | JM |
| Sara Joseph | SJ |

### Task 4: Rearrange Customer Names

Create a column named **Formatted Name**.

Display customer names in the following format:

`Last Name, First Name`

Examples:
- Khan, Ahmed
- Sheikh, Fatima
- Mathew, John
- Joseph, Sara

### Task 5: Generate Order Reference

Create a column named **Order Reference**.

Convert the Order ID into the following format:

| Order ID | Order Reference |
|---|---|
| O101 | ORDER-101 |
| O102 | ORDER-102 |
| O103 | ORDER-103 |
| O104 | ORDER-104 |

Use Flash Fill to complete the remaining records.

### Task 6: Create Customer Location

Create a column named **Customer Location**.

Combine the customer name and city using this format:

`Ahmed Khan - Mangalore`

Examples:
- Fatima Sheikh - Bhatkal
- John Mathew - Udupi
- Sara Joseph - Mangalore

Use Flash Fill to complete the remaining records.

---

## Part 3: Final Formatting

1. Arrange all columns neatly.
2. Apply suitable heading colours.
3. Adjust column widths.
4. Apply borders to the complete dataset.
5. Check all Flash Fill results for accuracy.

### Expected Additional Columns

| Customer Full Name | Customer Email | Initials | Formatted Name | Order Reference | Customer Location |
|---|---|---|---|---|---|
| Ahmed Khan | ahmed.khan@shop.com | AK | Khan, Ahmed | ORDER-101 | Ahmed Khan - Mangalore |

---

**Remember:** Flash Fill shortcut is `Ctrl + E`. You can also access it through Data → Flash Fill.