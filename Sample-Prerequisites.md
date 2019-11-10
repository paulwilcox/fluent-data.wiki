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

The samples in this wiki work with the same set of data.  It is the SampleDB package which you can retrieve from NPM:

    npm install sampledb --save-dev

There are four .js files you can use.  All have the same data, just in different form:

    // client
    import sample from './node_modules/sampledb/dist/sampledb.client.js'; 
    import sampleIdb from './node_modules/sampledb/dist/sampledb.idb.js';

    // server
    let sample = require('sampledb'); // or require('./node_modules/sampledb/dist/sampledb.server.js');
    let sampleMongo = require('./node_modules/sampledb/dist/sampledb.mongo.js');

To learn more about working with sample data, visit the [github](https://github.com/paulwilcox/SampleDB) page.
