**_reduce_** is similar in purpose to Javascript's **_reduce_** method.  However, it's syntax is different.  It is also intended to operate on a dataset, not an array.  

**_reduce_** works in tandem with **_reducers_**.  The former is the outer function used in the **_FluentDB_** chain.  The latter are specific functions operating on individual properties, or _columns_.  

## Built-in reducers

The following reducers are built into the core **_FluentDB_** structure:

* $$.first()
* $$.last()
* $$.sum()
* $$.count()
* $$.avg() // Average
* $$.mad() // Mean Absolute Deviation
* $$.cor() // Correlation

## Example

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a grouping on 'o' based on the 'customer' property.  

Aggregations are then performed.  In particular, the first customer in each group is retrieved (since it's grouped by customer, it really serves as the key), the average speed and rating is computed, and the correlation between speed and rating is computed.  

This alone would cause 'o' to be a set of one item arrays.  So **_ungroup_** is called to flatten the dataset.  Upon execution, the aggregated data for 'o' is retrieved.  

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let grouped = 
        $$({ o: sample.orders })
        .group(o => o.customer)
        .reduce(o => ({
            customer: $$.first(o.customer), 
            speed: $$.avg(o.speed),
            rating: $$.avg(o.rating),
            speed_cor: $$.cor(o.speed, o.rating)
        }))
        .ungroup('o')
        .execute(o => o);

    console.log(grouped);
