A **_dbConnector_** is an object that helps **_FluentDB_** connect to an external database.  It works together with a **_dsGetter_**, which uses the **_dbConnector_** to retrieve data and in some cases even modify data for a dataset in an external database.

## Built-in dbConnectors

**_FluentDB_** has dbConnectors and dsGetters for IndexedDB and MonboDB built into the core.  