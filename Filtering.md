`filter` returns elements of a dataset that pass a boolean test. 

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

## Filtering

The example below filters `orders` to focus on the lower performing ratings.  

[javascript]: # (log=true,setup=import)

    let result = 
        $$(orders)
        .filter(o => o.rating < 50)
        .get();

    console.log(result);

[--]: # ()

This results in:

[javascript]: # (output=true)

    [
      { customer: 'Alice', speed: 5, rating: 5 },
      { customer: 'Benny', speed: 10, rating: 25 }
    ]

[--]: # ()


