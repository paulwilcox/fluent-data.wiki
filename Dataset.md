A `dataset` is a structure of values in tabular format ultimately represented by an array of 
of javascript objects for which querying (SQL-like) operations are available.

## Setup

Below, the fluent-data library is loaded into the variable `$$` and three datasets are 
constructed with array arguments.  These datasets are used by the examples in this page.  

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');
    
    let students = $$([
        { id: 'a', name: 'Andrea',  topic: 'Abelard',   bias: 'analytic'    },
        { id: 'b', name: 'Brielle', topic: 'Bentham',   bias: 'buddhist'    }
    ]);

    let teachers = $$([
        { id: 'b', name: 'Brielle', topic: 'bijection', school: 'Berkley'   },
        { id: 'c', name: 'Chloe',   topic: 'change',    school: 'Cambridge' }
    ]);

    let purchases = $$([
        { customerId: 'b', books: 4, time: 16.68, price: 560, rating: 73 },
        { customerId: 'a', books: 1, time: 11.50, price:  80, rating: 95 },
        { customerId: 'a', books: 1, time: 12.03, price: 150, rating: 92 },
        { customerId: 'b', books: 2, time: 14.88, price: 220, rating: 88 },
        { customerId: 'a', books: 3, time: 13.75, price: 340, rating: 90 },
        { customerId: 'b', books: 4, time: 18.11, price: 330, rating: 66 },
        { customerId: 'a', books: 5, time: 21.09, price: 401, rating: 54 },
        { customerId: 'b', books: 5, time: 23.77, price: 589, rating: 31 }
    ]);

[--]: # ()


## General Methods

<details>
<summary>distinct</summary>

Eliminates duplicate rows in a dataset.

The following parameters are available:

- **func:** An optional parameter takes a function having a dataset row as 
  input and produces a value that is used to determine equality between rows.
  If omitted, the full row is considered.
- **sorter:** When two distinct rows that are equal under the `func` equality 
  comparer, this parameter ensures there is a definition of order so that the
  first one can be chosen.  

Below is an example of `distinct` used without a parameter.  The number of
records in the dataset are fewer because duplicates are removed.

[javascript]: # (log=true,setup=import)

    purchases
        .map(p => ({
            customerId: p.customerId,
            books: p.books
        }))
        .distinct()
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┐
    │ customerId │ books │
    ├────────────┼───────┤
    │ b          │ 4     │
    │ a          │ 1     │
    │ b          │ 2     │
    │ a          │ 3     │
    │ a          │ 5     │
    │ b          │ 5     │
    └────────────┴───────┘

[--]: # ()

And this is an example of distinct used with both the optional 
`func` and `sorter` parameters.  Just as before, the number of 
rows are reduced and duplicates are removed.  But this time the 
definition of what consitutes a duplicate does not involve the 
whole row.  So for the rows representing the distinct group, 
all columns (even not ones involved in distinct equality) 
survive.

The sorter helps control which row is selected to represent 
each distinct group. 

[javascript]: # (log=true,setup=import)

    purchases
        .distinct(
            p => p.customerId, 
            p => [p.customerId, -p.rating]
        )
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ b          │ 2     │ 14.88 │ 220   │ 88     │
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    └────────────┴───────┴───────┴───────┴────────┘

[--]: # ()

</details>

<details>
<summary>filter</summary>

Returns elements of a dataset that pass a boolean test. 

The parameter **func** should be a function with a dataset row as input
and a boolean value as output.  A true value will return the row in the
final result set, a false value will exclude the row.

The example below filters the purchases dataset to only include purchases
from customer 'a'.

[javascript]: # (log=true,setup=import)

    purchases
        .filter(p => p.customerId == 'a')
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    │ a          │ 1     │ 12.03 │ 150   │ 92     │
    │ a          │ 3     │ 13.75 │ 340   │ 90     │
    │ a          │ 5     │ 21.09 │ 401   │ 54     │
    └────────────┴───────┴───────┴───────┴────────┘

[--]: # ()

</details>

<details>
<summary>map</summary>

Creates a new dataset produced by calling a function on every element of the input dataset.  

The sole parameter expects a one-parameter function with a dataset row as input and a 
reshaped row as output.

The example below shows a complex use of the `map` function that demonstrates many of its
flexible features.   

[javascript]: # (log=true,setup=import)

    purchases
        .map(p => ({
            ...p,                       // return all properties of 'p'
            speed: p.time,              // but also add a 'speed' property that copies 'time'
            time: undefined,            // and then delete 'time' [.get() will omit undefined props] 
            rating: undefined,          // and delete 'rating',
            perBook: $$.round(          // and create a new property
                p.price / p.books, 
                2
            )   
        }))
        .log(); 

[--]: # ()

The use of the spread operator, the fact that repeated properties will return the value
listed last, and the fact that `get()` will not output undefined properties; all combine to 
result in a mapping that outputs all properties, but with 'time' renamed to 'speed', and 
with 'rating' deleted, and with 'perBook' added.

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬─────────┐
    │ customerId │ books │ price │ speed │ perBook │
    ├────────────┼───────┼───────┼───────┼─────────┤
    │ b          │ 4     │ 560   │ 16.68 │ 140     │
    │ a          │ 1     │ 80    │ 11.5  │ 80      │
    │ a          │ 1     │ 150   │ 12.03 │ 150     │
    │ b          │ 2     │ 220   │ 14.88 │ 110     │
    │ a          │ 3     │ 340   │ 13.75 │ 113.33  │
    │ b          │ 4     │ 330   │ 18.11 │ 82.5    │
    │ a          │ 5     │ 401   │ 21.09 │ 80.2    │
    │ b          │ 5     │ 589   │ 23.77 │ 117.8   │
    └────────────┴───────┴───────┴───────┴─────────┘

[--]: # ()

These tactics aren't always warranted for small numbers of properties, but for more 
complex rows, they can result in a syntax more pleasing than SQL. 

</details>

<details>
<summary>matrix</summary>

Converts a dataset to a matrix

Parameters:

- **selector:** Comma-separated string of property names or function with a dataset row 
  as input and an array of numbers as output.
- **rowNames:** A string pointing to a property name of the dataset rows or a function 
  with a dataset row ad input and returning the name as a string for the given row.

Example:

[javascript]: # (setup=import,log=true)

    let froCsv = 
        purchases
        .matrix('books, price, time', 'customerId')
        .log();

    let fromFuncs = 
        purchases
        .matrix(p => [p.books, p.price, p.time], p => p.customerId)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌───┬───────┬───────┬───────┐
    │   │ books │ price │ time  │
    ├───┼───────┼───────┼───────┤
    │ b │ 4     │ 560   │ 16.68 │
    │ a │ 1     │ 80    │ 11.5  │
    │ a │ 1     │ 150   │ 12.03 │
    │ b │ 2     │ 220   │ 14.88 │
    │ a │ 3     │ 340   │ 13.75 │
    │ b │ 4     │ 330   │ 18.11 │
    │ a │ 5     │ 401   │ 21.09 │
    │ b │ 5     │ 589   │ 23.77 │
    └───┴───────┴───────┴───────┘
    ┌───┬────┬─────┬───────┐
    │   │ c0 │ c1  │ c2    │
    ├───┼────┼─────┼───────┤
    │ b │ 4  │ 560 │ 16.68 │
    │ a │ 1  │ 80  │ 11.5  │
    │ a │ 1  │ 150 │ 12.03 │
    │ b │ 2  │ 220 │ 14.88 │
    │ a │ 3  │ 340 │ 13.75 │
    │ b │ 4  │ 330 │ 18.11 │
    │ a │ 5  │ 401 │ 21.09 │
    │ b │ 5  │ 589 │ 23.77 │
    └───┴────┴─────┴───────┘

[--]: # ()

</details>

<details>
<summary>reduce</summary>

`reduce` accumulates dataset rows to return an aggregated result. It expects an object
as a parameter.  This object should have properties with reducers as values.

A `reducer` is an aggregating function.  Examples are `first()`, `avg()`, and `cor()`.
All reducers expect a one-parameter lambda function.  The parameter represents a
dataset row.  The output depends on the particular reducer, but for the simplest it is
just a scalar value. 

Related resources: 
- For a list of built-in reducers, see [Built-In Reducers](Built-In-Reducers).
- For a guide on how to build custom reducers, see [Custom Reducers](Custom-Reducers).

**Reducing grouped data:**

The example below groups purchaces by customer and then applies the `first`, `avg`, and 
`cor` reducers.

[javascript]: # (log=true,setup=import)

    purchases
        .group(p => p.customerId) 
        .reduce(({
            customer: $$.first(p => p.customerId), 
            time: $$.avg(p => p.time),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.time, p.rating])
        }))
        .log();

[--]: # ()

This results in an ungrouped array with one row of aggregated results per customer.

[javascript]: # (output=true)

    ┌──────────┬────────────────────┬────────┬─────────────────────┐
    │ customer │ time               │ rating │ correlation         │
    ├──────────┼────────────────────┼────────┼─────────────────────┤
    │ a        │ 14.592500000000001 │ 82.75  │ -0.9918775896314932 │
    │ b        │ 18.36              │ 64.5   │ -0.9979566360005377 │
    └──────────┴────────────────────┴────────┴─────────────────────┘

[--]: # ()

**Reducing ungrouped data:**

The following example aggregates purchases.  This time, it does not first group by
customer.  

[javascript]: # (log=true,setup=import)

    purchases
        .reduce({
            time: $$.avg(p => p.time),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.time, p.rating])
        })
        .log(); 

[--]: # ()

The result becomes an object, as opposed to an array:

[javascript]: # (output=true)

    {
      time: 16.47625,
      rating: 73.625,
      correlation: -0.9821574166144001
    }

[--]: # ()

**Keeping the Group Level the Same:**

In general, one level of grouping is lost on each use of `reduce`.  If this is not desired, 
`reduce` has a second parameter: `ungroup`.  This defaults to true, but can be set to false.

The example below is the same as the last, except that it prevents ungrouping:

[javascript]: # (log=true,setup=import)

    purchases
        .reduce({
            time: $$.avg(p => p.time),
            rating: $$.avg(p => p.rating),
            correlation: $$.cor(p => [p.time, p.rating])
        }, false)
        .log(); 

[--]: # ()

This time, the result is still a one-item array:

[javascript]: # (output=true)

    ┌──────────┬────────┬─────────────────────┐
    │ time     │ rating │ correlation         │
    ├──────────┼────────┼─────────────────────┤
    │ 16.47625 │ 73.625 │ -0.9821574166144001 │
    └──────────┴────────┴─────────────────────┘

[--]: # ()

**Reducing to Primitive Values:**

The return value of a reduction need not be a dataset of objects having properties.  
It can instead return a dataset of primitive values, or a single primitive value.  
To do this, return a single reducer not wrapped in an object.

The example below averages the speed property for all purchases.

[javascript]: # (log=true,setup=import)

    purchases
        .reduce($$.avg(p => p.time))
        .log();

[--]: # ()

The result is an integer:

[javascript]: # (output=true)

    16.47625

[--]: # ()
**Reduce Syntax Limitation:**

Reduce will fail if the input function returns an object that does not have a reducer 
as one of it's properties.  In the example below, either of the properties would cause 
a failure.

[--]: # (log=false)

    purchases
        .reduce({
            speed: $$.avg(p => p.speed) + 10,
            rating: $$.sum(p => p.rating) / $$.count(p.rating)
        })
        .get(); 
    // This would fail

[--]: # ()

</details>

<details>
<summary>sort</summary>

Orders the rows of a dataset.  

The function `sorter` establishes the criteria in which to sort the rows.  If `sorter`
is a one-parameter function, then it's result directly serves as the ordering criteria.
If it is a two-parameter function, then it should return an integer.  Assume the two 
parameters, in order, are `a` and `b`.  If `sorter` returns a negative number, then 
effectively, 'a comes before b'.  If it returns 0, then 'a equals b', at least in terms
of ordering.  IF it returns a positive number, then 'b comes before a'.  

The example below sorts purchases the 'hard way'.  In other words, it uses the two-parameter
syntax that returns an integer.

[javascript]: # (setup=import,log=true)

    purchases.sort((p,p2) => 
        p.customerId > p2.customerId ? 1
        : p.customerId < p2.customerId ? -1  
        : p.rating > p2.rating ? -1 
        : p.rating < p2.rating ? 1
        : 0
    )
    .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    │ a          │ 1     │ 12.03 │ 150   │ 92     │
    │ a          │ 3     │ 13.75 │ 340   │ 90     │
    │ a          │ 5     │ 21.09 │ 401   │ 54     │
    │ b          │ 2     │ 14.88 │ 220   │ 88     │
    │ b          │ 4     │ 16.68 │ 560   │ 73     │
    │ b          │ 4     │ 18.11 │ 330   │ 66     │
    │ b          │ 5     │ 23.77 │ 589   │ 31     │
    └────────────┴───────┴───────┴───────┴────────┘

[--]: # ()

But because sort works with arrays, sorting in tiers based on the element positions, the
is done.  The elements are first sorted by customer in ascending order, and secondarily 
ordered by rating in descending order.  It is equivalent to the snippet above.

[javascript]: # (setup=import,log=true)

    purchases
        .sort(p => [p.customerId, -p.rating])
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    │ a          │ 1     │ 12.03 │ 150   │ 92     │
    │ a          │ 3     │ 13.75 │ 340   │ 90     │
    │ a          │ 5     │ 21.09 │ 401   │ 54     │
    │ b          │ 2     │ 14.88 │ 220   │ 88     │
    │ b          │ 4     │ 16.68 │ 560   │ 73     │
    │ b          │ 4     │ 18.11 │ 330   │ 66     │
    │ b          │ 5     │ 23.77 │ 589   │ 31     │
    └────────────┴───────┴───────┴───────┴────────┘

[--]: # ()

</details>


## Group-Related Methods

A `dataset` can have a nested structure.  Allthough most methods are built around this
feature of a dataset, the methods in this section particularly highlight the nested
structure. 

<details>
<summary>apply</summary>

Applies a function to every base-level grouping of a dataset.  

The sole **tableLevelFunc** parameter expects a dataset-like object as input (i.e. an
iterable that produces a dataset row on each iteration).  It returns a dataset-like
object as output.  Alternatively, it can be made async and yield objects as rows.  

The `apply()` method is not recommended for direct use.  However, most methods defined
on `dataset` use it under the hood.   If it is ever used directly, it is likely in 
order to extend `dataset` and write your own method that can operate on grouped data.

This example extends `dataset` and uses `apply` in order to create a custom method
that converts every row's value to it's type description.

[javascript]: # (setup=import,log=true)

    class myDataset extends $$.dataset {

        typeOfs () {
            function* tableLevelFunc (data) {
                for(let row of data) {
                    for(let key of Object.keys(row))
                        row[key] = typeof row[key];
                    yield row;
                } 
            };
            this.apply(tableLevelFunc);
            return this;
        }

    }

    new myDataset(purchases)
        .group(p => p.customerId)
        .typeOfs()
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────────────────────────────────────────────┐
    │ key: "b"                                           │
    │ ┌────────────┬────────┬────────┬────────┬────────┐ │
    │ │ customerId │ books  │ time   │ price  │ rating │ │
    │ ├────────────┼────────┼────────┼────────┼────────┤ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ └────────────┴────────┴────────┴────────┴────────┘ │
    │ key: "a"                                           │
    │ ┌────────────┬────────┬────────┬────────┬────────┐ │
    │ │ customerId │ books  │ time   │ price  │ rating │ │
    │ ├────────────┼────────┼────────┼────────┼────────┤ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ │ string     │ number │ number │ number │ number │ │
    │ └────────────┴────────┴────────┴────────┴────────┘ │
    └────────────────────────────────────────────────────┘

[--]: # ()

</details>

<details>
<summary>group</summary>

Gathers the rows of a dataset into seperate nestings based on a criteria.

The sole parameter expects a function that has a dataset row as input and returns 
a value to be used as the criteria on which to group the rows.  The value can be
complex, such as an array or object.  

An important feature of a dataset is that most methods applied to grouped datasets
operate inside of each grouping.  

The example below creates a special 'flag' property out of certain thresholds 
stemming from 'rating'.  The mapped rows are then grouped by customerId and 
by the flag.  Finally, the rows in each group are filtered to output only rows
with a rating greater than 50.

[javascript]: # (log=true,setup=import)

    purchases
        .map(p => ({
            ...p,
            flag: p.rating < 60 ? 'bad' : p.rating < 90 ? 'okay' : 'good'
        }))
        .group(p => [p.customerId, p.flag])
        .filter(p => p.rating > 50)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────────────────────────────────────────────────┐
    │ key: ["b","okay"]                                      │
    │ ┌────────────┬───────┬───────┬───────┬────────┬──────┐ │
    │ │ customerId │ books │ time  │ price │ rating │ flag │ │
    │ ├────────────┼───────┼───────┼───────┼────────┼──────┤ │
    │ │ b          │ 4     │ 16.68 │ 560   │ 73     │ okay │ │
    │ │ b          │ 2     │ 14.88 │ 220   │ 88     │ okay │ │
    │ │ b          │ 4     │ 18.11 │ 330   │ 66     │ okay │ │
    │ └────────────┴───────┴───────┴───────┴────────┴──────┘ │
    │ key: ["a","good"]                                      │
    │ ┌────────────┬───────┬───────┬───────┬────────┬──────┐ │
    │ │ customerId │ books │ time  │ price │ rating │ flag │ │
    │ ├────────────┼───────┼───────┼───────┼────────┼──────┤ │
    │ │ a          │ 1     │ 11.5  │ 80    │ 95     │ good │ │
    │ │ a          │ 1     │ 12.03 │ 150   │ 92     │ good │ │
    │ │ a          │ 3     │ 13.75 │ 340   │ 90     │ good │ │
    │ └────────────┴───────┴───────┴───────┴────────┴──────┘ │
    │ key: ["a","bad"]                                       │
    │ ┌────────────┬───────┬───────┬───────┬────────┬──────┐ │
    │ │ customerId │ books │ time  │ price │ rating │ flag │ │
    │ ├────────────┼───────┼───────┼───────┼────────┼──────┤ │
    │ │ a          │ 5     │ 21.09 │ 401   │ 54     │ bad  │ │
    │ └────────────┴───────┴───────┴───────┴────────┴──────┘ │
    │ key: ["b","bad"]                                       │
    │ ┌──┐                                                   │
    │ │  │                                                   │
    │ └──┘                                                   │
    └────────────────────────────────────────────────────────┘

[--]: # ()

</details>

<details>
<summary>ungroup</summary>

Rolls back the lowest level of grouping and flattens rows in sibling groups
into one set of data.  

The optional `mapper` parameter allows a user to pass a mapping function to
be applied to each row simultaneous with the ungrouping process.

If grouping is already at the top level, it is possible to apply ungroup and
output a naked object, provided that the original dataset only had one row.     

In the code below, purchases are grouped, then filtered, then ungrouped.  

[javascript]: # (log=true,setup=import)

    purchases
        .group(p => p.customerId)
        .filter(p => p.rating >= 55)
        .ungroup()
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    │ a          │ 1     │ 12.03 │ 150   │ 92     │
    │ a          │ 3     │ 13.75 │ 340   │ 90     │
    │ b          │ 4     │ 16.68 │ 560   │ 73     │
    │ b          │ 2     │ 14.88 │ 220   │ 88     │
    │ b          │ 4     │ 18.11 │ 330   │ 66     │
    └────────────┴───────┴───────┴───────┴────────┘

[--]: # ()

</details>


## Merge-Based Methods

Methods in this section ultimately wrap the `merge()` method.  It is where the various
'join' and 'exists' methods reside.

<details>
<summary>exists</summary>

A row in a 'left' dataset is output only if it has a 'match' in the 'right' dataset.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .exists(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬─────────┬──────────┐
    │ id │ name    │ topic   │ bias     │
    ├────┼─────────┼─────────┼──────────┤
    │ b  │ Brielle │ Bentham │ buddhist │
    └────┴─────────┴─────────┴──────────┘

[--]: # ()
</details>

<details>
<summary>join</summary>

Merges two datasets such that when rows between them 'match', a new row is output 
that combines both their properties (on name collision the right property wins out).  
Unmached rows are omitted from the results.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .join(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬───────────┬──────────┬─────────┐
    │ id │ name    │ topic     │ bias     │ school  │
    ├────┼─────────┼───────────┼──────────┼─────────┤
    │ b  │ Brielle │ bijection │ buddhist │ Berkley │
    └────┴─────────┴───────────┴──────────┴─────────┘

[--]: # ()

</details>

<details>
<summary>joinLeft</summary>

Merges two datasets such that when rows between them 'match', a new row is output 
that combines both their properties (on name collision the right property wins out).  
Unmached rows from the left dataset are output as-is.  And rows from the right 
dataset are omitted from the results.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .joinLeft(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬───────────┬──────────┬─────────────┐
    │ id │ name    │ topic     │ bias     │ school      │
    ├────┼─────────┼───────────┼──────────┼─────────────┤
    │ a  │ Andrea  │ Abelard   │ analytic │ <undefined> │
    │ b  │ Brielle │ bijection │ buddhist │ Berkley     │
    └────┴─────────┴───────────┴──────────┴─────────────┘

[--]: # ()

</details>

<details>
<summary>joinRight</summary>

Merges two datasets such that when rows between them 'match', a new row is output 
that combines both their properties (on name collision the right property wins out).  
Unmached rows from the left dataset are omitted from the results.  And rows from 
the right dataset are output as-is.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .joinRight(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬───────────┬─────────────┬───────────┐
    │ id │ name    │ topic     │ bias        │ school    │
    ├────┼─────────┼───────────┼─────────────┼───────────┤
    │ b  │ Brielle │ bijection │ buddhist    │ Berkley   │
    │ c  │ Chloe   │ change    │ <undefined> │ Cambridge │
    └────┴─────────┴───────────┴─────────────┴───────────┘

[--]: # ()

</details>

<details>
<summary>joinFull</summary>

Merges two datasets such that when rows between them 'match', a new row is output 
that combines both their properties (on name collision the right property wins out).  
Unmached rows from either dataset are output as-is.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .joinFull(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬───────────┬─────────────┬─────────────┐
    │ id │ name    │ topic     │ bias        │ school      │
    ├────┼─────────┼───────────┼─────────────┼─────────────┤
    │ a  │ Andrea  │ Abelard   │ analytic    │ <undefined> │
    │ b  │ Brielle │ bijection │ buddhist    │ Berkley     │
    │ c  │ Chloe   │ change    │ <undefined> │ Cambridge   │
    └────┴─────────┴───────────┴─────────────┴─────────────┘

[--]: # ()

</details>

<details>
<summary>merge</summary>

Combines the results of two datasets into a single dataset.  

This method expects the following parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mapper:** Function, required.  The logic of what to output when there is a match vs
  not.  Expects two parameters, the 'left row' and the 'right row'.  If there is a match,
  then both are defined.  If a match is not found, then the left or the right parameter
  will be populated, depending on which dataset is sending the row.
- **options:** Optional, object.  Allows other configurations of the merge process.

If the 'options' parameter is set, then the following properties are recognized: 

- **singular:** Boolean.  Sets `leftSingular` and `rightSingular` to this value, assuming 
  they're not set already. 
- **leftSingular:** Boolean.  If true, only distinct rows from the left dataset will 
  be considered.  Equality to determine distinction is what is passed to `matcher`.  So
  it will not be full object equality (unless that is what's passed to `matcher`). 
- **rightSingular:** Boolean.  The right-dataset counterpart to leftSingular.
- **hasher:** Function.  If set, `leftHasher` and `rightHasher` are also set to this value,
  assuming they're not set already.
- **leftHasher:** Function.  If set, the output of this function is compared with the outputs
  of rightHasher to determine equality between left and right dataset rows using a hashing
  algorithm.  It can work without `matcher` to be the final word on equality, or it can work
  together with a `matcher` to first narrow down nearly equal objects into buckets, and 
  then to make the final determination with the `matcher`.
- **rightHasher:** Function.  The right-dataset counterpart to leftHasher.
- **algo:** String.  The algorithm to use.  Can be 'hash' or 'loop'.

All methods in this section wrap this method.  In other words, this is the 
core implementation of all merges.  But it can be fairly complex to use directly,
hence the existence of the other methods.

Below, two merges are preformed.  The purpose of the first is to effectively 'stack' the students
and teachers to create a dataset of all people.  If a person is both a student and a teacher,
then the mapper logic chooses the student record to survive.  If a person is only one but not 
the other, it will output the record regardless.  The purpose of the second merge is to 
effectively 'left join' people to purchases.  The final output is mapped in order to select a 
subset of columns, simply for cleaner visualisation.  

[javascript]: # (setup=import,log=true)

    students  
        .merge(
            teachers,               
            (s,t) => s.id == t.id, // seek to match records based on the 'id' property
            (s,t) => 
                (s&&t)      // check if s and t both exist (if a match was found for the rows)
                ? s         // if so, ignore t, just output s
                : (s||t)    // if not, output whichever exists
        )
        .merge(
            purchases,
            null,
            (st,p) =>
                (st&&p)             // check if s and t both exist
                ? { ...st, ...p }   // if so, output an object combining the properties of both
                : st,               // if not, only output st, ignore unmatched p's.  
            {
                leftHasher: st => st.id,            // seek to match based on the 'id' property ...
                rightHasher: p => p.customerId      // .. against the customerId property
            }
        )
        .map(stp => ({ 
            name: stp.name, 
            topic: stp.topic, 
            school: stp.school, 
            books: stp.books, 
            price: stp.price 
        }))
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌─────────┬─────────┬─────────────┬─────────────┬─────────────┐
    │ name    │ topic   │ books       │ price       │ school      │
    ├─────────┼─────────┼─────────────┼─────────────┼─────────────┤
    │ Andrea  │ Abelard │ 1           │ 80          │ <undefined> │
    │ Andrea  │ Abelard │ 1           │ 150         │ <undefined> │
    │ Andrea  │ Abelard │ 3           │ 340         │ <undefined> │
    │ Andrea  │ Abelard │ 5           │ 401         │ <undefined> │
    │ Brielle │ Bentham │ 4           │ 560         │ <undefined> │
    │ Brielle │ Bentham │ 2           │ 220         │ <undefined> │
    │ Brielle │ Bentham │ 4           │ 330         │ <undefined> │
    │ Brielle │ Bentham │ 5           │ 589         │ <undefined> │
    │ Chloe   │ change  │ <undefined> │ <undefined> │ Cambridge   │
    └─────────┴─────────┴─────────────┴─────────────┴─────────────┘

[--]: # ()

</details>

<details>
<summary>notExists</summary>

A row in a 'left' dataset is output only if it has no 'match' in the 'right' dataset.

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .notExists(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬────────┬─────────┬──────────┐
    │ id │ name   │ topic   │ bias     │
    ├────┼────────┼─────────┼──────────┤
    │ a  │ Andrea │ Abelard │ analytic │
    └────┴────────┴─────────┴──────────┘

[--]: # ()
</details>

<details>
<summary>notExistsFull</summary>

Returns all 'unmatched' rows between two datasets, regardless of which dataset the 
row comes from. 

Parameters:

- **rightData:** Dataset, required.  The dataset to combine with the 
  'leftData' (the dataset from which the method is called).    
- **matcher:** Function, required.  The logic on which to determine equality, indicating
  whether two records are a 'match' or not.  Can also be the string '=', which 
- **mergeOptions:** Optional, object.  Allows other configurations of the merge process.
  For a list of recognized properties that can be passed, see the description of the 
  'options' parameter under the `merge` method.

Example:

[javascript]: # (setup=import,log=true)

    students
        .notExistsFull(teachers, (s,t) => s.id == t.id)
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬────────┬─────────┬─────────────┬─────────────┐
    │ id │ name   │ topic   │ bias        │ school      │
    ├────┼────────┼─────────┼─────────────┼─────────────┤
    │ a  │ Andrea │ Abelard │ analytic    │ <undefined> │
    │ c  │ Chloe  │ change  │ <undefined> │ Cambridge   │
    └────┴────────┴─────────┴─────────────┴─────────────┘

[--]: # ()
</details>


## Outputting Methods

A dataset itself is more like a processor than a final set of data.  But ultimately
you will want to print out the data or read out it's real state into a variable.
Methods in this section describe how to do that.

<details>
<summary>get</summary>

`get` processes the stored commands of a dataset and returns an array of objects.  The `get()` 
function will omit any records or properties that are undefined.  

Accepts an optional one-parameter function that invokes a mapping before producing the array.
If omitted, the full results of the dataset will be returned.

The example below converts numeric rating values to descriptive labels, then outputs the 
state of data as an array.

[javascript]: # (log=true,setup=import)

    let result = 
        purchases
        .get(p => ({
            customerId: p.customerId,
            rating: p.rating,
            flag: p.rating < 60 ? 'bad' : p.rating < 90 ? 'okay' : 'good'
        }));

    console.log(result);

[--]: # ()

[javascript]: # (output=true)

    [
      { customerId: 'b', rating: 73, flag: 'okay' },
      { customerId: 'a', rating: 95, flag: 'good' },
      { customerId: 'a', rating: 92, flag: 'good' },
      { customerId: 'b', rating: 88, flag: 'okay' },
      { customerId: 'a', rating: 90, flag: 'good' },
      { customerId: 'b', rating: 66, flag: 'okay' },
      { customerId: 'a', rating: 54, flag: 'bad' },
      { customerId: 'b', rating: 31, flag: 'bad' },
      key: 'null'
    ]

[--]: # ()
</details>

<details>
<summary>log</summary>

Output data to the console in a friendly table form that converts row property names 
to headers.  After logging, the method returns the matrix that called it so
that the fluent syntax chain can continue.

Parameters:
- **element:** An html element to print to.  Use the same selector syntax as you would use in 
  `document.querySelector()`.  Be sure the element is one in which it makes sense to append
  a `div` to.  If null (default), prints to the console.
- **caption:** A string representing a title for the output.  If null (default), does not print
  out a caption.
- **mapper:** A function giving a final mapping of the rows before output.  If null
  (default), `x => x` is ultimately passed.  If rounding of numbers is desired, then this is
  a good place to use `row => $$.round(row, digits)` (an object passed to `round` will round
  all numbers in it).
- **limit:** An integer (default = 50).  The maximum number of rows to be printed.   

[javascript]: # (log=true,setup=import)

    purchases
        .log(null, 'pre-mapped')
        .map(p => ({
            customerId: p.customerId,
            time: p.time,
            rating: p.rating,
            flag: p.rating < 60 ? 'bad' : p.rating < 90 ? 'okay' : 'good'
        }))
        .log(null, 'post-mapped', row => $$.round(row, 0));

[--]: # ()

[javascript]: # (output=true)

    pre-mapped
    ┌────────────┬───────┬───────┬───────┬────────┐
    │ customerId │ books │ time  │ price │ rating │
    ├────────────┼───────┼───────┼───────┼────────┤
    │ b          │ 4     │ 16.68 │ 560   │ 73     │
    │ a          │ 1     │ 11.5  │ 80    │ 95     │
    │ a          │ 1     │ 12.03 │ 150   │ 92     │
    │ b          │ 2     │ 14.88 │ 220   │ 88     │
    │ a          │ 3     │ 13.75 │ 340   │ 90     │
    │ b          │ 4     │ 18.11 │ 330   │ 66     │
    │ a          │ 5     │ 21.09 │ 401   │ 54     │
    │ b          │ 5     │ 23.77 │ 589   │ 31     │
    └────────────┴───────┴───────┴───────┴────────┘
    post-mapped
    ┌────────────┬──────┬────────┬──────┐
    │ customerId │ time │ rating │ flag │
    ├────────────┼──────┼────────┼──────┤
    │ b          │ 17   │ 73     │ okay │
    │ a          │ 12   │ 95     │ good │
    │ a          │ 12   │ 92     │ good │
    │ b          │ 15   │ 88     │ okay │
    │ a          │ 14   │ 90     │ good │
    │ b          │ 18   │ 66     │ okay │
    │ a          │ 21   │ 54     │ bad  │
    │ b          │ 24   │ 31     │ bad  │
    └────────────┴──────┴────────┴──────┘

[--]: # ()

</details>

## Communication Between Layers

<details>
<summary>toJsonString</summary>

Converts a dataset to a JSON string.  

The method allows two optional parameters, `replacer` and `space`, which are passed
to the underlying `JSON.stringify` function and so work the same way.

This method is designed to be invertible by using `fromJson()`.  If the structure of 
a dataset changes in the future, such as by adding another property, your code can
break if you're not accounting for it.  Using `toJson()` and `fromJson()` keeps
your code more stable.

The example below manipulates customers and then converts it to JSON, with some 
prettification. 

[javascript]: # (setup=import,log=true)

    let json = 
        $$(students)
        .map(c => ({...c, initial: c.name.substring(0,1)}))
        .toJsonString(null, 4);

    console.log(json);

[--]: # ()

[--]: # (output=true)

    [
        {
            "id": "a",
            "name": "Andrea",
            "topic": "Abelard",
            "bias": "analytic",
            "initial": "A"
        },
        {
            "id": "b",
            "name": "Brielle",
            "topic": "Bentham",
            "bias": "buddhist",
            "initial": "B"
        }
    ]

[--]: # ()

</details>

<details>
<summary>fromJson</summary>

Creates a dataset from a JSON object or from a JSON string.

This method is designed to be used in tandem with `toJson`.   

This example takes a json string, instantiates a dataset with it, then manipulates 
the data a bit.  

[javascript]: # (setup=import,log=true)

    let json = `[
        {
            "id": "a",
            "name": "Andrea",
            "topic": "Abelard",
            "bias": "analytic",
            "initial": "A"
        },
        {
            "id": "b",
            "name": "Brielle",
            "topic": "Bentham",
            "bias": "buddhist",
            "initial": "B"
        }
    ]`;

    $$.dataset.fromJson(json)
        .map(s => ({ ...s, initial: s.initial.toLowerCase() }))
        .log();

[--]: # ()

[javascript]: # (output=true)

    ┌────┬─────────┬─────────┬──────────┬─────────┐
    │ id │ name    │ topic   │ bias     │ initial │
    ├────┼─────────┼─────────┼──────────┼─────────┤
    │ a  │ Andrea  │ Abelard │ analytic │ a       │
    │ b  │ Brielle │ Bentham │ buddhist │ b       │
    └────┴─────────┴─────────┴──────────┴─────────┘

[--]: # ()

However, keep in mind that you'll never really want to instantiate from a JSON 
string directly.  Rather, you'll want to work with a string created from 
`dataset.toString()`, likely created due to the need to transfer the data through
a layer.  

</details>

<details>
<summary>Guide: Server and Client Communication</summary>

To get dataset instances from the client to the server and back, use `toJsonString()`
and `fromJson()`.

Imangine a JSON Sender:

    // _jsonSender.r.js
    async function serve(req, res) {
        let data = await sample(); // gets some sample datasets.
        let json = $$(data.customers).toJson();
        res.writeHead(200, 'ok');
        res.end(json);
    }

It can be fetched and rebuilt on the client quite easily:

    let ds = await 
        fetch('._/jsonSender.r.js')
        .then(resp => $$.dataset.fromJson(resp));

Imagine a JSON reciever:

    // _jsonReciever.r.js
    async function serve(req, res) {

        let json = '';
        req.on('data', chunk => json += chunk);

        req.on('end', () => {
            let ds = $$.dataset.fromJson(json);
            res.writeHead(200, 'ok');
            res.end(
                (ds.get().length > 0) 
                ? 'got it' 
                : 'nope'
            );
        });

    }

It can be posted to quite easily:

    return await 
        fetch('./_jsonReciever.r.js', { body: json, method: 'post' })
        .then(resp => resp.text()) 
        .then(result => {
            if (result !== 'got it')
                throw `${prefix}: test did not pass on server.`;
        });

</details>




