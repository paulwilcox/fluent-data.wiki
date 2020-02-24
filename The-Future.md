### Before Version 1 Release

  - Return dataset class when array passed to FluentDB constructor.  From there, it's like linq and not a databaes anymore.  Describe in documentation.
  - Create join method that is a training wheels for merge, where the first keyword is 'both', and the user passes in the second keyword.
  - Parsing for inequalities in matching logic for merge
  - Loop join and hybrid joining in merge when hash not possible
  - Merge distinct performance testing.
  - When more than one table is printed, paging controls in resulting tables are a problem.  And also consider just extracting visualizations into their own library entirely.  I may have to create a '.withDataset()' method so that such a library can be used in intermediate commands.
  
### Nice to have for the core but lower priority

  - Allow join to work against grouped data.
  - Allow keyword in merge matchingLogic to match on full equality
  - Report performance-testing in wiki.

### Possible Directions for Companion Libraries

  - **_Statistics_**: Special aggregations for statistical use.
  - **_Math_**: Special datasets that allow matrix operations, linear algebra, and the like.
  - **_Dimensions_**: working with multi-dimensional data.
  - **_GraphTheory_**: Graph-theoretical operations
  - **_UserFocus_**: Graphing capabilities and user interfaces that tie well to _FluentDB_.
  - **_TrueDB_**: Indexing, cascading, query hints, and other features expected of a relational database.  Maybe an ORM.
  _ **_InfiniteSets_**: Allowing representation for infinite sets (datasets with records allowing for properties representing ranges, and operations on such sets)


