## Introduction

**_merge_** causes a change in a target table's data based on records from a source table.  It has these parameters:

* **incoming:** _The source data to merge in._
* **matchingLogic:** _The function to match records between datasets._
* **mapper:** _The function to determine what output records look like._
* **distinct:** _If true (default false), only outputs one record when equality is determined._

Merging always involves two datasets: the left dataset, and the right dataset.  `mapper` is a function that expects two parameters.  When there is a match, the the record from the left dataset and the record from the right dataset are defined, and your job as the user is to decide what the result looks like to combine them.  When there is no match, then either the left record or the right record will be undefined.  Your job then is to decide what, if anything, from the defined record passes through.

## Example: Merging using a lambda for mapper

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

## Distinct behavior

The distinct keyword acts on the left dataset and right datasets before merge logic is applied.  It will not guarantee unduplicated records in the final output after the merge operation.  To guarantee that, handle your matching logic appropriately.