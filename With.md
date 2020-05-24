`with` allows you to work with the full fluent-data dataset while returning control to the fluent-data instance upon completion.  

Note that the dataset is converted to an array for use inside with. 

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

## Logging a dataset to the console

The following example uses `with` to log the intermediate state of data in the chain.  It then processes further and logs the final output as well.

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .filter(p => p.customer == 'Alice')
        .with(pArray => console.log({
            intermediate: pArray
        })) 
        .get(p => ({
            ...p,
            customer: undefined
        }));

    console.log({final: results});

[--]: # ()

This returns 

[javascript]: # (output=true)

    {
      intermediate: [
        { customer: 'Alice', speed: 5, rating: 90 },
        { customer: 'Alice', speed: 7, rating: 50 },
        { customer: 'Alice', speed: 25, rating: 35 }
      ]
    }
    {
      final: [
        { speed: 5, rating: 90 },
        { speed: 7, rating: 50 },
        { speed: 25, rating: 35 }
      ]
    }

[--]: # ()







