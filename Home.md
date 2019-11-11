** **I am close to release of Version 1!  Go to [The Future](The Future) and visit 'Before Version 1 Release'. ** **

Work with datasets (arrays of objects) by chaining methods -- similar to c# linq method syntax, though in many ways more pleasant. Query datasets composed from regular javascript, from indexedDb, from mongoDb, or mix them using the same API. 

- To get up and running, see [Prerequisites](Prerequisites)
- To better understand what kind of data this package is intended for, see the [SampleDB](https://github.com/paulwilcox/SampleDB) GitHub page.

## Syntax

Operations on **_FluentDB_** datasets typically involve arrow functions inside chained method calls.  The return value of most methods is the **_FluentDB_** instance calling the method.  This chaining approach is often referred to as 'fluent' syntax.  Hence the name 'FluentDB'.

One significant feature of **_FluentDB_** is that the parameters of the arrow functions refer to the object aliases of the loaded datasets.  So, for instance, the 'sc' parameter in the filter method below refers to the 'scores' dataset that was passed in during instantiation: 

    $$({ 
        sc: scores, 
        st: students 
    })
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

### Return Value

Upon calling execute(), if any dataset is a promise (such as when using $$.idb() or $$.mongo()), then a promise is returned.  Otherwise, the return value is not a promise.  In either case, the core value is an object of datasets, or in other words: a miniature database.  

## Operations and Features

The following operations are available on **_FluentDB_**:

* [filter](Using-filter()): Eliminate rows from a dataset. 
* [map](Using-map()): Replace each row in a dataset with the result of a function called on each row. 
* [sort](Using-sort()): Sort a dataset.  Supports multi-level sorting.
* [join](Using-join()): Horizontally join rows from two datasets.  Can do inner, left, right, and full joins. Will use hash algorithm (default) or loop algorithm.
* [group](Using-group()): Group rows of a dataset into nested arrays internally sharing a common criteria.
* [reduce](Using-reduce()-and-reducer()): Aggregate a dataset.  Custom aggregations are possible.
* [print](Using-print()): Show a dataset as an html table. 
* [merge](Using-merge()): Merge values from a source dataset into a target dataset.  
* [execute](Using-execute()): Execution of all functions above are deferred until execute() is run.

_FluentDB_ can also [connect](Using-dbConnectors-and-dsGetters) to external datasources such as IndexedDB and MongoDB.
