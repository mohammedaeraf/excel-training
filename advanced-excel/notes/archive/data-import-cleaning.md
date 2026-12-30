# Microsoft Excel – Data Import & Data Cleaning

## Tutorial & Practice Notes – Hotel Industry Example

---

# 1. Introduction

Hotel booking data may come from different systems such as:

- Online booking portals
- Hotel management software
- CSV files
- Text files
- Other Excel workbooks

Before analysing this data, it often needs to be **imported and cleaned**.

In this lesson, we will learn:

1. Data Import from CSV
2. Finding Duplicates
3. Removing Duplicates
4. Text to Columns
5. Flash Fill

---

# 2. Sample Hotel Booking Data

We will work with the following hotel booking records.

| Booking ID | Guest Name          | City      | Room Type | Check-in Date | Nights | Rate (SAR) | Payment Mode | Status      |
| ---------- | ------------------- | --------- | --------- | ------------- | -----: | ---------: | ------------ | ----------- |
| BK001      | Ahmed Al-Qahtani    | Riyadh    | Deluxe    | 05-Aug-2026   |      3 |        650 | Mada Card    | Confirmed   |
| BK002      | Mohammed Al-Harbi   | Jeddah    | Standard  | 06-Aug-2026   |      2 |        400 | Apple Pay    | Confirmed   |
| BK003      | Faisal Al-Otaibi    | Dammam    | Suite     | 08-Aug-2026   |      4 |       1100 | Credit Card  | Checked In  |
| BK004      | Khalid Al-Shammari  | Mecca     | Deluxe    | 10-Aug-2026   |      2 |        700 | Cash         | Confirmed   |
| BK005      | Abdullah Al-Dossari | Medina    | Standard  | 12-Aug-2026   |      5 |        450 | Mada Card    | Checked Out |
| BK006      | Omar Al-Mutairi     | Abha      | Suite     | 15-Aug-2026   |      3 |       1200 | Credit Card  | Confirmed   |
| BK007      | Saad Al-Zahrani     | Al Khobar | Deluxe    | 18-Aug-2026   |      1 |        600 | Apple Pay    | Checked In  |
| BK008      | Nasser Al-Hazmi     | Taif      | Standard  | 20-Aug-2026   |      4 |        380 | Cash         | Confirmed   |
| BK009      | Ibrahim Al-Ghamdi   | Tabuk     | Suite     | 22-Aug-2026   |      2 |       1050 | Mada Card    | Checked Out |
| BK010      | Majed Al-Anazi      | Hail      | Deluxe    | 25-Aug-2026   |      3 |        675 | Credit Card  | Confirmed   |
| BK011      | Fahad Al-Qahtani    | Riyadh    | Standard  | 26-Aug-2026   |      2 |        420 | Mada Card    | Confirmed   |
| BK012      | Saleh Al-Harbi      | Jeddah    | Suite     | 27-Aug-2026   |      3 |       1150 | Credit Card  | Checked In  |
| BK013      | Hamad Al-Otaibi     | Dammam    | Deluxe    | 28-Aug-2026   |      2 |        625 | Apple Pay    | Confirmed   |
| BK014      | Ali Al-Shammari     | Mecca     | Standard  | 29-Aug-2026   |      4 |        440 | Cash         | Cancelled   |
| BK015      | Yasser Al-Dossari   | Medina    | Suite     | 30-Aug-2026   |      2 |       1080 | Credit Card  | Confirmed   |
| BK016      | Sami Al-Ghamdi      | Riyadh    | Deluxe    | 01-Sep-2026   |      3 |        700 | Mada         | Confirmed   |
| BK017      | Nawaf Al-Harbi      | Jeddah    | Standard  | 02-Sep-2026   |      2 |        410 | Credit Card  | Cancelled   |
| BK018      | Turki Al-Qahtani    | Dammam    | Suite     | 03-Sep-2026   |      4 |       1250 | Apple Pay    | Confirmed   |
| BK019      | Bader Al-Zahrani    | Al Khobar | Deluxe    | 04-Sep-2026   |      3 |        680 | Mada Card    | Checked In  |
| BK020      | Waleed Al-Mutairi   | Abha      | Standard  | 05-Sep-2026   |      1 |        390 | Cash         | Checked Out |
| BK021      | Hassan Al-Shehri    | Taif      | Suite     | 06-Sep-2026   |      2 |       1000 | Credit Card  | Confirmed   |
| BK022      | Adel Al-Anazi       | Tabuk     | Deluxe    | 07-Sep-2026   |      3 |        620 | Mada Card    | Confirmed   |
| BK023      | Rayan Al-Hazmi      | Hail      | Standard  | 08-Sep-2026   |      2 |        400 | Apple Pay    | Checked Out |
| BK024      | Zaid Al-Ghamdi      | Riyadh    | Suite     | 09-Sep-2026   |      4 |       1300 | Credit Card  | Confirmed   |
| BK025      | Tariq Al-Dossari    | Jeddah    | Deluxe    | 10-Sep-2026   |      2 |        650 | Mada Card    | Confirmed   |
| BK005      | Abdullah Al-Dossari | Medina    | Standard  | 12-Aug-2026   |      5 |        450 | Mada Card    | Checked Out |
| BK009      | Ibrahim Al-Ghamdi   | Tabuk     | Suite     | 22-Aug-2026   |      2 |       1050 | Mada Card    | Checked Out |
| BK014      | Ali Al-Shammari     | Mecca     | Standard  | 29-Aug-2026   |      4 |        440 | Cash         | Cancelled   |
| BK026      | Mishal Al-Qahtani   | Riyadh    | Deluxe    | 11-Sep-2026   |        |        690 | Mada Card    | Confirmed   |
| BK027      | Nasser Al-Harbi     | Jeddah    |           | 12-Sep-2026   |      3 |            | Credit Card  | Confirmed   |

Notice that this data intentionally contains:

- Duplicate records
- Missing values
- An inconsistent payment method (`Mada` instead of `Mada Card`)

This makes it suitable for practising data-cleaning techniques.

---

# 3. Import Data from a CSV File

## What is CSV?

**CSV** stands for **Comma-Separated Values**.

It is a common file format used to transfer data between different applications.

A CSV file may look like:

```text
Booking ID,Guest Name,City,Room Type,Nights
BK001,Ahmed Al-Qahtani,Riyadh,Deluxe,3
BK002,Mohammed Al-Harbi,Jeddah,Standard,2
BK003,Faisal Al-Otaibi,Dammam,Suite,4
```

Each comma separates one field from another.

---

## Import a CSV File into Excel

Instead of directly opening the CSV file, we can use Excel's Data Import feature.

### Steps

1. Open a blank Excel workbook.
2. Go to the **Data** tab.
3. Select:

**Get Data → From File → From Text/CSV**

Depending on the Excel version, you may directly see:

**Data → From Text/CSV**

4. Select the Hotel Booking CSV file.
5. Click **Import**.

Excel displays a preview of the data.

Check that the delimiter is:

**Comma**

Excel should automatically separate the data into columns.

Click:

**Load**

The hotel booking data will be imported into Excel.

---

# 4. Why Use Data Import?

Importing is useful when data comes from:

- Hotel booking software
- Property Management Systems (PMS)
- Online booking portals
- Accounting systems
- External CSV/Text files

Instead of manually copying and pasting hundreds or thousands of records, Excel can import them directly.

---

# 5. Finding Duplicate Records

Duplicate records occur when the same information appears more than once.

In our hotel dataset, some Booking IDs occur twice.

Examples include:

**BK005, BK009 and BK014**

Before deleting duplicates, it is usually a good idea to **identify and review them first**.

---

# 6. Find Duplicates Using Conditional Formatting

Suppose Booking ID is in:

`A2:A31`

### Steps

1. Select the Booking ID column.
2. Go to:

**Home → Conditional Formatting**

3. Select:

**Highlight Cells Rules → Duplicate Values**

4. Ensure **Duplicate** is selected.
5. Choose a formatting style.
6. Click **OK**.

Excel highlights all duplicate Booking IDs.

### Result

You should see the following IDs highlighted:

**BK005**

**BK009**

**BK014**

No data has been deleted. Excel has only highlighted the duplicates.

---

# 7. Find Duplicates Using COUNTIF

We can also identify duplicates using a formula.

Create a new column called:

**Duplicate Status**

Enter:

```excel
=IF(COUNTIF($A$2:$A$31,A2)>1,"Duplicate","Unique")
```

Copy the formula down.

The result may look like:

| Booking ID | Duplicate Status |
| ---------- | ---------------- |
| BK001      | Unique           |
| BK002      | Unique           |
| BK005      | Duplicate        |
| BK006      | Unique           |
| BK009      | Duplicate        |
| BK014      | Duplicate        |

### How does it work?

```excel
COUNTIF($A$2:$A$31,A2)
```

counts how many times the Booking ID appears.

If the count is greater than `1`, the IF function displays:

**Duplicate**

Otherwise:

**Unique**

You can then use **Filter** to display only records marked as Duplicate.

---

# 8. Remove Duplicate Records

After reviewing the duplicate records, we can remove them.

### Important

**Remove Duplicates permanently deletes duplicate rows from the selected data.**

It is therefore good practice to review the records first.

### Steps

1. Select the complete hotel dataset.
2. Go to:

**Data → Data Tools → Remove Duplicates**

3. The Remove Duplicates dialog box appears.
4. Make sure:

**My data has headers**

is selected.

5. Select the columns that should be checked.
6. Click **OK**.

If all columns are selected, Excel looks for rows where all selected values are identical.

For this dataset, Excel should identify the repeated records for:

- BK005
- BK009
- BK014

After removal, only one copy of each record remains.

---

# 9. Checking Duplicates Using Booking ID Only

Sometimes two records may have the same Booking ID but other information may be different.

For example:

| Booking ID | Guest Name | Rate |
| ---------- | ---------- | ---: |
| BK101      | Ahmed Ali  |  600 |
| BK101      | Ahmed Ali  |  650 |

If **Booking ID must always be unique**, select only:

**Booking ID**

inside the Remove Duplicates dialog box.

Excel will then consider repeated Booking IDs as duplicates even if another field is different.

Use this carefully because Excel keeps the first occurrence and removes later occurrences.

---

# 10. Text to Columns

**Text to Columns** is used when multiple pieces of information are stored inside one column and need to be separated.

Suppose another hotel system exports the following data:

| Guest Details                           |
| --------------------------------------- |
| Ahmed Al-Qahtani - Riyadh - Deluxe      |
| Mohammed Al-Harbi - Jeddah - Standard   |
| Faisal Al-Otaibi - Dammam - Suite       |
| Khalid Al-Shammari - Mecca - Deluxe     |
| Abdullah Al-Dossari - Medina - Standard |

We want to separate this into:

| Guest Name        | City   | Room Type |
| ----------------- | ------ | --------- |
| Ahmed Al-Qahtani  | Riyadh | Deluxe    |
| Mohammed Al-Harbi | Jeddah | Standard  |
| Faisal Al-Otaibi  | Dammam | Suite     |

---

# 11. Using Text to Columns

### Steps

1. Select the **Guest Details** column.
2. Go to:

**Data → Data Tools → Text to Columns**

3. Select:

**Delimited**

4. Click **Next**.
5. Under Delimiters, select:

**Other**

6. Enter:

```text
-
```

7. Check the preview.
8. Click **Next**.
9. Select the destination if required.
10. Click **Finish**.

Excel separates the information into different columns.

---

# 12. What is a Delimiter?

A **delimiter** is a character used to separate pieces of data.

Common delimiters include:

| Delimiter | Example                 |
| --------- | ----------------------- |
| Comma     | Ahmed,Riyadh,Deluxe     |
| Tab       | Ahmed → Riyadh → Deluxe |
| Semicolon | Ahmed;Riyadh;Deluxe     |
| Space     | Ahmed Riyadh Deluxe     |
| Hyphen    | Ahmed - Riyadh - Deluxe |

Choose the delimiter that matches the source data.

---

# 13. Flash Fill

**Flash Fill** automatically recognizes a pattern from examples provided by the user and fills the remaining cells.

Keyboard shortcut:

**Ctrl + E**

Flash Fill is useful for quickly:

- Extracting names
- Combining text
- Changing text formats
- Creating IDs
- Reformatting information

---

# 14. Flash Fill Example – Extract First Name

Suppose the Guest Name column contains:

| Guest Name          | First Name |
| ------------------- | ---------- |
| Ahmed Al-Qahtani    | Ahmed      |
| Mohammed Al-Harbi   |            |
| Faisal Al-Otaibi    |            |
| Khalid Al-Shammari  |            |
| Abdullah Al-Dossari |            |

In the First Name column, type:

```text
Ahmed
```

for the first record.

Then select the next cell and press:

**Ctrl + E**

Excel recognizes the pattern and fills:

```text
Mohammed
Faisal
Khalid
Abdullah
```

---

# 15. Flash Fill Example – Combine Guest and City

Suppose we want:

| Guest Name        | City   | Guest Details             |
| ----------------- | ------ | ------------------------- |
| Ahmed Al-Qahtani  | Riyadh | Ahmed Al-Qahtani - Riyadh |
| Mohammed Al-Harbi | Jeddah |                           |
| Faisal Al-Otaibi  | Dammam |                           |

Type the first example manually:

```text
Ahmed Al-Qahtani - Riyadh
```

Press:

**Ctrl + E**

Excel detects the pattern and creates similar values for the remaining records.

---

# 16. Flash Fill Example – Create Booking Reference

Suppose you want to create a simple reference containing the City and Booking ID.

Example:

| Booking ID | City   | Reference    |
| ---------- | ------ | ------------ |
| BK001      | Riyadh | Riyadh-BK001 |
| BK002      | Jeddah |              |
| BK003      | Dammam |              |

Type:

```text
Riyadh-BK001
```

Then press:

**Ctrl + E**

Excel attempts to generate the remaining references automatically.

---

# 17. Flash Fill vs Text to Columns

Students sometimes confuse these two features.

| Text to Columns                   | Flash Fill                     |
| --------------------------------- | ------------------------------ |
| Splits data into columns          | Detects a pattern              |
| Uses delimiters or fixed width    | Uses examples                  |
| Good for structured imported data | Good for quick transformations |
| Example: Name-City-Room           | Example: Extract First Name    |
| Found under Data tab              | Shortcut: Ctrl + E             |

### Example

For:

```text
Ahmed Al-Qahtani - Riyadh - Deluxe
```

Use **Text to Columns** if you want to systematically split the value at every `-`.

Use **Flash Fill** if you simply want Excel to recognize a pattern such as extracting `Ahmed`.

---

# 18. Recommended Data Cleaning Workflow

When receiving raw hotel data, a useful workflow is:

**Step 1:** Import the CSV/Text file

↓

**Step 2:** Review the imported columns

↓

**Step 3:** Find duplicate records

↓

**Step 4:** Review the duplicates

↓

**Step 5:** Remove confirmed duplicates

↓

**Step 6:** Find and correct missing values

↓

**Step 7:** Correct inconsistent values

↓

**Step 8:** Use Text to Columns where necessary

↓

**Step 9:** Use Flash Fill for quick transformations

↓

**Step 10:** Analyse the cleaned data

---

# 19. Practice Exercise

Using the Hotel Booking dataset, perform the following tasks:

1. Import the Hotel Booking CSV file using **From Text/CSV**.
2. Highlight duplicate Booking IDs using **Conditional Formatting**.
3. Identify duplicates using **COUNTIF**.
4. Filter the data to display only duplicate records.
5. Review the duplicate records.
6. Remove confirmed duplicates using **Remove Duplicates**.
7. Identify the missing values in the dataset.
8. Correct `Mada` to `Mada Card`.
9. Create a **Guest Details** column containing:

```text
Guest Name - City - Room Type
```

10. Copy the Guest Details column to another area and use **Text to Columns** to separate it.
11. Use **Flash Fill** to extract the guest's first name.
12. Use Flash Fill to create:

```text
City-BookingID
```

Example:

```text
Riyadh-BK001
```

---

# 20. Challenge Exercise

You receive the following information from another hotel system:

| Booking Information                           |
| --------------------------------------------- |
| BK101 - Ahmed Al-Shehri - Riyadh - Deluxe     |
| BK102 - Mohammed Al-Harbi - Jeddah - Standard |
| BK103 - Faisal Al-Qahtani - Dammam - Suite    |
| BK104 - Khalid Al-Otaibi - Mecca - Deluxe     |
| BK105 - Omar Al-Ghamdi - Medina - Suite       |

Using **Text to Columns**, convert it into:

| Booking ID | Guest Name | City | Room Type |
| ---------- | ---------- | ---- | --------- |

Then use **Flash Fill** to create a new field in the format:

```text
Guest Name - City
```

---

# 21. Quick Revision

| Feature                                       | Purpose                                         |
| --------------------------------------------- | ----------------------------------------------- |
| **From Text/CSV**                             | Import external data into Excel                 |
| **Conditional Formatting – Duplicate Values** | Highlight duplicates without deleting them      |
| **COUNTIF**                                   | Identify how many times a value occurs          |
| **Remove Duplicates**                         | Permanently remove repeated records             |
| **Text to Columns**                           | Split combined data into separate columns       |
| **Flash Fill**                                | Automatically fill data by recognizing patterns |

---

# Key Takeaway

Real-world data is rarely perfectly clean.

Before analysing hotel booking information, we may need to:

**Import → Inspect → Find Duplicates → Remove Duplicates → Clean → Transform**

Excel provides several tools that make this process faster and more reliable.

**Text to Columns** is useful when information needs to be systematically separated, while **Flash Fill** is useful when Excel can recognize the transformation pattern from an example.

Always remember:

> **Find and review duplicates before removing them.**

Once the data is clean, it is ready for further analysis using **Sorting, Filtering, SUMIF, COUNTIF, Pivot Tables, Charts, and other Excel tools**.
