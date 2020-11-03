As time passes, fluent-data will have reducers that can do more kinds of statistics.  Presently, fluent-data can 
perform a standard deviation, correlation, and a multivariate linear regression:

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
            regress: $$.regress(
                'cases, distance', 'time', 
                {ci: 0.95, maxDigits: 4}
            )
        })
        .get();
        

[--]: # ()

This results in:

[javascript]: # (setup=base,log=true)

    console.log(results);

[--]: # ()

[javascript]: # (output=true)

    {
      std: 1.8973665961010275,
      cor: 0.8698760132309848,
      regress: {
        data: dataset { data: [Array], groupLevel: 1 },
        coefficients: [ [Object], [Object], [Object] ],
        model: {
          rSquared: 0.7568,
          rSquaredAdj: 0.5947,
          F: 4.6684,
          pVal: 0.1199,
          breuchPagan: 5.4282,
          breuchPaganPval: 0.0663
        }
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

    { name: intercept, value: 8.5656, stdErr: 2.092, t: 4.0945, df: 3, pVal: 0.0263, ci: [1.908, 15.2232]}
    { name: cases, value: 1.1965, stdErr: 0.436, t: 2.7444, df: 3, pVal: 0.0711, ci: [-0.191, 2.584]}
    { name: distance, value: -0.0002, stdErr: 0.0049, t: -0.0415, df: 3, pVal: 0.9695, ci: [-0.0157, 0.0153]}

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


