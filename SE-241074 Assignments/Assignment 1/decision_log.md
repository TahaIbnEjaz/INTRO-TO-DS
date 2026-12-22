
Columns:
['order_id', 'customer_id', 'customer_ref', 'city', 'category', 'quantity', 'unit_price', 'order_date', 'status', 'notes']

# Data Cleaning Decision Log

| Problem | Evidence | Decision | Reason and rejected alternative |
|--|--|--|---|
| Invalid quantity | '2o' found once | Convert to missing and flag | Cannot confirm intended value; rejected assuming it means 20. |
| Missing quantity | 2 N/A values | Keep missing and flag | No reliable replacement; rejected filling with median. |
| Missing unit price | 3 missing values | Keep missing and flag | Price cannot be established; rejected filling with average. |
| Missing order date | 5 missing values | Keep missing and flag | Original dates unknown; rejected inventing dates. |
| Missing status | 1 blank value | Keep missing and flag | Actual status unknown; rejected assuming completed. |
| City inconsistency | Karachi, karachi, KHI | Standardize to Karachi | Same city representations; rejected treating them as separate cities. |
| Redundant column | Both customer columns match | Remove customer_ref | Identical information; rejected retaining redundant data. |
| Missing notes | 155 blank values | Leave unchanged | Notes appear optional; rejected deleting these records. |
| Malformed records | 7 and 11 fields instead of 10 | Flag for owner review | Cannot safely reconstruct; rejected silently repairing or deleting records. |
