A **_Connector_** is an object that connects to external data for read or write purposes.  Connectors for IndexedDB and MonboDB are built as static helper methods in FluentDB.  Connectors for other sources are likely to be built into the future.  

You can also create your own connector for a source.  Documentation on that will come in the near future. 

In the following guidance, be sure to mind your [Prerequisites](Prerequisites).

## Example: IndexedDB

In the case of IndexedDB, pass the database name as the parameter.  

    let connector = $$.idb(
        'orders', // objectStore name
        'SampleDB' // database name
    ); 

Call the connector's import method to get the data.  It is convenient to do this inside the constructor:

    let results = 
        $$({
            o: data.orders,
            c: await idbConnector.import(c => c)
        })
        .merge((c,o) => c.id == o.customer, 'both left')
        .get(c => c);

    console.log(result);

## Example: MongoDB

In the case of MongoDB, pass the url connection string:

    let connector = $$.mongo(
        'customers', // collection name
        'mongodb://localhost:27017/SampleDB' // url
    ); 

The rest is the same as IndexedDB.

