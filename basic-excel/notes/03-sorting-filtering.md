# Microsoft Excel Tutorial: Sorting and Filtering Data

## 1. Introduction

Microsoft Excel provides two important features to manage and analyse large amounts of data:

1. **Sorting** – Arranging data in a specific order.
2. **Filtering** – Displaying only the data that meets certain conditions.

These features help us organise information, find specific records, and analyse data quickly.

For example, consider an employee database containing employee names, departments, salaries, cities, joining dates, and performance ratings.

We can use Sorting to arrange employees by salary and Filtering to display only employees working in the IT department.

---

## 2. Understanding Sorting in Excel

**Sorting** means arranging data in a particular order.

Excel supports different types of sorting:

| Sorting Type        | Description                   |
| ------------------- | ----------------------------- |
| A to Z              | Alphabetical ascending order  |
| Z to A              | Alphabetical descending order |
| Smallest to Largest | Numerical ascending order     |
| Largest to Smallest | Numerical descending order    |
| Oldest to Newest    | Date ascending order          |
| Newest to Oldest    | Date descending order         |

### Example 1: Sorting Names Alphabetically

Suppose you have the following employee names:

| Employee Name |
| ------------- |
| Zoya Ahmed    |
| Ahmed Khan    |
| Priya Rao     |
| Danish Ali    |
| Rahul Shetty  |

**Steps:**

1. Select any cell in the Employee Name column.
2. Go to the **Data** tab.
3. Click **Sort A to Z**.
4. Excel will arrange the names alphabetically.

Result:

| Employee Name |
| ------------- |
| Ahmed Khan    |
| Danish Ali    |
| Priya Rao     |
| Rahul Shetty  |
| Zoya Ahmed    |

### Example 2: Sorting Salary

Suppose you want to identify the highest-paid employee.

**Steps:**

1. Click any cell in the Salary column.
2. Go to the Data tab.
3. Click **Sort Largest to Smallest**.
4. Excel will arrange employees according to their salaries, with the highest salary appearing first.

Similarly, choose **Sort Smallest to Largest** to display the lowest salary first.

### Important: Sort the Entire Dataset

When sorting employee records, always ensure that the entire dataset is sorted together.

For example, if you sort only the Salary column without the corresponding employee records, employee names and salaries may no longer match.

Excel usually detects the surrounding data and asks whether you want to expand the selection.

Always choose:

**Expand the selection → Sort**

---

## 3. Understanding Filtering in Excel

**Filtering** means displaying only those records that satisfy specific conditions while temporarily hiding the remaining records.

For example:

- Display only IT department employees.
- Display employees from Bangalore.
- Display employees earning more than ₹40,000.
- Display employees with Excellent performance.

### How to Apply Filters

**Steps:**

1. Select any cell inside your dataset.
2. Go to the **Data** tab.
3. Click **Filter**.
4. You will notice small dropdown arrows appearing in the column headings.
5. Click the dropdown arrow of the column you want to filter.
6. Select the required values or conditions.
7. Click OK.

**Keyboard Shortcut:** `Ctrl + Shift + L`

### Example 1: Filter IT Department Employees

Suppose you want to display only employees working in the IT department.

**Steps:**

1. Click the dropdown arrow in the Department column.
2. Uncheck Select All.
3. Select IT.
4. Click OK.

Excel will display only employees belonging to the IT department.

### Example 2: Filter Employees Earning More Than ₹40,000

**Steps:**

1. Click the dropdown arrow in the Salary column.
2. Select Number Filters.
3. Click Greater Than.
4. Enter `40000`.
5. Click OK.

Excel will display employees whose salary is greater than ₹40,000.

### Example 3: Filter Employees by City

Suppose you want to display employees from Mangalore.

**Steps:**

1. Click the dropdown arrow in the City column.
2. Uncheck Select All.
3. Select Mangalore.
4. Click OK.

Only employees from Mangalore will be displayed.

---

## 4. Types of Filters in Excel

Excel provides different filtering options depending on the type of data.

### A. Text Filters

Used when filtering text-based information.

Examples:

- Equals
- Does Not Equal
- Begins With
- Ends With
- Contains

Example: Display employees whose names begin with the letter A.

### B. Number Filters

Used when filtering numerical information.

Examples:

- Equals
- Greater Than
- Less Than
- Between
- Top 10

Example: Display employees earning between ₹30,000 and ₹50,000.

### C. Date Filters

Used when filtering dates.

Examples:

- Before
- After
- Between
- This Month
- Last Year

Example: Display employees who joined after 1 January 2022.

---

## 5. Applying Multiple Filters

Excel allows us to apply filters to multiple columns simultaneously.

For example, suppose you want to display:

**Female employees working in the IT department.**

Steps:

1. Apply a filter to the Gender column and select Female.
2. Apply a filter to the Department column and select IT.
3. Excel will display only records satisfying both conditions.

Another example:

Display employees who:

- Work in the Finance department.
- Earn more than ₹40,000.

Apply the Department filter first and then the Salary filter.

**Remember:** When filtering multiple columns, Excel displays records that satisfy all the applied column filters.

---

## 6. Custom Sorting (Multiple-Level Sorting)

Sometimes we need to sort data using more than one column.

Example:

Sort employees using the following conditions:

1. Department – A to Z.
2. Salary – Largest to Smallest.

**Steps:**

1. Select any cell inside the dataset.
2. Go to the Data tab.
3. Click **Sort**.
4. Ensure My data has headers is selected.
5. Under Sort by, select Department.
6. Under Order, select A to Z.
7. Click Add Level.
8. Under Then by, select Salary.
9. Under Order, select Largest to Smallest.
10. Click OK.

Excel will first arrange employees department-wise and then arrange employees within each department according to salary.

---

## 7. Removing Filters

To display all records again:

**Option 1:** Go to Data → Clear.

**Option 2:** Open the filter dropdown and select Clear Filter From the relevant column.

**Option 3:** Click Data → Filter to turn off filtering completely.

Note: Clearing a filter displays all records again. It does not delete the data.

---

## 8. Practical Exercises

Use the Employee Performance Dataset provided by your trainer to complete the following exercises.

### Exercise A: Sorting

1. Sort Employee Names from A to Z.
2. Sort Employee Names from Z to A.
3. Arrange salaries from Smallest to Largest.
4. Arrange salaries from Largest to Smallest.
5. Arrange employees by Joining Date from Oldest to Newest.
6. Sort employees by Department alphabetically.

### Exercise B: Filtering

1. Display only IT department employees.
2. Display only female employees.
3. Display employees from Mangalore.
4. Display employees earning more than ₹40,000.
5. Display employees with Excellent performance.
6. Display employees who joined in 2022.
7. Display Finance employees from Bangalore.
8. Display IT employees earning more than ₹50,000.

### Exercise C: Advanced Tasks

1. Display female employees working in the IT department.
2. Display employees earning between ₹35,000 and ₹50,000.
3. Display employees with Excellent or Very Good performance.
4. Sort employees by Department and then by Salary (Highest to Lowest).
5. Display employees who joined after 1 January 2022 and earn more than ₹35,000.

---

## 9. Important Points to Remember

1. Sorting changes the order in which records are displayed.
2. Filtering temporarily hides records that do not meet the selected conditions.
3. Always sort the complete dataset, not just an individual column.
4. Excel filters can be applied to multiple columns.
5. Text, numbers, and dates have different filtering options.
6. Use `Ctrl + Shift + L` to quickly enable or disable filters.
7. Removing filters does not delete any records.

---

## 10. Conclusion

Sorting and Filtering are essential Excel skills used in offices, businesses, accounting, HR, sales, and data analysis.

With these features, you can easily organise large datasets, identify important information, and make better decisions.

**Practice regularly to become confident in using Microsoft Excel!**
