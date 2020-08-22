`reduce` scrolls over a dataset and accumulates rows to return an aggregated result. 

In this document, a `reducer` refers to an aggregating function passed to `reduce`.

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
        .reduce(({
            customer: $$.first(p => p.customer), 
            speed: $$.avg(p => p.speed),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.speed, p.rating])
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
        .reduce({
            speed: $$.avg(p => p.speed),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.speed, p.rating])
        })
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
        .reduce({
            speed: $$.avg(p => p.speed),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.speed, p.rating])
        }, false)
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
        .reduce($$.avg(p => p.speed))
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
- **cor():** correlation between two values.

All except `cor()` require a function that returns a scalar value as a parameter.

`cor()` requies a lambda that returns an array of exactly two numbers.  Optionally it can accept a second parameter that is an
object containing options.  If the second parameter is omitted, then a simple coefficient is returned.  But if the options object 
has a property called 'tails' and is set to '1' or '2', then an object is returned that includes the correlation coefficient, but also
the p-value and other statistics.

The example below shows each reducer above in action:

[javascript]: # (log=true,setup=import)

    let results = 
        $$(purchases)
        .reduce({
            first: $$.first(p => p.customer),
            last: $$.last(p => p.customer),
            sum: $$.sum(p => p.rating),
            count: $$.count(p => p.rating),
            avg: $$.avg(p => p.rating),
            mad: $$.mad(p => p.rating),
            cor: $$.cor(p => [p.speed, p.rating]),
            corFull: $$.cor(p => [p.speed, p.rating], { tails: 1 })
        })
        .get();
        
    console.log(results);

[--]: # ()

This results in:

[javascript]: # (output=true)

    {
      first: 'Benny',
      last: 'Alice',
      sum: 494,
      count: 8,
      avg: 61.75,
      mad: 21.25,
      cor: -0.7626515008901722,
      corFull: {
        cor: -0.7626515008901722,
        pVal: 0.9861203952147797,
        n: 8,
        df: 6,
        t: -2.888186821595356
      }
    }

[--]: # ()

## Simple Custom Reducers

To build a custom reducer, create a function that accepts a function as its first parameter and returns a function as it's output.  The parameter function is to be used in the output function body to operate on each row of a dataset.  It shapes the row for use in aggregation.  Optionally, additional parameters can be required and later used in the output funciton body.  The output function returned by the reducer should have one parameter that expects a dataset.     

The following is an example of a reducer that produces the sum of two columns:

[javascript]: # (log=true,setup=import)

    let multiColSum = rowFunc => 
        data => {
            let s = 0;
            for(let row of data) {
                let shaped = rowFunc(row);
                s += shaped[0] + shaped[1];
            }
            return s;
        }

    let results = 
        $$(purchases)
        .reduce({
            mcs: multiColSum(p => [p.speed, p.rating])
        })
        .get(); 

    console.log(results);     

[--]: # ()

[javascript]: # (output=true)

    { mcs: 578 }

[--]: # ()

See the code for `cor` for an example of a reducer that can accept a second parameter from the user.  In that case it permits the user to
pass options.

## Complex Custom Reducers (runEmulators)

Often, the logic of a desired aggregation calls for use of existing aggregations.  For instance, an average requires the use of a sum and a count.  Below is an example of a more complex reducer that makes use of existing reducers.  

[javascript]: # (log=true,setup=import)

    let multiColAvg = rowFunc =>
        data => {

            let xSum = $$.sum(row => rowFunc(row)[0])(data);
            let ySum = $$.sum(row => rowFunc(row)[1])(data);
            let xCount = $$.count(row => rowFunc(row)[0])(data);
            let yCount = $$.count(row => rowFunc(row)[1])(data);

            return (xSum + ySum) / (xCount + yCount);

        };

    let results = 
        $$(purchases)
        .reduce({
            mca: multiColAvg(p => [p.speed, p.rating])
        })
        .get(); 

    console.log(results);     

[--]: # ()

This produces:

[javascript]: # (output=true)

    { mca: 36.125 }

[--]: # ()

*'Emulators' in `runEmulators` signifies that the reducers used above such as `$$.sum` and `$$.count` aren't functions, but rather objects that emulate functions in order to defer the application of their logic.*

## Reduce Syntax Limitation

Reduce will fail if the input function returns an object that does not have a reducer as one of it's properties.  In the example below, either of the properties would cause a failure:

[javascript]: # (log=false)

    $$(purchases)
    .reduce({
        speed: $$.avg(p => p.speed) + 10,
        rating: $$.sum(p => p.rating) / $$.count(p.rating)
    })
    .get(); 

    // This would fail

[--]: # ()



















