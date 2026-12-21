# **Google Sheets Tutorial: Charting, Sorting & Filtering**



Beginner Level

Quick Tutorial



## **1. Introduction**

Google Sheets provides several tools to organize, analyze, and present data effectively.

In this tutorial, we will learn three important features:

1. **Charting:** Convert data into visual representations such as bar charts and pie charts.
2. **Sorting:** Arrange data in ascending or descending order.
3. **Filtering:** Display only the records that match specific conditions.

## **2. Sample Dataset**

Let's use the following Sales Report for our practical exercises.

| Sales Executive | Region | Product | Sales  |
| --------------- | ------ | ------- | ------ |
| Ahmed           | North  | Laptop  | 75,000 |
| Fatima          | South  | Mobile  | 45,000 |
| Salman          | East   | Laptop  | 90,000 |
| Ayesha          | West   | Tablet  | 35,000 |
| Imran           | North  | Mobile  | 60,000 |
| Zoya            | South  | Laptop  | 85,000 |
| Sameer          | East   | Tablet  | 40,000 |
| Sara            | West   | Mobile  | 55,000 |

## **3. Charting in Google Sheets**

**What is Charting?**

Charting is the process of converting numerical data into graphical representations, making it easier to understand and compare information.

### **Steps to Insert a Chart**

1. Select the data you want to represent graphically.
2. Click **Insert → Chart**.
3. Google Sheets automatically creates a chart.
4. Use the Chart Editor on the right side to customize it.
5. Under the Setup tab, choose your preferred chart type.
6. Under Customize, change the chart title, colors, legend, and other settings.

[How to Create a KPI Dashboard in Google Sheets - Polymer](https://images.openai.com/static-rsc-4/e0ByNc0yzqnRfr5ZLIKok6S6lkpRmVt0-do7zhBhjq9PvQJ-FfR2Dt0sdSalUK0qzl2OXKyWi9MrUysny91li5jvAlQ2mw-Rq0_coBGYyNqqyC45sQY3uKtxZUVnsqaz9IDrBhBtAUUsnHV700jpPgw47JR-_K4R7HfyRuH2rgo?purpose=inline)

[polymersearch.com](https://www.polymersearch.com/google-sheets-dashboard/google-sheets-kpi-dashboard?utm_source=chatgpt.com)

### **Common Chart Types**

[How to Make a Pie Chart in Google Sheets? \[Secret of Creating Stunning Charts\] | Datapad](https://images.openai.com/static-rsc-4/Y23AjFhnl3PUL1AfdhxkGKercZXwKyjOEiFvvPxsPJpMzPyNxJ_R1_SPVrEh3IUXoBz6qxcder3_FzV_jhl6NebpABRb_EelXTvpREpjzTTN_eKSHMHNtPq09Smt8wARpmLLdMZiR5pAyf01QOkGg0cGWGPJAxiULkqfR0E_6yo?purpose=inline)

**1. Column Chart**

Compares values across different categories using vertical bars.

*Example:* Compare sales of different executives.

[How to Make a Pie Chart in Google Sheets? \[Secret of Creating Stunning Charts\] | Datapad](https://images.openai.com/static-rsc-4/hiGXno6_E6x6zq6XnB2z_RSCBu209GeE5tAnDsjFysrDluYy8sBnIVy4NNBp92p-IcC4RHR1jFyl_qo8E-scTpzepelSnBc6B1Hj_gbhZzXW2ZE74GQo_dlsilRAnhaMOxecE_BTsiejLsB1sqNHqvXsuEAqOpzgnwuRJxFg9lg?purpose=inline)

**2. Pie Chart**

Shows how different categories contribute to a total.

*Example:* Percentage of sales contributed by each region.

[How to Make Bar Graphs in Google Sheets: Easiest Method In 2025 | Datapad](https://images.openai.com/static-rsc-4/sXGDwR7-f19rUg4yXwcB7OTZy9rnlDoZz1wT_rhQjM4wL5pJO-SZBNK2PyHn6P_G6_eGrNm6Wim25sFBshad0YPpwxfYnZ_sYSYRTXhBxEnTeWq6VJ9TGyDAy4lppYZvyBBCDJB9Vn1YlAQFer1eqB1DKY4-ie8YDfsFY245iJU?purpose=inline)

**3. Line Chart**

Shows trends and changes over time.

*Example:* Monthly sales performance.

[How to Make Bar Graphs in Google Sheets: Easiest Method In 2025 | Datapad](https://images.openai.com/static-rsc-4/OTE4R1Z7_Ma6fshtRtZfF4PYDg7IXgnR5MDFcLHr3EzQZnWxajjoEy94qbI685JZppHzuWHCYXHkQ3CzStWwkqZe6jSfwzMjW1Geq5bMz9JEoJDtATE2pR0051w4XnshpstHXCEsvDYIIudyo2EcupMuf0wyLb-lWuVzpP0HBQw?purpose=inline)

**4. Bar Chart**

Compares categories using horizontal bars.

*Example:* Compare sales across different products.

**Practical Exercise:**

Create a Column Chart using Sales Executive and Sales columns.

## **4. Sorting in Google Sheets**

**What is Sorting?**

Sorting means arranging data in a particular order, such as alphabetical order or numerical order.

Google Sheets provides two common sorting options:

| Sorting Option | Description      |
| -------------- | ---------------- |
| Sort A → Z     | Ascending order  |
| Sort Z → A     | Descending order |

### **Example 1: Sort Sales from Highest to Lowest**

1. Select the entire dataset, including headings.
2. Click **Data → Sort range → Advanced range sorting options**.
3. Check **Data has header row**.
4. Select the Sales column.
5. Choose **Z → A**.
6. Click Sort.

[How to Sort in Google Sheets](https://images.openai.com/static-rsc-4/OsaxIGYuCaNrfwEA6L7oFkfcKRkWcFFKTWZTR58ADjoZxcnhTOrzdZBFeOXGIU4sdyv4qTQWE6tDAmJSFd7uZhabQZmTKdkWewl3orYpA1TPuBciKI3sxcuIURQh9tH4wtQf2EKWsSN7mCVe62rC0IurAMyg4EWwBYXRmQbTUMU?purpose=inline)

[smallbiztrends.com](https://smallbiztrends.com/how-to-sort-in-google-sheets/?utm_source=chatgpt.com)

**Expected Result:**

| Sales Executive | Sales  |
| --------------- | ------ |
| Salman          | 90,000 |
| Zoya            | 85,000 |
| Ahmed           | 75,000 |
| Imran           | 60,000 |
| Sara            | 55,000 |
| Fatima          | 45,000 |
| Sameer          | 40,000 |
| Ayesha          | 35,000 |

### **Example 2: Sort Names Alphabetically**

1. Select the entire dataset.
2. Go to **Data → Sort range**.
3. Select Sales Executive.
4. Choose **A → Z**.
5. Click Sort.

**Important:** Always sort the entire dataset rather than a single column. Otherwise, the records may become mismatched.

## **5. Filtering in Google Sheets**

**What is Filtering?**

Filtering allows us to display only those records that meet specific conditions while temporarily hiding the remaining records.

### **Steps to Apply a Filter**

1. Select the dataset, including headings.
2. Click **Data → Create a filter**.
3. Filter icons will appear beside the column headings.
4. Click the filter icon of the column you want to filter.
5. Select or deselect the required values.
6. Click OK.

[Cómo trabajar con Google Sheets](https://images.openai.com/static-rsc-4/gJ3gpWvvi1Dfdmq4wycTgZrb3kJMIJEzjLcLwDSaiFmeR71pwvgrb1LAwz4T3ExERkeuv_vM-eT17QUPX-nxxBSvsoHzm4yu7gwKex0oztVyc3-h2sjOzqtDGLNZeOrXmeZ89Hu-0usjAy8HEcRvLn6L1JbFntvph8WnU7_DjGs?purpose=inline)

[blog.cainetwork.com](https://blog.cainetwork.com/como-trabajar-con-google-sheets/?utm_source=chatgpt.com)

### **Example 1: Display Only North Region Sales**

1. Click the filter icon beside Region.
2. Uncheck Select all.
3. Select North.
4. Click OK.

**Expected Result:**

| Sales Executive | Region | Product | Sales  |
| --------------- | ------ | ------- | ------ |
| Ahmed           | North  | Laptop  | 75,000 |
| Imran           | North  | Mobile  | 60,000 |

### **Example 2: Display Sales Greater Than ₹50,000**

1. Click the filter icon beside Sales.
2. Select **Filter by condition**.
3. Choose **Greater than**.
4. Enter `50000`.
5. Click OK.

Only records with sales above ₹50,000 will be displayed.

### **Removing a Filter**

- Click the filter icon and select all values to display all records again.
- Alternatively, go to **Data → Remove filter** to turn off filtering.
