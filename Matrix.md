A `matrix` is a structure of numbers in tabular format for which mathematical operations
that are analagous to arithmetic or that are geometrical in nature are available. 

## Setup

Below, the fluent-data library is loaded into the variable `$$` and and three arrays are 
created.  These arrays are used by the examples in this page.  

The arrays represent a storyline.  It is not necessary to follow it, but it might put
a little flavor onto the examples.  

Five families live in a community.  But they cannot remain there.  Their land is being 
overtaken for commercial purposes.  They get a good payout in order to buy new homes.  
But they're a close knit community.  So they want to remain together.  Furthermore, they 
enjoy the layout of their town, so they'd like to keep that.  For instance, the Keita 
family really enjoys being positioned half-say between the school and the park.  So one 
of the Romeros them mapped out the positions of objects in the community, using the park 
as origin, and setting the distance to the school as 10 units.  Then, one of the Lebedevs
scouted out plots of land to rebuild afresh.  Two possible plots were found.  Plot A and 
Plot B.  They pulled maps of the plots and wrote down the coordinates of the possible 
parks and schools using the map's system of units.

    ```javascript {id=import}
    let $$ = require('./dist/fluent-data.server.js');
    
    let community = [
        { marker: 'Applewood Park', x: 0, y: 0 },
        { marker: 'Orangewood School', x: 10, y: 0},
        { marker: `The Millers`, x: -5, y: 0 },
        { marker: 'The Romeros', x: 0, y: -5 },
        { marker: 'The Lees', x: 5, y: 5 },
        { marker: 'The Keitas', x: 5, y: 0 },
        { marker: 'The Lebedevs', x: 15, y: 5 }
    ];
    
    let plotA = [
        { marker: 'possible park', x: 660, y: -660 },
        { marker: 'possible school', x: -1320, y: 1320 }
    ];

    let plotB = [
        { marker: 'possible park', x: 112.1830, y: 33.5425 },
        { marker: 'possible school', x: 112.3693, y: 33.6295 }
    ];
    ```

## Construction and Reading Out

Perhaps the quickest method to constructing a matrix is to use the csv
syntax.  Simply list the properties you wish to include in the matrix
in a comma separated string.  This will pick up the relevant properties
for inclusion into the matrix and it will set the column names.  You
can add an optional second string parameter to identify the property
having the row names.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA)
        .matrix('x, y', 'marker');

    console.log(mxPlotA);
    ```

    ```javascript {output=true}
    matrix {
      colNames: [ 'x', 'y' ],
      rowNames: [ 'possible park', 'possible school' ],
      data: [ [ 660, -660 ], [ -1320, 1320 ] ]
    }
    ```

Matrices have a 'log` method that will read out the matrix in tabular form.
It takes an optional parameter that will round all cells in the matrix to
the specified number of digits.  Below are readouts of matrix versions of 
plotA and B.

    ```javascript {log=true,setup=import}
    let mxPlotB = $$(plotB).matrix('x, y', 'marker').log(2);
    ```

    ```javascript {output=true}
    ┌─────────────────┬────────┬───────┐
    │     (index)     │   x    │   y   │
    ├─────────────────┼────────┼───────┤
    │  possible park  │ 112.18 │ 33.54 │
    │ possible school │ 112.37 │ 33.63 │
    └─────────────────┴────────┴───────┘
    ```

Sometimes it is necessary to construct a matrix in a way that doesn't simply
just list the property names.  For such situations, an alternate constructor 
syntax is available that accepts a lambda function returning an array.  Its
use is below, as is the use of methods that can set the row and column names
outside of the constructor.  Finally, the use of the `log` method is 
shown in the middle of the method chain below.  Note that because it was 
invoked befoe the second renaming of the columns, the renaming is not shown.

    ```javascript {log=true,setup=import}
    let mxCommunity = $$(community)
        .matrix(row => [row.x, row.y])
        .setColNames('x, y')
        .setRowNames(community.map(row => row.marker))
        .log()
        .setColNames('ex, why');
    ```

    ```javascript {output=true}
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
    ```

## Methods

A `logMany` method exists as a static method on the matrix object.  It is 
demonstrated here first so that it can serve as the baseline comparison
against the other methods that modify the objects in the exandable sections 
below.  

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let mxPlotB = $$(plotB).matrix('x, y', 'marker');
    let mxCommunity = $$(community).matrix('x, y', 'marker');
    $$.matrix.logMany({mxPlotA, mxPlotB, mxCommunity}, 'Baseline Objects')
    ```

    ```javascript {output=true} 
    ---------- printing Baseline Objects ----------
     Matrix For: mxPlotA
    ┌─────────────────┬───────┬──────┐
    │     (index)     │   x   │  y   │
    ├─────────────────┼───────┼──────┤
    │  possible park  │  660  │ -660 │
    │ possible school │ -1320 │ 1320 │
    └─────────────────┴───────┴──────┘
     Matrix For: mxPlotB
    ┌─────────────────┬──────────┬─────────┐
    │     (index)     │    x     │    y    │
    ├─────────────────┼──────────┼─────────┤
    │  possible park  │ 112.183  │ 33.5425 │
    │ possible school │ 112.3693 │ 33.6295 │
    └─────────────────┴──────────┴─────────┘
     Matrix For: mxCommunity
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
     ---------- done printing Baseline Objects ----------
    ```

If you don't care for the 'printing Baseline Objects' lines, set the second
parameter to `null`.  

<details>
<summary>clone</summary>

By default, performing an operation on a matrix will change that matrix, even 
if the result is assigned to another variable.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let modified = mxPlotA.transpose();
    mxPlotA.log();
    ```
    
So `transposed` is serving as a reference to mxPlotB.  Changes to the former 
affect the latter.  

    ```javascript {output=true} 
    ┌─────────┬───────────────┬─────────────────┐
    │ (index) │ possible park │ possible school │
    ├─────────┼───────────────┼─────────────────┤
    │    x    │      660      │      -1320      │
    │    y    │     -660      │      1320       │
    └─────────┴───────────────┴─────────────────┘
    ```

If this is not desired behavior, it an be prevented by using the `clone()` method.
It can be called at any point to break the reference and produce an independent object.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let transposed = mxPlotA.clone().transpose();
    mxPlotA.log();
    ```

Notice now that `mxPlotA` remains unchanged.

    ```javascript {output=true}
    ┌─────────────────┬───────┬──────┐
    │     (index)     │   x   │  y   │
    ├─────────────────┼───────┼──────┤
    │  possible park  │  660  │ -660 │
    │ possible school │ -1320 │ 1320 │
    └─────────────────┴───────┴──────┘
    ```
</details>

<details>
<summary>transpose</summary>

Swaps out rows for columns.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let transposed = mxPlotA.clone().transpose();
    transposed.log(); 
    ```

    ```javascript {output=true}
    ┌─────────┬───────────────┬─────────────────┐
    │ (index) │ possible park │ possible school │
    ├─────────┼───────────────┼─────────────────┤
    │    x    │      660      │      -1320      │
    │    y    │     -660      │      1320       │
    └─────────┴───────────────┴─────────────────┘
    ```
</details>

<details>
<summary>apply</summary>

Apply a function to each cell in a matrix.  Or, apply a function 
relating each cell in two matrices of the same size.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let mxPlotB = $$(plotB).matrix('x, y', 'marker');
    
    let directions = mxPlotA.clone().apply(cell => Math.sign(cell));
    let biggers = mxPlotA.clone().apply(mxPlotB, (a,b) => a > b ? 'a' : 'b')

    $$.matrix.logMany({directions, biggers}, null); 
    ```

    ```javascript {output=true}
    Matrix For: directions
    ┌─────────────────┬────┬────┐
    │     (index)     │ x  │ y  │
    ├─────────────────┼────┼────┤
    │  possible park  │ 1  │ -1 │
    │ possible school │ -1 │ 1  │
    └─────────────────┴────┴────┘
     Matrix For: biggers
    ┌─────────────────┬─────┬─────┐
    │     (index)     │  x  │  y  │
    ├─────────────────┼─────┼─────┤
    │  possible park  │ 'a' │ 'b' │
    │ possible school │ 'b' │ 'a' │
    └─────────────────┴─────┴─────┘
    ```
</details>

<details>
<summary>add and subtract</summary>

Add or subtract two matrices from each other: cell by cell.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let mxPlotB = $$(plotB).matrix('x, y', 'marker');
    
    let added = mxPlotA.clone().add(mxPlotB);
    let subtracted = mxPlotA.clone().subtract(mxPlotB);

    $$.matrix.logMany({added, subtracted}, null); 
    ```

    ```javascript {output=true}
    Matrix For: added
    ┌─────────────────┬────────────┬───────────┐
    │     (index)     │     x      │     y     │
    ├─────────────────┼────────────┼───────────┤
    │  possible park  │  772.183   │ -626.4575 │
    │ possible school │ -1207.6307 │ 1353.6295 │
    └─────────────────┴────────────┴───────────┘
     Matrix For: subtracted
    ┌─────────────────┬────────────┬───────────┐
    │     (index)     │     x      │     y     │
    ├─────────────────┼────────────┼───────────┤
    │  possible park  │  547.817   │ -693.5425 │
    │ possible school │ -1432.3693 │ 1286.3705 │
    └─────────────────┴────────────┴───────────┘
    ```
</details>

<details>
<summary>reduce</summary>

Aggregate (aka: summarize or fold) a matrix.  

The first parameter indicates the direction of the aggregation.  You can choose 
'row', 'col', or 'all'.  Alternatively, you can plug in 1, 2, or 0 to get the 
respective directions.  Finally, you can write out 'column' entirely.

The second parameter requires a two-parameter function used to indicate how
the aggregation occurs.  The first parameter of this function is the working 
aggregation.  The second is the new incoming cell value to be worked into the
first.  It is similar in concept to javascript's `Array.reduce()`.

The third parameter is optional.  It allows the user to pass in a seed to get
the aggregation started.  

Below are simple additiona aggregations for each direction.  The last one 
demonstrates the use of a seed of 100.


    ```javascript {log=true,setup=import}
    let mxCommunity = $$(community).matrix('x, y', 'marker');
    let rowAggs = mxCommunity.clone().reduce('row', (a,b) => a + b); 
    let colAggs = mxCommunity.clone().reduce('col', (a,b) => a + b); 
    let fullAgg = mxCommunity.clone().reduce('all', (a,b) => a + b); 
    let seeded = mxCommunity.clone().reduce('all', (a,b) => a + b, 100);
    $$.matrix.logMany({colAggs, rowAggs, fullAgg, seeded}, null); 
    ```

    ```javascript {output=true}
    Matrix For: colAggs
    ┌─────────┬────┬───┐
    │ (index) │ x  │ y │
    ├─────────┼────┼───┤
    │    0    │ 30 │ 5 │
    └─────────┴────┴───┘
     Matrix For: rowAggs
    ┌───────────────────┬────┐
    │      (index)      │ 0  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 10 │
    │    The Millers    │ -5 │
    │    The Romeros    │ -5 │
    │     The Lees      │ 10 │
    │    The Keitas     │ 5  │
    │   The Lebedevs    │ 20 │
    └───────────────────┴────┘
     Matrix For: fullAgg
    ┌─────────┬────┐
    │ (index) │ 0  │
    ├─────────┼────┤
    │    0    │ 35 │
    └─────────┴────┘
     Matrix For: seeded
    ┌─────────┬─────┐
    │ (index) │  0  │
    ├─────────┼─────┤
    │    0    │ 135 │
    └─────────┴─────┘
    ```
</details>

<details>
<summary>multiply</summary>

Multiply a matrix with a scalar value, a 'vector', or another matrix.

    ```javascript {log=true,setup=import}
    let mxCommunity = $$(community).matrix('x, y', 'marker');
    let mxPlotA = $$(plotA).clone().matrix('x, y', 'marker'); 
    let MultbyArray = mxCommunity.multiply([10,10])
    $$.matrix.logMany({multByArray}, null); 
    ```

    ```javascript {output=true}
    ```

</details>















