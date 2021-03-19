Sometimes, our data depends on other columns. For example:

| Item| Value |
|--|--|
|Prod. A| 10.00|
|Prod. B| 5.00|
|**Total**| 15.00|

In this case, we could have the following structure:
* `Table Order (total_items_price)`
* `Table Order_Item(name, price)`