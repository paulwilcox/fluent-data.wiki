**_sort_** arranges the rows of a dataset in order.  It has one parameter that accepts a function.  

## Function types

There are three types of functions you can pass to **_sort_**.  

- <b>Two-Parameter Comparison Function:</b> If you pass a function with two parameters that returns a an integer value, then the sort will work in the same way that Javascript's _Array.sort_ works when utilizing the optional comparison function parameter.  The only difference is that in **_FluentDB_**, the first parameter is bound in that it must be the name of the dataset it seeks to sort.  The second parameter is free, though it is recommended that it be named similarly to the first dataset.  So, for instance, if you wish to sort dataset 'o'.  You may want to pass:

    (o,o2) => o.prop > o2.prop ? 1 : o.prop < o2.prop ? -1 : 0

- <b>One-Parameter Array Function:</b> If you pass in a function that returns an array, then the dataset will be sorted in multiple levels, according to the values at each position in the array, respectively.  The parameter name is important, as it is matched to the name of the dataset it should act on.   

- <b>One-Parameter Non-Array Function:</b>: Equivalent to passing a function with the return value wrapped in an array.

## Example: multi-parameter boolean function

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a sort logic on 'o' that sorts primarily by customer, and secondarily by product rating (in reverse order).  Upon execution, it retrieves the sorted data for 'o'.  

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let sorted = 
        $$({ o: sample.orders })
        .sort((o,o2) => // 'o2' is free, in that it doesn't matter what you name it
            o.customer > o2.customer ? 1
            : o.customer < o2.customer ? -1  
            : o.rating > o2.rating ? -1 
            : o.rating < o2.rating ? 1
            : 0
        )
        .execute(o => o);

    console.log(sorted);

## Example: single parameter array function

As you can see, primary and seondary sorting and reverse order sorting can make the required sort function quite complex and difficult to follow.  That is why **_FluentDB_** offers another equivalent way to perform such sorting:

    let sorted = 
        $$({ o: sample.orders })
        .sort(o => [o.customer, -o.rating])
        .execute(o => o);

    console.log(sorted);

Here, the customer property is considered for equivalency first, then the rating property is considered, in reverse order of the values.

If only one level of sorting is desired, returning an array is not required:

    .sort(o => -o.rating)

