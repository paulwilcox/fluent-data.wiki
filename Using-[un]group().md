**_group_** arranges the rows of a dataset into groupings based on a criteria.  Pass in a function that returns a value that will determine how rows will be grouped.  The parameter name is important, as it is matched to the name of the dataset it should act on.   

## Grouping Rows

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a grouping logic on 'o' that groups by the customer property.  Upon execution, it retrieves the grouped data for 'o'.  

By 'grouped' data, what is meant is that the data for 'o' is now, instead of being an array of objects, is now an array of array of objects.  So in the example, 'sorted' is an array having three nested arrays.  Each nested array is composed of objects that internally have the same customer property value in common. 

    let grouped = 
        $$({ o: sample.orders })
        .group(o => o.customer)
        .get(o => o);

    console.log(grouped);

## Working with Grouped Rows

Many operations, will work for grouped rows.  In the following example, the grouped customers are filtered and mapped.  The filtering and mapping works inside of the nested arrays.

    let grouped = 
        $$({ o: sample.orders })
        .group(o => o.customer)
        .filter(o => o.rating < 10)
        .get(o => ({
            cust: o.customer, 
            prod: o.product,
            speed: `${o.speed} min`,
            rating: o.rating
        }));

    console.log(grouped);

**_fold_** works the same way, except that it unnests the inner groups and places the folded results into a combined dataset.

## Ungrouping Rows

To undo the effects of the last level of grouping, simply call ungroup.  The parameter to ungroup allows you to perform any mapping on the resulting records simultaneous with the ungrouping.  

    let unGrouped = 
        $$({ o: sample.orders })
        .group(o => o.customer)
        .ungroup(o => o)
        .get(o => o);

    console.log(unGrouped);
