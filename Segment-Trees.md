# Overview
![A basic segment tree](https://miro.medium.com/max/632/1*cQMJz0g083iVgP8Df4XfVQ.jpeg)

# Properties of segment trees
`n - number of vertices`

-   Height: `O(logn)`
-   Build: `O(n)`
-   Query: `O(logn)`
-   Memory: `O(n)`

# Features of implementation
-   Dynamic build operation, nodes constructs only if a query needs to retrieve the segment.
-   User defined `Merge` enabling user to construct segment trees of choice like sum, min, max segment tree.
-   User defined `Range` enabling user to define their own range types like integer, date etc.
-   User defined `SegmentData` enabling users to build the segment tree over any kind of data.

# Profiling
A segment tree over range of 1 to 10,000 will have:
-   `10,000` leaf nodes and `9,999` non-leaf nodes.
-   Each node size is `64 Bytes` in current implementation.
-   Total memory taken by segment tree will be `64 * 19,999 = 1,279,936 Bytes` or `1.22 MB`

# Todo(s)
-   Memory efficient implementation
-   Update operation
-   concurrent get/update/build operations
-   Range updates via Lazy propogation
-   Higher dimension
-   Preserving history - Persistence