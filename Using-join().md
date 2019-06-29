**_join_** horizontally merges records from two datasets and places them into a new dataset.  

### Parameters

**_join_** has the following parameters, in order:

* **_newKey_**: The name of the dataset you want to create.  This will hold the results of the joined records.
* **_joinType_**: The type of join you desire.  Currently, 'inner', 'left', 'right', and 'full' are supported.
* **_matchingLogic_**: A boolean function with two parameters describing whether the left dataset associates with the right dataset.  The parameter names are important.  The first should match the name of the 'left' dataset.  The second should match the name of the 'right' dataset.
* **_algorithm_**: The way you want the join performed.  Currently, 'hash' and 'loop' are supported.  'hash' is the default.

### Types

Joins act as follows:
* An **_inner join_** will return a merged record whenever a left row matches a right row.
* A **_left join_** will do this, and also will return any left row whether it was matched or not.
* A **_right join_** will do the reverse, returning any right row whether it was matched or not.
* A **_full join_** will do it all.  Namely, it will return merged rows for matches, and unmerged rows for unmatched left and right rows.

### Example

In the example below, 'orders', 'products', and 'customers' are loaded into a new **_FluentDB_** as datasets 'o', 'p', and 'c' respectively.  

Then, each row in 'o' is set to merge with a row in 'p' wherever the 'id' property in the row for 'o' matches the 'product' property in the row for 'p'.  The results are placed into a dataset called 'op'.  Being an inner join, 'op' will have no records from either source table that did not produce a match.  No algorithm is passed, so a hash join is performed.

Next, each row in 'op' is set to merge with a row in 'c' wherever the 'customer' property in the row for 'op' matches the 'id' property in the row for 'c'.  The results are placed into a dataset called 'opc'.  Being a left join, 'opc' will include unmerged records from the 'op' table even if they did not have a match in 'c'.  The loop join algorithm is used.

Finally, the commands are executed and the final result is a mapping that includes one (renamed) property from each source table 'o', 'p', and 'c'.  As of this writing, the 'customers' table in the sample data library does not include an entry for customer with id = 7, while the 'orders' table in fact includes an entry for that customer.  As a result of the left join, 'customerName' in one row is undefined.

    let joined = 
        $$({
            o: sample.orders,
            p: sample.products,
            c: sample.customers
        })
        .join('op', 'inner', (o,p) => o.product == p.id)
        .join('opc', 'left', (op,c) => op.customer == c.id, 'loop')
        .execute(opc => ({
            customerName: opc.fullname,
            productPrice: opc.price,
            orderRating: opc.rating
        }));

    console.log(joined);

