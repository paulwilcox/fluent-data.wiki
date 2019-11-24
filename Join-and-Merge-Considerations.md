# Join and Merge Considerations

As I develop in my knowledge, I am strongly considering combining my 'merge' logic together with my 'join' logic.  I am choosing 'merge' as the label because, although 'join' is traditionally taken to be a horizontal combination and 'merge' a vertical one, I percieve 'merge' as being the looser term allowing for an opening with fewer mental hurdles.

## Syntax

The minimum you need for a merge is a matching logic, a determination of what to do when a match is found, and a determination of what to do when a match is not found.  

One approach to express this would be to use a function to describe the matching logic and an ordered pair of keywords to desribe the actions to be taken.  For instance, we could express a left-join, where we combine all properties of both left and right rows when matched and only output left rows when unmatched, as follows: 

    .merge(
        (left,right) => left.pk = right.fk,
        'both left'   
    );

Alternatively, if we treat 'undefined' as a deletion or non-inclusion, we can give the user greater flexibility by allowing them to pass in a function.  For instance, if we wanted to perform a left-join, except delete any record where the right-side meets a condition, we could proceed as follows:

    merge(
        (left,right) => left.pk = right.fk,
        (left,right) => 
              left && right && right.bomb ? undefined 
            : left && right ? Object.assign(left, right) 
            : left
    );

## Keywords (and academics)

To represent join and merge operations, there is always a consideration of the left-row vs the right-row.  Therefore, we have the following keywords:

- both:     Output both rows. If both are present, combine all properties.
- left:     Only output left row
- right:    Only output right row
- null:     Output no rows.

This has to be crossed with what to output when matched, and what to output when not matched.  With these terms alone, you can represent any horizontal or vertical merge operation, and a few other operations not generally considered:

- fullJoin: both both
- leftJoin: both left
- rightJoin: both right
- innerJoin: both null 

- upsert: right both
- update: right left
- replace: right right
- uplete: right null

- insert: left both 
- preserve: left left
- reverseUpdate: left right
- exists: left null 

- dualNotExists: null both
- notExists: null left 
- reverseNotExists: null right
- clear: null null    

It's possible then that our syntax could then involve a single keyword from above, though if possible without turning too many people off, I would prefer to have the community shape their minds around using the pair of terms.  Maybe I make the keywords available but discourage their use.  

**'dualNotExists', or more accurately what woud be 'dualNotExcept', is known as the 'symmetric difference'.**

**If the matching logic between rows is equivalence, then 'insert', 'exists', and 'notExists' are known as 'union', 'intersect', and 'except', respectively.**

## Duplicate Records 

There are some merge considerations not quite captured with just 'left', 'right', 'both' and 'null'.  For instance:

- We can't represent 'union' vs 'unionAll'
- Our 'insert' doesn't represent a simple appending of rows to a table.  In a simple appending, an incoming row will be placed into the table even when there is a matching row in the table.   

We can allow a suffix.  'Distinct' can indicate that you want you expect only one record.  But what do you do if you come accross multiple?  Do you want to error out?  Do you want to choose one of them?  Using 'left' as the example core term, we can introduce:

    - leftDistinct: (alias 'leftDist', error out or use custom function when multiple),
    - leftFirst: (consider the first record only)
    - leftLast: (consider the last record only)

This covers thinks like 'union' vs 'unionAll'.  But it doesn't cover the 'insert' concern above.  For that, we can introduce a new base keyword to use instead of 'both'.  Namely:

    stacked

'stacked' is a form of 'both' that instead of combining all properties, it outputs both records vertically, and flatly so that no nested sets are produced.  So the insert we would want to capture would be 

    stacked both

Note that this is only relevant for when there is a match.  When not matched, you could use 'stacked' instead of 'both', but it produces the same output because there is only one record.  

## Bonus: Representing 'Delete' as 'notExists'

Not that important, but 'Delete' can technically be represented as 'notExists'.  

The pseudo-function deleteWhere(x => x.prop == 0) would be represented as 

    notExists((x,y) => x.prop == y.prop) 
    
where y is `[{prop: 0}]`.

Unfortunately, I can't represent it as such in my system until I can represent infinite sets.  Becasue 

    delete(x => x.prop <= 0) 
    
would be equivalent to

    notExists((x,y) => x.prop == y.prop) 
    
where y is `[{prop:0}...{prop:-infinity}]`.


