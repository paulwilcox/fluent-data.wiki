## Installing and Importing FluentDB

You can import `FluentDB` as anything you like.  However, in all samples in this wiki, it is imported as `$$`.  In the project example files, these are imported from the client and server files in /dist.

    import $$ from '../dist/FluentDB.client.js';
    let $$ = require('../dist/FluentDB.server.js');

But you will probably be working with it as a third party tool:

    npm install FluentDB 

And so you'll likely be working with them like this:

    import $$ from './node_modules/FluentDB/dist/FluentDB.client.js';
    let $$ = require('FluentDB');

## Getting Sample Data

Follow the instructions on the [SampleDB](https://github.com/paulwilcox/SampleDB) github page.  But if you really, really don't want to visit that page, a quick version follows.

In the console, do:

    npm install sampledb --save-dev

And, as needed in any .html or .js file, do:

    // client
    import sample from './node_modules/sampledb/dist/sampledb.client.js'; 
    import sampleIdb from './node_modules/sampledb/dist/sampledb.idb.js';

    // server
    let sample = require('sampledb'); // or require('./node_modules/sampledb/dist/sampledb.server.js');
    let sampleMongo = require('./node_modules/sampledb/dist/sampledb.mongo.js');

The default exports of sampledb.client.js and sampledb.server.js can be used as is.  They're simple javascript objects, so just start using them.  

For IndexedDB, a quick start that resets all data looks like this:

    sampleIdb('SampleDB', true, true)
    .then(db => 
        console.log([...db.objectStoreNames]) // or whatever
    );

For MongoDB, it looks like this:

    sampleMongo('mongodb://localhost:27017/SampleDB', true, true)
    .then(db =>
        console.log(db.getCollectionNames()) // or whatever
    );

To know the actual contents of the sample data, visit the github website referenced above, or just 

    console.log(sample);