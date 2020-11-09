As time passes, fluent-data will have reducers that can do more kinds of statistics.  Presently, fluent-data can 
perform a standard deviation, correlation, covariance and/or correlation matrix, and a multivariate linear regression:

## Setup

Consider the followinng small dataset.

[javascript]: # (id=base,log=true)

    let $$ = require('./dist/fluent-data.server.js');

    let data = [
        { cases: 7, distance: 560, time: 16.68 },
        { cases: 3, distance: 220, time: 11.50 },
        { cases: 3, distance: 340, time: 12.03 },
        { cases: 4, distance: 80, time: 14.88 },
        { cases: 6, distance: 150, time: 13.75 },
        { cases: 7, distance: 330, time: 18.11 }
    ];

    let results =
        $$(data)
        .reduce({
            std: $$.std(row => row.cases, true),
            cor: $$.cor(row => [row.cases, row.time]),
            cor2: $$.cor(row => [row.cases, row.time], { tails: 2 }),
            covMatrix: $$.covMatrix('cases, distance, time'),
            covMatrixPop: $$.covMatrix(row => [row.cases, row.distance, row.time], false),
            corMatrix: $$.corMatrix('cases, distance, time'),
            regress: $$.regress('cases, distance', 'time', {ci: 0.95, maxDigits: 4})
        })
        .get();

[--]: # ()

## Basic Statistics

A few basic statistics are available.  Note that the correlation reducer allows you to pass options.
One option is 'tails'.  If this option is omitted, a scalar correlation is returned ('cor').  If it
is included and the value is 1 or 2, then a p-value and other associated statistics are included 
('cor2').

[javascript]: # (setup=base,log=true)

    console.log({
        std: results.std, 
        cor: results.cor, 
        cor2: results.cor2
    });

[--]: # ()

[javascript]: # (output=true)

    {
      std: 1.8973665961010275,
      cor: 0.8698760132309848,
      cor2: {
        cor: 0.8698760132309848,
        pVal: 0.024296731835766527,
        n: 6,
        df: 4,
        t: 3.5269740584270273
      }
    }

[--]: # ()

## Covariance and Correlation Matricies

Covariance and correlation matrix reducers are available.  Pass comma separated property 
names or a function returning an array.  For a covariance matrix, the default is to 
output sample covariances, but set the second parameter ('isSample') to 'false' to output 
population results.  This parameter is not necessry for a correlation matrix because the
results are the same whether it be sample or population (but of course your interperetation 
is different).

[javascript]: # (setup=base,log=true)

    console.log({
        covMatrix: results.covMatrix,
        covMatrixPop: results.covMatrixPop,
        corMatrix: results.corMatrix
    });

[--]: # ()

This results in three matricies:

[javascript]: # (output=true)

    {
      covMatrix: matrix {
        colNames: [ 'cases', 'distance', 'time' ],
        rowNames: [ 'cases', 'distance', 'time' ],
        data: [ [Array], [Array], [Array] ]
      },
      covMatrixPop: matrix {
        colNames: null,
        rowNames: null,
        data: [ [Array], [Array], [Array] ]
      },
      corMatrix: matrix {
        colNames: [ 'cases', 'distance', 'time' ],
        rowNames: [ 'cases', 'distance', 'time' ],
        data: [ [Array], [Array], [Array] ]
      }
    }

[--]: # ()

Looking deeper at the data in each:

[javascript]: # (setup=base,log=true)

    console.log({
        covMatrix: results.covMatrix.round(5).data,
        covMatrixProp: results.covMatrixPop.round(5).data,
        corMatrix: results.corMatrix.round(5).data
    });

[--]: # ()

[javascript]: # (output=true)

    {
      covMatrix: [
        [ 3.6, 146, 4.278 ],
        [ 146, 29000, 168.84 ],
        [ 4.278, 168.84, 6.71838 ]
      ],
      covMatrixProp: [
        [ 3, 121.66667, 3.565 ],
        [ 121.66667, 24166.66667, 140.7 ],
        [ 3.565, 140.7, 5.59865 ]
      ],
      corMatrix: [
        [ 1, 0.45186, 0.86988 ],
        [ 0.45186, 1, 0.38251 ],
        [ 0.86988, 0.38251, 1 ]
      ]
    }

[--]: # ()

## Multivariate Linear Regression

To run a regression, pass a comma-separated string of property names for the independent variables,
the property name for the dependent variable, and optionally pass some options.  The options include
'ci', which is the confiedende interval levels desired in the output (if omitted, functions are ouotput 
that expect confidence levels as inputs), and 'maxDigits', which simply rounds output numbers in the
output.

[javascript]: # (setup=base,log=true)

    console.log(results.regress);

[--]: # ()

This results in:

[javascript]: # (output=true)

    {
      data: dataset {
        data: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
        groupLevel: 1
      },
      coefficients: [
        {
          name: 'intercept',
          value: 8.5656,
          stdErr: [Array],
          t: 4.0945,
          df: 3,
          pVal: 0.0263,
          ci: [Array]
        },
        {
          name: 'cases',
          value: 1.1965,
          stdErr: [Array],
          t: 2.7444,
          df: 3,
          pVal: 0.0711,
          ci: [Array]
        },
        {
          name: 'distance',
          value: -0.0002,
          stdErr: [Array],
          t: -0.0415,
          df: 3,
          pVal: 0.9695,
          ci: [Array]
        }
      ],
      model: {
        rSquared: 0.7568,
        rSquaredAdj: 0.5947,
        F: 4.6684,
        pVal: 0.1199,
        breuchPagan: 5.4282,
        breuchPaganPval: 0.0663
      }
    }

[--]: # ()

*The breuchPagan properties represent tests of uniformity of variance.*

Looking deeper into the regression coefficients:

[javascript]: # (setup=base,log=true)

    for(let row of results.regress.coefficients)
        console.log(JSON.stringify(row).replace(/"/g, '').replace(/(:|\{|,)/g, '$1 '));

[--]: # ()

[javascript]: # (output=true)

    { name: intercept, value: 8.5656, stdErr: [2.092], t: 4.0945, df: 3, pVal: 0.0263, ci: [1.908, 15.2232]}
    { name: cases, value: 1.1965, stdErr: [0.436], t: 2.7444, df: 3, pVal: 0.0711, ci: [-0.191, 2.584]}
    { name: distance, value: -0.0002, stdErr: [0.0049], t: -0.0415, df: 3, pVal: 0.9695, ci: [-0.0157, 0.0153]}

[--]: # ()

Looking deeper into the regression data you will notice that the input dataset is returned, but 
with estimates and residuals attached:

[javascript]: # (setup=base,log=true)

    for(let row of results.regress.data)
        console.log(JSON.stringify(row).replace(/"/g, '').replace(/(:|\{|,)/g, '$1 '));

[--]: # ()

[javascript]: # (output=true)

    { cases: 7, distance: 560, time: 16.68, estimate: 16.8282, actual: 16.68, residual: -0.1482}
    { cases: 3, distance: 220, time: 11.5, estimate: 12.1107, actual: 11.5, residual: -0.6107}
    { cases: 3, distance: 340, time: 12.03, estimate: 12.0865, actual: 12.03, residual: -0.0565}
    { cases: 4, distance: 80, time: 14.88, estimate: 13.3355, actual: 14.88, residual: 1.5445}
    { cases: 6, distance: 150, time: 13.75, estimate: 15.7144, actual: 13.75, residual: -1.9644}
    { cases: 7, distance: 330, time: 18.11, estimate: 16.8746, actual: 18.11, residual: 1.2354}

[--]: # ()




