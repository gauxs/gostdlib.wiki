# Properties of segment trees
`n - number of vertices`

-   Height: O(logn)
-   Build: O(n)
-   Query: O(logn)
-   Memory: O(n)

# Features of implementation
-   Dynamic build operation, nodes constructs only if a query needs to retrieve the segment.
-   User defined `Merge` enabling user to construct segment trees of choice like sum, min, max segment tree.
-   User defined `Range` enabling user to define their own range types like integer, date etc.
-   User defined `SegmentData` enabling users to build the segment tree over any kind of data.

# Higher dimensions

# Preserving history - Persistence

# Possible queries
1.   `Finding the k-th smallest number in a range`