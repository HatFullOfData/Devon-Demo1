# Power Query Training – Exercise Data Files

This repository contains sample data files for a 2-hour Power Query transformations training session.
Delegates can download the files and follow the exercises using Power BI Desktop or Excel.

---

## File Structure

```
customers.csv          – 20 customers (shops, gyms and schools)
products.csv           – 30 sports-goods products
orders/
    2025_01.csv        – January 2025 orders
    2025_02.csv        – February 2025 orders
    ...
    2025_12.csv        – December 2025 orders
```

---

## File Descriptions

### customers.csv

| Column | Description |
|---|---|
| CustomerID | Unique ID (C001–C020) |
| CustomerName | Business name (shop, gym or school) |
| ContactName | Full name in a single column |
| Phone | Contact phone number |
| Email | Contact e-mail address |
| Address | Full address in a single column |
| CustomerType | Shop / Gym / School |
| CreditLimit | Credit limit stored as formatted text (e.g. `£3,000`) |
| AccountOpenedDate | Date stored as a date-time value (e.g. `2023-06-15 09:30:00`) |
| Region | UK region |

### products.csv

| Column | Description |
|---|---|
| ProductID | Unique ID (P001–P030) |
| ProductName | Product name |
| Category\|SubCategory | Category and sub-category in a single column, separated by `\|` |
| Brand | Brand name |
| Price | Price stored as formatted text (e.g. `£24.99`) |
| StockQty | Stock quantity stored as text |
| Weight_Unit | Weight with unit in a single column (e.g. `410g`, `1.5kg`, `22.5kg`) |
| Description | Short product description |

### orders/2025_MM.csv (12 files)

| Column | Description |
|---|---|
| OrderID | Unique order reference (e.g. `ORD-2025-1001`) |
| OrderDateTime | Order date-time stored as a date-time value (e.g. `2025-01-04 07:47:17`) |
| CustomerID | Links to `customers.csv` |
| ProductID | Links to `products.csv` |
| Qty | Quantity stored as decimal text (e.g. `3.0`) |
| UnitPrice | Unit price stored as formatted text (e.g. `£19.99`) |
| Discount | Discount stored as percentage text (e.g. `10%`) |
| TotalAmount | Total stored as formatted text (e.g. `£59.97`) |
| Status | Order status – contains inconsistent capitalisation |
| DeliveryNotes | Free-text delivery note – some entries have leading/trailing spaces |

---

## Expected Transformations

The data has been deliberately designed to require the following common Power Query transformations.
Use this as a guide when preparing the session.

### 1. Split Column by Delimiter
**File:** `customers.csv`, column **ContactName**  
*Problem:* First name and last name are in a single column (e.g. `James Wilson`).  
*Fix:* **Split Column → By Delimiter → Space → Left-most delimiter** to produce `FirstName` and `LastName`.

---

### 2. Split Column by Delimiter (multi-value address)
**File:** `customers.csv`, column **Address**  
*Problem:* Street, city, county and postcode are combined in one column, separated by commas (e.g. `12 High Street, Manchester, Greater Manchester, M1 2AB`).  
*Fix:* **Split Column → By Delimiter → Comma** and rename the resulting columns to `Street`, `City`, `County`, `PostCode`.

---

### 3. Split Column by Delimiter (pipe-separated)
**File:** `products.csv`, column **Category|SubCategory**  
*Problem:* Category and sub-category are stored together, separated by `|` (e.g. `Team Sports|Football`).  
*Fix:* **Split Column → By Delimiter → |** and rename the resulting columns to `Category` and `SubCategory`.

---

### 4. Split Column – Extract Number from Unit
**File:** `products.csv`, column **Weight_Unit**  
*Problem:* The numeric weight and the unit of measure are in the same column (e.g. `410g`, `1.5kg`, `22.5kg`).  
*Fix:* **Split Column → By Non-Digit to Digit (or By Digit to Non-Digit)** to separate the number from the unit, then rename to `Weight` and `WeightUnit` and change `Weight` to a *Decimal Number* type.

---

### 5. Remove Time from a Date
**File:** `customers.csv`, column **AccountOpenedDate**; `orders/2025_MM.csv`, column **OrderDateTime**  
*Problem:* Date columns include a time component (e.g. `2023-06-15 09:30:00`), making grouping and filtering by date unreliable.  
*Fix:* Change the column data type to **Date** (not *Date/Time*) – Power Query will strip the time automatically. Alternatively use **Transform → Date → Date Only**.

---

### 6. Remove Currency Symbol and Change to Number
**File:** `customers.csv`, column **CreditLimit**; `products.csv`, column **Price**; `orders/2025_MM.csv`, columns **UnitPrice** and **TotalAmount**  
*Problem:* Monetary values are stored as text with a `£` prefix and sometimes a thousands comma (e.g. `£3,000`, `£24.99`).  
*Fix:* **Transform → Replace Values** – replace `£` with nothing, then replace `,` with nothing, then **Change Type → Decimal Number** (or *Currency*).

---

### 7. Remove Percentage Symbol and Convert to Decimal
**File:** `orders/2025_MM.csv`, column **Discount**  
*Problem:* Discount is stored as percentage text (e.g. `10%`).  
*Fix:* **Replace Values** – replace `%` with nothing → **Change Type → Decimal Number** → **Standard → Divide → 100** to convert to a true decimal fraction (e.g. `0.10`).

---

### 8. Change Data Type – Text to Whole Number
**File:** `orders/2025_MM.csv`, column **Qty**; `products.csv`, column **StockQty**  
*Problem:* Numeric columns have been imported as text. `Qty` also has an unnecessary decimal (e.g. `3.0`).  
*Fix:* **Change Type → Whole Number**. Power Query will round `3.0` to `3` automatically.

---

### 9. Replace Values – Standardise Inconsistent Text
**File:** `orders/2025_MM.csv`, column **Status**  
*Problem:* The same status has been entered in different cases and with slight spelling variations (e.g. `Complete`, `complete`, `COMPLETE`, `Completed`).  
*Fix:* **Transform → Capitalize Each Word** (or **lowercase** first), then use **Replace Values** to normalise variants (`Completed` → `Complete`, etc.) so the column contains only `Complete`, `Pending` and `Cancelled`.

---

### 10. Trim Whitespace and Standardise Capitalisation
**File:** `customers.csv`, columns **CustomerName** and **ContactName** (some entries have leading/trailing spaces); `orders/2025_MM.csv`, column **DeliveryNotes**  
*Problem:* Extra spaces cause mismatches when filtering or merging. `DeliveryNotes` also has mixed capitalisation (e.g. `leave at reception` alongside `Leave at reception`).  
*Fix:* **Transform → Trim** to remove spaces, then **Transform → Capitalize Each Word** to standardise capitalisation.

---

### 11. Replace Values – Standardise Phone Format
**File:** `customers.csv`, column **Phone**  
*Problem:* Phone numbers use inconsistent formatting – some include hyphens (e.g. `07891-234567`) while others do not (e.g. `07700123456`).  
*Fix:* **Replace Values** – replace `-` with nothing (empty string) to produce a consistent 11-digit number.

---

### 12. Fill Down (bonus exercise)
*Scenario:* If delegates export the order files with merged cells, some `CustomerID` or `ProductID` cells will be blank. **Transform → Fill → Down** populates each blank cell with the value from the cell above.

---

### 13. Merge Queries (Lookup / JOIN)
*Scenario:* After cleaning, combine the data:
- **Merge** `orders` with `customers` on `CustomerID` to add `CustomerName`, `CustomerType` and `Region`.
- **Merge** `orders` with `products` on `ProductID` to add `ProductName`, `Category`, `SubCategory` and `Brand`.

---

### 14. Append Queries (Union all months)
*Scenario:* Each monthly order file is a separate query. Use **Append Queries → Append as New** to stack all 12 months into a single `AllOrders` table.

---

## Transformation Quick-Reference Summary

| # | Column | File | Transformation |
|---|---|---|---|
| 1 | ContactName | customers | Split by Space → First/Last name |
| 2 | Address | customers | Split by Comma → Street/City/County/PostCode |
| 3 | Category\|SubCategory | products | Split by `\|` → Category/SubCategory |
| 4 | Weight_Unit | products | Split digit/non-digit → Weight/WeightUnit |
| 5 | AccountOpenedDate / OrderDateTime | customers, orders | Change type to Date (removes time) |
| 6 | CreditLimit / Price / UnitPrice / TotalAmount | all files | Remove `£` and `,`, change to Decimal Number |
| 7 | Discount | orders | Remove `%`, change to Decimal Number, divide by 100 |
| 8 | Qty / StockQty | orders, products | Change type to Whole Number |
| 9 | Status | orders | Replace Values to standardise capitalisation |
| 10 | CustomerName / ContactName / DeliveryNotes | customers, orders | Trim whitespace; Capitalize Each Word |
| 11 | Phone | customers | Replace `-` with empty string |
| 12 | (any sparse column) | — | Fill Down |
| 13 | CustomerID / ProductID | orders | Merge Queries (Lookup) |
| 14 | All monthly files | orders | Append Queries (Union) |