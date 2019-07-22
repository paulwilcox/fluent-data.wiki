## Introduction

**_merge_** causes a change in a target table's data based on records from a source table.  It has three parameters:

* <b>operation:</b> _The type of merge to conduct_
* <b>targetIdentityKey:</b> _A function that determines what constitutes the identity, or 'key', for a target row_
* <b>sourceIdentityKey:</b> _A function that determines what constitutes the identity for a source row_

The syntax looks like this:

    FluentDBObject.merge(
        'operation', 
        targetStore => targetStore.key, 
        sourceStore => sourceStore.key
    );

The following operations are supported:

* <b>Insert:</b> _Append the source record to the target dataset when no match is found in the target_
* <b>Update:</b> _Replace the target record with the matching source record (at this time, whole record replacement occurs)_
* <b>Delete:</b> _Remove the target record when a match is found in the source_
* <b>Upsert:</b> _Logic of insert and update combined_
* <b>Full:</b> _Upsert, and also delete the target record if not found in the source_

For the rare instance in which the above operations will not cover a need, a four-item boolean array can also be passed to the operation parameter.  It works as follows:

* <b>Position 0:</b> _Update if matched_
* <b>Position 1:</b> _Delete if matched_
* <b>Position 2:</b> _Insert if no target_
* <b>Position 3:</b> _Delete if no source_

## Example: merging into a FluentDB dataset

The following example loads the 'customers', 'potentialCustomers', and 'shoplifters' sample datasets into a new **_FluentDB_** instance and names them 'c', 'pc', and 's', respectively.  It then upserts the contents of pc into c wherever they match on the 'id' property.  It then deletes any contents found in c that exist in s, again based on the 'id' property.  Upon execution, the contents of 'c' are selected, which now includes the records from 'potentialCustomers' and excludes any 'shoplifters'.  

    import { sample } from "../dist/FluentDB.sample.client.js";
    import $$ from "../dist/FluentDB.client.next.js";

    let merged = 
        $$({
            c: sample.customers, 
            pc: sample.potentialCustomers,
            s: sample.shoplifters
        })
        .merge('upsert', c => c.id, pc => pc.id)
        .merge('delete', c => c.id, s => s.id)
        .execute(c => c);
      
    console.log(merged);

## Example: merging into an external dataset

Consider the following function that logs the output of an IndexedDB object store:

    // Just for testing, probably best to write in
    // some 'onerror' functions in any real version.
    function logIdbStore (database, storeName) { 
        window.indexedDB.open(database).onsuccess = event => 
        event.target.result
            .transaction(storeName)
            .objectStore(storeName).getAll().onsuccess = event => 
                console.log(event.target.result);
    }

The following example does the same as the first example, except that the 'customers' dataset, which is the target of the merge, is an IndexedDB objectStore.  logIdbStore is used to show the state of 'customers' before and after merge.

    logIdbStore('sample', 'customers');

    $$({
        sam: $$.idb('sample'),
        c: sam => 'customers', 
        pc: sample.potentialCustomers,
        s: sample.shoplifters
    })
    .merge('upsert', c => c.id, pc => pc.id)
    .merge('delete', c => c.id, s => s.id)
    .execute();

    logIdbStore('sample', 'customers');

## Example: Merging using custom operation

The following example loads the 'customers', 'potentialCustomers', into a new **_FluentDB_** instance as 'c' and 'pc'.  It then updates pc into c wherever they match on the 'id' property, and deletes any row in c not matched by pc.  Upon execution, the contents of 'c' are selected.  

    import { sample } from "../dist/FluentDB.sample.client.js";
    import $$ from "../dist/FluentDB.client.next.js";

    let merged = 
        $$({ c: sample.customers, pc: sample.potentialCustomers })
        .merge([true, false, false, true], c => c.id, pc => pc.id)
        .execute(c => c);
      
    console.log(merged);