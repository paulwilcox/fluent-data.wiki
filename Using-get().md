## Introduction

**_get_** is similar to **_map_**, except that it returns the actual data from the target dataset as opposed to the FluentDB instance calling the method.

The syntax looks like this:

    FluentDBObject
    ... // various commands
    .get(ds => ({ ds.doSomething })); 

You can also simply pass a string to `.get()` that represents the name of a dataset.  It will then return the data from that dataset.

## Example

The example below filters the 'orders' data and returns a mapping of the 'orders' data.

    let orders =
        $$({
            o: sample.orders
        })
        .filter(o => o.rating >= 10)
        .get(o => ({
            customer: o.customer,
            product: o.product,
            speed: `${o.speed} min`,
            rating: `${o.rating} points`  
        }));

    console.log(orders); 

To return data from 'o' 'as-is', just pass 'o' to `get()`.
