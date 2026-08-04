# Excel Data Validation

### Tutorial & Practice Notes – Hotel Industry Example

## 1. What is Data Validation?

**Data Validation** is an Excel feature used to control what type of data a user can enter into a cell.

For example, in a hotel booking system, we may want to ensure that:

* Room Type is only **Standard, Deluxe, or Suite**
* Number of Nights is between **1 and 30**
* Guest Rating is between **1 and 5**
* Payment Mode is selected from a predefined list
* Check-in Date falls within an allowed period

Data Validation helps **reduce data-entry errors and maintain consistent data**.

To access it:

**Data → Data Tools → Data Validation**

---

# 2. Sample Hotel Booking Data

Create the following worksheet in Excel.

| Booking ID | Guest Name          | City      | Room Type | Check-in Date | Nights | Guests | Room Rate (SAR) | Payment Mode | Guest Rating |
| ---------- | ------------------- | --------- | --------- | ------------- | -----: | -----: | --------------: | ------------ | -----------: |
| BK001      | Ahmed Al-Qahtani    | Riyadh    | Deluxe    | 05-Aug-2026   |      3 |      2 |             650 | Mada Card    |            5 |
| BK002      | Mohammed Al-Harbi   | Jeddah    | Standard  | 06-Aug-2026   |      2 |      1 |             400 | Apple Pay    |            4 |
| BK003      | Faisal Al-Otaibi    | Dammam    | Suite     | 08-Aug-2026   |      4 |      3 |            1100 | Credit Card  |            5 |
| BK004      | Khalid Al-Shammari  | Mecca     | Deluxe    | 10-Aug-2026   |      2 |      2 |             700 | Cash         |            3 |
| BK005      | Abdullah Al-Dossari | Medina    | Standard  | 12-Aug-2026   |      5 |      2 |             450 | Mada Card    |            4 |
| BK006      | Omar Al-Mutairi     | Abha      | Suite     | 15-Aug-2026   |      3 |      4 |            1200 | Credit Card  |            5 |
| BK007      | Saad Al-Zahrani     | Al Khobar | Deluxe    | 18-Aug-2026   |      1 |      2 |             600 | Apple Pay    |            4 |
| BK008      | Nasser Al-Hazmi     | Taif      | Standard  | 20-Aug-2026   |      4 |      1 |             380 | Cash         |            3 |
| BK009      | Ibrahim Al-Ghamdi   | Tabuk     | Suite     | 22-Aug-2026   |      2 |      3 |            1050 | Mada Card    |            5 |
| BK010      | Majed Al-Anazi      | Hail      | Deluxe    | 25-Aug-2026   |      3 |      2 |             675 | Credit Card  |            4 |

We will configure Data Validation rules so that new booking records follow the hotel's requirements.

---

# 3. List Validation – Room Type

We want users to select the room type rather than type it manually.

Allowed room types are:

```text
Standard
Deluxe
Suite
```

### Steps

1. Select the cells under **Room Type**.
2. Go to **Data → Data Validation**.
3. Under **Allow**, select **List**.
4. In **Source**, enter:

```text
Standard,Deluxe,Suite
```

5. Click **OK**.

A drop-down arrow will now appear when the cell is selected.

### Try It

Select a Room Type cell and choose **Deluxe** from the drop-down.

---

# 4. List Validation – City

We can also prevent users from entering different spellings of city names.

Allowed cities:

```text
Riyadh
Jeddah
Dammam
Mecca
Medina
Abha
Al Khobar
Taif
Tabuk
Hail
```

For a small list, these values can be stored separately in the worksheet and used as the source for the Data Validation list.

For example, place them in:

**M2:M11**

Then:

1. Select the City cells.
2. Open **Data Validation**.
3. Select **List**.
4. Set Source to:

```excel
=$M$2:$M$11
```

5. Click **OK**.

This approach is preferable when the list contains many items.

---

# 5. Whole Number Validation – Nights

Suppose the hotel allows guests to book between:

**1 and 30 nights**

### Steps

1. Select the **Nights** cells.
2. Open **Data Validation**.
3. Set **Allow** to `Whole number`.
4. Set **Data** to `between`.
5. Enter:

**Minimum:** `1`
**Maximum:** `30`

6. Click **OK**.

### Test

Try entering:

```text
45
```

Excel should prevent the entry if an appropriate Error Alert is enabled.

---

# 6. Whole Number Validation – Guests

Suppose each booking can contain between **1 and 6 guests**.

Set Data Validation to:

| Setting | Value        |
| ------- | ------------ |
| Allow   | Whole number |
| Data    | Between      |
| Minimum | 1            |
| Maximum | 6            |

Valid examples:

`1`, `3`, `6`

Invalid examples:

`0`, `8`, `-2`

---

# 7. Decimal Validation – Room Rate

Suppose the hotel's room rates must be between:

**SAR 300 and SAR 2,500**

Select the **Room Rate** cells and configure:

| Setting | Value   |
| ------- | ------- |
| Allow   | Decimal |
| Data    | Between |
| Minimum | 300     |
| Maximum | 2500    |

Now values such as **650**, **1250**, and **1999.50** are allowed.

A value such as **2800** should be rejected.

---

# 8. List Validation – Payment Mode

The hotel accepts the following payment methods:

```text
Cash
Mada Card
Credit Card
Apple Pay
Bank Transfer
```

Select the **Payment Mode** cells.

Go to:

**Data → Data Validation → List**

Enter the Source:

```text
Cash,Mada Card,Credit Card,Apple Pay,Bank Transfer
```

Click **OK**.

Users can now select a payment method from the drop-down.

---

# 9. Whole Number Validation – Guest Rating

The hotel asks guests to rate their experience from:

**1 = Poor**
to
**5 = Excellent**

Configure the Guest Rating cells as:

| Setting | Value        |
| ------- | ------------ |
| Allow   | Whole number |
| Data    | Between      |
| Minimum | 1            |
| Maximum | 5            |

### Test

Try entering:

`4` → Valid

`5` → Valid

`7` → Invalid

`0` → Invalid

---

# 10. Date Validation – Check-in Date

Suppose the hotel is currently accepting bookings only for **August 2026**.

Select the Check-in Date cells.

Configure:

| Setting    | Value       |
| ---------- | ----------- |
| Allow      | Date        |
| Data       | Between     |
| Start Date | 01-Aug-2026 |
| End Date   | 31-Aug-2026 |

Now:

**15-Aug-2026** → Valid

**10-Sep-2026** → Invalid

---

# 11. Text Length Validation – Guest Name

Data Validation can also control the number of characters entered.

Suppose Guest Name cannot exceed **40 characters**.

Select the Guest Name cells and configure:

| Setting | Value                 |
| ------- | --------------------- |
| Allow   | Text length           |
| Data    | Less than or equal to |
| Maximum | 40                    |

Excel will reject names containing more than 40 characters.

---

# 12. Input Message

An **Input Message** provides instructions to users before they enter data.

For example, select the **Guest Rating** cells.

Open:

**Data → Data Validation → Input Message**

Enter:

**Title:**

```text
Guest Rating
```

**Input Message:**

```text
Enter a rating between 1 and 5.
```

Click **OK**.

Now select the cell.

Excel will display the instruction beside the selected cell.

---

# 13. Error Alert

An **Error Alert** displays a message when invalid data is entered.

For example, select the **Nights** cells and open:

**Data Validation → Error Alert**

Set:

**Style:** `Stop`

**Title:**

```text
Invalid Number of Nights
```

**Error Message:**

```text
Please enter a value between 1 and 30.
```

Click **OK**.

Now try entering:

```text
40
```

Excel displays your custom error message and prevents the invalid entry.

---

# 14. Types of Error Alerts

Excel provides three Error Alert styles.

| Style           | Purpose                                    |
| --------------- | ------------------------------------------ |
| **Stop**        | Prevents invalid data from being entered   |
| **Warning**     | Warns the user but allows them to continue |
| **Information** | Informs the user but allows the value      |

For strict hotel booking rules, **Stop** is generally the most appropriate.

---

# 15. Summary of Validation Rules

Your completed Hotel Booking worksheet can use the following rules:

| Column        | Validation Type | Rule                          |
| ------------- | --------------- | ----------------------------- |
| Booking ID    | —               | —                             |
| Guest Name    | Text Length     | Maximum 40 characters         |
| City          | List            | Select from city list         |
| Room Type     | List            | Standard, Deluxe, Suite       |
| Check-in Date | Date            | 01-Aug to 31-Aug-2026         |
| Nights        | Whole Number    | 1–30                          |
| Guests        | Whole Number    | 1–6                           |
| Room Rate     | Decimal         | SAR 300–2,500                 |
| Payment Mode  | List            | Cash, Mada, Credit Card, etc. |
| Guest Rating  | Whole Number    | 1–5                           |

---

# Practice Exercise

Create a new worksheet called **Hotel Bookings** with these columns:

```text
Booking ID
Guest Name
City
Room Type
Check-in Date
Nights
Guests
Room Rate
Payment Mode
Guest Rating
```

Apply the following Data Validation rules:

1. Create a drop-down for **City**.
2. Create a drop-down containing Standard, Deluxe and Suite for **Room Type**.
3. Allow only August 2026 dates for **Check-in Date**.
4. Allow **1–30** for Nights.
5. Allow **1–6** for Guests.
6. Allow room rates between **SAR 300 and SAR 2,500**.
7. Create a drop-down for **Payment Mode**.
8. Allow only **1–5** for Guest Rating.
9. Add an Input Message to the **Guest Rating** column.
10. Add a **Stop Error Alert** to the Nights column.

### Challenge

After creating the validation rules, test your worksheet by deliberately entering:

* Room Type: `Premium`
* Nights: `50`
* Guests: `10`
* Room Rate: `3000`
* Check-in Date: `15-Sep-2026`
* Guest Rating: `8`

Observe how Excel responds to each invalid value.

## Key Takeaway

**Data Validation controls what users are allowed to enter into Excel cells.**

It is especially useful when creating **forms, booking sheets, employee records, inventory systems, sales reports, and other worksheets where accurate and consistent data entry is important.**
