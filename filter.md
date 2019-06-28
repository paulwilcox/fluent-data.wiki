# Example of using .filter()

_filter_ is similar to Javascript's _filter_ method, except of course it operates on and returns a FluentDB (or a Promise of one).  The function parameter name is important, as it is matched to the name of the dataset it should act on.

The following example loads the _orders_ array of objects as a dataset into a new FluentDB instance and names the dataset 'o'.  It then creates a filter on 'o', and, upon execution, it retrieves the data for 'o'.  

`    
    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let ordersForCustomer2 = 
        $$({ o: sample.orders })
        .filter(o => o.customer == 2)
        .execute(o => o);

    console.log(ordersForCustomer2);
`