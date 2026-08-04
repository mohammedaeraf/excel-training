# Excel Data Consolidation

## Tutorial & Practice Notes – Hotel Industry Example

### 1. What is Data Consolidation?

**Data Consolidation** is an Excel feature used to combine data from multiple worksheets or ranges into a single summary report.

For example, a hotel group may operate hotels in different cities:

- Riyadh
- Jeddah
- Dammam

Each hotel maintains its own monthly revenue report. The Head Office may want to combine the data from all hotels into **one consolidated revenue report**.

Excel's **Consolidate** feature can perform this automatically.

To access it:

**Data → Data Tools → Consolidate**

---

# 2. Hotel Industry Example

Assume **Arabian Hospitality Group** operates three hotels in Saudi Arabia.

We will create separate worksheets for:

**Riyadh | Jeddah | Dammam**

Each hotel records its revenue for different departments.

---

# 3. Riyadh Worksheet

Create a worksheet and rename it:

**Riyadh**

Enter the following data:

| Department       | January | February |  March |
| ---------------- | ------: | -------: | -----: |
| Room Revenue     |  420000 |   450000 | 480000 |
| Restaurant       |  125000 |   132000 | 140000 |
| Banquet          |   85000 |    92000 |  88000 |
| Spa              |   42000 |    45000 |  48000 |
| Laundry          |   18000 |    19500 |  21000 |
| Airport Transfer |   25000 |    27000 |  29000 |

All revenue figures are in **SAR**.

---

# 4. Jeddah Worksheet

Create another worksheet and rename it:

**Jeddah**

Enter:

| Department       | January | February |  March |
| ---------------- | ------: | -------: | -----: |
| Room Revenue     |  390000 |   410000 | 445000 |
| Restaurant       |  140000 |   148000 | 155000 |
| Banquet          |   75000 |    82000 |  90000 |
| Spa              |   38000 |    41000 |  44000 |
| Laundry          |   16500 |    18000 |  19500 |
| Airport Transfer |   28000 |    30000 |  32000 |

---

# 5. Dammam Worksheet

Create another worksheet and rename it:

**Dammam**

Enter:

| Department       | January | February |  March |
| ---------------- | ------: | -------: | -----: |
| Room Revenue     |  310000 |   325000 | 350000 |
| Restaurant       |   95000 |   102000 | 108000 |
| Banquet          |   58000 |    62000 |  67000 |
| Spa              |   30000 |    32000 |  35000 |
| Laundry          |   14000 |    15000 |  16500 |
| Airport Transfer |   21000 |    22500 |  24000 |

You should now have three worksheets containing revenue data:

**Riyadh | Jeddah | Dammam**

---

# 6. Create the Consolidated Report

Create one more worksheet and rename it:

**Consolidated Report**

Select cell:

**A1**

Now go to:

**Data → Consolidate**

The Consolidate dialog box will appear.

---

# 7. Select the Consolidation Function

Under **Function**, select:

**SUM**

SUM is used because we want to calculate the **combined revenue of all three hotels**.

Excel also provides other consolidation functions such as:

- Average
- Count
- Max
- Min
- Product

For this exercise, use **SUM**.

---

# 8. Add the Riyadh Data

In the **Reference** box, select the Riyadh worksheet data.

The reference should be:

```text
Riyadh!$A$1:$D$7
```

Click:

**Add**

The range will appear under **All references**.

---

# 9. Add the Jeddah Data

Select the Jeddah worksheet data:

```text
Jeddah!$A$1:$D$7
```

Click:

**Add**

---

# 10. Add the Dammam Data

Select:

```text
Dammam!$A$1:$D$7
```

Click:

**Add**

You should now have three ranges under **All references**.

---

# 11. Use Labels

Under **Use labels in**, select:

☑ **Top row**

☑ **Left column**

These options are important.

### Top Row

The Top Row contains:

**January, February, March**

Excel uses these headings to match the monthly data.

### Left Column

The Left Column contains:

**Room Revenue, Restaurant, Banquet, Spa, etc.**

Excel uses these labels to identify the different hotel departments.

---

# 12. Complete the Consolidation

Click:

**OK**

Excel will combine the data from Riyadh, Jeddah and Dammam.

The Consolidated Report should look like this:

| Department       | January | February |   March |
| ---------------- | ------: | -------: | ------: |
| Room Revenue     | 1120000 |  1185000 | 1275000 |
| Restaurant       |  360000 |   382000 |  403000 |
| Banquet          |  218000 |   236000 |  245000 |
| Spa              |  110000 |   118000 |  127000 |
| Laundry          |   48500 |    52500 |   57000 |
| Airport Transfer |   74000 |    79500 |   85000 |

---

# 13. Understanding the Result

Consider **January Room Revenue**.

Riyadh:

**SAR 420,000**

Jeddah:

**SAR 390,000**

Dammam:

**SAR 310,000**

Therefore:

```text
420,000 + 390,000 + 310,000
= 1,120,000
```

The consolidated January Room Revenue is therefore:

**SAR 1,120,000**

Excel performs these calculations automatically for every department and month.

---

# 14. Using Other Consolidation Functions

SUM is the most common function, but you can also demonstrate other functions.

### AVERAGE

Suppose each hotel records its **Guest Satisfaction Rating**.

You could use:

**Function → Average**

to calculate the average rating across the hotels.

### MAX

Use **MAX** to identify the highest value.

### MIN

Use **MIN** to identify the lowest value.

### COUNT

Use **COUNT** to count numeric entries from the different ranges.

---

# 15. Important Points to Remember

When using Data Consolidation:

1. Source data should be organised properly.
2. Avoid unnecessary blank rows and columns.
3. Use consistent column headings where possible.
4. Use **Top row** when column headings are present.
5. Use **Left column** when row labels are present.
6. Select the appropriate function such as SUM or Average.
7. Make sure all required source ranges are added before clicking OK.

---

# 16. Quick Revision

| Option         | Purpose                        |
| -------------- | ------------------------------ |
| Reference      | Selects the source data        |
| Add            | Adds a source range            |
| All References | Shows all selected ranges      |
| Function       | Determines the calculation     |
| Top Row        | Uses column headings as labels |
| Left Column    | Uses row headings as labels    |

---

# 17. Practice Exercise

A hotel chain has opened another property in **Medina**.

Create a new worksheet called:

**Medina**

Enter the following data:

| Department       | January | February |  March |
| ---------------- | ------: | -------: | -----: |
| Room Revenue     |  350000 |   370000 | 395000 |
| Restaurant       |  105000 |   112000 | 120000 |
| Banquet          |   65000 |    70000 |  76000 |
| Spa              |   34000 |    36000 |  39000 |
| Laundry          |   15000 |    16500 |  18000 |
| Airport Transfer |   23000 |    25000 |  27000 |

Now consolidate data from:

**Riyadh + Jeddah + Dammam + Medina**

into a new **Consolidated Report**.

Use:

**Function → SUM**

and select:

☑ Top row
☑ Left column

---

# Key Takeaway

**Data Consolidation combines data from multiple worksheets or ranges into one summary report.**

In the hotel industry, it can be used to combine information from different:

**Hotels → Branches → Departments → Cities → Months**

For example:

**Riyadh Hotel + Jeddah Hotel + Dammam Hotel → Consolidated Head Office Report**

It is particularly useful when an organisation maintains similar reports separately but management needs a **single combined summary for analysis and decision-making**.
