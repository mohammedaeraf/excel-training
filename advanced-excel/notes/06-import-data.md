# Microsoft Excel – Lesson: Importing CSV Data

## 1. What is a CSV File?

CSV stands for **Comma-Separated Values**.

A CSV file stores tabular data in plain text format, where individual values are separated by commas.

CSV files are commonly used to transfer data between applications such as Excel, databases and accounting software.

## 2. Sample Employee CSV Data

Create a text file using Notepad and enter the following data:

```csv
Employee ID,First Name,Last Name
E101,Ahmed,Khan
E102,Fatima,Sheikh
E103,John,Mathew
E104,Sara,Joseph
E105,David,DSouza
E106,Ayesha,Rahman
E107,Peter,Fernandes
E108,Zain,Ahmed
E109,Grace,Thomas
E110,Imran,Ali
E111,Omar,Abdullah
E112,Maria,Dias
E113,Daniel,Wilson
E114,Sana,Patel
E115,Rahul,Sharma
E116,Noor,Hussain
E117,Kevin,Martins
E118,Anaya,Verma
E119,Yusuf,Ibrahim
E120,Emily,Robertson
```

Save the file as:

`EmployeeData.csv`

**Important:** While saving in Notepad, select Save as type: All Files and ensure the filename ends with `.csv`.

## 3. Method 1: Open CSV File Directly in Excel

1. Open Microsoft Excel.
2. Click File → Open → Browse.
3. Locate `EmployeeData.csv`.
4. Select the file and click Open.

Excel will display the employee data in separate columns.

## 4. Method 2: Import CSV Using Data Tab

1. Open a new Excel workbook.
2. Go to the **Data** tab.
3. Click **From Text/CSV**.
4. Browse and select `EmployeeData.csv`.
5. Excel displays a preview of the data.
6. Verify that the delimiter is set to **Comma**.
7. Click **Load**.

The employee data will be imported into your worksheet.

## 5. Understanding the Imported Data

After importing, you should see three columns:

| Employee ID | First Name | Last Name |
| ----------- | ---------- | --------- |
| E101        | Ahmed      | Khan      |
| E102        | Fatima     | Sheikh    |
| E103        | John       | Mathew    |
| E104        | Sara       | Joseph    |
| E105        | David      | DSouza    |

There should be 20 employee records, excluding the heading row.

## 6. Practice Exercise

After importing the CSV file, perform the following tasks:

1. Rename the worksheet to `Employee Data`.
2. Make the column headings bold.
3. Apply borders to the employee data.
4. Adjust column widths.
5. Apply a suitable fill colour to the heading row.
6. Save the workbook as `EmployeeData.xlsx`.

## 7. Important Points to Remember

- CSV files generally use commas to separate values.
- CSV files do not preserve Excel formatting, formulas or multiple worksheets.
- Opening a CSV directly in Excel does not convert the original file into an XLSX file.
- Use **Data → From Text/CSV** when you want to import and preview the data before loading it.
- Save the imported workbook as `.xlsx` if you want to retain Excel formatting and features.
