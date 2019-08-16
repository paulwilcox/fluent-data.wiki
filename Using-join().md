**_join_** horizontally merges records from two datasets and places them into a new dataset.  

## Parameters

**_join_** has the following parameters, in order:

* **_newKey_**: Optional.  The name of the dataset you want to create.  This will hold the results of the joined records.  If bypassed, then the results overwrite the dataset referenced by the first parameter of _matchingLogic_.
* **_options_**: Optional.  Space-separated keywords that determine the type of join you desire (currently, 'inner', 'left', 'right', and 'full' are supported), and the algorithm you desire to use (currently 'hash' and 'loop').  If bypassed, 'inner hash' is used.
* **_matchingLogic_**: A boolean function with two parameters describing whether the left dataset associates with the right dataset.  The parameter names are important.  The first should match the name of the 'left' dataset.  The second should match the name of the 'right' dataset.
* **_mapper_**: Optional.  A function that maps the result set.  Works similar to `FluentDB.map()`, except that the function passed in expects two parameters, one referencing the left dataset and the other referencing the right dataset.  If bypassed, (left,right) => ({...left, ...right}) is used, where 'left' and 'right' are the names of the datasets in _matchingLogic_.

If the first parameter passed is not a string, then it is assumed that both 'newKey' and 'options' have been bypassed.  If the second parameter passed is not a string, then it is assumed that 'newKey' has been bypassed.

## Join Types

Joins act as follows:
* An **_inner join_** will return a merged record whenever a left row matches a right row.
* A **_left join_** will do this, and also will return any left row whether it was matched or not.
* A **_right join_** will do the reverse, returning any right row whether it was matched or not.
* A **_full join_** will do it all.  Namely, it will return merged rows for matches, and unmerged rows for unmatched left and right rows.

## Example

In the example below, 'orders', 'products', and 'customers' are loaded into a new **_FluentDB_** as datasets 'o', 'p', and 'c' respectively.  

Then, each row in 'o' is set to combine with a row in 'p' wherever the 'id' property in the row for 'o' matches the 'product' property in the row for 'p'.  The combination takes the form of all properties in 'o' and 'p' being output, plus an extra parameter 'order' that represents the 'id' property of 'o'.  No value was passed for 'newKey', so 'o' will be overwritten with the results.  No value was passed for 'options', so an inner hash join is performed.

Next, each row in 'op' is set to merge with a row in 'c' wherever the 'customer' property in the row for 'op' matches the 'id' property in the row for 'c'.  The results are placed into a dataset called 'opc'.  Being a left join, 'opc' will include unmerged records from the 'op' table even if they did not have a match in 'c'.  The loop join algorithm is used.

Finally, the commands are executed and the final result is a mapping that includes one (renamed) property from each source table 'o', 'p', and 'c'.  As of this writing, the 'customers' table in the sample data library does not include an entry for customer with id = 7, while the 'orders' table in fact includes an entry for that customer.  As a result of the left join, 'customerName' in one row is undefined.

    import { sample, sampleIdb } from "../dist/FluentDB.sample.client.js";
    import $$ from "../dist/FluentDB.client.next.js";

    let joined = 
        $$({
            o: sample.orders,
            p: sample.products,
            c: sample.customers
        })
        .join(
            (o,p) => o.product == p.id, 
            (o,p) => ({ ...o, ...p, order: o.id })
        )
        .join('left loop', (o,c) => o.customer == c.id)
        .execute(o => ({...o, id: undefined }));

    console.log(joined);

