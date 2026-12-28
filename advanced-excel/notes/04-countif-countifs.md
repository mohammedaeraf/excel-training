# Excel Tutorial: COUNTIF() and COUNTIFS() Functions

**Topic:** Counting Records Based on Conditions  
**Difficulty:** Beginner to Intermediate

## 1. What are COUNTIF() and COUNTIFS()?

Excel provides two useful functions to count cells based on conditions.

- **COUNTIF():** Counts cells that satisfy one condition.
- **COUNTIFS():** Counts records that satisfy two or more conditions simultaneously.

### Real-life examples

- Count how many employees belong to the IT department.
- Count how many students scored more than 80 marks.
- Count how many sales were made by Ahmed.
- Count how many Laptop sales were made in the North region.

## 2. COUNTIF() Function

### Syntax

```excel
=COUNTIF(range, criteria)
```

| Argument | Description |
|---|---|
| range | The cells where Excel should check the condition |
| criteria | The condition to be satisfied |

### Example 1: Count Laptop Sales

Using the sales dataset from the previous lessons, calculate how many times Laptop appears in the Product column.

Formula:

```excel
=COUNTIF(C2:C16,"Laptop")
```

**Result: 6**

Explanation:
- C2:C16 = Product column.
- "Laptop" = Condition.
- Excel counts all records where the product is Laptop.

### Example 2: Count Sales by Ahmed

Calculate how many sales records belong to Ahmed.

```excel
=COUNTIF(B2:B16,"Ahmed")
```

**Result: 4**

### Example 3: Count Sales Above ₹30,000

Calculate how many sales transactions have an amount greater than ₹30,000.

```excel
=COUNTIF(E2:E16,">30000")
```

**Result: 6**

### Example 4: Count Sales Equal to ₹25,000

```excel
=COUNTIF(E2:E16,25000)
```

**Result: 1**

### Example 5: Count Sales Below ₹20,000

```excel
=COUNTIF(E2:E16,"<20000")
```

**Result: 4**

## 3. COUNTIFS() Function

COUNTIFS() is used when we need to count records that satisfy multiple conditions.

### Syntax

```excel
=COUNTIFS(criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

| Argument | Description |
|---|---|
| criteria_range1 | Range for checking the first condition |
| criteria1 | First condition |
| criteria_range2 | Range for checking the second condition |
| criteria2 | Second condition |

**Important:** Unlike SUMIFS(), COUNTIFS() does not require a sum_range.

### Example 1: Count Ahmed's Laptop Sales

We need two conditions:
1. Sales Executive = Ahmed.
2. Product = Laptop.

Formula:

```excel
=COUNTIFS(B2:B16,"Ahmed",C2:C16,"Laptop")
```

**Result: 2**

### Example 2: Count Fatima's Sales in South Region

Conditions:
1. Sales Executive = Fatima.
2. Region = South.

Formula:

```excel
=COUNTIFS(B2:B16,"Fatima",D2:D16,"South")
```

**Result: 3**

### Example 3: Count Laptop Sales Above ₹30,000

Conditions:
1. Product = Laptop.
2. Sales Amount greater than ₹30,000.

Formula:

```excel
=COUNTIFS(C2:C16,"Laptop",E2:E16,">30000")
```

**Result: 6**

### Example 4: Count Sales Between ₹15,000 and ₹50,000

Conditions:
1. Sales Amount greater than or equal to ₹15,000.
2. Sales Amount less than or equal to ₹50,000.

Formula:

```excel
=COUNTIFS(E2:E16,">=15000",E2:E16,"<=50000")
```

**Result: 11**

### Example 5: Count Ahmed's Laptop Sales in North Region

Conditions:
1. Sales Executive = Ahmed.
2. Product = Laptop.
3. Region = North.

Formula:

```excel
=COUNTIFS(B2:B16,"Ahmed",C2:C16,"Laptop",D2:D16,"North")
```

**Result: 2**

## 4. COUNTIF() vs COUNTIFS()

| Feature | COUNTIF() | COUNTIFS() |
|---|---|---|
| Purpose | Counts matching cells | Counts matching records |
| Conditions | One | Multiple |
| Syntax | `=COUNTIF(range,criteria)` | `=COUNTIFS(range1,criteria1,range2,criteria2)` |
| Example | Count Laptop sales | Count Ahmed's Laptop sales |

## 5. Practical Exercises

Use the Sales Report dataset from the previous lessons.

### Exercise A – COUNTIF()

1. Count the number of Laptop sales.
2. Count the number of Mobile sales.
3. Count the number of Printer sales.
4. Count how many sales records belong to John.
5. Count how many sales transactions are greater than ₹40,000.
6. Count how many sales transactions are less than ₹20,000.
7. Count how many sales transactions are exactly ₹50,000.

### Exercise B – COUNTIFS()

1. Count Ahmed's Laptop sales.
2. Count Fatima's Mobile sales.
3. Count John's sales in the East region.
4. Count Sara's sales in the West region.
5. Count Laptop sales in the North region.
6. Count Mobile sales in the South region.
7. Count Laptop sales above ₹30,000.
8. Count Ahmed's Laptop sales in the North region.

### Exercise C – Create a Sales Summary

Create the following summary table in Excel:

| Product | Number of Sales |
|---|---:|
| Laptop | |
| Mobile | |
| Printer | |
| **Total Transactions** | |

Use COUNTIF() to calculate the number of transactions for each product.

**Hint:** Use an absolute reference for the Product range so that you can copy the formula down.

Example formula:

```excel
=COUNTIF($C$2:$C$16,A2)
```

## 6. Important Points to Remember

1. COUNTIF() checks one condition.
2. COUNTIFS() checks multiple conditions.
3. In COUNTIFS(), all conditions must be satisfied.
4. Text criteria should be enclosed in double quotation marks.
5. Numerical comparison criteria such as `">30000"` must be enclosed in double quotation marks.
6. COUNTIFS() can handle more than two conditions.
7. All criteria ranges in COUNTIFS() should have the same dimensions.

## 7. Quick Revision

| Function | What does it do? |
|---|---|
| SUM() | Adds numbers |
| SUMIF() | Adds numbers based on one condition |
| SUMIFS() | Adds numbers based on multiple conditions |
| COUNT() | Counts cells containing numbers |
| COUNTA() | Counts non-empty cells |
| COUNTIF() | Counts cells based on one condition |
| COUNTIFS() | Counts records based on multiple conditions |

**Conclusion:** COUNTIF() and COUNTIFS() help us analyse data by counting records that match specific conditions. These functions are useful in attendance reports, employee records, student marks, inventory management and sales analysis.