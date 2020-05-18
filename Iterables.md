When an object representing a dataset is passed to the FluentDB constructor, it is converted to an Iterable.  This has a few implications.

## Setup

Below, the FluentDB library is loaded into the variable `$$` and an array is created.  These are used by all examples in this page.

    ```javascript {id=import} 
    let $$ = require('./dist/FluentDB.server.js');
    
    let purchases = [
        { customer: 'Alice', speed: 5, rating: 5 },
        { customer: 'Benny', speed: 10, rating: 25 },
        { customer: 'Cathy', speed: 15, rating: 75 }
    ];
    ```

## Deferred Execution

    ```javascript {log=true, setup=import} 
    let calibrations = 
        $$(purchases).map(p => ({
            ...p, 
            recalibrated: p.speed - 10
        }));

    console.log('Calibrations 1:', calibrations.get(), `\r\n`);

    purchases.push({ customer: 'David', speed: 20, rating: 1 });

    console.log('Calibrations 2:', calibrations.get());
    ```

    ```javascript {output=true}
    Calibrations 1: [
      { customer: 'Alice', speed: 5, rating: 5, recalibrated: -5 },
      { customer: 'Benny', speed: 10, rating: 25, recalibrated: 0 },
      { customer: 'Cathy', speed: 15, rating: 75, recalibrated: 5 }
    ] 
    
    Calibrations 2: [
      { customer: 'Alice', speed: 5, rating: 5, recalibrated: -5 },
      { customer: 'Benny', speed: 10, rating: 25, recalibrated: 0 },
      { customer: 'Cathy', speed: 15, rating: 75, recalibrated: 5 }
    ]
    ``` 



