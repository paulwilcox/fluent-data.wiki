## Introduction

**_print_** places the results of a **_FluentDB_** dataset into an html object.  The results are structured as a formatted table, with paging capabilities.

The syntax looks like this:

    FluentDBObject.print(
        dataset_name => mapper, 
        'cssSelector', 
        'caption'
    );

The first parameter maps the rows of a dataset before printing.  To print 'as-is', simply return the parameter of the mapping function.  So, for instance, for a dataset named 'c', pass 'c => c' to show the contents of the dataset.  But, of course, put in stronger mapping logic as desired.

## Example: Printing FluentDB data

The following example loads the 'orders' array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  Upon execution it prints a slightly modified version of the contents of 'o'.  The 'printed' results go into the 'output' div, structured as an html table, with the caption 'Orders'.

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

## Example: Printing external database data

The following example loads the 'sample' database from IndexedDB as an external database connecter and uses it to load the 'customers' objectStore.  It also loads the 'potentialCustomers' and 'shoplifters' datasets from the standard sample.  It names these datasets 'c', 'pc', and 's', respectively.  Then 'c' is appended as-is to the html of the 'results' div with the caption 'Before Merges'.  'c' is then the target of two merge operations, which transforms its state.  This new state is then appended to the 'results' div with the caption 'After Merges'.  

    <div id='results'></div>

    <script type='module'>

        import { sample, sampleIdb } from "../dist/FluentDB.sample.client.js";
        import $$ from "../dist/FluentDB.client.next.js";

        $$({
            sam: $$.idb('sample'),
            c: sam => 'customers', 
            pc: sample.potentialCustomers,
            s: sample.shoplifters
        })
        .print(c => c, '#results', 'Before Merges')
        .merge('upsert', c => c.id, pc => pc.id)
        .merge('delete', c => c.id, s => s.id)
        .print(c => c, '#results', 'After Merges')
        .execute();
        
    </script>