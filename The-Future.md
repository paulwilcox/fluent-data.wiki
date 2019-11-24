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
  - **_TrueDB_**: Indexing, cascading, query hints, and other features expected of a relational database.  Maybe an ORM.
  _ **_InfiniteSets_**: Allowing representation for infinite sets (datasets with records allowing for properties representing ranges, and operations on such sets)

### Known Bugs

  - When more than one table is printed, paging controls in resulting tables are a problem

### Before Version 1 Release

  - Document 'catch'
  - Seperate logic in 'print' to create 'printExternal' function
  - Update markdown for mergeExternal and printExternal
  - Do performance-testing and report in wiki.
  - Maybe change parameter order for print and parameter syntax for merge and mergeExternal

