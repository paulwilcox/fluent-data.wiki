`distinct` returns unique elements in a dataset. 

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');
    
    let customers = [
        { id: 1, name: 'Alice' },
        { id: 2, name: 'Benny' },
        { id: 2, name: 'Benny' },
        { id: 3, name: 'Cathy' },
        { id: 3, name: 'Catherine' }
    ];

[--]: # ()

## Simple Distinct

The example below produces distinct records for the customers dataset.  

[javascript]: # (log=true,setup=import)

    let result = 
        $$(customers)
        .distinct()
        .get();

    console.log(result);

[--]: # ()

This condenses the 'Benny' records into one:

[javascript]: # (output=true)

    [
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Benny' },
      { id: 3, name: 'Cathy' },
      { id: 3, name: 'Catherine' }
    ]

[--]: # ()

## Distinct with Custom Row Identity

The exmaple below produces distinct records, but this time the 'id' field is what determines whether two rows are equal or not.

[javascript]: # (log=true,setup=import)

    let result = 
        $$(customers)
        .distinct(c => c.id)
        .get();

    console.log(result);

[--]: # ()

Because 'Cathy' and 'Catherine' share an 'id' of '3', one of those records is removed:

[javascript]: # (output=true)

    [
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Benny' },
      { id: 3, name: 'Cathy' }
    ]

[--]: # ()

If control over which record should survive the distinct process is desired, pass a function to the second parameter, which serves as a sorter.  The following example sorts by name length when there is a duplication in 'id'.

[javascript]: # (log=true,setup=import)

    let result = 
        $$(customers)
        .distinct(c => c.id, c => -c.name.length())
        .get();

    console.log(result);

[--]: # ()

Because 'Catherine' is longer than 'Cathy', it was kept and the latter dropped:

[javascript]: # (output=true)

    [
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Benny' },
      { id: 3, name: 'Catherine' }
    ]

[--]: # ()



