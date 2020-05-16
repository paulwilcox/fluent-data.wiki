### Introduction

`filter` returns elements of a dataset that pass a boolean test. 

### Setup

Below, the FluentDB library is loaded into the variable `$$` and two arrays of data are created.  These are used by all examples in this page.

    ```javascript {id=import} 
    let $$ = require('./dist/FluentDB.server.js');

    let customers = [
        { id: 0, name: 'Alice' },
        { id: 1, name: 'Benny' },
        { id: 2, name: 'Cathy' }
    ];

    let orders = [
        { customer: 0, speed: 5, rating: 5 },
        { customer: 1, speed: 10, rating: 25 },
        { customer: 2, speed: 15, rating: 75 }
    ];
    ```

### Filtering from a dataset

The example below filters `orders` to focus on the lower performing ratings.  

    ```javascript {log=true, setup=import}
    let result = 
        $$(orders)
        .filter(o => o.rating < 50)
        .get();

    console.log(result);
    ```

This results in:

    ```javascript {output=true}
    [
      { customer: 0, speed: 5, rating: 5 },
      { customer: 1, speed: 10, rating: 25 }
    ]
    ```

### Filtering from a database

The database format is similar:

    ```javascript {log=true, setup=import}
    let result = 
        $$({ c: customers, o: orders })
        .filter(o => o.rating < 50)
        .get('o');

    console.log(result);
    ```

The result is the same as before:

    ```javascript {output=true}
    [
      { customer: 0, speed: 5, rating: 5 },
      { customer: 1, speed: 10, rating: 25 }
    ]
    ```

