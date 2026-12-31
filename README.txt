# Task 04 – KPI Reconciliation and Validation

## 1. Project Objective
The objective of this project is to validate the key performance indicators (KPIs) in Power BI by comparing them with calculations performed in Excel using the original practice dataset.

## 2. Dataset Used
The project uses the provided practice-data.csv file.

The dataset contains 160 records and the following columns:
- sale_id
- date
- region
- product
- price
- cost

## 3. KPI Calculations- units
**Total Sales**

     Total Sales = SUM of (units × price)

**Total Profit**

     Total Profit = SUM of (units × (price − cost))

The price and cost fields are treated as per-unit values for these calculations.

## 4. KPI Reconciliation Results

The Power BI results were compared with the totals calculated in Excel.

 |      KPI        | Excel Total | Power BI Total |
 |   Total Sales   |    933826   |     933826     |
 |   Total Profit  |    839710   |     839710     |

Both KPI values matched successfully. The difference between the Excel and Power BI totals was zero.

## 5. Validation Test Cases

### T01 – Normal Input
Expected: Total Sales and Total Profit should match the Excel calculations.

Observed: Both KPI values matched.

Result: PASS

### T02 – Empty Input
Expected: An empty input should return zero rows.

Observed: Power Query displayed "This table has no rows."

Result: PASS

### T03 – Constraint Violation
Expected: An invalid units value should be rejected.

Observed: The text value "abc" was displayed as an Error when converted to Whole Number.

Result: PASS

## 6. Date Filter Validation
A date slicer was used to test the filter behaviour. When the selected date range changed, both Total Sales and Total Profit values changed accordingly.

## 7. Tools Used
- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX
- CSV dataset

## 8. Limitations
- The project uses a synthetic practice dataset.
- The results are based only on the provided sample data.
- The validation results do not represent a live business reporting system.

## 9. Conclusion
The Power BI KPI values were successfully reconciled with the Excel calculations. Three validation test cases were completed, and the date-filter behaviour was checked. The results demonstrate that the KPI calculations matched the independent Excel totals.