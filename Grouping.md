`group` bundles the elements of a dataset into seperate datasets enveloped by an outer dataset.  This can happen at arbitrary levels of nesting.

`ungroup` flattens the elements of a grouped dataset by one level.

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array of data is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');

    let purchases = [
        { customer: 'Benny', speed: 15, rating: 50 },
        { customer: 'Alice', speed: 5, rating: 90 },
        { customer: 'Alice', speed: 7, rating: 55 },
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Alice', speed: 25, rating: 35 },
        { customer: 'Benny', speed: 4, rating: 88 }
    ];

[--]: # ()

## Grouping Rows with One Criteria

The example below groups the dataset by customer:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .group(p => p.customer)
        .get();

    console.log(results);

[--]: # ()

This produces:

[javascript]: # (output=true)

    [
      [
        { customer: 'Benny', speed: 15, rating: 50 },
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Benny', speed: 4, rating: 88 }
      ],
      [
        { customer: 'Alice', speed: 5, rating: 90 },
        { customer: 'Alice', speed: 7, rating: 55 },
        { customer: 'Alice', speed: 25, rating: 35 }
      ]
    ]

[--]: # ()

## Grouping Rows with Multiple Criteria

To group by multiple criteria, it is possible to pass an arrow function that returns an object with multiple properties.  The following code, for instance, groups a dataset by both the 'customer' and 'rating' properties:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .group(p => ({ 
            customer: p.customer, 
            rating: p.rating
        }))
        .get();

    console.log(results);

[--]: # ()

This results in many one-item groups, except for 'Benny' with rating of '88', which occurs twice and and so therefore pair together into one group:

[javascript]: # (output=true)

    [
      [ { customer: 'Benny', speed: 15, rating: 50 } ],
      [ { customer: 'Alice', speed: 5, rating: 90 } ],
      [ { customer: 'Alice', speed: 7, rating: 55 } ],
      [
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Benny', speed: 4, rating: 88 }
      ],
      [ { customer: 'Alice', speed: 25, rating: 35 } ]
    ]

[--]: # ()

But to avoid having to provide keys for every property you wish to group by, you can simply place the property values in an array:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .group(p => [p.customer, p.rating])
        .get();

    console.log(results);

[--]: # ()

The results are the same as above:

[javascript]: # (output=true)

    [
      [ { customer: 'Benny', speed: 15, rating: 50 } ],
      [ { customer: 'Alice', speed: 5, rating: 90 } ],
      [ { customer: 'Alice', speed: 7, rating: 55 } ],
      [
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Benny', speed: 4, rating: 88 }
      ],
      [ { customer: 'Alice', speed: 25, rating: 35 } ]
    ]

[--]: # ()

## Working with Grouped Rows

Most other methods operate inside the nested groups.  For instance, the example below filters after grouping has occured. 

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .group(p => p.customer)
        .filter(p => p.rating >= 55)
        .get();

    console.log(results);

[--]: # ()

This results in:

[javascript]: # (output=true)

    [
      [
        { customer: 'Benny', speed: 6, rating: 88 },
        { customer: 'Benny', speed: 4, rating: 88 }
      ],
      [
        { customer: 'Alice', speed: 5, rating: 90 },
        { customer: 'Alice', speed: 7, rating: 55 }
      ]
    ]

[--]: # ()

## Ungrouping Rows

If you have grouped rows and are ready to ungroup them, simply call `ungroup`.  The example below is the same as before, except that the results are ungrouped before returning the result:

[javascript]: # (setup=import,log=true)

    let results = 
        $$(purchases)
        .group(p => p.customer)
        .filter(p => p.rating >= 55)
        .ungroup()
        .get();

    console.log(results);

[--]: # ()

Which results in:

[javascript]: # (output=true)

    [
      { customer: 'Benny', speed: 6, rating: 88 },
      { customer: 'Benny', speed: 4, rating: 88 },
      { customer: 'Alice', speed: 5, rating: 90 },
      { customer: 'Alice', speed: 7, rating: 55 }
    ]

[--]: # ()

`ungroup` accepts an optional function that allows you to perform a map while ungrouping.  

If ungrouping with the database syntax, you must pass an arrow function with the parameter matching the key of a dataset, even if the function just outputs the parameter passed to it (i.e. `.ungroup(p => p)`).

## Contrasting with C# LINQ

`fluent-data.Group` is similar to C#'s `IEnumerable.GroupBy`, but has significant differences.  The following code samples compare c# vs javascript using fluent-data to accomplish a conceptually similar task:

C#: 

[C#]: # (log=false)

    IEnumerable
        .GroupBy(row => new {row.a, row.b})
        .SelectMany(group => 
            group
                .Where(row => row.c != 0)
                .Select(row => new { row.a, row.b, row.c, d = row.d * 10})
        )
        .ToArray();

[--]: # ()

Javascript:

[javascript]: # (log=false)

    fluent-data
        .group(row => [row.a, row.b])
        .filter(row => row.c != 0)
        .get(row => ({
            ...row,
            d: row.d * 10 // overwrites 'd' in ...row
        }));

[--]: # ()










