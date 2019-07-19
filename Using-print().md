**_print_** places the results of a **_FluentDB_** dataset into an html object.  The results are structured as a formatted table, with paging capabilities.

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  Upon execution it prints a slightly modified version of the contents of 'o'.  The 'printed' results go into the 'output' div, structured as an html table, with the caption 'Orders'.

    <div id='output'></div>

    <script type='module'>

        import { sample } from '../dist/FluentDB.sample.client.js';
        import $$ from '../dist/FluentDB.client.next.js';

        $$({o: sample.orders})
        .print(
            o => ({ 
                order: o.id, 
                customer: o.customer, 
                product: o.product, 
                speed: `${o.speed} min`,
                rating: `${o.rating} points` 
            }), 
            '#output', 
            'Orders'
        )
        .execute();

    </script>