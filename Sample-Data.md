To make learning **_FluentDB_** easy, various files prefixed as 'sampleData' are available in the 'dist' folder.  These provide sample data in various forms of memory.  

When working with **_FluentDB_**, you will probably work with the exports of sampleData.client.js and sampleData.server.js directly.  But the primary benefit of sampleData.idb.js and sampleData.mongo.js is their ability to easily reset their state.  After any such reset, you will work with IndexedDB and mongoDB via the dsGetters and dsConnectors available on **_FluentDB_**.  Although, of course, utilizing the objects directly is still possible and may be very useful for other purposes.

## sampleData.client.js

The client file forms the basis of all the rest.  To use it directly, simple import the default object:

    import sample from '../dist/sampleData.client.js'; 

It is simply a listing of sample datasets.  Two such datasets are excerpted below:

    export default {

        products: [
            { id: 123456, price: 5 },
            { id: 123457, price: 2 },
            { id: 123458, price: 1.5 },
            { id: 123459, price: 4 }
        ],        

        customers: [
            { id: 1, fullname: "Jane Doe" },
            { id: 2, fullname: "John Doe" }
        ],    

        // ...

    }

## sampleData.server.js 

The server file is simply the same but in cjs syntax so that it is are consumable in a 'require' statement as you would use in NodeJS.  

    let sample = require('../dist/sampleData.client.js');

## sampleData.idb.js 

This file exports a function that returns an opened IndexedDb promise that you can start working with.  It has the option to reset a given database to a refreshed state.

Import it as follows:

    import sampleIdb from '../dist/sampleData.idb.js';

It has three parameters.  

- <b>dbName:</b> The name of the database you wish to connect to
- <b>reset:</b> Either a boolean indicating whether you want to reset the database state, or an object of datasets which will reset the database state to having the passed object.  If 'true' is passed, then the database is reset to have the contents of sampleData.client.js.
- <b>keyPaths:</b> If reset is a object of datasets, then this is an object that shares the same keys as 'reset', but the values are strings indicating which columns are to server as the 'keyPath' property (basically the primary key).  If omitted, then 'id' is used, and if it's not present in the first row of any given dataset, then it is auto-incremented.

The following example creates an IndexedDb database called 'sampleData' and sets its contents to what is in sampleData.client.js.  It then outputs the store names to the console.
 
    sampleIdb('sampleData', true)
    .then(db => console.log(db.objectStoreNames));

The following example does the same, but now because 'sampleData' already exists, it does not need to be reset.

    sampleIdb('sampleData')
    .then(db => console.log(db.objectStoreNames));

The following example resets 'sampleData' with custom data. The keyField for table1 is set to 'a' and that of table2 is set to 'b'.  The version number of sampleData remains '1' because the reset dropped the database and then recreated it.

    let data = { 
        table1: [{ a: 'ay', b: 'bee' }, { a: 'eigh', b: 'bea' }],
        table2: [{ x: 'ex', y: 'why' }, { x: 'ecks', y: 'ooaye' }]
    };

    sampleIdb('sampleData', data, { table1: 'a', table2: 'x'})
    .then(db => console.log(db.objectStoreNames));

## sampleData.mongo.js

This file works similarly to sampleData.idb.js.  Of course, instead of just passing a database name, you pass a full url to a mongo database.  But you can reset to a default state or with custom data just as with IDB.  The main difference is that there is no third parameter to pass keyFields.

Import is as follows:

    let sampleMongo = require('../dist/sampleData.mongo.js'); 

The following example is extracted from server.js.  It shows how the server is set up to allow the user to reset the mongo instance via url routing.

    let http = require('http');
    let sampleMongo = require('./dist/sampleData.mongo.js'); 

    module.exports = http.createServer(async (request, response) => {

        switch (request.url) {
 
            case '/resetMongo':
                await sampleMongo('mongodb://localhost:27017/sampleData', true);
                response.writeHead(200, { 'Content-type': 'text/plain' });
                response.end('sampleData in MongoDB has been reset to its original state.');
                break;

            case '/resetMongoCustom':
                let data = { 
                    table1: [{ a: 'ay', b: 'bee' }, { a: 'eigh', b: 'bea' }],
                    table2: [{ x: 'ex', y: 'why' }, { x: 'ecks', y: 'ooaye' }]
                };
                await sampleMongo('mongodb://localhost:27017/sampleData', data);
                response.writeHead(200, { 'Content-type': 'text/plain' });
                response.end('sampleData in MongoDB has been reset with custom data.');
                break;

        }
  
    })
    .listen(8081);