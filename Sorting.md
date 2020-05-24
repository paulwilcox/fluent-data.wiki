`sort` arranges the rows of a dataset in order.  

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array of data is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');

    let purchases = [
        { customer: 'Benny', speed: 15, rating: 50 },
        { customer: 'Alice', speed: 5, rating: 90 },
        { customer: 'Alice', speed: 7, rating: 50 },
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Alice', speed: 25, rating: 35 },
        { customer: 'Benny', speed: 4, rating: 88 }
    ];

[--]: # ()

## Sorting by Two-Parameter Comparison (The Hard Way)

When a two-parameter function is passed to `sort`, a comparison function is expected.  The comparison function determines the ordering of the two rows passed to it based on whether the return value is negative (the left parameter is lesser), positive (the right parameter is greater), or zero (they are equal in order).

Below, purchases are ordered primarily by customer name in ascending order, and secondarily by rating in descending order:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .sort((p,p2) => 
            p.customer > p2.customer ? 1
            : p.customer < p2.customer ? -1  
            : p.rating > p2.rating ? -1 
            : p.rating < p2.rating ? 1
            : 0
        )
        .get();

    console.log(results);

[--]: # ()

Which results in:

[javascript]: # (output=true)

    [
      { customer: 'Alice', speed: 5, rating: 90 },
      { customer: 'Alice', speed: 7, rating: 50 },
      { customer: 'Alice', speed: 25, rating: 35 },
      { customer: 'Benny', speed: 4, rating: 88 },
      { customer: 'Benny', speed: 6, rating: 88 },
      { customer: 'Benny', speed: 15, rating: 50 }
    ]

[--]: # ()

When sorting in database-style, the first parameter must match the key of a dataset.  The second parameter is free.

## Sorting by Array Comparison (The Easy Way)

As experienced above, a comparison sort can be cumbersome and inelegant.  For this reason, `fluent-data` offers a different form of sort.  When a one-parameter function is passed to `sort`, an array is expected as the return value.  Simply pass values to each entry in the array.  The order that values are placed in the array indicate their sorting primacy.

The above sort can be expressed as follows:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .sort(p => [p.customer, -p.rating])
        .get();

    console.log(results);

[--]: # ()

The results are the same:

[javascript]: # (output=true)

    [
      { customer: 'Alice', speed: 5, rating: 90 },
      { customer: 'Alice', speed: 7, rating: 50 },
      { customer: 'Alice', speed: 25, rating: 35 },
      { customer: 'Benny', speed: 4, rating: 88 },
      { customer: 'Benny', speed: 6, rating: 88 },
      { customer: 'Benny', speed: 15, rating: 50 }
    ]

[--]: # ()

## Sorting By Value 

If only one level of sorting is required, you do not need to wrap the return value of the one-parameter function into an array.  You can simply return a value:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .sort(p => -p.rating)
        .get();

    console.log(results);

[--]: # ()

Which results in:

[javascript]: # (output=true)

    [
      { customer: 'Alice', speed: 5, rating: 90 },
      { customer: 'Benny', speed: 4, rating: 88 },
      { customer: 'Benny', speed: 6, rating: 88 },
      { customer: 'Alice', speed: 7, rating: 50 },
      { customer: 'Benny', speed: 15, rating: 50 },
      { customer: 'Alice', speed: 25, rating: 35 }
    ]

[--]: # ()


## Contrasting with C# LINQ

`fluent-data.sort` is similar to C#'s `IEnumerable.OrderBy`, but has significant differences.  The following code samples compare c# vs javascript using fluent-data to accomplish a conceptually similar task:

C#: 

[C#]: # (log=false)

    IEnumerable
        .OrderBy(row => row.a)
        .ThenByDescending(row => row.b)
        .ToArray();

[--]: # ()

Javascript:

[javascript]: # (log=false)

    fluent-data
        .sort(row => [row.a, -row.b])
        .get();

[--]: # ()






