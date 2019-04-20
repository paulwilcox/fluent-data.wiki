## Instantiation

The oneQuery class can be instantiated in the following ways:

    new oneQuery(objectOfSources)
    $$(objectOfSources)

For instance, 

    $$({
        st: datasets.students,
        sc: datasets.scores
    })

The oneQuery instance will now load the datasets for *students* and *scores* into *st* and *sc*, respectively.  All future operations within oneQuery will make reference to these new aliases, unless an operation modifies or deletes a store alias. 

### Persisted Databases 

*> Presently, only 'idb' is supported as a persistence type.*

If you want to load from an objectStore in IndexedDb:

    $$({
        db: someSampleDatabase,  // e.g., an IdbPromise 
        ds: db => 'someDatasetName' // e.g., the name of an objectStore in the IdbPromsie   
    })

Note that 'ds' has an arrow function with parameter 'db'.  This matches the 'db' property defined above it.  The name of the parameter is how oneQuery knows which database the dataset in 'ds' comes from.