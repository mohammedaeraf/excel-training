# Microsoft Excel Tutorial: Creating Charts (Column Chart & Line Chart)

## 1. Introduction to Charts in Excel

Charts are graphical representations of data that help us understand, compare, and analyse information easily.

Instead of looking at numbers in a table, we can use charts to present data visually.

For example, a company may want to compare the Target Sales and Actual Sales achieved by different sales executives.

Excel provides different types of charts, including:

| Chart Type   | Purpose                                      |
| ------------ | -------------------------------------------- |
| Column Chart | Comparing values across different categories |
| Bar Chart    | Comparing values using horizontal bars       |
| Line Chart   | Showing trends and changes in data           |
| Pie Chart    | Showing proportions or percentages           |
| Area Chart   | Showing changes in values over time          |

In this tutorial, we will learn how to create:

1. Column Chart
2. Line Chart

---

## 2. Understanding the Sales Dataset

We will use the following dataset to demonstrate chart creation.

### Sales Performance Data

| Sales Executive | Target Sales | Actual Sales |
| --------------- | -----------: | -----------: |
| Ahmed           |       100000 |       125000 |
| Fatima          |       120000 |       110000 |
| John            |        90000 |        90000 |
| Sara            |       150000 |       175000 |
| David           |       110000 |        85000 |
| Ayesha          |       130000 |       145000 |
| Peter           |       100000 |        95000 |
| Zain            |       140000 |       160000 |

**Important:** Enter the sales figures as numbers without manually typing the currency symbol or commas. You can apply Indian Rupee currency formatting later.

---

## 3. What is a Column Chart?

A Column Chart is used to compare values across different categories.

In our example, we want to compare the Target Sales and Actual Sales of each sales executive.

Each executive will have two columns:

- Target Sales
- Actual Sales

This helps us quickly identify who achieved their target and who did not.

### Steps to Create a Column Chart

**Step 1: Select the Data**

1. Open Microsoft Excel.
2. Enter the Sales Performance dataset.
3. Select the complete data range, including the column headings.

For example:

`A1:C9`

**Step 2: Insert a Column Chart**

1. Click the Insert tab.
2. Locate the Charts section.
3. Click Insert Column or Bar Chart.
4. Select 2-D Column.
5. Choose Clustered Column.

Excel will automatically generate a Column Chart.

**Step 3: Add Chart Title**

1. Click the Chart Title.
2. Replace the default title with:

`Sales Target vs Actual Sales`

**Step 4: Add Axis Titles**

1. Select the chart.
2. Click the Chart Elements (+) button.
3. Enable Axis Titles.
4. Enter the following:

- Horizontal Axis: Sales Executives
- Vertical Axis: Sales Amount (₹)

**Step 5: Add Data Labels**

1. Click the Chart Elements (+) button.
2. Enable Data Labels.

The actual sales figures will now appear above the columns.

**Step 6: Format the Chart**

You can customise your chart by:

- Changing the chart colours.
- Selecting a different chart style.
- Adjusting the chart size.
- Changing the font size.
- Formatting the vertical axis as currency.

### What Does the Column Chart Show?

The Column Chart helps us compare Target Sales against Actual Sales for each executive.

For example:

- Ahmed achieved more than his target.
- Fatima did not achieve her target.
- John achieved exactly his target.
- Sara exceeded her target.
- David did not achieve his target.

---

## 4. What is a Line Chart?

A Line Chart is used to represent trends and changes in data.

It connects individual data points using lines, making it easier to identify patterns.

In our example, we can use a Line Chart to compare Target Sales and Actual Sales across all eight sales executives.

Although our dataset represents different employees rather than time periods, a Line Chart can still demonstrate how two sets of values vary across categories.

**Note:** Line Charts are especially useful when analysing trends over time, such as monthly sales, yearly revenue, or website traffic.

### Steps to Create a Line Chart

**Step 1: Select the Data**

1. Select the complete dataset, including headings.
2. Select the range:

`A1:C9`

**Step 2: Insert a Line Chart**

1. Click the Insert tab.
2. Locate the Charts section.
3. Click Insert Line or Area Chart.
4. Select 2-D Line.
5. Choose Line with Markers.

Excel will generate a Line Chart containing two lines:

- Target Sales
- Actual Sales

**Step 3: Add Chart Title**

Change the chart title to:

`Sales Performance Comparison`

**Step 4: Add Axis Titles**

Enable Axis Titles using the Chart Elements (+) button.

Enter:

- Horizontal Axis: Sales Executives
- Vertical Axis: Sales Amount (₹)

**Step 5: Add Data Labels**

Enable Data Labels to display the sales values on the chart.

**Step 6: Format the Chart**

Customise the chart by:

- Changing line colours.
- Increasing line thickness.
- Displaying markers.
- Adding a legend.
- Formatting the vertical axis as currency.

### What Does the Line Chart Show?

The Line Chart allows us to observe the differences between Target Sales and Actual Sales.

For example:

- Ahmed's actual sales are higher than his target.
- Fatima's actual sales are lower than her target.
- Sara has the highest actual sales.
- David has the lowest actual sales.

---

## 5. Difference Between Column Chart and Line Chart

| Feature             | Column Chart               | Line Chart                  |
| ------------------- | -------------------------- | --------------------------- |
| Appearance          | Vertical columns           | Connected lines             |
| Main Purpose        | Comparing values           | Showing trends and patterns |
| Best Used For       | Comparing sales executives | Tracking monthly sales      |
| Data Representation | Individual columns         | Connected data points       |
| Example             | Target vs Actual Sales     | Monthly Sales Growth        |

---

## 6. Practical Exercise

Use the Sales Performance dataset to complete the following tasks.

### Exercise A: Column Chart

1. Create a Clustered Column Chart.
2. Set the chart title as Sales Target vs Actual Sales.
3. Add horizontal and vertical axis titles.
4. Display data labels.
5. Change the chart style.
6. Format the vertical axis using Indian Rupee currency.
7. Identify the executives who exceeded their sales targets.

### Exercise B: Line Chart

1. Create a Line Chart with Markers.
2. Set the chart title as Sales Performance Comparison.
3. Add axis titles.
4. Display data labels.
5. Change the line colours.
6. Display the legend.
7. Identify the executive with the highest actual sales.

### Exercise C: Analysis Questions

Answer the following questions based on the dataset:

1. Which sales executive achieved the highest actual sales?
2. Which sales executive achieved the lowest actual sales?
3. How many executives exceeded their targets?
4. How many executives failed to achieve their targets?
5. Which executive achieved exactly 100% of their target?
6. What is the total target sales of all executives?
7. What is the total actual sales of all executives?

---

## 7. Important Excel Charting Concepts

**Chart Title:** The heading displayed at the top of a chart.

**Horizontal Axis (X-Axis):** Usually displays categories, such as sales executive names.

**Vertical Axis (Y-Axis):** Usually displays numerical values, such as sales amounts.

**Legend:** Identifies the different data series displayed in a chart.

**Data Labels:** Display the actual numerical values on the chart.

**Chart Elements:** Additional components such as axis titles, gridlines, legends, and data labels.

**Chart Styles:** Predefined formatting options that change the appearance of a chart.

---

## 8. Important Points to Remember

1. Always select the correct data range before inserting a chart.
2. Include column headings so Excel can identify the data series.
3. Choose the chart type based on the purpose of your analysis.
4. Use Column Charts for comparing different categories.
5. Use Line Charts primarily for analysing trends over time.
6. Always provide a meaningful chart title.
7. Use axis titles wherever necessary.
8. Avoid unnecessary colours and decorative effects.
9. Keep charts simple, clear, and easy to understand.

---

## 9. Conclusion

Charts are powerful tools in Microsoft Excel that help convert numerical data into meaningful visual information.

Column Charts help compare different categories, while Line Charts help identify trends and patterns.

Learning to create and format charts is an important skill for anyone working with data in Excel.

**Practice these chart types regularly to improve your Excel skills!**
