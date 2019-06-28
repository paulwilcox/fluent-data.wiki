Work with datasets (arrays of objects) by chaining methods -- similar to c# linq method syntax, though in many ways more pleasant. Query datasets composed from regular javascript, from indexedDb, from mongoDb, or mix them using the same API. 

## Rename

Note, OneQuery has changed it's name to FluentDB.  Documentation does not yet reflect this.

## Datasets and Instantiation

A **dataset** is an array of objects with named properties, such as:

    let students = [
        { id: "a", name: "Andrea" },
        { id: "b", name: "Becky" },
        { id: "c", name: "Colin" }
    ],

or 

    let scores = [
        {id: 1, student: "a", score: 5 },
        {id: 2, student: "b", score: 7 },
        {id: 3, student: "c", score: 10 },
        {id: 4, student: "a", score: 0 },
        {id: 5, student: "b", score: 6 },
        {id: 6, student: "c", score: 9 }
    ].

Instantiate a OneQuery class as follows:

    $$({ st: students, sc: scores })

OneQuery, then, is to be considered a miniature database.

OneQuery also works with IndexedDb.  If 'scores' were an objectstore inside an indexedDb database called 'sampleIdb', you would instantiate as follows:

    $$({
        sam: $$.idb('sampleIdb'),
        c: sam => 'customers',
        o: orders
    }) 

Note that the 'sam' property is not a dataset, but rather a connector to an external database.  The 'c' property uses this connector to retrieve a getter for the 'customers' table.  For all intents and purposes, this object can now be treated as a dataset in the same way the 'o' property is.  However, under the hood, the data is not immediately fetched for performance reasons.  

The same can be said for mongoDb on the server:

    $$({ sam: $$.mongo('sampleIdb'), c: sam => 'customers', o: orders }) 


## Syntax

Operations on OneQuery datasets typically involve arrow functions inside chained method calls.  The parameters of the arrow functions are taken to refer to the object aliases of the loaded datasets.  Consider, for instance:

    $$({ sc: scores, st: students })
        .filter(sc => sc.score != 0) 
        .join((sc,st) => sc.student == st.id)
        .orderBy(sc => [sc.score])
        .groupBy(st => st.name)
        .map('tm', (sc,st) => ({
            scoreId: sc.id, 
            studentId: sc.student, 
            student: st.name, 
            score: sc.score
        }))
        .print(tm => tm, "#someHtmlDivId", "oneQuery Result Js") 
        .execute();

Which will cause **print** to display:

![Results](https://github.com/paulwilcox/FluentDB/blob/master/example/javascript.png).

*sc* and *st* in the **join** method reference the respective datasets loaded in the **from** method.  What results is a single dataset, though it's properties are still tracked to their original aliases.  In the use of **map**, the joined dataset is renamed to *tm*.  So further references to data must point instead to *tm*, as done in **print**.  

### Return Value

Upon calling execute(), if any dataset is a promise (such as when using $$.idb() or $$.mongo()), then a promise is returned.  Otherwise, the return value is not a promise.  In either case, the core value is an object of datasets, or in other words: a miniature database.  

## Operations

The following operations are available on oneQuery:

[filter](Using-.filter()): Filter a dataset.  Works just like 'filter' in standard javascript, except that the arrow function parameter must match a loaded store alias. 

[map](Using-.map()): Map a dataset.  Works similar to 'map' in standard javascript, except that the arrow function parameter must match a loaded store alias.  A string as a first parameter will cause the result to be loaded into a new dataset with a new alias. 

**join**: Horizontally join two datasets.  Can do inner, left, right, and full joins.  Documentation on that will be added later. 

**sort**: Order a dataset.  In the arrow function, return an array of values.  The ordering will occur stepwise based on the order of values in the array.  This is syntactically more pleasant than the 'orderBy().thenBy()' approach in c# linq.

**group**: Group rows of a dataset.  Can be done in advance of aggregation, or can just be there to create nesting in the dataset.  In the arrow function, you can return a simple value as above, but you can also return an object with named properties, which will group based on multiple criteria.

**print**: Show a dataset as an html table.  The first parameter is an arrow function that maps what is to be output.  Can be a little quirky, be sure to only print from a single source (joined datasets count as a single source).  The second parameter is the div to put the html table into.  The third parameter is a caption for the table.  The table is quite versatile.  It can accommodate different object types, has paging, and so on.  Inspired by LinqPad visualizations, but of course quite different.

**fold**: Aggregate or reduce a dataset.  More documentation to come on this.

**merge**: Merge values from one dataset into another.  Inspired by slowly-changing-dimension approach.  More documentation to come on this.  

**printExternal**: same as print(), except it prints from a source outside of OneQuery.

**mergeExternal**: Same as merge(), except it merges into a source outside of OneQuery.

**execute**: Execution of all functions above is deferred until execute() is run.

## The future

  - Document how to add in aggregate functions
  - Document how to add an external database connector (such as if someone wanted to build one for Postgre).
  - Document use of different join types
  - Finalize hash vs loop join options (I may have already done this, document it's use if I did).
  - Allow join to work against grouped data.
  - Have aggregators should reference the common aggregate object, as opposed to the 'data' property inside them that they reference (this is a behind the scenes refactoring for performance).

