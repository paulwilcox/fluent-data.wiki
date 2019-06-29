**_sort_** arranges the rows of a dataset in order.  Pass in a function that returns a value, or an array of values.  The parameter name is important, as it is matched to the name of the dataset it should act on.  If the function returns an array of values, then the dataset will be sorted in multiple levels, according to the values at each position in the array, respectively. 

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a sort logic on 'o' that sorts primarily by customer, and secondarily by product rating (in reverse order).  Upon execution, it retrieves the multi-sorted data for 'o'.  

    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let sorted = 
        $$({ o: sample.orders })
        .sort(o => [o.customer, -o.rating])
        .execute(o => o);

    console.log(sorted);
