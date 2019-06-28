The use of **_map_** and the use of **_execute_** with a parameter have similar effects.  Consider the following **_FluentDB_**:

`    
    import { sample } from '../dist/FluentDB.sample.client.js';
    import $$ from '../dist/FluentDB.client.next.js';

    let db = $$({ o: sample.orders });
`

If we desired a mapping of the properties of 'o', we could set a mapping directive on the 'o' dataset, and then return the 'o' dataset upon execution:

`
        let oMap = db.map(o => ({
            customer: o.customer,
            rating: o.rating,
            flag: o.rating < 10 ? 'bad' : o.rating < 50 ? 'okay' : 'good'
        }))
        .execute(o => o);

    console.log(oMap);
` 

But, equivalently, we could also just place the mapping directive into the **_execute_** function.

`
        let oMap = db.execute(o => ({
            customer: o.customer,
            rating: o.rating,
            flag: o.rating < 10 ? 'bad' : o.rating < 50 ? 'okay' : 'good'
        }));

    console.log(oMap);
`

The advantage of the latter approach is code simplicity.  Use **_execute_** when your mapping function comes at the end of the line of all commands, and you desire the mapped data as the output, as opposed to the entire **_FluentDB_** database.  

Otherwise, if the mapping logic is part of the throughput, or when you desire to return the entire **_FluentDB_**, use **_map_**. 