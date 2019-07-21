Work with datasets (arrays of objects) by chaining methods -- similar to c# linq method syntax, though in many ways more pleasant. Query datasets composed from regular javascript, from indexedDb, from mongoDb, or mix them using the same API. 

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

Sample data can be found as the 'sample' object in 'FluentDB.sample.client.js'.  

    import { sample } from "../dist/FluentDB.sample.client.js";
    console.log(sample.students, sample.scores);

The **_FluentDB_** class is the default export in 'FluentDB.client.[version].js'.  In the wiki examples, **_FluentDB_** is imported as '$$', but of course you can import as any name you desire.

    import $$ from "../dist/FluentDB.client.next.js";

Instantiate a **_FluentDB_** class as follows:

    import $$ from "../dist/FluentDB.client.next.js";

    $$({ st: students, sc: scores })

The purpose of **_FluentDB_** is to hold and operate on multiple datasets.  Therefore, **_FluentDB_** is a miniature database.

**_FluentDB_** also works with IndexedDb.  If 'scores' were an objectstore inside an indexedDb database called 'sampleIdb', you would instantiate as follows:

    $$({
        sam: $$.idb('sampleIdb'),
        c: sam => 'customers',
        o: orders
    }) 

Note that the 'sam' property is not a dataset, but rather a connector to an external database.  The 'c' property uses this connector to retrieve a getter for the 'customers' table.  For all intents and purposes, this object can now be treated as a dataset in the same way the 'o' property is.  However, under the hood, the data is not immediately fetched for performance reasons.  

The same can be said for mongoDb on the server:

    $$({ sam: $$.mongo('sampleIdb'), c: sam => 'customers', o: orders }) 


## Syntax

Operations on **_FluentDB_** datasets typically involve arrow functions inside chained method calls.  The return value of most methods is the **_FluentDB_** instance calling the method.  This chaining approach is often referred to as 'fluent' syntax.  Hence the name 'FluentDB'.

One significant feature of **_FluentDB_** is that the parameters of the arrow functions refer to the object aliases of the loaded datasets.  So, for instance, the 'sc' parameter in the filter method below refers to the 'scores' dataset that was passed in during instantiation: 

    $$({ sc: scores, st: students })
    .filter(sc => sc.score != 0) 

These features promote concise syntax:

    $$({ 
        sc: sample.scores, 
        st: sample.students 
    })
    .filter(sc => sc.score != 0) 
    .join('sct', 'inner', (sc,st) => sc.student == st.id)
    .sort(sct => sct.score)
    .group(sct => sct.name)
    .map(sct => ({
        scoreId: sct.id, 
        studentId: sct.student, 
        student: sct.name, 
        score: sct.score
    }))
    .print(sct => sct, "#someHtmlDivId", "FluentDB Result Js") 
    .execute();

The example above will cause **print** to display:

![Results](https://github.com/paulwilcox/FluentDB/blob/master/example/javascript.png).

*sc* and *st* in the **join** method reference the respective datasets loaded in the **from** method.  What results is a single dataset, though it's properties are still tracked to their original aliases.  In the use of **map**, the joined dataset is renamed to *tm*.  So further references to data must point instead to *tm*, as done in **print**.  

### Return Value

Upon calling execute(), if any dataset is a promise (such as when using $$.idb() or $$.mongo()), then a promise is returned.  Otherwise, the return value is not a promise.  In either case, the core value is an object of datasets, or in other words: a miniature database.  

## Operations

The following operations are available on **_FluentDB_**:

* [filter](Using-filter()): Eliminate rows from a dataset. 
* [map](Using-map()): Replace each row in a dataset with the result of a function called on each row. 
* [sort](Using-sort()): Sort a dataset.  Supports multi-level sorting.
* [join](Using-join()): Horizontally join rows from two datasets.  Can do inner, left, right, and full joins. Will use hash algorithm (default) or loop algorithm.
* [group](Using-group()): Group rows of a dataset into nested arrays internally sharing a common criteria.
* [reduce](Using-reduce()-and-reducer()): Aggregate a dataset.  Custom aggregations are possible.
* [print](Using-print()): Show a dataset as an html table. 
* [merge](Using-merge()): Merge values from a source dataset into a target dataset.  
* **printExternal**: same as print(), except it prints from a source outside of FluentDB.
* **mergeExternal**: Same as merge(), except it merges into a source outside of FluentDB.
* **execute**: Execution of all functions above is deferred until execute() is run.

## The future

  - Document how to add an external database connector (such as if someone wanted to build one for Postgre).
  - When two datasets have a property of the same name, one is overwritten by the other.  Go back to an old approach or use an alternate approach where originaldb.propname is created, one for each db.
  - Consider creating a version of join that does not output to a new dataset, but rather overwrites the left dataset and perhaps deletes the right dataset.
  - Allow join to work against grouped data.
  - Add 'exists' to join operations as a semi-join
  - Add set-theoretical operations such as 'union', 'intersect', 'except' and the like to merge.
  - Bug in 'print' paging controls when more than one table is printed
