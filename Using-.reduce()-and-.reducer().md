## Descriptions

**_reduce_** is similar in purpose to Javascript's **_reduce_** method.  However, it is intended to operate on a dataset, not an array, and so many concepts are quite different. 

**_reduce_** works in tandem with **_reducers_**.  The former is the outer function used in the **_FluentDB_** chain.  The latter are specific functions operating on individual properties, or _columns_.  

## Ungrouping Behavior

Note that **_reduce_** takes a dataset, which is in essence an array of objects, and aggregates it into an object.  So a dataset grouped one level deep (an array of arrays) will automatically ungroup to become an ungrouped dataset, with each row representing the aggregation of what used to be a group.  

However, for an ungrouped dataset to begin with, this would cause a naked object (one not inside an array) to output.  This would render most methods in **_FluentDB_** inoperable.  Therefore, in this situation, the resulting row is wrapped inside an array.

## Built-in reducers

The following reducers are built into the core **_FluentDB_** structure:

* $$.first()
* $$.last()
* $$.sum()
* $$.count()
* $$.avg() // Average
* $$.mad() // Mean Absolute Deviation
* $$.cor() // Correlation

## Example of Reduce

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a grouping on 'o' based on the 'customer' property.  

Aggregations are then performed.  In particular, the first customer in each group is retrieved (since it's grouped by customer, it really serves as the key), the average speed and rating are computed, and the correlation between speed and rating is computed. 

Upon execution, the aggregated data for 'o' is retrieved.  The result is one row for every customer.

Note that if you comment out the line beginning with '.group', a one-item array will result for dataset 'o' (as opposed to a 'naked' object not wrapped in an array).  

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let grouped = 
        $$({ o: sample.orders })
        .group(o => o.customer) // if you don't group, '.reduce' will still output an array (with one item)
        .reduce(o => ({
            customer: $$.first(o.customer), 
            speed: $$.avg(o.speed),
            rating: $$.avg(o.rating),
            speed_cor: $$.cor(o.speed, o.rating)
        }))
        .execute(o => o);

    console.log(grouped);

## Custom Reducers

To build a custom reducer usable inside of **_reduce_**, use **_reducer_**.  **_reducer_** has four parameters:

1. **obj:** The object for which you wish to hold the reducer.
2. **name:** The name you want to give the reducer
3. **rowMaker:** A function that takes the parameters passed in by the user and build a dataset row by row.
4. **processor:** A function that processes your dataset and provides the result of the reducer when it is called.


