** **I am close to release of Version 1!  See 'The Future' below.** **

Work with datasets (arrays of objects) by chaining methods -- similar to c# linq method syntax, though in many ways more pleasant. Query datasets composed from regular javascript, from indexedDb, from mongoDb, or mix them using the same API. 

- To better understand what kind of data this package is intended for, see the [SampleDB](https://github.com/paulwilcox/SampleDB) GitHub page.
- To get up and running, see [Prerequisites](Prerequisites)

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

## The Future

### Desired Features for the Core

  - Allow join to work against grouped data.
  - Add 'exists' and 'not exists' to join operations as a semi and anti-semi-joins
  - Add set-theoretical operations such as 'union', 'intersect', 'except'.

### Possible Directions for Companion Libraries

  - **_Statistics_**: Special aggregations for statistical use.
  - **_Math_**: Special datasets that allow matrix operations, linear algebra, and the like.
  - **_Dimensions_**: working with multi-dimensional data.
  - **_GraphTheory_**: Graph-theoretical operations
  - **_UserFocus_**: Graphing capabilities and user interfaces that tie well to _FluentDB_.
  - **_FullDB_**: Indexing, cascading, query hints, and other features expected of a relational database.  Maybe an ORM.

### Known Bugs

  - When more than one table is printed, paging controls in resulting tables are a problem
  - SampleIdb creates a database called 'sample', but a lot of the examples expect 'sampleIdb'.

### Before Version 1 Release

  - Document 'catch'
  - Seperate logic in 'print' to create 'printExternal' function
  - Update markdown for mergeExternal and printExternal
  - Update markdown for home page to make shorter, especially since much is now caught in 'prerequisites' 
  - Update markdown for home to use 'customer' related tables and not 'student' tables
  - Do performance-testing and report in wiki.
  - Maybe change parameter order for print and parameter syntax for merge and mergeExternal

