### Introduction

**_merge_** combines the results of two datasets into a single dataset.  

Merge has these parameters:

* **matcher:** the function to match records between datasets.
* **options/mapper:** directives to determine what output records look like.  If 
  a function, serves as a mapper to shape the output.
* **method:** (optional) The algorithm to use when merging.

### Setup

Below, the FluentDB library is loaded into the variable `$$` and two arrays of data are created.  These are used by all examples in this page.

    ```javascript {id=import} 
    let $$ = require('./dist/FluentDB.server.js');

    // philosophers
    let ph = [
        { id: 'a', name: 'Andrea', topic: 'linguistics', hobby: 'running' },
        { id: 'b', name: 'Brie', topic: 'ontology', hobby: 'hiking' },
        { id: 'c', name: 'Chloe', topic: 'ethics', hobby: 'biking' }
    ];

    // mathematicians
    let ma = [
        { id: 'b', name: 'Brielle', topic: 'set theory' },
        { id: 'c', name: 'Chloe', topic: 'calculus', age: 39 },
        { id: 'd', name: 'David', topic: 'geometry', age: 61 }
    ];
    ```

## Merging with Function Logic

In the example below mathematicians are merged into philosophers using 'id' as the matching field.  If a mathematician is unmatched, nothing is output.  Otherwise, a record merging their properties is returned.   

    ```javascript {log=true, setup=import}
    let results = 
        $$(ph)
        .merge(
            ma,
            (p,m) => p.id == m.id, 
            (p,m) => !p ? undefined : ({...m, ...p})
        )
        .get();

    console.log(results);
    ```

In other words, the merge is a left join favoring the pholosopher properties when there's a name clash:

    ```javascript {output=true}
    [
      { id: 'a', name: 'Andrea', topic: 'linguistics', hobby: 'running' },
      { id: 'b', name: 'Brie', topic: 'ontology', hobby: 'hiking' },
      { id: 'c', name: 'Chloe', topic: 'ethics', age: 39, hobby: 'biking' }
    ]
    ```

### Merging with Keywords

There are many common types of merges between datasets.  Most must address two questions:

1. What to output when records are matched?
2. What to output when records are not matched?

Either one can be addressed with one of the following keywords:

- **both:** Return either or both records.  If both are present, combine thier 
  properties into one object.  If there are name collisions, favor the left record.
- **thob:** Same as `both`, except favor the right record on name collision (
  phonetically backward for 'both').
- **stack:** Same as 'both', except if both are present, output each as a seperate 
  record.
- **left:** Return the left record only (if present).  Ignore the right record.
- **right:** Return the right record only (if present).  Ignore the left record.
- **null:** Ignore all records.  Output nothing in all cases.

The left join in the last example can be expressed with `.merge(ma, (p,m) => p.id == m.id, 'both left')`.  But the keywords can be reduced further by simply passing two characters, one letter each representing the first letter of the full keyword.

    ```javascript {log=true, setup=import}
    let results = 
        $$(ph)
        .merge(ma, (p,m) => p.id == m.id, 'both left')
        .get();

    console.log(results);
    ```

This results in the same array as above:

    ```javascript {output=true}
    [
      { id: 'a', name: 'Andrea', topic: 'linguistics', hobby: 'running' },
      { id: 'b', name: 'Brie', topic: 'ontology', hobby: 'hiking' },
      { id: 'c', name: 'Chloe', topic: 'ethics', age: 39, hobby: 'biking' }
    ]
    ```





### matcher

A two-parameter lambda function that returns a boolean.  This is used to compare records between the datasets and identifies matches or non-matches.

Alterntively, a two-parameter lambda function that returns a string representing a merge method (see 'method' parameter);  If this alternative is used, then matching is based on object equality by value.  

### options

Can be either, a two-parameter lambda function, a string of keywords, or an object with named properties. 

If options is a two-parameter lambda function, then the parameters represent datasource names.  The first parameter represents a row from the target (left) datasource.  The second parameter represents a row from the incoming (right) datasource.  When there is no match between records, either the first or the second parameter will be undefined, and you must handle it appropriately.  Return undefined if the desire is to exclude the record from the merged dataset.

If options is a string, it is expected to represent keywords.  These keywords get translated into a function as described above.  See 'keywords' below for more information.

If options is an object with properties, it allows more granular controll of the merge process.  To pass object to be hashed for comparison, pass single parameter functions to properties 'leftHasher' and 'rightHasher' which construct objects from the left and right rows, respectively.  Alternatively, pass one single parameter function to the 'hasher' property to be applied to both rows.  In either case, also pass 'mapper', which can either be a two-parameter function or a string of keywords, as you would pass to options if you didn't pass an object. 

### method

Pass a string of 'loop', 'hash', or 'hashDistinct'.  Other algorithms may become available in the future.  The static 'mergeMethod' property on FluentDB gives an enum of available methods.  For instance:

    $$.mergeMethod.loop
    $$.mergeMethod.hash
    $$.mergeMethod.hashDistinct

Loop matching and hash matching have their normal meanings.  'HashDistinct' indicates that, during the hashing process, only one item from each created bucket is selected.  This can improve performance if the context lends itself to it's use.  Do not confuse it with a distinct operation in the result set.  This will not always be the case.



## Keywords and the types of merges they represent 

Common merge operations can be placed into the matrix produced by crossing on matched (m) strategy with on unmatched (um) strategy. 

Matched (m): horizontal axis
Unmatched (um): vertical axis

|          | m-both     | m-left         | m-right | m-null             |
| -------- | ---------- | -------------- | ------- | ------------------ |
| um-both  | full join  | insert         | upsert  | dual not exists    |
| um-left  | left join  | preserve       | update  | not exists         |
| um-right | inner join | reverse update | replace | reverse not exists | 
| um-null  | right join | exists         | uplete  | clear              |

<table>
    <tr>
        <th colspan=4>When Matched</th>
    </tr>
    <tr>
        <th>both</th>
        <th>left</th>
        <th>right</th>
        <th>null</th>
    </tr>
    <tr>
        <th rowspan=2>When Unmatched</th>
        <td>full join</td>
        <td>insert</td>
        <td>upsert</td>
        <td>dual-not-exists</td>
    </tr>
    <tr>
        <td>left join</td>
        <td>preserve</td>
        <td>update</td>
        <td>not-exists</td>
    </tr>
</table>

- **preserve** means that the the left dataset is left untouched.
- **replace** is a reverse preserve, meaning the right dataset is output.
- **uplete** is not a common operation, just one that pops up in this analysis.
- The **not exists** entries are forms of 'delete'.

If the matching logic involves full equivalence between objects, then some other set-theoretical operations emerge:

|          | m-both/left/right | m-null               |
| -------- | ----------------- | -------------------- |
| um-both  | union             | symmetric difference |
| um-left  |                   | difference           |
| um-right |                   | reverse difference   | 
| um-null  | intersection      |                      |

- On full equivalence, the left record is equal to the right record.  So on matched strategy is identical for 'both', 'left', or 'right'.
- 'Difference' is also known as 'except'.

Other deviations on common merge types with these methods can be achieved by using the `distinct` parameter, or by using `stacked` or `thob` in place of `both`.

Use the alternate version of the 'matcher' parameter for a friendlier syntax for full-object equivalence comparisons.

## Manipulating the Algorithm:

The algorithm used to work the merge can be dictated by the `method` parameter and by making full use of the `options` parameter.  Imagine, for instance, that you desired a hash join, and you wanted full control over the objects that are used for hash comparisons.  In this case, you would want to pass 'hash' as the method, and define 'leftHasher' and 'rightHasher' in the objects parameter.

    let results = 
        $$({
            p: data.philosophites,
            m: data.mathematicians
        })
        .merge(
            (p,m) => p.id == m.id, 
            {
                // In this case, you could also just 
                // pass a single 'hasher' for both
                leftHasher: x => x.id,
                rightHasher: x => x.id,
                mapper: 'both both'
            },
            $$.mergeMethod.hash
        )
        .get(p => p);

## Merge using full object equality

In javascript, 

    let obj1 = { x: 0, y: 1, z: { a: 3 } };
    let obj2 = { x: 0, y: 1, z: { a: 3 } };
    console.log(obj1 == obj2); // false

outputs `false` becuase comparison between objects is by their reference.  To get equality by value, you have to compare equality for each property individually:

    console.log(
           obj1.x == obj2.x 
        && obj1.y == obj2.y
        && obj1.z.a == obj2.z.a
    );
    // true

This can be cumbersome in merge operations.  Therefore, an alternate syntax for the merge parameter is provided.  Pass a two-parameter lamba funciton, with parameters representing datasets, and return a string representing a merge algorithm method.  This will compare the objects by the value of each of their properties.  

For instance, the following takes the symmetric difference of philosophites and mathematicians, using all their properties in the comparison, without having to actually list out all properties.

    let results = 
        $$({
            p: data.philosophites,
            m: data.mathematicians
        })
        .merge((p,m) => 'hash', 'null both')
        .get(p => p);

    console.log(results);






















