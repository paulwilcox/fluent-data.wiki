**_sort_** arranges the rows of a dataset in order.  Pass in a function that returns a value, or an array of values.  The parameter name is important, as it is matched to the name of the dataset it should act on.  If the function returns an array of values, then the dataset will be sorted in multiple levels, according to the values at each position in the array, respectively. 

## Example: multi-parameter boolean function

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a sort logic on 'o' that sorts primarily by customer, and secondarily by product rating (in reverse order).  Upon execution, it retrieves the sorted data for 'o'.  

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let sorted = 
        $$({ o: sample.orders })
        .sort((o,o2) => 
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

