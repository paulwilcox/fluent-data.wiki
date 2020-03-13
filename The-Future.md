### Before Version 1 Release

  - Create join method that is a training wheels for merge, where the first keyword is 'both', and the user passes in the second keyword.
  - More powerful parsing of logic in the merge method, if possible.
  - Maybe more rigourous performance testing.
  - Consider extracting distinct from merge and into its own method.
  - Consider adding .with() to connectors if feasible.
  - Consider deleting connector.js
  - Get test code to point to src, not dist
  - Document the mergeMethod enum, and the change from distinct to method parameter in merge.
  - Implement distinct as a stand alone function.
  - Give option in 'reduce' that, if result would be a one-item array, that it stays as an array instead of converting to an object.
  - Implement ungroup.  The difficulty is ungrouping from the inside out.
  - Give one more look into deferred execution.

  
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


