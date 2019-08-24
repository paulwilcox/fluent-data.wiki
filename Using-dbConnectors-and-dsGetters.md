A **_dbConnector_** is an object that helps **_FluentDB_** connect to an external database.  It works together with a **_dsGetter_**, which uses the dbConnector to retrieve data and in some cases even modify data for a dataset in an external database.

## Interacting with IndexedDB

**_FluentDB_** has a dbConnector and dsGetter for IndexedDB built into the core.  dbConnectors are instantiated by static methods in FluentDB.  In the case of IndexedDB, pass the database name as the parameter.  In the case of MongoDB, pass the url connection string.  Assuming FluentDB is imported as '$$' and the database names we're seeking to connect to are called 'sapleIdb' and 'sampleMongo', then:

    $$.idb('sampleIdb')

These should be called inside the FluentDB constructor.  Assign them as a value to a key just as you would a dataset.  In the case of sampleIdb:

    $$({
        sam: $$.idb('sampleIdb')
    });

The key used then becomes the connection alias when trying to fetch data from a dataset.  And doing this is easy.  Simply call a function that has the dsConnector alias as a parameter, and returns a string of the dataset name ('objectStore') you wish to interact with.  Assign this to a key in the constructor:

    $$({
        sam: $$.idb('sampleIdb'),
        o: sam => 'customers'
    });

Now you can interact with dataset 'o' in the same way you would if the dataset were a regular dataset.  Below is a sample of such an interaction from the 'sampleIdb' database that is constructed from then FluentDB.sample.client.js library:

    import { sampleIdb } from "../dist/FluentDB.sample.client.js"; 
    import $$ from "../dist/FluentDB.client.next.js";

    let result = 
        $$({
            sam: $$.idb('sampleIdb'),
            o: sam => 'orders'
        })
        .filter(o => o.customer == 1)
        .map(o => ({ 
            id: o.id, 
            customer: o.customer, 
            product: o.product,
            rating: o.rating 
        }))
        .group(o => o.rating <= 10)
        .reduce(o => ({ avgRating: $$.avg(o.rating) }))
        .execute(o => o);

    console.log(result);

The only observable difference is that 'result' is now a `Promise` returning an array, when otherwise it would have been a regular array.

## Interacting with MongoDB

**_FluentDB_** also has a dbConnector and dsGetter for MongoDB built into the core.  As with 'sampleIdb', there is a library built to help set up a sample mongo database: FluentDB.sampleMongo.js.  In the following code, a function is created called _getJson_ which, after giving the option to rebuild the sample mongo database, interacts with mongo in the same way we previously interacted with IndexedDB.  After execution, we take the results and convert them to JSON, in preparation for consumption by the client.

    // server-side file

    let sampleMongo = require('../dist/FluentDB.sampleMongo.js');
    let $$ = require('../dist/FluentDB.server.next.js');

    module.exports.getJson = async function (resetMongo) {

        if (resetMongo)
            await sampleMongo('mongodb://localhost:27017/sampleMongo', true);

        return $$({
            sam: $$.mongo('mongodb://localhost:27017/sampleMongo'),
            o: sam => 'orders'
        })
        .filter(o => o.customer == 1)
        .map(o => ({ 
            id: o.id, 
            customer: o.customer, 
            product: o.product,
            rating: o.rating 
        }))
        .group(o => o.rating <= 10)
        .reduce(o => ({ avgRating: $$.avg(o.rating) }))
        .execute(o => o)
        .then(db => JSON.stringify(db));

    }

In the source code, the server is started and routing is handled (primitively) in server.js.  The _getJson_ function we created is utilized to create the response when '/scratch' is called in the url:

    // server-start file

    let http = require('http');
    let fs = require('fs');
    let scratch = require('./example/server.scratch.js');

    http.createServer(function (request, response) {

        ... 

        else if (request.url == '/scratch') {
            response.writeHead(200, { 'Content-Type': 'application/json' });
            scratch.getJson().then(json => response.end(json)).catch(e => console.log(e));
        }

        ...

    }).listen(8081);

    console.log('Server running at http://127.0.0.1:8081/');

This can then be fetched from the client.  In the source code, this is done in 'server.index.html', but 'server' here just means that the code relates to a server-side use of FluentDB.  But this file is client-side code:

    // client-side file:

    <script type='module'>

        fetch('scratch')
        .then(response => response.json())
        .then(json => console.log(json))
        .catch(e => console.log({e}));

    </script>

## Creating your own dsConnector and dsGetter

**_FluentDB_** is built with the possibility of creating custom dbConnectors and dsGetters in mind.  Let's rebuild the Mongo connector, but with a custom object, just to see how the process works.  

We will first need the _MongoClient_ and **_FluentDB_**.

    let MongoClient = require('mongodb').MongoClient;
    let $$ = require('../dist/FluentDB.server.next.js');

Within FluentDB, there is a **_dbConnector_** class.  Create a class called 'connector' that extends _dbConnector_.  In the constructor, allow passage of the mongo url, call 'super' to execute what's required to construct the base _dbConnector_ class, and then use the url to connect to MongoDB.  Store this connection into a variable on the instance (in this case 'client').  

Then create the required **_dsGetter_** method.  This accepts the name of a collection (i.e. a dataset or table) as a parameter, and it returns an instance of 'getter', which will be created momentarially, and which accepts the collection name and the connection.

    class connector extends $$.dbConnector {

        constructor (url) {
            super();
            this.client = MongoClient.connect(url, { useNewUrlParser: true });
        }

        dsGetter(collectionName) {
            return new getter(collectionName, this.client);
        }

    } 

Next, create a _getter_ class, which will extend **_FluentDB.dsGetter_**.  Call 'super' to execute the base class constructor.  then store the _collectionName_ and _connector_ parameters so that the class methods can access them.  Finally (as far as the constructor goes), create an empty property 'filterFunc'.  

Two methods are required for any class extending _dsGetter_: **_filter_** and **_map_**.  You can implement them as you wish, but notice below that _filter_ never communicates with _MongoDB_.  Rather, it simply accepts a function (preferrably a lambda) as a parameter and stores it into the 'filterFunc' property on the instance.  If the method is called again, the filter rule is simply added atop what exists.

Only in **_map_** do we finally reach out to _MongoDB_.  When we do, we make use of the mapping function passed in to the _map_ method, but we also make use of any previously stored filters.  This is so that mapping and filtering happens simultaneously.  

    class getter extends $$.dsGetter {

        constructor (collectionName, connector) {
            super();
            this.collectionName = collectionName;
            this.connector = connector;
            this.filterFunc;
        }

        filter(filterFunc) {

            if (!this.filterFunc) 
                this.filterFunc = filterFunc;
            else 
                this.filterFunc = this.filterFunc && filterFunc;

            return this;

        }

        map(mapFunc) {
                
            return this.connector
                .then(async client => {
                    
                    let db = client.db();
                    let filterFunc = this.filterFunc || (x => true);
                        
                    let results = [];

                    await db.collection(this.collectionName)
                        .find()
                        .forEach(record => {
                            if (filterFunc(record))
                                results.push(mapFunc(record));
                        });

                    client.close(); 
                    
                    return results;

                });

        }

    } 

We can then export our work.  We only need to export the connector.  Below it is exported as wrapped inside a function that calls the constructor.  It is placed inside 'customConnector.js'.

    // customConnector.js

    module.exports = function (url) { return new connector(url) };

We can now import this file and build our query just as we did earlier, but this time using our custom object:

    let sampleMongo = require('../dist/FluentDB.sampleMongo.js');
    let $$ = require('../dist/FluentDB.server.next.js');
    let customConnector = require('./customConnector.js');

    module.exports.getJson = async function (resetMongo) {

        if (resetMongo)
            await sampleMongo('mongodb://localhost:27017/sampleMongo', true);

        return $$({
                sam: customConnector('mongodb://localhost:27017/sampleMongo'),
                o: sam => 'orders'
            })
            .filter(o => o.customer == 1)
            .map(o => ({ 
                id: o.id, 
                customer: o.customer, 
                product: o.product,
                rating: o.rating 
            }))
            .group(o => o.rating <= 10)
            .reduce(o => ({ avgRating: $$.avg(o.rating) }))
            .execute(o => o)
            .then(db => JSON.stringify(db));

    }
