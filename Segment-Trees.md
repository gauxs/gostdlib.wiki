# Properties of segment trees
`n - number of vertices`

-   Height: O(logn)
-   Build: O(n)
-   Query: O(logn)
-   Memory: O(n)

# Features of implementation
-   Dynamic build operation, nodes constructs only if a query needs to retrieve the segment.
-   User defined `Merge(), Range, SegmentData{}`.