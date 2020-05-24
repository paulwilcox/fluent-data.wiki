`toJsonString` outputs a dataset as JSON string.

`fromJson` instantiates a fluent-data dataset from JSON.

## Setup

Below, the fluent-data library is loaded into the variable `$$` and an array is created.  These are used by all examples in this page.

[javascript]: # (id=import)

    let $$ = require('./dist/fluent-data.server.js');
    
    let customers = [
        { id: 1, name: 'Alice' },
        { id: 2, name: 'Benny' },
        { id: 3, name: 'Cathy' }
    ];

[--]: # ()

## toJsonString

The example below manipulates customers and then converts it to JSON.  

[javascript]: # (log=true,setup=import)

    let json = 
        $$(customers)
        .map(c => ({...c, initial: c.name.substring(0,1)}))
        .toJsonString();

    console.log(json);

[--]: # ()

This results in:

[javascript]: # (output=true)

    {"data":[{"id":1,"name":"Alice","initial":"A"},{"id":2,"name":"Benny","initial":"B"},{"id":3,"name":"Cathy","initial":"C"}],"groupLevel":1}

[--]: # ()

## fromJson

This example takes a json string, instantiates a fluent-data object with it, then manipulates the data a bit.

[javascript]: # (log=true,setup=import)

    let json = `{
        "data":[
            {"id":1,"name":"Alice","initial":"A"},
            {"id":2,"name":"Benny","initial":"B"},
            {"id":3,"name":"Cathy","initial":"C"}
        ],
        "groupLevel":1
    }`;

    let results = 
        $$.fromJson(json)
        .filter(c => c.initial != 'C')
        .get();

    console.log(results);

[--]: # ()

This returns:

[javascript]: # (output=true)

    [
      { id: 1, name: 'Alice', initial: 'A' },
      { id: 2, name: 'Benny', initial: 'B' }
    ]

[--]: # ()

## Server and Client Communication

As can be imagined, the primary purpose of this is to get fluent-data instances to pass data to each other from client to server and back.

Imangine a JSON Sender:

    // _jsonSender.r.js
    async function serve(req, res) {

        let data = await sample();

        let json = 
            $$(data.customers)
            .toJson();

        res.writeHead(200, 'ok');
        res.end(json);

    }

It can be fetched and rebuilt on the client quite easily:

    let data = await 
        fetch('._/jsonSender.r.js')
        .then(resp => $$.fromJson(resp));

    let results = 
        data
        .filter(c => c.initial != 'c')
        .get();

Imagine a JSON reciever (this one just runs a test on the recieved data):

    // _jsonReciever.r.js
    async function serve(req, res) {

        let json = '';
        req.on('data', chunk => json += chunk);

        req.on('end', () => {
            let ds = $$.fromJson(json);
            let c = ds.sort(c => c.id).get();
            let result = c.length > 0 && c[0].id == 1;
            res.writeHead(200, 'ok');
            res.end(result.toString());
        });

    }

It can be posted to quite easily:

    return await 
        fetch('./_jsonReciever.r.js', { body: json, method: 'post' })
        .then(resp => resp.text()) 
        .then(result => {
            if (result !== 'true')
                throw `${prefix}: test did not pass on server.`;
        });



