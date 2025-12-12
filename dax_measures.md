# DAX Measures – Pizza Sales Dashboard

## Total Sales

Total Sales = SUMX('Order Details', 'Order Details'[Quantity]*RELATED(Pizza[Price]))



## Average Orders Per Day

Avg Orders\Day = DIVIDE(DISTINCTCOUNT('Order Details'[Order ID]),DISTINCTCOUNT(Orders[Date]))



## Total Orders

Orders = DISTINCTCOUNT('Order Details'[Order ID])



## Average Pizza Per Order

Avg Pizzas\Order = DIVIDE(DISTINCTCOUNT('Order Details'[Order Details ID]),DISTINCTCOUNT(Orders[Order ID]))


## Average Price Per Order

Avg Price = DIVIDE(CALCULATE(SUM('Order Details'[sales])), [Number of Orders])


