**This documentation is in progress.  It is not yet complete**

A `matrix` is a structure of numbers in tabular format for which mathematical operations
that are analagous to arithmetic or that are geometrical in nature are available. 

## Setup

Below, the fluent-data library is loaded into the variable `$$` and and three arrays are 
created.  These arrays are used by the examples in this page.  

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

### Methods that return a matrix:

<details>
<summary>add</summary>

Add two matrices from each other: cell by cell.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let mxPlotB = $$(plotB).matrix('x, y', 'marker');
    
    mxPlotA.clone().add(mxPlotB).log();
    ```

    ```javascript {output=true}
    ┌─────────────────┬────────────┬───────────┐
    │     (index)     │     x      │     y     │
    ├─────────────────┼────────────┼───────────┤
    │  possible park  │  772.183   │ -626.4575 │
    │ possible school │ -1207.6307 │ 1353.6295 │
    └─────────────────┴────────────┴───────────┘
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
<summary>diagonal</summary>

Takes the diagonal entries of a matrix to the exclusion of the rest.
An optional boolean parameter controls whether the output is as a 
matrix with zeroed out non-diagonal entries, or if it is a vector 
with the diagonal entries listed in a single column.  The default is
the former.

    ```javascript {log=true,setup=import}
    $$(plotA).matrix('x, y', 'marker').diagonal().log();
    $$(plotA).matrix('x, y', 'marker').diagonal(true).log();
    ```

    ```javascript {output=true}
    ┌─────────────────┬─────┬──────┐
    │     (index)     │  x  │  y   │
    ├─────────────────┼─────┼──────┤
    │  possible park  │ 660 │  0   │
    │ possible school │  0  │ 1320 │
    └─────────────────┴─────┴──────┘
    ┌─────────┬──────┐
    │ (index) │  0   │
    ├─────────┼──────┤
    │    0    │ 660  │
    │    1    │ 1320 │
    └─────────┴──────┘
    ```

</details>

<details>
<summary>get</summary>

Gets rows and columns of a matrix based on index attributes or cell value.
Remember that javascript has 0-based indexing.  So there is such a thing 
as row 0.  It's the first row.

The example below grabs rows 0, 3, and 5 of the community matrix.  It repeats
the third row twice and it switches the order of the columns.

    ```javascript {log=true,setup=import}
    let mx = $$(community).matrix('x, y', 'marker');
    mx.clone().get([0,3,3,5], [1,0]).log(); 
    ```

    ```javascript {output=true}
    ┌─────────────────┬────┬───┐
    │     (index)     │ y  │ x │
    ├─────────────────┼────┼───┤
    │ Applewood Park  │ 0  │ 0 │
    │   The Romeros   │ -5 │ 0 │
    │ The Romeros (2) │ -5 │ 0 │
    │   The Keitas    │ 0  │ 5 │
    └─────────────────┴────┴───┘
    ```

If only one row or column is desired, an integer can be passed instead of an
array.  If all rows or all columns are desired, pass null or undefined to the 
respective parameter.

    ```javascript {log=true,setup=import}
    let mx = $$(community).matrix('x, y', 'marker');
    let secondCol = mx.clone().get(null, 1); 
    let sixthRow = mx.clone().get(5); 
    let all = mx.clone().get();
    $$.matrix.logMany({secondCol, sixthRow, all}, null) 
    ```

    ```javascript {output=true}
    Matrix For: secondCol
    ┌───────────────────┬────┐
    │      (index)      │ y  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 0  │
    │    The Millers    │ 0  │
    │    The Romeros    │ -5 │
    │     The Lees      │ 5  │
    │    The Keitas     │ 0  │
    │   The Lebedevs    │ 5  │
    └───────────────────┴────┘
     Matrix For: sixthRow
    ┌────────────┬───┬───┐
    │  (index)   │ x │ y │
    ├────────────┼───┼───┤
    │ The Keitas │ 5 │ 0 │
    └────────────┴───┴───┘
     Matrix For: all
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

Here, all rows are fetched becaue the first parameter is null.  All columns
are returned except the first, because a negative in front of a positional
indicates to exclude that column but include the rest.  There is such
a thing as a negative 0 in javascript, so it is not equivalent to replacing
it with positive 0. 

    ```javascript {log=true,setup=import}
    let mx = $$(community).matrix('x, y', 'marker');
    mx.clone().get(null, [-0]).log(); 
    ```

    ```javascript {output=true}
    ┌───────────────────┬────┐
    │      (index)      │ y  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 0  │
    │    The Millers    │ 0  │
    │    The Romeros    │ -5 │
    │     The Lees      │ 5  │
    │    The Keitas     │ 0  │
    │   The Lebedevs    │ 5  │
    └───────────────────┴────┘
    ```

`get` also has a functional syntax.  The first parameter of the input function is 
the row or column index.  The second parameter is optional.  If passed in it points 
to the entire row or entire column.

The first example below fetches all rows with index of 3 or less (the first four 
rows). The second example fetches the first column for any row with a value in that
column that is positive.

    ```javascript {log=true,setup=import}
    let mx = $$(community).matrix('x, y', 'marker');
    let firstFour = mx.clone().get(ix => ix <= 3, null); 
    let col1positives = mx.clone().get((ix,row) => row[0] > 0, 0);
    $$.matrix.logMany({firstFour, col1positives}, null); 
    ```

    ```javascript {output=true}
    Matrix For: firstFour
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    └───────────────────┴────┴────┘
     Matrix For: col1positives
    ┌───────────────────┬────┐
    │      (index)      │ x  │
    ├───────────────────┼────┤
    │ Orangewood School │ 10 │
    │     The Lees      │ 5  │
    │    The Keitas     │ 5  │
    │   The Lebedevs    │ 15 │
    └───────────────────┴────┘
    ```
</details>

<details>
<summary>log</summary>

Output matrix data to the console in a friendly table form
that utilizes the existing row and column names.  After 
logging, the method returns the matrix that called it so
that the fluent syntax chain can continue.

An optional parameter accepts a positive integer to round
the results to the given number of digits.

    ```javascript {log=true,setup=import}
    $$(plotB)
        .matrix('x, y', 'marker')
        .log()
        .apply(cell => cell + 1)
        .log(2);
    ```

    ```javascript {output=true}
    ┌─────────────────┬──────────┬─────────┐
    │     (index)     │    x     │    y    │
    ├─────────────────┼──────────┼─────────┤
    │  possible park  │ 112.183  │ 33.5425 │
    │ possible school │ 112.3693 │ 33.6295 │
    └─────────────────┴──────────┴─────────┘
    ┌─────────────────┬────────┬───────┐
    │     (index)     │   x    │   y   │
    ├─────────────────┼────────┼───────┤
    │  possible park  │ 113.18 │ 34.54 │
    │ possible school │ 113.37 │ 34.63 │
    └─────────────────┴────────┴───────┘
    ```

</details>

<details>
<summary>multiply</summary>

Multiply a matrix with a scalar value, a 'vector', or another matrix.

    ```javascript {log=true,setup=import}
    let mxCommunity = $$(community).matrix('x, y', 'marker');
    let mxPlotA = $$(plotA).matrix('x, y', 'marker'); 
    let vectorTens = new $$.matrix([[10],[10]]);

    let multByMatrix = mxCommunity.clone().multiply(mxPlotA);
    let multByVector = mxCommunity.clone().multiply(vectorTens);
    let multByScalar = mxCommunity.clone().multiply(10);

    $$.matrix.logMany({multByMatrix, multByVector, multByScalar}, null); 
    ```

    ```javascript {output=true}
    Matrix For: multByMatrix
    ┌───────────────────┬───────┬───────┐
    │      (index)      │   x   │   y   │
    ├───────────────────┼───────┼───────┤
    │  Applewood Park   │   0   │   0   │
    │ Orangewood School │ 6600  │ -6600 │
    │    The Millers    │ -3300 │ 3300  │
    │    The Romeros    │ 6600  │ -6600 │
    │     The Lees      │ -3300 │ 3300  │
    │    The Keitas     │ 3300  │ -3300 │
    │   The Lebedevs    │ 3300  │ -3300 │
    └───────────────────┴───────┴───────┘
     Matrix For: multByVector
    ┌───────────────────┬─────┐
    │      (index)      │  0  │
    ├───────────────────┼─────┤
    │  Applewood Park   │  0  │
    │ Orangewood School │ 100 │
    │    The Millers    │ -50 │
    │    The Romeros    │ -50 │
    │     The Lees      │ 100 │
    │    The Keitas     │ 50  │
    │   The Lebedevs    │ 200 │
    └───────────────────┴─────┘
     Matrix For: multByScalar
    ┌───────────────────┬─────┬─────┐
    │      (index)      │  x  │  y  │
    ├───────────────────┼─────┼─────┤
    │  Applewood Park   │  0  │  0  │
    │ Orangewood School │ 100 │  0  │
    │    The Millers    │ -50 │  0  │
    │    The Romeros    │  0  │ -50 │
    │     The Lees      │ 50  │ 50  │
    │    The Keitas     │ 50  │  0  │
    │   The Lebedevs    │ 150 │ 50  │
    └───────────────────┴─────┴─────┘
    ```
</details>

<details>
<summary>pseudoInverse</summary>

`pseudoInverse` produces a matrix such that when the new matrix is multiplied
by the original matrix (or the other way around), the identity matrix is produced. 
This will produce an approximation, so it is advised that the end-result be 
rounded before reporting out.

Two optional parameters are available.  The first, 'errorThreshold',  determines 
when to stop the iterative process.  The second, 'maxIterations', sets a custom cap
on the number of iterations that are permitted before a failure is returned.  

In the example below, `pseudoInverse` is called with possible values for these
parameters commented out.  

    ```javascript {log=true,setup=import}
    let mxPlotB = $$(plotB).matrix('x, y', 'marker'); 
    let inverted = mxPlotB.clone().pseudoInverse(/* 1e-16, 1000 */);
    let multiplied = mxPlotB.clone().multiply(inverted);
    $$.matrix.logMany({mxPlotB, inverted, multiplied}, null, 8);
    ```

`mxPlotB` multiplied by its inverse in fact produces an identity matrix. 

    ```javascript {output=true}
    Matrix For: mxPlotB
    ┌─────────────────┬──────────┬─────────┐
    │     (index)     │    x     │    y    │
    ├─────────────────┼──────────┼─────────┤
    │  possible park  │ 112.183  │ 33.5425 │
    │ possible school │ 112.3693 │ 33.6295 │
    └─────────────────┴──────────┴─────────┘
     Matrix For: inverted
    ┌─────────┬──────────────┬─────────────┐
    │ (index) │      0       │      1      │
    ├─────────┼──────────────┼─────────────┤
    │    0    │  9.5784528   │ -9.55367321 │
    │    1    │ -32.00535353 │ 31.95229102 │
    └─────────┴──────────────┴─────────────┘
     Matrix For: multiplied
    ┌─────────────────┬───┬───┐
    │     (index)     │ 0 │ 1 │
    ├─────────────────┼───┼───┤
    │  possible park  │ 1 │ 0 │
    │ possible school │ 0 │ 1 │
    └─────────────────┴───┴───┘
    ```

Presently, there is an `inverse` method that produces the inverse.  This uses the  
`solve` method to find it.  It is not advised to use it.  PseudoInverse is typically
more accurate.  It may dissapear in the future.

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
<summary>round</summary>

Round all cells in a matrix to a specified number of digits.  In contrast
to logging with a rounding parameter, the `round` method actually changes
the state of the matrix.

    ```javascript {log=true,setup=import}
    $$(plotB)
        .matrix('x, y', 'marker')
        .round(3)
        .log(); 
    ```

    ```javascript {output=true}
    ┌─────────────────┬─────────┬────────┐
    │     (index)     │    x    │   y    │
    ├─────────────────┼─────────┼────────┤
    │  possible park  │ 112.183 │ 33.542 │
    │ possible school │ 112.369 │ 33.63  │
    └─────────────────┴─────────┴────────┘
    ```

</details>

<details>
<summary>solve</summary>

Solves a system of linear equations.  Assume a matrix A and a matrix or vector B.
Given these, solve for x if A * x = B.

    ```javascript {log=true,setup=import}
    let plot = $$(plotB).matrix('x, y', 'marker');
    let repeated = $$.matrix.repeat(2,2);
    let x = plot.clone().solve(repeated.clone());
    let test = plot.clone().multiply(x);

    $$.matrix.logMany({plot, repeated, x, test}, null, 8); 
    ```

In the example below, we start with `plot` and `repeated`.  We plug these 
into `solve` and get matrix `x`.  And as can be seen in `test` below, 
plot * x produces the same values as `repeated`. 

    ```javascript {output=true}
    Matrix For: plot
    ┌─────────────────┬──────────┬─────────┐
    │     (index)     │    x     │    y    │
    ├─────────────────┼──────────┼─────────┤
    │  possible park  │ 112.183  │ 33.5425 │
    │ possible school │ 112.3693 │ 33.6295 │
    └─────────────────┴──────────┴─────────┘
     Matrix For: repeated
    ┌─────────┬───┬───┐
    │ (index) │ 0 │ 1 │
    ├─────────┼───┼───┤
    │    0    │ 2 │ 2 │
    │    1    │ 2 │ 2 │
    └─────────┴───┴───┘
     Matrix For: x
    ┌─────────────────┬─────────────┬─────────────┐
    │     (index)     │      x      │      y      │
    ├─────────────────┼─────────────┼─────────────┤
    │  possible park  │ 0.04955919  │ 0.04955919  │
    │ possible school │ -0.10612502 │ -0.10612502 │
    └─────────────────┴─────────────┴─────────────┘
     Matrix For: test
    ┌─────────────────┬───┬───┐
    │     (index)     │ x │ y │
    ├─────────────────┼───┼───┤
    │  possible park  │ 2 │ 2 │
    │ possible school │ 2 │ 2 │
    └─────────────────┴───┴───┘
    ```
</details>

<details>
<summary>subtract</summary>

Subtract two matrices from each other, cell by cell.

    ```javascript {log=true,setup=import}
    let mxPlotA = $$(plotA).matrix('x, y', 'marker');
    let mxPlotB = $$(plotB).matrix('x, y', 'marker');
    
    mxPlotA.subtract(mxPlotB).log();
    ```

    ```javascript {output=true}
    ┌─────────────────┬────────────┬───────────┐
    │     (index)     │     x      │     y     │
    ├─────────────────┼────────────┼───────────┤
    │  possible park  │  547.817   │ -693.5425 │
    │ possible school │ -1432.3693 │ 1286.3705 │
    └─────────────────┴────────────┴───────────┘
    ```
</details>

<details>
<summary>transpose</summary>

Swaps out rows for columns.

    ```javascript {log=true,setup=import}
    $$(plotA)
        .matrix('x, y', 'marker')
        .transpose()
        .log(); 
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
<summary>validate</summary>

Throws an error if the matrix is not in valid form.  Otherwise
returns the matrix calling it.

    ```javascript {log=true,setup=import}
    let applyAndLog = (func) => {
        try {
            $$(plotA)
                .matrix('x, y', 'marker')
                .apply(func)
                .validate()
                .log();
        }
        catch (err) {
            console.log(
                `\nInput function produced a bad matrix: \n\t${err}`
            );
        } 
    }

    applyAndLog(cell => cell / 10);
    applyAndLog(cell => 'a' + cell);
    ```

    ```javascript {output=true}
    ┌─────────────────┬──────┬─────┐
    │     (index)     │  x   │  y  │
    ├─────────────────┼──────┼─────┤
    │  possible park  │  66  │ -66 │
    │ possible school │ -132 │ 132 │
    └─────────────────┴──────┴─────┘
    
    Input function produced a bad matrix: 
    	'x' in row 0 is not a finite number
    ```

</details>

### Methods that return multiple matricies

-- decomposeEigen
-- decomposeLU
-- decomposeQR
-- decomposeSVDcomp

### Methods that describe a matrix

-- isSquare, isLowerTriangular, isUpperTriangular and isDiagonal
-- equals
-- determinant
-- norm

### Static methods on the matrix class

-- logMany
-- repeat, zeroes, ones and identity
-- randomizer
















