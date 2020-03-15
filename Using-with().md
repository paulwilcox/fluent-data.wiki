
## Introduction

**_with_** allows you to work with a full **_FluentDB_** dataset while returning control to the FluentDB instance upon completion.  This allows you to keep the fluent process going when you need to do something with a dataset that does not involve a built-in operation.  Unlike most other methods, the parameter in `with` represents a full dataset, not a row within the dataset.

## Example: Logging a dataset to the console

The following example uses `with` to log orders to the console, but then continues with other operations on the orders dataset.

    $$({o: sample.orders})
    .filter(o => o.customer == 2)
    .with(o => console.log(o)) // logs o before manipulation with 'get'
    .get(o => ({
        customer: o.customer, 
        rating: o.rating
    }));
