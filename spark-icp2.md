# **Task-1**
Merge-Sort using the map-reduce algorithm
# **Introduction:**
Merge sort is divide and conquer sorting technique where we divide the whole array into parts then apply merge technique on them and then combine them in order to produce the final sorted array. Merge sort consist of two basic algorithms called MERGE and MERGE_SORT.

# **Steps:**
This algorithm is performed using the MapReduce algorithm.
The given input array is divided into two sub-arrays and merged after sorting is done.
We use two functions to perform this, namely merge() and mergesort().
Splitting of the array is done based on the middle value of the array, and then sorted later on, which is basically the mergesort() method.
The merge() method is used to combine all the split up arrays.
Here, a single array is considered as an input. This input array is then parallelized, followed by the defined functions.
Initially, a midpoint is found by dividing the first and last index numbers by 2. The mergesort() function is called for each of the sub-array obtained. Then the split arrays are created and sorted. The element which is the least than the other element will be inserted into the merged array using the merge() function.
Dependencies
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/build.PNG)
# **Program-Merge-sort:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/1-1.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/1-2.PNG)

# **Output merge-sort:**
# **Output will be the sorted list in ascending order:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/1-3.PNG)
# **Conclusion:**
This is the standard description of the merge sort. It is a divide and conquers method of sorting. Merge sort is a sorting where best, worst and average-case time complexities are the same

# **Task-2**
Write a program to perform the Depth First Search Algorithm.
# **Introduction:**
The DFS algorithm is a recursive algorithm that uses the idea of backtracking. It involves exhaustive searches of all the nodes by going ahead, if possible, else by backtracking.

# **Steps:**
We define a function DFS with several parameters - starting vertex as well as the entire graph.
DFS0 has defined with elements of each list as well a visited list containing the vertices that are already visited.
Result varies depending upon the starting vertex. For this program, I gave the vertex '3' as starting vertex.
# **Program DFS:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/2-1.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp2/documentation/2-2.PNG)
# **Conclusion:**
The memory requirement is Linear WRT Nodes.
Less time and space complexity.
The solution can be found out without much more search.


