`reduce` scrolls over a dataset and accumulates rows to return an aggregated result. 

A `reducer` is an object used inside of a function passed to `reduce` to operate on an input object's property for the purpose of accumulating it.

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
        { customer: 'Benny', speed: 9, rating: 66 },
        { customer: 'Benny', speed: 4, rating: 88 },
        { customer: 'Alice', speed: 13, rating: 22 }
    ];

[--]: # ()

## Reducing grouped data

The example below groups purchaces by customer and then applies the `first`, `avg`, and `cor` reducers.

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .group(p => p.customer) 
        .reduce(p => ({
            customer: $$.first(p.customer), 
            speed: $$.avg(p.speed),
            rating: $$.avg(p.rating),
            correlation: $$.cor(p.speed, p.rating)
        }))
        .get();

    console.log(results); 

[--]: # ()

This results in an ungrouped array with one row of aggregated results per customer.

[javascript]: # (output=true)

    [
      {
        customer: 'Benny',
        speed: 8.5,
        rating: 73,
        correlation: -0.9687207518737329
      },
      {
        customer: 'Alice',
        speed: 12.5,
        rating: 50.5,
        correlation: -0.6613435247207501
      }
    ]

[--]: # ()

## Reducing ungrouped data

The following example aggregates purchases.  This time, it does not first group by customer.  

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .reduce(p => ({
            speed: $$.avg(p.speed),
            rating: $$.avg(p.rating),
            correlation: $$.cor(p.speed, p.rating)
        }))
        .get(); 

    console.log(results); 

[--]: # ()

The result becomes an object, as opposed to an array:

[javascript]: # (output=true)

    { speed: 10.5, rating: 61.75, correlation: -0.7626515008901722 }

[--]: # ()

## Keeping the Group Level the Same

In general, one level of grouping is lost on each use of `reduce`.  If this is not desired, `reduce` has a second parameter: `ungroup`.  This defaults to true, but can be set to false.

The example below is the same as the last, except that it prevents ungrouping:

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .reduce(p => ({
            speed: $$.avg(p.speed),
            rating: $$.avg(p.rating),
            correlation: $$.cor(p.speed, p.rating)
        }), false)
        .get(); 

    console.log(results); 

[--]: # ()

This time, the result is still a one-item array:

[javascript]: # (output=true)

    [ { speed: 10.5, rating: 61.75, correlation: -0.7626515008901722 } ]

[--]: # ()

## Reducing to Primitive Values

The return value of a reduction need not be a dataset of objects having properties.  It can instead return a dataset of primitive values, or a single primitive value.  To do this, return a single reducer not wrapped in an object.

The example below averages the speed property for all purchases.

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .reduce(p => $$.avg(p.speed))
        .get();
        
    console.log(results);

[--]: # ()

The result is an integer:

[javascript]: # (output=true)

    10.5

[--]: # ()

## Built-In Reducers

The following reducers are available within `fluent-data`:

- **first():** the first non-null value
- **last():** the last non-null value
- **sum():** sum of the values
- **count():** count of the values
- **avg():** average of the values
- **mad():** mean absolute deviation of the values
- **cor():** correlation between two values

## Simple Custom Reducers

To build a custom reducer, use `reducer`.  `reducer` has two parameters:

- **inputShaper:** A function that shapes each row of an input dataset to prepare it for consumption by a 'processor' used in the reduction.  
- **processor:** A function that holds the logic of the reduction.

The following is an example of a reducer that produces the sum of two columns:

[javascript]: # (log=true,setup=import)

    let multiColSum = $$.reducer(
        (x,y) => x + y, 
        data => data.reduce((a,b) => a + b)
    );

    let results = 
        $$(purchases)
        .reduce(p => ({
            mcs: multiColSum(p.speed, p.rating)
        }))
        .get(); 

    console.log(results);     

[--]: # ()

[javascript]: # (output=true)

    { mcs: 578 }

[--]: # ()

## Complex Custom Reducers (runEmulators)

Often, the logic of a desired aggregation calls for use of existing aggregations.  For instance, an average requires the use of a sum and a count.  To recycle existing reducers, use `runEmulators(array, function)` where the second parameter has the same syntax as the function you would pass to `reduce`.

[javascript]: # (log=true,setup=import)

    let multiColAvg = $$.reducer(
        (x,y) => ({x,y}), 
        data => {

            let agg = $$.runEmulators(data, val => ({
                xSum: $$.sum(val.x),
                ySum: $$.sum(val.y), 
                xCount: $$.count(val.x),
                yCount: $$.count(val.y)     
            }));

            return (agg.xSum + agg.ySum) / (agg.xCount + agg.yCount);

        });

    let results = 
        $$(purchases)
        .reduce(p => ({
            mca: multiColAvg(p.speed, p.rating)
        }))
        .get(); 

    console.log(results);     

[--]: # ()

This produces:

[javascript]: # (output=true)

    { mca: 36.125 }

[--]: # ()

*'Emulators' in `runEmulators` signifies that the reducers used above such as `$$.sum` and `$$.count` aren't functions, but rather objects that emulate functions in order to defer the application of their logic.*

## Reduce Syntax Limitation

Reduce will fail if the input function returns an object that does not have a reducer as one of it's properties.  In the example below, any of the properties would cause a failure:

[javascript]: # (log=false)

    $$(purchases)
    .reduce(p => ({
        customer: p.customer,
        speed: $$.avg(p.speed) + 10,
        rating: $$.sum(p.rating) / $$.count(p.rating)
    }))
    .get(); 

    // This would fail

[--]: # ()

















