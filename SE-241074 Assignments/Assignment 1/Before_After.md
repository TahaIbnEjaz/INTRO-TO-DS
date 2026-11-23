#  BEFORE AND AFTER SUMMARY 

Rows before cleaning: 199
Rows after cleaning: 199

# Missing values BEFORE cleaning:

order_id: 0
customer_id: 0
customer_ref: 0
city: 0
category: 0
quantity: 2
unit_price: 3
order_date: 5
status: 1
notes: 155

# Missing values AFTER cleaning:

order_id                0
customer_id             0
city                    0
category                0
quantity                3
unit_price              3
order_date              5
status                  1
notes                 155
quantity_missing        0
unit_price_missing      0
order_date_missing      0
status_missing          0
dtype: int64

Flag columns added:
['quantity_missing', 'unit_price_missing', 'order_date_missing', 'status_missing']