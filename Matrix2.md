**This documentation is in progress.  It is not yet complete**

A `matrix` is a structure of numbers in tabular format for which mathematical operations
that are analagous to arithmetic or that are geometrical in nature are available. 

## Setup

Below, the fluent-data library is loaded into the variable `$$` and and three arrays are 
created.  These arrays are then pushed into three corresponding matricies.  These arrays 
and matricies are used by the examples in this page.  

    ```javascript {id=import}
    let $$ = require('./dist/fluent-data.server.js');
    
    let community_array = [
        { marker: 'Applewood Park', x: 0, y: 0 },
        { marker: 'Orangewood School', x: 10, y: 0},
        { marker: 'Kiwitown Market', x: 1, y: 10 },
        { marker: `The Millers`, x: -5, y: 0 },
        { marker: 'The Romeros', x: 0, y: -5 },
        { marker: 'The Lees', x: 5, y: 5 },
        { marker: 'The Keitas', x: 5, y: 0 },
        { marker: 'The Lebedevs', x: 15, y: 5 }
    ];
    
    let plotA_array = [
        { marker: 'possible park', x: 660, y: -660 },
        { marker: 'possible school', x: -1320, y: 1320 }
    ];

    let plotB_array = [
        { marker: 'possible park', x: 112.1830, y: 33.5425 },
        { marker: 'possible school', x: 112.3693, y: 33.6295 }
    ];

    let community = $$(community_array).matrix('x,y', 'marker');
    let plotA = $$(community_array).matrix('x,y', 'marker');
    let plotB = $$(community_array).matrix('x,y', 'marker');
    ```

For reference in the expandable examples below, the contents of the matricies are as
follows:

    ```javascript {log=true, setup=import}
    $$.matrix.logMany({community, plotA, plotB}, null, 8);
    ```

    ```javascript {output=true}
    Matrix For: community
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
     Matrix For: plotA
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
     Matrix For: plotB
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
    ```

<detail> 
<summary>Constructing a Matrix</summary>

Perhaps the quickest method to constructing a matrix is to use the csv
syntax.  Simply list the properties you wish to include in the matrix
in a comma separated string.  This will pick up the relevant properties
for inclusion into the matrix and it will set the column names.  You
can add an optional second string parameter to identify the property
having the row names.

    ```javascript {log=false}
    let plotA = $$(plotA_array).matrix(
        'x, y', // the properties to include in the matrix
        'marker' // the property describing a given row's name
    );
    ```

Sometimes it is necessary to construct a matrix in a way that doesn't simply
just list the property names.  For such situations, an alternate constructor 
syntax is available that accepts a lambda function returning an array.  Its
use is below, as is the use of methods that can set the row and column names
outside of the constructor.  

    ```javascript {log=false}
    let community = $$(community_array)
        .matrix(row => [row.x + 1, row.y / 2])
        .setColNames('xPlusOne, yHalf')
        .setRowNames(community_array.map(row => row.marker))
    ```
</detail> 


## Methods that return a matrix:

<details>
<summary>add</summary>

Add two matrices from each other: cell by cell.

    ```javascript {log=true,setup=import}    
    plotA.add(plotB).log();
    ```

    ```javascript {output=true}
    ┌───────────────────┬─────┬─────┐
    │      (index)      │  x  │  y  │
    ├───────────────────┼─────┼─────┤
    │  Applewood Park   │  0  │  0  │
    │ Orangewood School │ 20  │  0  │
    │  Kiwitown Market  │  2  │ 20  │
    │    The Millers    │ -10 │  0  │
    │    The Romeros    │  0  │ -10 │
    │     The Lees      │ 10  │ 10  │
    │    The Keitas     │ 10  │  0  │
    │   The Lebedevs    │ 30  │ 10  │
    └───────────────────┴─────┴─────┘
    ```
</details>

<details>
<summary>apply</summary>

Apply a function to each cell in a matrix.  Or, apply a function 
relating each cell in two matrices of the same size.

    ```javascript {log=true,setup=import}
    let directions = plotA.apply(cell => Math.sign(cell));
    let biggers = plotA.apply(plotB, (a,b) => a > b ? 'a' : 'b')

    $$.matrix.logMany({directions, biggers}, null); 
    ```

    ```javascript {output=true}
    Matrix For: directions
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 1  │ 0  │
    │  Kiwitown Market  │ 1  │ 1  │
    │    The Millers    │ -1 │ 0  │
    │    The Romeros    │ 0  │ -1 │
    │     The Lees      │ 1  │ 1  │
    │    The Keitas     │ 1  │ 0  │
    │   The Lebedevs    │ 1  │ 1  │
    └───────────────────┴────┴────┘
     Matrix For: biggers
    ┌───────────────────┬─────┬─────┐
    │      (index)      │  x  │  y  │
    ├───────────────────┼─────┼─────┤
    │  Applewood Park   │ 'b' │ 'b' │
    │ Orangewood School │ 'b' │ 'b' │
    │  Kiwitown Market  │ 'b' │ 'b' │
    │    The Millers    │ 'b' │ 'b' │
    │    The Romeros    │ 'b' │ 'b' │
    │     The Lees      │ 'b' │ 'b' │
    │    The Keitas     │ 'b' │ 'b' │
    │   The Lebedevs    │ 'b' │ 'b' │
    └───────────────────┴─────┴─────┘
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
    plotA.diagonal().log();
    plotA.diagonal(true).log();
    ```

    ```javascript {output=true}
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
    community.get([0,3,3,5], [1,0]).log(); 
    ```

    ```javascript {output=true}
    ┌─────────────────┬───┬────┐
    │     (index)     │ y │ x  │
    ├─────────────────┼───┼────┤
    │ Applewood Park  │ 0 │ 0  │
    │   The Millers   │ 0 │ -5 │
    │ The Millers (2) │ 0 │ -5 │
    │    The Lees     │ 5 │ 5  │
    └─────────────────┴───┴────┘
    ```

If only one row or column is desired, an integer can be passed instead of an
array.  If all rows or all columns are desired, pass null or undefined to the 
respective parameter.

    ```javascript {log=true,setup=import}
    let secondCol = community.get(null, 1); 
    let sixthRow = community.get(5); 
    let all = community.get();
    $$.matrix.logMany({secondCol, sixthRow, all}, null) 
    ```

    ```javascript {output=true}
    Matrix For: secondCol
    ┌───────────────────┬────┐
    │      (index)      │ y  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 0  │
    │  Kiwitown Market  │ 10 │
    │    The Millers    │ 0  │
    │    The Romeros    │ -5 │
    │     The Lees      │ 5  │
    │    The Keitas     │ 0  │
    │   The Lebedevs    │ 5  │
    └───────────────────┴────┘
     Matrix For: sixthRow
    ┌──────────┬───┬───┐
    │ (index)  │ x │ y │
    ├──────────┼───┼───┤
    │ The Lees │ 5 │ 5 │
    └──────────┴───┴───┘
     Matrix For: all
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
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
    community.get(null, [-0]).log(); 
    ```

    ```javascript {output=true}
    ┌───────────────────┬────┐
    │      (index)      │ y  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 0  │
    │  Kiwitown Market  │ 10 │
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
    let firstFour = community.get(ix => ix <= 3, null); 
    let col1positives = community.get((ix,row) => row[0] > 0, 0);
    $$.matrix.logMany({firstFour, col1positives}, null); 
    ```

    ```javascript {output=true}
    Matrix For: firstFour
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    └───────────────────┴────┴────┘
     Matrix For: col1positives
    ┌───────────────────┬────┐
    │      (index)      │ x  │
    ├───────────────────┼────┤
    │ Orangewood School │ 10 │
    │  Kiwitown Market  │ 1  │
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
    plotB
        .log()
        .apply(cell => cell + 1)
        .log(2);
    ```

    ```javascript {output=true}
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 1  │ 1  │
    │ Orangewood School │ 11 │ 1  │
    │  Kiwitown Market  │ 2  │ 11 │
    │    The Millers    │ -4 │ 1  │
    │    The Romeros    │ 1  │ -4 │
    │     The Lees      │ 6  │ 6  │
    │    The Keitas     │ 6  │ 1  │
    │   The Lebedevs    │ 16 │ 6  │
    └───────────────────┴────┴────┘
    ```

</details>

<details>
<summary>multiply</summary>

Multiply a matrix with a scalar value, a 'vector', or another matrix.

    ```javascript {log=true,setup=import}
    let vectorTens = new $$.matrix([[10],[10]]);

    let multByMatrix = community.multiply(plotA);
    let multByVector = community.multiply(vectorTens);
    let multByScalar = community.multiply(10);

    $$.matrix.logMany({multByMatrix, multByVector, multByScalar}, null); 
    ```

    ```javascript {output=true}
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
    let inverted = plotB.pseudoInverse(/* 1e-16, 1000 */);
    let multiplied = plotB.multiply(inverted);
    $$.matrix.logMany({inverted, multiplied}, null, 8);
    ```

`plotB` multiplied by its inverse in fact produces an identity matrix. 

    ```javascript {output=true}
    Matrix For: inverted
    ┌─────────┬────┬─────────────┬─────────────┬─────────────┬─────────────┬────────────┬─────────────┬────────────┐
    │ (index) │ r0 │     r1      │     r2      │     r3      │     r4      │     r5     │     r6      │     r7     │
    ├─────────┼────┼─────────────┼─────────────┼─────────────┼─────────────┼────────────┼─────────────┼────────────┤
    │   r0    │ 0  │ 0.03013345  │ -0.01592768 │ -0.01506672 │ 0.00947051  │ 0.00559621 │ 0.01506672  │ 0.03572966 │
    │   r1    │ 0  │ -0.01894102 │ 0.06715454  │ 0.00947051  │ -0.03452432 │ 0.02505381 │ -0.00947051 │ 0.00611279 │
    └─────────┴────┴─────────────┴─────────────┴─────────────┴─────────────┴────────────┴─────────────┴────────────┘
     Matrix For: multiplied
    ┌───────────────────┬────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
    │      (index)      │ r0 │     r1      │     r2      │     r3      │     r4      │     r5      │     r6      │     r7      │
    ├───────────────────┼────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
    │  Applewood Park   │ 0  │      0      │      0      │      0      │      0      │      0      │      0      │      0      │
    │ Orangewood School │ 0  │ 0.30133448  │ -0.1592768  │ -0.15066724 │ 0.09470512  │ 0.05596212  │ 0.15066724  │  0.3572966  │
    │  Kiwitown Market  │ 0  │ -0.1592768  │ 0.65561774  │  0.0796384  │ -0.33577271 │ 0.25613431  │ -0.0796384  │ 0.09685751  │
    │    The Millers    │ 0  │ -0.15066724 │  0.0796384  │ 0.07533362  │ -0.04735256 │ -0.02798106 │ -0.07533362 │ -0.1786483  │
    │    The Romeros    │ 0  │ 0.09470512  │ -0.33577271 │ -0.04735256 │ 0.17262161  │ -0.12526905 │ 0.04735256  │ -0.03056393 │
    │     The Lees      │ 0  │ 0.05596212  │ 0.25613431  │ -0.02798106 │ -0.12526905 │ 0.15325011  │ 0.02798106  │ 0.20921223  │
    │    The Keitas     │ 0  │ 0.15066724  │ -0.0796384  │ -0.07533362 │ 0.04735256  │ 0.02798106  │ 0.07533362  │  0.1786483  │
    │   The Lebedevs    │ 0  │  0.3572966  │ 0.09685751  │ -0.1786483  │ -0.03056393 │ 0.20921223  │  0.1786483  │ 0.56650882  │
    └───────────────────┴────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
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
    let rowAggs = community.reduce('row', (a,b) => a + b); 
    let colAggs = community.reduce('col', (a,b) => a + b); 
    let fullAgg = community.reduce('all', (a,b) => a + b); 
    let seeded = community.reduce('all', (a,b) => a + b, 100);
    $$.matrix.logMany({colAggs, rowAggs, fullAgg, seeded}, null); 
    ```

    ```javascript {output=true}
    Matrix For: colAggs
    ┌─────────┬────┬────┐
    │ (index) │ x  │ y  │
    ├─────────┼────┼────┤
    │    0    │ 31 │ 15 │
    └─────────┴────┴────┘
     Matrix For: rowAggs
    ┌───────────────────┬────┐
    │      (index)      │ 0  │
    ├───────────────────┼────┤
    │  Applewood Park   │ 0  │
    │ Orangewood School │ 10 │
    │  Kiwitown Market  │ 11 │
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
    │    0    │ 46 │
    └─────────┴────┘
     Matrix For: seeded
    ┌─────────┬─────┐
    │ (index) │  0  │
    ├─────────┼─────┤
    │    0    │ 146 │
    └─────────┴─────┘
    ```
</details>

<details>
<summary>round</summary>

Round all cells in a matrix to a specified number of digits.  In contrast
to logging with a rounding parameter, the `round` method actually changes
the state of the matrix.

    ```javascript {log=true,setup=import}
    plotB.round(3).log(); 
    ```

    ```javascript {output=true}
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
    ```

</details>

<details>
<summary>solve</summary>

Solves a system of linear equations.  Assume a matrix A and a matrix or vector B.
Given these, solve for x if A * x = B.

    ```javascript {log=true,setup=import}
    let repeated = $$.matrix.repeat(2,2);
    let x = plotB.solve(repeated);
    let test = plotB.multiply(x);

    $$.matrix.logMany({repeated, x, test}, null, 8); 
    ```

In the example below, we plug `plotB` and `repeated` into `solve` and get 
matrix `x`.  And as can be seen in `test` below, plotB * x produces the 
same values as `repeated`. 

    ```javascript {output=true}
    ```
</details>

<details>
<summary>subtract</summary>

Subtract two matrices from each other, cell by cell.

    ```javascript {log=true,setup=import}
    plotA.subtract(plotB).log();
    ```

    ```javascript {output=true}
    ┌───────────────────┬───┬───┐
    │      (index)      │ x │ y │
    ├───────────────────┼───┼───┤
    │  Applewood Park   │ 0 │ 0 │
    │ Orangewood School │ 0 │ 0 │
    │  Kiwitown Market  │ 0 │ 0 │
    │    The Millers    │ 0 │ 0 │
    │    The Romeros    │ 0 │ 0 │
    │     The Lees      │ 0 │ 0 │
    │    The Keitas     │ 0 │ 0 │
    │   The Lebedevs    │ 0 │ 0 │
    └───────────────────┴───┴───┘
    ```
</details>

<details>
<summary>transpose</summary>

Swaps out rows for columns.

    ```javascript {log=true,setup=import}
    plotA.transpose().log(); 
    ```

    ```javascript {output=true}
    ┌─────────┬────────────────┬───────────────────┬─────────────────┬─────────────┬─────────────┬──────────┬────────────┬──────────────┐
    │ (index) │ Applewood Park │ Orangewood School │ Kiwitown Market │ The Millers │ The Romeros │ The Lees │ The Keitas │ The Lebedevs │
    ├─────────┼────────────────┼───────────────────┼─────────────────┼─────────────┼─────────────┼──────────┼────────────┼──────────────┤
    │    x    │       0        │        10         │        1        │     -5      │      0      │    5     │     5      │      15      │
    │    y    │       0        │         0         │       10        │      0      │     -5      │    5     │     0      │      5       │
    └─────────┴────────────────┴───────────────────┴─────────────────┴─────────────┴─────────────┴──────────┴────────────┴──────────────┘
    ```
</details>

<details>
<summary>validate</summary>

Throws an error if the matrix is not in valid form.  Otherwise
returns the matrix calling it.

    ```javascript {log=true,setup=import}
    let applyAndLog = (func) => {
        try {
            plotA.apply(func).validate().log();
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
    ┌───────────────────┬──────┬──────┐
    │      (index)      │  x   │  y   │
    ├───────────────────┼──────┼──────┤
    │  Applewood Park   │  0   │  0   │
    │ Orangewood School │  1   │  0   │
    │  Kiwitown Market  │ 0.1  │  1   │
    │    The Millers    │ -0.5 │  0   │
    │    The Romeros    │  0   │ -0.5 │
    │     The Lees      │ 0.5  │ 0.5  │
    │    The Keitas     │ 0.5  │  0   │
    │   The Lebedevs    │ 1.5  │ 0.5  │
    └───────────────────┴──────┴──────┘
    
    Input function produced a bad matrix: 
    	'x' in row 0 is not a finite number
    ```

</details>

### Methods that return multiple matricies

<details>
<summary>eigen</summary>

Calculates eigenvectors and eigenvalues for a matrix.  

The method takes one parameter, but in reality it acts as multiple named parameters:

Pass an object with one or more of the following properties:
- *valueThreshold:* Determines when the converging iterations to calculate the 
  eigenvalues stops (default is 1e-8).
- *valueLoopMax:* Determines the maximum permitted iterations for the calculation of 
  eigenvalues (default is 1000),
- *valueMerge:* Determines the proximity of two eigenvalues required to interperet 
  them as the same.  If they are deemed the same, they are averaged out into the same 
  value.  The calcuation of eigenvectors then happens against this merged value 
  (default is 1e-3).
- *vectorThreshold:* Determines when the convertiong iterations to calculate each 
  eigenvector stops (default is 1e-8).
- *vectorLoopMax:* Determines the maximum permitted iterations for the calculation 
  of each eigenvector (default is 1000).
- *testThreshold:* A test is taken to ensure that the matrix multiplied by each 
  eigenvector equals the eigenvector multiplied by its eigenvalue.  This threshold 
  determines how close the equality must be in order to succeed (default is 1e-6). 

Alternative parameter structures include: 
- Pass *threshold* as a property in the object parameter to set value and vector 
  thresholds simultaneously.  
- Pass *loopMax* as a property in the object parameter to set value and vector loop 
  max settings simultaneously.
- Pass an integer to have the same effect as passing an object with only the 
  'threshold' parameter set. 

Returns an object with the following properties:

- *A:* The matrix calling the method.
- *values:* An array of the eigenvalues.
- *vectors:* A square matrix holding the eigenvectors.
- *rawValues:* An array of the eigenvectors before special modifications were  
  applied to it.
- *iterations:* An object showing the history of the iterations for different
  calculations.  Properties are 'values', 'vector 1', 'vector 2', ..., 
  'vector n', with integers indicating numbers of itereations for each. 

*Example:*

The 'transformer' below represents a shear transform that, if applied to the 
'community', would precicely move Kiwitown market just enough to the right in 
order to make an equilateral triangle between the park, the school, and the 
market.

    ```javascript {id=eiTran, log=true}
    let transformer = $$([
        { x: 1, y: 0.4 },
        { x: 0, y: Math.pow(3,0.5) / 2 }
    ]).matrix('x, y');
    ```

Using the `eigen` method, we can observe the eigenvectors and the eigenvalues.  

    ```javascript {id=eiEigen, log=true}
    let eigen = transformer.eigen({loopMax: 10000});
    ```

    ```javascript {log=true}
    console.log('eigenvalues:', eigen.values, '\n');
    console.log('eigenvectors: ')
    eigen.vectors.log(8);
    ```

    ```javascript {output=true, setup=import}
    eigenvalues: [ 1, 0.8660254 ] 
    
    eigenvectors: 
    ┌─────────┬────┬─────────────┐
    │ (index) │ c0 │     c1      │
    ├─────────┼────┼─────────────┤
    │    x    │ 1  │ -0.94822626 │
    │    y    │ 0  │ 0.31759558  │
    └─────────┴────┴─────────────┘
    ```

*Note:* **Stop here if you just needed to see the output for `eigen`.  But if you need**
**a little more help on what the eigenvectors and values actually do, read on for**
**an applied example.** 

*Application:*

The more interesting eigen pair is vector (-0.94822626, 0.31759558) of length
1 (it will always be 1) corresponding to value 0.8660254.  This means that any 
vector on the same line as this eigenvector will remain on the same line after 
transformation, but will scale by the eigenvalue.   

Imagine someone desired to build a theatre.  It would start out as a temporary 
drive-in.  But the community will be moving and will rebuild on a new plot of 
land with the coordinates produced by the transformation.  In the new 
community, the thature will be brick-and-mortar.  But the owner wants to build 
a signpost at the park with arrows pointing to the school and to the theatre.  
If it is to remain accurate after the transformation, he'd better put his 
theatre along the one of the eigenvectors.  The owner is not so worried about 
the distance of the temporary drive-in.  But after transformation it should be 
5 units away from the park.  

Since the eigenvector of interest is unit length 1, but will scale to become 
0.8660254 units, the vector (5 / 0.8660254) * (-0.94822626, 0.31759558) should 
remain on the same line that is mapped out by the eigenvector and should scale 
out to become 5 units long.  

    ```javascript {id=eiTheatre, log=true}
    let scaleFactor = 5 / eigen.values[1];

    community_array.push({ 
        marker: 'theatre', 
        x: eigen.vectors.getCell(0,1) * scaleFactor, 
        y: eigen.vectors.getCell(1,1) * scaleFactor
    });

    community = $$(community_array).matrix('x, y', 'marker');
    ```

Now let's build the community, transform it, and observe the new position of the theatre.

    ```javascript {id=eiTran2, log=true}
    let transformed = transformer.multiply(community.transpose()).transpose();
    ```

    ```javascript {log=true}
    $$.matrix.logMany({
        ['theatre Before Transform']: community.get('theatre'),
        transformed
    }, null, 8);
    ```

    ```javascript {output=true, setup=[import,eiTran,eiEigen]}
    Matrix For: theatre Before Transform
    ┌─────────┬─────────────┬────────────┐
    │ (index) │      x      │     y      │
    ├─────────┼─────────────┼────────────┤
    │ theatre │ -5.47458692 │ 1.83363893 │
    └─────────┴─────────────┴────────────┘
     Matrix For: transformed
    ┌───────────────────┬─────────────┬─────────────┐
    │      (index)      │     r0      │     r1      │
    ├───────────────────┼─────────────┼─────────────┤
    │  Applewood Park   │      0      │      0      │
    │ Orangewood School │     10      │      0      │
    │  Kiwitown Market  │      5      │ 8.66025404  │
    │    The Millers    │     -5      │      0      │
    │    The Romeros    │     -2      │ -4.33012702 │
    │     The Lees      │      7      │ 4.33012702  │
    │    The Keitas     │      5      │      0      │
    │   The Lebedevs    │     17      │ 4.33012702  │
    │      theatre      │ -4.74113134 │ 1.58797789  │
    └───────────────────┴─────────────┴─────────────┘
    ```

Eyeballing the theatre distance seems to show that it is close to the expected 
5 units.  And a quick check in code confirms that:

    ```javascript {log=true}
    let theatreDist = transformed.get('theatre', null).norm('euclidian');
    console.log(`theatre distance from park: ${theatreDist}`);
    ```

    ```javascript {output=true, setup=[import,eiTran,eiEigen,eiTheatre,eiTran2]}
    theatre distance from park: 5.000000021849468
    ```

</details>

<details>
<summary>decomposeLU</summary>

Returns an object with the following properties:
- *A*: The original matrix before decomposition
- *L*: A lower triangular matrix
- *U*: An upper triangular matrix.

A is 'decomposed' into L and U.  So multiplying L * U will produce A.

This can be seen by the decomposition of 'plotB' below:

    ```javascript {log=true, setup=import}
    let lu = plotB.decomposeLU();
    $$.matrix.logMany(lu, null, 8);

    let test = lu.L.multiply(lu.U).equals(plotB);
    console.log(`\nIt is '${test}' that lu.L * lu.U = plotB`);
    ```

    ```javascript {output=true}
    ```

</details>

<details>
<summary>decomposeQR</summary>

Returns an object with the following properties:
- *A*: The original matrix before decomposition
- *Q*: An orthogonal matrix (e.g. vectors are mutually perpendicular)
- *R*: An upper triangular matrix.

A is 'decomposed' into L and U.  So multiplying L * U will produce A.

This can be seen by the decomposition of 'plotB' below:

    ```javascript {log=true, setup=import}
    let qr = plotB.decomposeQR();
    $$.matrix.logMany(qr, null, 8);

    let testMult = qr.Q.multiply(qr.R).equals(plotB, 1e-8);
    let testOrth = qr.Q.isOrthonormal();
    console.log(`\nIt is '${testMult}' that qr.Q * qr.R = plotB`);
    console.log(`It is '${testOrth}' that qr.Q is orthonormal`);
    ```

    ```javascript {output=true}
    Matrix For: A
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
     Matrix For: R
    ┌─────────┬─────────────┬──────────────┐
    │ (index) │      x      │      y       │
    ├─────────┼─────────────┼──────────────┤
    │   r0    │ 20.02498439 │  5.49313786  │
    │   r1    │      0      │ -12.03434404 │
    │   r2    │      0      │      0       │
    │   r3    │      0      │      0       │
    │   r4    │      0      │      0       │
    │   r5    │      0      │      0       │
    │   r6    │      0      │      0       │
    │   r7    │      0      │      0       │
    └─────────┴─────────────┴──────────────┘
     Matrix For: Q
    ┌─────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
    │ (index) │     c0      │     c1      │     c2      │     c3      │     c4      │     c5      │     c6      │     c7      │
    ├─────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
    │   r0    │      0      │      0      │ -0.47279085 │ -0.3234062  │ 0.26873604  │ 0.05467016  │  0.3234062  │ 0.70148256  │
    │   r1    │ 0.49937617  │ 0.22794281  │ -0.57206037 │ 0.04752995  │ 0.28127719  │ -0.32880714 │ -0.04752995 │ -0.42386703 │
    │   r2    │ 0.04993762  │ -0.80816086 │ 0.17765722  │ -0.10315091 │ 0.42148648  │ -0.31833558 │ 0.10315091  │ -0.11203377 │
    │   r3    │ -0.24968808 │ -0.1139714  │ -0.23735128 │ 0.90242482  │ 0.12843316  │ -0.03085798 │ 0.09757518  │ 0.16429238  │
    │   r4    │      0      │ 0.41547757  │ 0.43490652  │ 0.06133297  │ 0.77641344  │ 0.16225359  │ -0.06133297 │ 0.03958764  │
    │   r5    │ 0.24968808  │ -0.30150617 │ -0.19755524 │ 0.03624221  │  0.0951534  │ 0.86860439  │ -0.03624221 │ -0.20388003 │
    │   r6    │ 0.24968808  │  0.1139714  │ 0.23735128  │ 0.09757518  │ -0.12843316 │ 0.03085798  │ 0.90242482  │ -0.16429238 │
    │   r7    │ 0.74906425  │ -0.07356336 │ 0.27714733  │ 0.23139257  │ -0.16171292 │ -0.06967965 │ -0.23139257 │ 0.46753521  │
    └─────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
    
    It is 'true' that qr.Q * qr.R = plotB
    It is 'true' that qr.Q is orthonormal
    ```

</details>

<details>
<summary>decomposeSVDcomp</summary>

Computes the compact Singular Value Decomposition of a matrix.  It is 'compact' 
because it only calculates the values and vectors for non-zero singular values.

The following parameters are available:

- *errorThreshold:* Determines when the converging iterations to calculate the 
  values stops (default is 1e-8).
- *maxIterations:* Determines the maximum number of iterations to allow before
  it is determined that a value will not converge (default is 1000).

Returns an object with the following properties:
- *A:* The original matrix before decomposition
- *L:* A matrix with the 'left' singular vectors of A.
- *D:* A diagonal matrix with the 'singular values' of A on the diagonal.
- *R:* A matrix with the 'right' singular values of A.
- *iterations*: The number of iterations required to produce the calculation.

This can be seen by the decomposition of 'community' below:

    ```javascript {log=true, setup=import}
    let svd = community.decomposeSVDcomp();
    
    // for better display
    let iterations = svd.iterations;
    svd.iterations = undefined;

    $$.matrix.logMany(svd, null, 8);
    console.log(`\niterations: ${iterations}`);
    ```

    ```javascript {output=true}
    Matrix For: A
    ┌───────────────────┬────┬────┐
    │      (index)      │ x  │ y  │
    ├───────────────────┼────┼────┤
    │  Applewood Park   │ 0  │ 0  │
    │ Orangewood School │ 10 │ 0  │
    │  Kiwitown Market  │ 1  │ 10 │
    │    The Millers    │ -5 │ 0  │
    │    The Romeros    │ 0  │ -5 │
    │     The Lees      │ 5  │ 5  │
    │    The Keitas     │ 5  │ 0  │
    │   The Lebedevs    │ 15 │ 5  │
    └───────────────────┴────┴────┘
     Matrix For: L
    ┌─────────┬─────────────┬─────────────┐
    │ (index) │     c0      │     c1      │
    ├─────────┼─────────────┼─────────────┤
    │   r0    │      0      │      0      │
    │   r1    │  0.4388266  │ 0.32979645  │
    │   r2    │ 0.22220216  │ -0.77861668 │
    │   r3    │ -0.2194133  │ -0.16489822 │
    │   r4    │ -0.08915975 │ 0.40579816  │
    │   r5    │ 0.30857305  │ -0.24089994 │
    │   r6    │  0.2194133  │ 0.16489822  │
    │   r7    │ 0.74739965  │ 0.08889651  │
    └─────────┴─────────────┴─────────────┘
     Matrix For: D
    ┌─────────┬────────────┬─────────────┐
    │ (index) │     c0     │     c1      │
    ├─────────┼────────────┼─────────────┤
    │   c0    │ 21.1115864 │      0      │
    │   c1    │     0      │ 11.41494282 │
    └─────────┴────────────┴─────────────┘
     Matrix For: R
    ┌─────────┬────────────┬─────────────┐
    │ (index) │     c0     │     c1      │
    ├─────────┼────────────┼─────────────┤
    │   r0    │ 0.92643256 │ 0.37646076  │
    │   r1    │ 0.37646076 │ -0.92643256 │
    └─────────┴────────────┴─────────────┘
    
    iterations: 20
    ```

</summary>

### Methods that describe a matrix

-- equals
-- determinant
-- isSquare, isLowerTriangular, isUpperTriangular, isOrthonormal, and isDiagonal
-- norm
-- nRow, nCol, nCell

### Static methods on the matrix class

-- logMany
-- repeat, zeroes, ones and identity
-- randomizer

### properties

-- cols
-- colNames
-- data
-- rows
-- rowNames







































































































































































































































































