### Before Version 1 Release

  - Create join method that is a training wheels for merge, where the first
    keyword is 'both', and the user passes in the second keyword.
  - Reworking of the wiki
     * include single character keywords
     * include description of stack and thob and returning arrays in function
  - Review TODOs

### Nice to have for the core but lower priority

  - Report performance-testing in wiki.
  - More powerful parsing of logic in the merge method, if possible.
  - Commenting and changing variable names in reduce
  - Implement a reduce that doesn't return one record, such as a factor or cluster
    analysis, just to show the concept.
  - Can reusable iterable functions be gotten, instead of the iterators
    directly?

### Possible Directions for Companion Libraries

  - **_Statistics_**: Special aggregations for statistical use.
  - **_Math_**: Special datasets that allow matrix operations, linear algebra, and the like.
  - **_Dimensions_**: working with multi-dimensional data.
  - **_GraphTheory_**: Graph-theoretical operations
  - **_UserFocus_**: Graphing capabilities and user interfaces that tie well to _FluentDB_.
  - **_TrueDB_**: Indexing, cascading, query hints, and other features expected of a relational database.  Maybe an ORM.
  _ **_InfiniteSets_**: Allowing representation for infinite sets (datasets with records allowing for properties representing ranges, and operations on such sets)


