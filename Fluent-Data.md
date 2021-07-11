[Home](Home)
<hr/>

The default export of the `fluent-data` library is a function accepting an iterable
object as input (such as an array) and returning a `dataset`.  This function also 
has properties defined on it.  This page describes those properties.

## Setup

Below, the fluent-data library is loaded into the variable `$$`.  This variable is 
used by the examples in this page.  

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');

[--]: # ()

## Functionality described elsewhere

The following functionality has other dedicated pages and so will not be described here:

- [fluent-data()](Dataset#Construction): Creates a new dataset from an iterable.
- [fluent-data.dataset](Dataset#Construction): Creates a new dataset from an iterable.
- [fluent-data.matrix](Matrix#Construction): Creates a new matrix from an iterable.
- [Built-In Reducers](Built-In Reducers): Aids in `fluent-data.reducers`.

## Special Functionality

<details>
<summary>round</summary>

Rounds a number or an object with numbers in it to the nearest multiple.  

Parameters: 

- **term:** The number of object with containing numbers to be rounded.
- **multiple:** The multiple to round the term towards.

Example:

The examples below shows the use of `round` to round a primitive number to the nearest 
1/4th, and to round an object of numbers to the nearest 1/1000th place.

[javascript]: # (log=true,setup=import)

    let primitive = 123.321;
    let complex = { a: 123.456789, b: 'bee', c: 98.765432}
    
    console.log(  $$.round(primitive, 0.25)  );
    console.log(  $$.round(complex, 1e-3)    )

[--]: # ()

[javascript]: # (output=true)

    123.25
    { a: 123.457, b: 'bee', c: 98.765 }

[--]: # ()

</details>

<details>
<summary>roundToDigits</summary>

Rounds a number or an object with numbers to a specified number of digits.  

Parameters: 

- **term:** The number of object with containing numbers to be rounded.
- **digits:** The number of digits to round to.

Example:

The examples below shows the use of `roundToDigits` to round a primitive 
number to the nearest 1/10th, and to round an object of numbers to the 
nearest 1/1000th place.

[javascript]: # (log=true,setup=import)

    let primitive = 123.321;
    let complex = { a: 123.456789, b: 'bee', c: 98.765432}
    
    console.log(  $$.roundToDigits(primitive, 1)  );
    console.log(  $$.roundToDigits(complex, 3)    )

[--]: # ()

[javascript]: # (output=true)

    123.3
    { a: 123.457, b: 'bee', c: 98.765 }

[--]: # ()

</details>

<details>
<summary>random</summary>

Creates a random number between two other numbers.  

Parameters:

- **min:** The random number should be this number or higher.
- **max:** The random number should be this number or lower.
- **integers:** Boolean (default = false).  If true, output an integer.

Example:

The example below pumps an array with random numbers between -7 and 2.

[javascript]: # (log=true,setup=import)

    let house = [];
    for(let i = 0; i < 6; i++) 
        house.push($$.random(-7,2));
    console.log(house);

[--]: # ()

[javascript]: # (output=true)

    [
      -6.127433011982027,
      1.5735856582712628,
      1.0212609210743064,
      0.7276864265995364,
      -4.382298692037353,
      0.8959399434878046
    ]

[--]: # ()

</details>

## Undocumented Functionality

Fluent-data has a few properties defined on it that are not here documented, but
may proved useful to the user.  To learn more about the procedures, review general.js
in the source code.

- **tableToString:** Takes an array of objects and stringifies it into something loggable.
- **gamma:** The mathematical gamma function.
- **gammaLogged:** Outputs a logged gamma in order to deal with very large numbers.
- **incGamma:** The incomplete gamma function.
- **incGammaLower:** The incomplete lower gamma function.
- **beta:** The mathematical beta function.
- **incBeta:** The incomplete beta function.
- **invIncBeta:** The inverse incomplete beta function.
- **chiCdf:** The chi-square cumulative distribution function.
- **Fcdf:** The F cumulative distribution function
- **Fquantile:** Get Fisher's F critical value from probability (may need to be renamed)
- **studentsTcdf:** Student's-T cumulative distribution function
- **studentsTfromCor:** Get Students-T critical value from correlation
- **studentsTquantile:** Get Student's-T critical value from probability (may need to be renamed)























