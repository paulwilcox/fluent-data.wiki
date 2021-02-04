A `matrix` is a structure of numbers in tabular format for which mathematical operations
that are analagous to arithmetic or that are geometrical in nature are available. 

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');
    
    let diningLog = [
        { day: 'mon', hoursOpen: 6, customers: 45 },
        { day: 'tue', hoursOpen: 6, customers: 37 },
        { day: 'wed', hoursOpen: 6, customers: 22 },
        { day: 'thu', hoursOpen: 6, customers: 41 },
        { day: 'fri', hoursOpen: 6, customers: 44 }
    ];

    let employeeLog = [
        { employee: 'Teresa', monthsExp: 16, wage: 17 },
        { employee: 'Tom', monthsExp: 21, wage: 18 },
        { employee: 'Dolores', monthsExp: 39, wage: 20 },
        { employee: 'Donovan', monthsExp: 7, wage: 16 },
        { employee: 'Rachelle', monthsExp: 27, wage: 19 },
        { employee: 'Ryan', monthsExp: 25, wage: 21 }
    ];


[--]: # ()

## Arithmetical Operations

The example below ...:  

[javascript]: # (log=true,setup=import)

    let result = 
        $$(diningLog).matrix(row => [row.hoursOpen, row.customers]);

    console.log(result);


[--]: # ()

As you can see ...:

[javascript]: # (output=true)

    matrix {
      colNames: null,
      rowNames: null,
      data: [ [ 6, 45 ], [ 6, 37 ], [ 6, 22 ], [ 6, 41 ], [ 6, 44 ] ]
    }

[--]: # ()


