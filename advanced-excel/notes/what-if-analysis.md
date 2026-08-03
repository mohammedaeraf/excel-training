# Excel What-If Analysis

### Practice Tutorial – Hotel Industry Example

## 1. What is What-If Analysis?

**What-If Analysis** allows us to change input values in Excel and observe how those changes affect the result of a formula.

For example, a hotel manager may want to know:

- What happens to profit if **occupancy increases**?
- What room rate is required to achieve a **target profit**?
- What happens during **low season and peak season**?
- How does profit change for different combinations of **room rates and occupancy rates**?

Excel provides three important What-If Analysis tools:

1. **Goal Seek**
2. **Scenario Manager**
3. **Data Table**

---

# 2. Create the Hotel Performance Model

Create the following table in Excel.

| Cell | Particular                           |       Value |
| ---- | ------------------------------------ | ----------: |
| B2   | Total Rooms                          |         100 |
| B3   | Days in Month                        |          30 |
| B4   | Occupancy Rate                       |         70% |
| B5   | Average Room Rate (SAR)              |         500 |
| B6   | Food & Other Revenue / Occupied Room |         120 |
| B7   | Variable Cost / Occupied Room        |         150 |
| B8   | Fixed Monthly Costs                  |      650000 |
| B9   | Available Room Nights                |     Formula |
| B10  | Occupied Room Nights                 |     Formula |
| B11  | Room Revenue                         |     Formula |
| B12  | Food & Other Revenue                 |     Formula |
| B13  | Total Revenue                        |     Formula |
| B14  | Variable Costs                       |     Formula |
| B15  | Total Costs                          |     Formula |
| B16  | **Monthly Profit**                   | **Formula** |

Enter the following formulas.

**Available Room Nights – B9**

```excel
=B2*B3
```

**Occupied Room Nights – B10**

```excel
=B9*B4
```

**Room Revenue – B11**

```excel
=B10*B5
```

**Food & Other Revenue – B12**

```excel
=B10*B6
```

**Total Revenue – B13**

```excel
=B11+B12
```

**Variable Costs – B14**

```excel
=B10*B7
```

**Total Costs – B15**

```excel
=B14+B8
```

**Monthly Profit – B16**

```excel
=B13-B15
```

With the above values, the monthly profit should be:

**SAR 337,000**

---

# 3. Goal Seek

**Goal Seek** is used when you know the result you want, but you don't know what input value is required to achieve that result.

### Example

The hotel currently earns **SAR 337,000** profit.

Management wants to earn:

**SAR 500,000 per month**

We want Excel to determine the **Occupancy Rate** required to achieve this profit.

### Steps

1. Go to the **Data** tab.
2. Click **What-If Analysis**.
3. Select **Goal Seek**.
4. Enter the following:

| Option           | Value    |
| ---------------- | -------- |
| Set Cell         | `$B$16`  |
| To Value         | `500000` |
| By Changing Cell | `$B$4`   |

5. Click **OK**.
6. Excel will calculate the required occupancy rate.

The required occupancy should be approximately:

**78.76%**

### Interpretation

The hotel needs approximately **79% occupancy** to achieve a monthly profit of SAR 500,000, assuming all other values remain unchanged.

### Practice Exercise

Use Goal Seek to answer:

> What **Average Room Rate** is required to achieve a monthly profit of **SAR 600,000**?

**Hint:** Change the Average Room Rate cell `B5`.

---

# 4. Scenario Manager

**Scenario Manager** allows us to save and compare different combinations of input values.

Hotels commonly experience different business conditions during the year.

For example:

| Scenario      | Occupancy Rate | Average Room Rate |
| ------------- | -------------: | ----------------: |
| Low Season    |            50% |               400 |
| Normal Season |            70% |               500 |
| Peak Season   |            95% |               750 |

We can use Scenario Manager to compare the profitability of these three situations.

### Steps

1. Go to **Data**.
2. Select **What-If Analysis**.
3. Click **Scenario Manager**.
4. Click **Add**.

### Create Low Season

Scenario Name:

**Low Season**

Changing Cells:

```text
B4,B5
```

Enter:

- Occupancy Rate: `50%`
- Average Room Rate: `400`

Click **OK**.

Repeat the process for:

**Normal Season**

- Occupancy: `70%`
- Room Rate: `500`

**Peak Season**

- Occupancy: `95%`
- Room Rate: `750`

---

## Viewing a Scenario

Select a scenario such as **Peak Season** and click:

**Show**

Excel will automatically change the Occupancy Rate and Average Room Rate.

Notice how the **Monthly Profit** changes.

### Scenario Summary

To compare all scenarios:

1. Open **Scenario Manager**.
2. Click **Summary**.
3. Select **Scenario Summary**.
4. For Result Cells, select:

```text
B16
```

5. Click **OK**.

Excel will create a new worksheet containing a comparison of all three scenarios.

---

# 5. One-Variable Data Table

A **Data Table** allows us to calculate many possible results automatically.

Suppose management wants to see how different **occupancy rates** affect monthly profit.

Create the following table:

| Occupancy Rate | Monthly Profit |
| -------------: | -------------: |
|            40% |                |
|            50% |                |
|            60% |                |
|            70% |                |
|            80% |                |
|            90% |                |
|           100% |                |

Above the Monthly Profit column, create a reference to the original profit cell:

```excel
=B16
```

### Steps

1. Select the entire Data Table.
2. Go to **Data → What-If Analysis → Data Table**.
3. Leave **Row Input Cell** blank.
4. Set **Column Input Cell** to:

```text
$B$4
```

5. Click **OK**.

Excel will calculate the monthly profit for every occupancy rate.

### Why Column Input Cell?

Our different occupancy rates are arranged **vertically in a column**, so we use **Column Input Cell**.

---

# 6. Two-Variable Data Table

We can make the analysis more powerful by changing **two variables simultaneously**.

Suppose management wants to analyse:

- Occupancy Rate
- Average Room Rate

Create a table similar to this:

| Occupancy ↓ / Room Rate → | 400 | 500 | 600 | 700 | 800 |
| ------------------------- | --: | --: | --: | --: | --: |
| 50%                       |     |     |     |     |     |
| 60%                       |     |     |     |     |     |
| 70%                       |     |     |     |     |     |
| 80%                       |     |     |     |     |     |
| 90%                       |     |     |     |     |     |
| 100%                      |     |     |     |     |     |

In the **top-left corner** of the Data Table, enter a reference to Monthly Profit:

```excel
=B16
```

Then:

1. Select the complete table.
2. Go to **Data → What-If Analysis → Data Table**.
3. Set:

**Row Input Cell**

```text
$B$5
```

because Room Rates are arranged horizontally across the row.

**Column Input Cell**

```text
$B$4
```

because Occupancy Rates are arranged vertically down the column.

4. Click **OK**.

Excel will automatically calculate profit for every combination.

---

# 7. Add Conditional Formatting

To make the Two-Variable Data Table easier to understand:

1. Select the calculated profit values.
2. Go to **Home → Conditional Formatting**.
3. Select **Color Scales**.
4. Choose a suitable color scale.

Students can now quickly identify combinations producing **lower and higher profits**.

---

# 8. Remember the Difference

| Tool                        | Purpose                                      | Hotel Example                             |
| --------------------------- | -------------------------------------------- | ----------------------------------------- |
| **Goal Seek**               | Find the input required for a desired result | Occupancy required for SAR 500,000 profit |
| **Scenario Manager**        | Compare different situations                 | Low, Normal and Peak seasons              |
| **One-Variable Data Table** | Test many values of one variable             | Different occupancy rates                 |
| **Two-Variable Data Table** | Test combinations of two variables           | Occupancy + Room Rate                     |

### Easy way to remember

**Goal Seek:**

> "I know my target. What input do I need?"

**Scenario Manager:**

> "What happens under different business situations?"

**Data Table:**

> "Show me the results for many possible values."

---

# Practice Tasks

Using the same Hotel Performance Model, try the following:

1. Use **Goal Seek** to determine the occupancy required for **SAR 400,000 profit**.
2. Find the **Average Room Rate** required for **SAR 700,000 profit**.
3. Create a new Scenario called **Festival Season** with:
   - Occupancy: 100%
   - Average Room Rate: SAR 900

4. Compare Festival Season with Low, Normal and Peak Season.
5. Create a One-Variable Data Table using room rates from **SAR 300 to SAR 900**.
6. Create a Two-Variable Data Table using:
   - Occupancy: 50%–100%
   - Room Rate: SAR 400–900

7. Apply Conditional Formatting to identify the most profitable combinations.

## Key Takeaway

**What-If Analysis helps managers make better decisions by experimenting with different assumptions without permanently changing the underlying business model.**

In the hotel industry, it can help answer practical questions such as:

**"What if occupancy increases?" → "What if we increase room rates?" → "What if costs rise?" → "What do we need to achieve our target profit?"**
