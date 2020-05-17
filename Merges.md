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
        .merge(ma, (p,m) => p.id == m.id, 'bl')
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

Common merge operations can be derived by these two keywords alone: 

<br/>
<style>
    table {
        border-collapse: collapse;
        border: 1px solid maroon;
    }
    td { 
        background-color: white; 
        color: maroon;
        text-align: center;
        vertical-align: middle;
        line-height: 14px;
    }
    th { 
        background-color: navajowhite; 
        color: maroon; 
        font-weight: normal 
    }
    .vdiv {
        writing-mode: vertical-rl; 
        white-space: nowrap;
    }
    .weak {
        font-style: italic;
        font-size: xx-small;
        color: gray;
    }
</style>

<table style="border:1px solid maroon">
    <tr>
        <th style="background-color:orange"></th>
        <th colspan=5><b>When Matched</b></th>
    </tr>
    <tr>
        <th></th>
        <th></th>
        <th>both</th>
        <th>left</th>
        <th>right</th>
        <th>null</th>
    </tr>
    <tr>
        <th rowspan=4>
            <div class="vdiv" style="max-width:9ch">
                <b>When Not Matched</b>
            </div>
        </th>
        <th>both</th>
        <td>full-join</td>
        <td>insert</td>
        <td>upsert</td>
        <td>
            dual-not-exists
            <br/><span class="weak">(either, delete matched)</span>
        </td>
    </tr>
    <tr>
        <th>left</th>
        <td>left-join</td>
        <td>
            preserve
            <br/><span class="weak">(output left dataset)</span>
        </td>
        <td>update</td>
        <td>
            not-exists
            <br/><span class="weak">(left, delete matched)</span>
        </td>
    </tr>
    <tr>
        <th>right</th>
        <td>inner-join</td>
        <td>
            reverse-update
            <br/><span class="weak">(right target, left source)</span>
        </td>
        <td>
            replace
            <br/><span class="weak">(output right dataset)</span>
        </td>
        <td>
            reverse-not-exists
            <br/><span class="weak">(right, delete matched)</span>
        </td> 
    </tr>
    <tr>
        <th>null</th>
        <td>right-join</td>
        <td>exists</td>
        <td>
            uplete
            <br/><span class="weak">(okay, not common)</span>
        </td>
        <td>clear</td>
    </tr>
</table>

### Working with Algorithmic Options

If you desire to specify an algorithm for merging, you may do so with the third parameter:

    ```javascript {log=false} 
    $$(ph).merge(
        ma, 
        (p,m) => p.id == m.id, 
        'both left',
        'loop'
    );
    ```

`FluentDB.mergeMethod` gives an enum of available methods:

    $$.mergeMethod.loop (fallback, if hash is not possible)
    $$.mergeMethod.hash (default, if possible)
    $$.mergeMethod.hashDistinct (must be requested explicitly)

<div class="weak">
    Loop matching and hash matching have their normal meanings.  'HashDistinct' indicates that, during the hashing process, only one item from each created bucket is selected.  This can improve performance if the context lends itself to it's use.  Do not confuse it with a distinct operation in the result set.  This will not always be the same thing.
</div>

If using a hash algorithm, the matching function is parsed to determine which properties are relevant.  These properties are then stringified to produce hashing keys.  But to have greater control over the hashing method, it is possible to pass custom hashing functions.

The example below searches for mismatched names.  A hash merge is requested.  However, the matching function would have trouble passing the parser to prepare for hashing due to the inequality operator.  However, because the hash functions are passed explicitly, the function can proceed.  

    ```javascript {log=true, setup=import}
    let results = 
        $$(ph)
        .merge(
            ma,
            (p,m) => p.id == m.id && p.name != m.name,  
            {
                // In this case, a single 'hasher' property would suffice as well
                leftHasher: x => x.id,
                rightHasher: x => x.id,
                mapper: 'stack null'
            },
            'hash'
        )
        .get();

    console.log(results);
    ```


This returns the records for 'b', which have mis-matching names:

    ```javascript {output=true}
    [
      { id: 'b', name: 'Brie', topic: 'ontology', hobby: 'hiking' },
      { id: 'b', name: 'Brielle', topic: 'set theory' }
    ]
    ```

## Merge Using Full Object Equality

Consider two objects:

    ```javascript {id=objects}
    let obj1 = { x: 0, y: 1, z: { a: 3 } };
    let obj2 = { x: 0, y: 1, z: { a: 3 } }; 
    ```

Comparing their equality directly

    ```javascript {log=true, setup=objects}
    console.log(obj1 == obj2)
    ```

returns

    ```javascript {output=true}
    false
    ```

becuase in javascript comparison between objects is by their reference.  `obj1` is not the same thing as `obj2`, despite their identical values, so they are not equal in this sense.  

To get equality by value, you have to compare equality for each property individually:

    ```javascript {log=true, setup=objects}
    console.log(
           obj1.x == obj2.x 
        && obj1.y == obj2.y
        && obj1.z.a == obj2.z.a
    );
    ```

    ```javascript {output=true}
    true
    ```

To avoid this, pass a function that returns a string representing a merge algorithm.  The processor will know to compare by full value equality.

The following example is effectively an intersection.

    ```javascript {log=true, setup=import}

    let a = [
        { x: 'ex', y: 'why', z: ['zee', 'zei' ]},
        { x: 'ecks', y: 'whai', z: ['zee', 'zei' ]}
    ];

    let b = [
        { x: 'ex', y: 'why', z: ['zee', 'zei' ]},
        { x: 'ex', y: 'why', z: ['zee', 'zei' ]},
        { x: 'aecks', y: 'whoi', z: ['zey', 'zei' ]}
    ];

    let results = 
        $$(a)
        .merge(b, (p,m) => 'hash', 'both null')
        .distinct()
        .get();

    console.log(results);
    ```

The intersection, as expected, results in only one record:

    ```javascript {output=true}
    [ { x: 'ex', y: 'why', z: [ 'zee', 'zei' ] } ]
    ```

If `distinct` is utilized, and the matching logic involves full equivalence between objects, then some other common set-theoretical operations emerge:

<table>
    <tr>
        <th></th>
        <th colspan=3><b>When Matched</b></th>
    </tr>
    <tr>
        <th></th>
        <th></th>
        <th>both/left/right</th>
        <th>null</th>
    </tr>
    <tr>
        <th rowspan=4>
            <div class="vdiv" style="max-width:9ch">
                <b>When Not Matched</b>
            </div>
        </th>
        <th>both</th>
        <td>union</td>
        <td>
            symmetric-difference
            <br/><span class="weak">(symmetric-except)</span>
        </td>
    </tr>
    <tr>
        <th>left</th>
        <td></td>
        <td>
            difference
            <br/><span class="weak">(left except right)</span>
        </td>
    </tr>
    <tr>
        <th>right</th>
        <td></td>
        <td>
            right-difference
            <br/><span class="weak">(right except left)</span>
        </td>
    </tr>
    <tr>
        <th>null</th>
        <td>intersection</td>
        <td></td>
    </tr>
</table>

<div class="weak"> 
    For full equivalence, the left record is fully equal to the right record.<br/> 
    So 'on matched' strategy is identical for 'both', 'left', or 'right'.
</div>






















































