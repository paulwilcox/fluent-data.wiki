## Introduction

**_execute_** runs the commands invoked in a **_FluentDB_** instance.  These commands are otherwise deferred.

The syntax looks like this:

    FluentDBObject
    ... // various commands
    .execute(); // Optional mapping parameter if desired

Calling **_execute_** without parameters will return the entire FluentDB structure.  However, if the results from a particular dataset are desired, simply pass a mapping function to **_execute_**.  To return the dataset 'as-is', simply return the parameter of the mapping function.  So, for instance, for a dataset named 'c', pass 'c => c' to return the contents of the dataset.  But, of course, put in stronger mapping logic as desired.

## Example: Returning the entire database structure

The example below loads the 'orders' and 'customers' sample datasets in to a **_FluentDB_** instance as 'o' and 'c', respectively.  The 'o' dataset is then set up to be filtered for high ratings.  **_execute_** is then called to actually perform the filter on the dataset.  The results are placed into a variable called 'results'.

Because no parameter is passed to **_execute_**, the entire structure of the **_FluentDB_** instance is returned.  This gives access to all datasets in the return object.  The data for the 'o' dataset is placed into the variable 'orders'. 

    import { sample } from "../dist/FluentDB.sample.client.js";
    import $$ from "../dist/FluentDB.client.next.js";

    let results =
        $$({
            o: sample.orders, 
            c: sample.customers
        })
        .filter(o => o.rating >= 10)
        .execute();

    console.log(results); 

    let orders = results.datasets.find(ds => ds.key == 'o').data;
    console.log(orders);

## Example: Returning data for a particular dataset

    Because the parameterless use of **_execute_** returns an object that requires deep traversal to get to a particular dataset's rows, a mapping function can be passed to **_execute_** to output the rows directly.

The example below bypasses the need for the deep traversal of the 'results' variable because the parameterized use of **_execute_** returns a slightly transformed version of the rows from 'o' directly.

    let orders =
        $$({
            o: sample.orders, 
            c: sample.customers
        })
        .filter(o => o.rating >= 10)
        .execute(o => ({
            customer: o.customer,
            product: o.product,
            speed: `${o.speed} min`,
            rating: `${o.rating} points`  
        }));

    console.log(orders); 

Of course, to return data from 'o' 'as-is', just pass 'o => o' to **_execute_**.

