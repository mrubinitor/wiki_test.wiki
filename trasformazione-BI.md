# Power BI Semantic Model Documentation
## Overview
This semantic model is designed to support sales performance analysis. It integrates master data (products, customers, salespersons) with transactional revenue data and provides KPIs for decision-making.
**Data Sources:** Internal ERP system extracts for items, customers, salespersons, and revenue transactions.
## Relationships
| From | To | Description |
|------|----|-------------|
| fct_revenue.revenue_salesperson_code | dim_salesperson.salespersonNo | Links transactions to salespersons. |
| fct_revenue.revenue_item_no | dim_item.itemNo | Links transactions to product items. |
| fct_revenue.revenue_customer_sellto_no | dim_customer_sellto.customerNo | Links transactions to sell-to customers. |
| fct_revenue.revenue_customer_billto_no | dim_customer_billto.customerNo | Links transactions to bill-to customers. |
| fct_revenue.revenue_posting_date | dim_calendar.date | Enables time-based analysis. |
## Tables
### dim_item
Contains product master data including item codes, descriptions, and pricing details.
### dim_salesperson
Holds information about sales representatives and their organizational hierarchy.
### dim_customer_sellto
Represents customers who receive goods/services (Sell-to customers).
### dim_customer_billto
Represents customers responsible for billing (Bill-to customers).
### dim_calendar
Provides calendar attributes for time-based analysis (dates, months, quarters).
### fct_revenue
Stores transactional sales data including quantities, amounts, and related dimensions.
### dax_measures
Contains business KPIs and aggregated measures for reporting.
## Columns and Measures
| Name | Description |
|------|-------------|
| itemNo | Unique identifier for each product item. |
| itemDescription | Descriptive name of the product item. |
| itemValue | Internal classification or value code for the item. |
| itemCommGrp0 | Primary commission group for the item. |
| itemCommGrp1 | Secondary commission group for the item. |
| itemUoM | Unit of measure for the item (e.g., pieces, kg). |
| itemPackageQty | Quantity per package for the item. |
| itemSalesPrice | Standard sales price for the item. |
| salespersonNo | Unique identifier for the salesperson. |
| salespersonName | Full name of the salesperson. |
| salespersonRole | Role or position of the salesperson. |
| salespersonAreaManager | Code of the area manager supervising the salesperson. |
| salespersonAreaManagerName | Name of the area manager supervising the salesperson. |
| customerNo | Unique identifier for the customer. |
| customerName | Name of the customer. |
| customerValue | Internal classification or value code for the customer. |
| date | Specific date for the transaction. |
| year | Year extracted from the date. |
| month | Month extracted from the date. |
| day | Day extracted from the date. |
| weekDay | Numeric representation of the weekday. |
| weekDayName | Name of the weekday. |
| monthName | Name of the month. |
| weekNumberISO | ISO week number for the date. |
| quarter | Quarter of the year. |
| revenue_document_no | Document number for the revenue transaction. |
| revenue_posting_date | Date when the revenue was posted. |
| revenue_document_type | Type of the revenue document (e.g., invoice). |
| revenue_document_line_no | Line number within the revenue document. |
| revenue_salesperson_code | Code of the salesperson linked to the transaction. |
| revenue_customer_billto_no | Bill-to customer code for the transaction. |
| revenue_customer_sellto_no | Sell-to customer code for the transaction. |
| revenue_item_no | Item code for the product sold. |
| revenue_itemcommissiongroup_1 | Commission group associated with the item. |
| revenue_UoM | Unit of measure for the transaction. |
| revenue_quantity | Quantity sold in the transaction. |
| revenue_sales_amount | Total sales amount for the transaction. |
| rev_all | Total revenue across all transactions (SUM of revenue_sales_amount). |
| qty_all | Total quantity sold across all transactions (SUM of revenue_quantity). |
## KPIs
- **rev_all:** Total revenue across all transactions.
- **qty_all:** Total quantity sold across all transactions.
## RLS Roles
| Role | Description |
|------|-------------|
| agent | Restricts data access to a specific item (itemNo = '006167') for agents. |
| all | Provides full read access to all data without restrictions. |
