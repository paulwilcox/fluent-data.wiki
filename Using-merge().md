## Introduction

**_merge_** causes a change in a target table's data based on records from a source table.  It has these parameters:

* **matcher:** _The function to match records between datasets._
* **options:** _Directive(s) to determine what output records look like._
* **method:** _(Optional) The algorithm to use when merging._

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

## Example: Merging using a lambda for options

In the example below, two datasets ('p' and 'm') are analyzed for a match based on the 'id' property of each.  If either `p` or `m` are undefined (meaning either a row in p was not matched by a row in m or the reverse), then the output row is undefined (undefined rows don't output in the final dataset).  If they are both defined (meaning there was a match), then their properties are combined in a new object.  

    let results = 
        $$({
            p: data.philosophites,
            m: data.mathematicians
        })
        .merge(
            (p,m) => p.id == m.id, 
            (p,m) => (!p || !m) ? undefined : ({...m, ...p})
        )
        .get(p => p);

    console.log(results);

## Keywords

You may notice that the effect of the example above is effectively an inner join.  There are many common types of merges between datasets.  Most have to address two questions:

1. What do you do when records are matched?
2. What do you do when records are not matched?

And they answer both with these options:

- Output the properties of either/both records.
- Output the properties of the left record only.
- Output the properties of the right record only.
- Output nothing (null).

For instance, an inner join answers 'both' to question 1, and 'nothing' to question 2.

For convenience, the `mapper` parameter allows a string of keywords so that a function doesn't have to be written for every way to address these questions.  It expects two words, separated by a space.  The words are:

- both
- thob
- stack
- left
- right
- null

The first keyword describes the strategy when matched, the second keyword describes the strategy when not matched.

`thob` and `stack` are different ways of doing `both` when there's a match.  If matching records share a property name, `both` will output the left record's property value, `thob` will output the right record's property value.  `stack` will output two records for every match, the left one and the right one ('stacked' on top of each other).  When there's not a match, they all have the same effect.  Simply using `both` is recommended.

## Example: Merging using keywords for mapper

This example has the same effect as the last.

    let results = 
        $$({
            p: data.philosophites,
            m: data.mathematicians
        })
        .merge((p,m) => p.id == m.id, 'both null')
        .get(p => p);

    console.log(results);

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

