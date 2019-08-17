**_join_** horizontally merges records from two datasets and places them into a new dataset.  

## Parameters

**_join_** has the following parameters, in order:

* **_newKey_**: Optional.  The name of the dataset you want to create.  This will hold the results of the joined records.  If bypassed, then the results overwrite the dataset referenced by the first parameter of _matchingLogic_.
* **_options_**: Optional.  Space-separated keywords that determine the type of join you desire (currently, 'inner', 'left', 'right', and 'full' are supported), and the algorithm you desire to use (currently 'hash' and 'loop').  If bypassed, 'inner hash' is used.
* **_matchingLogic_**: A boolean function with two parameters describing whether the left dataset associates with the right dataset.  The parameter names are important.  The first should match the name of the 'left' dataset.  The second should match the name of the 'right' dataset.  Alternatively, an array of two mapping functions can be passed for the left and right datasets respectively, and the function results will be compared for equality (if reference types, comparison is by value, not reference equality).
* **_mapper_**: Optional.  A function that maps the result set.  Works similar to `FluentDB.map()`, except that the function passed in expects two parameters, one referencing the left dataset and the other referencing the right dataset.  If bypassed, (left,right) => ({...right, ...left}) is used, where 'left' and 'right' are the names of the datasets in _matchingLogic_.  _right is inserted before left so that when there are key collisions, the values in the left table survive.  This is deemed to be more intuitive especially when also bypassing _newKey_.

If the first parameter passed is not a string, then it is assumed that both 'newKey' and 'options' have been bypassed.  If the second parameter passed is not a string, then it is assumed that 'newKey' has been bypassed.

## Join Types

Joins act as follows:
* An **_inner join_** will return a merged record whenever a left row matches a right row.
* A **_left join_** will do this, and also will return any left row whether it was matched or not.
* A **_right join_** will do the reverse, returning any right row whether it was matched or not.
* A **_full join_** will do it all.  Namely, it will return merged rows for matches, and unmerged rows for unmatched left and right rows.

## Example: boolean function for matching logic

In the example below, 'orders', 'products', and 'customers' are loaded into a new **_FluentDB_** as datasets 'o', 'p', and 'c' respectively.  

Then, each row in 'o' is set to combine with a row in 'p' wherever the 'id' property in the row for 'o' matches the 'product' property in the row for 'p'.  Because 'options' was bypassed, an inner hash join is performed, meaning no unmatched records will pass through to the results.  Because 'mapper' was bypassed, the resulting row will be a merging of all properties of matching records in 'o' and 'p' being output.  'id' is common to both 'o' and 'p'.  The surviving 'id' represents the value from 'o'.  Because 'newKey' was bypassed, 'o' will be overwritten.  

Next, each row in 'o' is set to merge with a row in 'c' wherever the 'customer' property in the row for 'o' matches the 'id' property in the row for 'c'.  A left join type is used with a loop algorithm, meaning the results will include unmerged records from 'o' even if they did not have a match in 'c'.  The results are mapped to include all properties from both tables, and also effectively renames 'id' to 'order'.  The results will go into a new dataset called 'opc'.

_As of this writing, the 'customers' table in the sample data library does not include an entry for customer with id = 7, while the 'orders' table in fact includes an entry for that customer.  As a result, 'customerName' in the resulting row is undefined._

Finally, the commands are executed the results of 'opc' are returned.  

    import { sample, sampleIdb } from "../dist/FluentDB.sample.client.js";
    import $$ from "../dist/FluentDB.client.next.js";

    let joined = 
        $$({
            o: sample.orders,
            p: sample.products,
            c: sample.customers
        })
        .join((o,p) => o.product == p.id)
        .join(
            'opc',
            'left loop', 
            (o,c) => o.customer == c.id,
            (o,c) => ({ ...c, ...o, order: o.id, id: undefined })
        )
        .execute(opc => opc);

    console.log(joined);

## Example: array of mapping functions for matching logic

In the example below, an inner join is performed between the 'product' field in the 'o' dataset and the 'id' field in the 'p' dataset.  Note that an array is passed to the matchingLogic parameter.  The array has two items, each composed of object selectors.  A match is determined based on the _value_ equality of these object selectors.  

    let joined = 
        $$({
            o: sample.orders,
            p: sample.products,
            c: sample.customers
        })
        .join([o => o.product, p => p.id])
        .execute(o => o);

    console.log(joined);