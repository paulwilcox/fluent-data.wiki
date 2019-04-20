NOTE: The version of OneQuery presently loaded does not yet work as described below.  However in the coming days, such a version will be loaded.

Work with datasets (arrays of objects) in fluent fashion -- similar to c# linq method syntax, though in many ways more pleasant. Query datasets composed from regular javascript, from indexedDb, or mix them using the same API. 

A future goal is to allow this to work with server-side persistence (such as Postgre or Mongo) from inside Node.js in the same way it now works with indexedDb on the client machine.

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

OneQuery then, is to be considered a miniature database.

OneQuery also works with IndexedDb.  If 'scores' were an objectstore inside an indexedDb database called 'sampleIdb', you would instantiate as follows:

    $$({
        sam: $$.idb('sampleIdb'),
        c: sam => 'customers',
        o: orders
    }) 

Note that the 'sam' property is not a dataset, but rather a connector to an external database.  The 'c' property uses this connector to retrieve a getter for the 'customers' table.  For all intents and purposes, this object can now be treated as a dataset in the same way the 'o' property is.  However, under the hood, the data is not immediately fetched for performance reasons.  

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
    .map(tm => tm);

Which, when used on [these](Datasets) datassets, will cause **print** to display:

![Results](https://github.com/paulwilcox/oneQuery/blob/master/example/javascript.png).

*sc* and *sc* in the **join** method reference the respective datasets loaded in the **from** method.  What results is a single dataset, though it's properties are still tracked to their original aliases.  In the first use of **map**, the joined store is renamed to *tm*.  So further references to data must point instead to *tm*, as they do in **print** and the second use of **map**.  

### Return Value

Upon calling execute(), if any dataset is a promise, then a promise is returned.  Otherwise, the return value is not a promise.  In either case, the core value is an object of datasets, or in other words: a miniature database.  

## Operations

The following operations are available on oneQuery:

**filter**: Filter a dataset.  Works just like 'filter' in standard javascript, except that the arrow function parameter must match a loaded store alias. 

**join**: Horizontally join two datasets.  Can do inner, left, right, and full joins.  Documentation on that will be added later.  Ability to do hash vs loop joins is just around the corner.  The code is complete, but it is not yet integrated into the API.

**sort**: Order a dataset.  In the arrow function, return an array of values.  The ordering will occur stepwise based on the order of values in the array.  This is syntactically more pleasant than the 'orderBy().thenBy()' approach in c# linq.

**group**: Group rows of a dataset.  Can be done in advance of aggregation, or can just be there to create nesting in the dataset.  In the arrow function, you can return a simple value as above, but you can also return an object with named properties, which will group based on multiple criteria.

**map**: Map a dataset.  Works similar to 'map' in standard javascript, except that the arrow function parameter must match a loaded store alias.  A single arrow function as a parameter will mark the end-of-the line and in consequence return the mapped dataset.   

**print**: Show a dataset as an html table.  The first parameter is an arrow function that maps what is to be output.  Can be a little quirky, be sure to only print from a single source (joined datasets count as a single source).  The second parameter is the div to put the html table into.  The third parameter is a caption for the table.  The table is quite versatile.  It can accommodate different object types, has paging, and so on.  Inspired by LinqPad visualizations, but of course quite different.

**fold**: Aggregate or reduce a dataset.  More documentation to come on this.

**merge**: Merge values from one dataset into another.  Inspired by slowly-changing-dimension approach.  More documentation to come on this.  

**printExternal**: same as print(), except it prints from a source outside of OneQuery.

**mergeExternal**: Same as merge(), except it merges into a source outside of OneQuery.

**execute**: Execution of all functions above is deferred until execute() is run.

## The future

The following are desired features for OneQuery:

  - Allow static fold functions to be dynamically added, such as in a plugin fashion
  - Create an API/interface/contract to integrate code that allows OneQuery to work with an external database such as Postgre, Sql Server, MongoDb, etc.  Make sure IndexedDb follows this api.
  - Create one server-side persistance integration that utilizes this API
  - Map option while printing a dataset from an external database (which is not yet loaded in).

The following are significant code refactorings that are on the horizon:

  - OneQuery.databases is a little clunky.  Datasets are too isolated.  As a result, it's hard to work with print and merge. 
  - Relatedly, 'PretendPromise' should perhaps be better structured.
  - Maybe I shouldn't shy away from 'executeAll'.  If I don't put in a mapping capacity.  Basically, make it work like 'map' except differentiate them in the sense that 'map' is not the end of the line, and 'execute' is.


