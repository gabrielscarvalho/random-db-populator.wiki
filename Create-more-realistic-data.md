Sometimes, our data depends on other columns. For example:

| Item| Value |
|--|--|
|Prod. A| 10.00|
|Prod. B| 5.00|
|**Total**| 15.00|

In this case, we could have the following structure:
* `Table Order (total_items_price)`
* `Table Order_Item(name, price)`

If we just use random data, it will not be realistic. That's why we can **modify** generated data before printing the query.  We have 2 ways to do so:
* Create `afterGenerateData` function
* Making manual changes to results.

## Creating `afterGenerateData`
Check this [example](https://github.com/gabrielscarvalho/random-db-populator-example/blob/master/scenarios-ts/4-make-data-more-realistic.ts)
You create a function that allows you to edit the object after the data is generated. Use this function for editing internal values of this result.

## Making manual changes to objects.
Check this [example](https://github.com/gabrielscarvalho/random-db-populator-example/blob/master/scenarios-ts/5-make-data-more-realistic-othe-tables.ts). You can see how items affect the total price.




