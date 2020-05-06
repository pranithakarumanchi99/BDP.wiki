# **What are GraphFrames?**
GraphFrames support general graph processing, similar to Apache Spark’s GraphX library. However, GraphFrames are built on top of Spark DataFrames, resulting in some key advantages:

Python, Java & Scala APIs: GraphFrames provide uniform APIs for all 3 languages. For the first time, all algorithms in GraphX are available from Python & Java.
Powerful queries: GraphFrames allow users to phrase queries in the familiar, powerful APIs of Spark SQL and DataFrames.
Saving & loading graphs: GraphFrames fully support DataFrame data sources, allowing writing and reading graphs using many formats like Parquet, JSON, and CSV.
In GraphFrames, vertices and edges are represented as DataFrames, allowing us to store arbitrary data with each vertex and edge.

# **Programs**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/PROG1%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/PROG2%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/PROG3%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/PROG4%20(1).PNG)

# **PART1**
Import the dataset as a CSV file and create a data frame directly on import than create a graph out of the data frame created.

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/1.1%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/1.1%20(1).PNG)

# **2.Triangle Count:**
every vertex would be listed for neighbor vertices based on connected edges. loop through each of the neighbor vertices and find its neighbor vertex. find the intersection between vertex from step1 and vertex from step2, that should give connected triangles. outputs
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/2.PNG)


# **3.Find Shortest Paths w.r.t. Landmarks:**
shortest path algorithms are usually greedy in nature. at the first step calculate the distance between a current node to the next node. move the pointer with weight added to all neighbor nodes. keep doing the same until the result node arrives. having the sum of values between all nodes, we should be able to find out the shortest of all paths until the last node is met.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/3.PNG)

# **4.Apply Page Rank algorithm on the dataset.**
Initialize each page’s rank to 1.0. On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to). Set each page’s rank to 0.15 + 0.85 * contributionsReceived. *The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations. 

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/4.1.PNG)

# **5.Save graphs generated to a file:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/5PRAN.PNG)

# **Bonus:**
# **1: Apply Label Propagation Algorithm**
It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterward, those labels propagate to further unlabeled points throughout the algorithm.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/BONUS-1%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/BONUS1.1.PNG)

# **2: Apply the BFS algorithm**
Breadth-first search is that, from the root node, visit all the neighbor nodes first, before moving to the next layer of nodes. this is a graph traversal technique. There is also another possibility of the search as a depth-first search.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp6/BONUS2%20(2).PNG) 