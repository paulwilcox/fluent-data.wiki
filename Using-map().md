**_map_** is similar to Javascript's _map_ method, except of course it operates on and returns a **_FluentDB_** (or a Promise of one).  The parameter name is important, as it is matched to the name of the dataset it should act on.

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

But sometimes you have to deal with datasets having many fields.  It can be cumbersome to select all fields from a row except for one, or to select all fields, but then rename one.  Three facts can help save you some typing:

1. Javascript's spread operator (...) will insert all the properties of one object and place it into another.
2. **_FluentDB_** will delete any field in an object with a value of undefined.
3. Javascript syntax allows for multiple keys of the same name, but it will process each key in order leaving only the value of the final key.

In the following code, we populate our results with the fields of 'o', then delete the 'customer' and 'speed' keys of 'o', and then we effectively rename the 'id' field to 'orderId' by copying it under a new key and then deleting the old key:

    let mapped = 
        $$({ o: sample.orders })
        .map(o => ({
            ...o,
            customer: undefined,
            speed: undefined,
            orderId: o.id,
            id: undefined
        }))
        .execute(o => o);

    console.log(mapped);

'o' could have dozens of fields and this is still all that would have to be typed.

Note that the use of **_map_** can be similar to the use of **_execute_** with a parameter.  See [this](Differentiating-map()-from-execute()) page to differentiate their use.