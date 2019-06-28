**_map_** is similar to Javascript's **_map_** method, except of course it operates on and returns a **_FluentDB_** (or a Promise of one).  The parameter name is important, as it is matched to the name of the dataset it should act on.

The following example loads the **_orders_** array of objects as a dataset into a new **_FluentDB_** instance and names the dataset 'o'.  It then creates a mapping to an object on 'o' which selects a subset of properties, and creates a calculated property based on the rating property.  Upon execution, it retrieves the mapped data for 'o'.  

    
    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let ratingFlags = 
        $$({ o: sample.orders })
        .map(o => ({
            customer: o.customer,
            rating: o.rating,
            flag: o.rating < 10 ? 'bad' : o.rating < 50 ? 'okay' : 'good'
        }))
        .execute(o => o);

    console.log(ratingFlags);

When two parameters are passed to **_map_**--the first being a string and the second being a function--this will cause the result to be loaded into a new dataset with a new alias.  The old dataset will remain as it is.

Note that the use of **_map_** can be similar to the use of **_execute_** with a parameter.  See [this](Differentiating-map()-from-execute()) page to differentiate their use.