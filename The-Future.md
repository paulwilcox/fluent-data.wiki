### Desired Features for the Core

  - Allow join to work against grouped data.
  - Add 'exists' and 'not exists' to join operations as a semi and anti-semi-joins
  - Add set-theoretical operations such as 'union', 'intersect', 'except'.

### Possible Directions for Companion Libraries

  - **_Statistics_**: Special aggregations for statistical use.
  - **_Math_**: Special datasets that allow matrix operations, linear algebra, and the like.
  - **_Dimensions_**: working with multi-dimensional data.
  - **_GraphTheory_**: Graph-theoretical operations
  - **_UserFocus_**: Graphing capabilities and user interfaces that tie well to _FluentDB_.
  - **_FullDB_**: Indexing, cascading, query hints, and other features expected of a relational database.  Maybe an ORM.

### Known Bugs

  - When more than one table is printed, paging controls in resulting tables are a problem
  - SampleIdb creates a database called 'sample', but a lot of the examples expect 'sampleIdb'.

### Before Version 1 Release

  - Document 'catch'
  - Seperate logic in 'print' to create 'printExternal' function
  - Update markdown for mergeExternal and printExternal
  - Update markdown for home page to make shorter, especially since much is now caught in 'prerequisites' 
  - Update markdown for home to use 'customer' related tables and not 'student' tables
  - Do performance-testing and report in wiki.
  - Maybe change parameter order for print and parameter syntax for merge and mergeExternal

