`map` creates a new dataset produced by calling a function on every element of the input dataset.  

`get` returns a loaded dataset as an array.  `fluent-data` operations are no longer available on the returned object.  `get` accepts an arrow function that often lets it replace the use of `map`.

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');

    let orders = [
        { customer: 'Alice', speed: 5, rating: 5 },
        { customer: 'Benny', speed: 10, rating: 25 },
        { customer: 'Cathy', speed: 15, rating: 75 }
    ];

[--]: # ()

## Mapping

The example below maps `orders` to produce rating flags.  The use of `get` is required to return the dataset as an array.

[javascript]: # (log=true,setup=import)

    let result = 
        $$(orders)
        .map(o => ({
            customer: o.customer,
            rating: o.rating,
            flag: o.rating < 10 ? 'bad' : o.rating < 50 ? 'okay' : 'good'
        }))
        .get();

    console.log(result);

[--]: # ()

This results in:

[javascript]: # (output=true)

    [
      { customer: 'Alice', rating: 5, flag: 'bad' },
      { customer: 'Benny', rating: 25, flag: 'okay' },
      { customer: 'Cathy', rating: 75, flag: 'good' }
    ]

[--]: # ()

## Getting

The simple use of `get` is shown above in the uses of `map`.  However, `get` also has an overload that accepts a lambda for mapping.  A chained occurrence of `.map().get()` can simply be replaced with `get`.

[javascript]: # (log=true,setup=import)

    let result = $$(orders).get(o => ({
        customer: o.customer,
        rating: o.rating,
        flag: o.rating < 10 ? 'bad' : o.rating < 50 ? 'okay' : 'good'
    }));

    console.log(result);

[--]: # ()

The results are the same:

[javascript]: # (output=true)

    [
      { customer: 'Alice', rating: 5, flag: 'bad' },
      { customer: 'Benny', rating: 25, flag: 'okay' },
      { customer: 'Cathy', rating: 75, flag: 'good' }
    ]

[--]: # ()

## Rows with Many Properties

Sometimes you have to deal with rows having many properties.  It can be cumbersome to select all fields from a row except for one, or to select all fields, but then rename one.  Three facts can be helpful here:

1. `...` will place all the properties of one object into another.
2. If multiple keys in an object have the same name, the value of the 
   last key is what counts.
3. This library will delete any field in an object with a value of undefined.

Below, the orders dataset has the 'speed' property deleted, and the 'id' property renamed to 'orderId':

[javascript]: # (log=true,setup=import)

    let result = $$(orders).get(o => ({
        ...o,
        speed: undefined,
        orderId: o.id,
        id: undefined
    }));

    console.log(result);

[--]: # ()

This results in:

[javascript]: # (output=true)

    [
      { customer: 'Alice', rating: 5 },
      { customer: 'Benny', rating: 25 },
      { customer: 'Cathy', rating: 75 }
    ]

[--]: # ()




