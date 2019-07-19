## Introduction

**_reduce_** is similar in purpose to Javascript's _reduce_ method.  However, it is intended to operate on a dataset, not an array, and so many concepts are quite different. 

**_reduce_** works in tandem with **_reducers_**.  The former is the outer function used in the **_FluentDB_** chain.  The latter are specific functions operating on individual properties, or _columns_.  

Assuming **_FluentDB_** is imported as '$$', you would reduce like this:

    $$({ds: SomeData})
    .reduce(ds => $$.someReducer(ds.someField))
    .execute();

## Built-in reducers

The following reducers are built into the core **_FluentDB_** structure:

|<b>REDUCER</b>|<b>DESCRIPTION</b>|
|---|:--|
|first()|the first non-null item|
|last()|the last non-null item|
|sum()|sum of the items|
|count()|count of the items|
|avg()|average of the items|
|mad()|mean absolute deviation of the items|
|cor()|correlation between two items|

## Ungrouping Behavior

Note that **_reduce_** takes a dataset, which is in essence an array of objects, and aggregates it into an object.  So a dataset grouped one level deep (an array of arrays) will automatically ungroup to become an ungrouped dataset, with each row representing the aggregation of what used to be a group.  

However, for an ungrouped dataset to begin with, this would cause a naked object (one not inside an array) to output.  This would render most methods in **_FluentDB_** inoperable.  Therefore, in this situation, the resulting row is wrapped inside an array.

## Example of Reduce

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a grouping on 'o' based on the 'customer' property.  

Aggregations are then performed.  In particular, the first customer in each group is retrieved (since it's grouped by customer, it really serves as the key), the average speed and rating are computed, and the correlation between speed and rating is computed. 

Upon execution, the aggregated data for 'o' is retrieved.  The result is one row for every customer.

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

Note that if you comment out the line beginning with '.group', a one-item array will result for dataset 'o' (as opposed to a 'naked' object not wrapped in an array).  

## Custom Reducers

To build a custom reducer usable inside of **_reduce_**, use **_FluentDB.reducer()_**.  **_reducer_** has four parameters:

|<b>Parameter</b>|<b>Description</b>|
|---|:--|
|obj|The object for which you wish to hold the reducer.|
|name|The name you want to give the reducer|
|rowMaker|A function that takes the parameters passed in by the user and builds an array row by row.|
|processor|A function that processes the created array and provides the result of the reducer when it is called.|

Of course, to avoid name collisions, it is recommended that you put custom reducers into your own object.  Putting reducers into the **_FluentDB_** object is ill-advised as it can cause name collisions.

Often, the logic of a desired aggregation calls for use of existing aggregations.  For instance, an average requires the use of a sum and a count.  It makes sense, then, that **_FluentDB.avg()_** would recycle **_FluentDB.sum()_** and **_FluentDB.count()_**.  And in fact it does.  To recycle existing reducers, use: 

    FluentDB.runEmulators(data, func);

Data is an array.  Func is a function with the same syntax of **_reduce_** except that the parameter name is free and does not refer to an existing dataset in **_FluentDB_**.

_'Emulators' signifies that the items described above such as '$$.sum', '$$.count', '$$.avg' etc (assuming FluentDB is imported as '$$') aren't the true reducers, but rather just emulate them._

## Example of Reducer

In the example below, an empty object called 'custom' is created, in preparation to hold a custom reducer.  Then **_reducer_** is called with 'custom' as the first parameter.  

In the second parameter, the name 'absSumDiff' is chosen for the reducer because its purpose will be to take the sum of absolute value of the two 'columns' and output (the absolute value of) their difference.  

In the third parameter, the two parameters expected to be passed by the user calling 'absSumDiff' are parsed into an object with 'x' and 'y' as keys.  These will be pushed into an array for processing.

In the fourth parameter, the core of the 'absSumDiff' logic is implemented.  The array produced by the third parameter is referred to as 'data' in this function.  The received rows are transformed so that each value is made positive.  Then an local object called 'agg' is created which, using **_runEmulators_**, aggregates the data with two uses of **_sum_**.  The output of 'absSumDiff' is then made to be the absolute value of the difference of the two intermediate summations.

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let custom = {}; // the object that will hold your custom reducers

    $$.reducer(custom, 'absSumDiff', (x,y) => ({ x, y }), data => {

        for(let row of data) {
            row.x = Math.abs(row.x);
            row.y = Math.abs(row.y);
        } 

        let agg = $$.runEmulators(data, row => ({ 
            xSum: $$.sum(row.x), 
            ySum: $$.sum(row.y) 
        }));

        return Math.abs(agg.xSum - agg.ySum);

    });

    let grouped = 
        $$({ o: sample.orders })
        .reduce(o => ({
            sumSpeed: $$.sum(o.speed),
            sumRating: $$.sum(o.rating),
            sumDif: custom.absSumDiff(o.speed, o.rating)
        }))
        .execute();

    console.log(grouped);

Notice that the output of the fourth parameter can be any object, not just a number, string, or other primitive.  In fact, the result need not be a 'reduction' at all.  However, at this time, other uses of **_reducer_** have not yet been explored.