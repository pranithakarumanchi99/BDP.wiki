GraphFrames support general graph processing, similar to Apache Spark’s GraphX library. However, GraphFrames are built on top of Spark DataFrames, resulting in some key advantages:

Python, Java & Scala APIs: GraphFrames provide uniform APIs for all 3 languages. For the first time, all algorithms in GraphX are available from Python & Java.
Powerful queries: GraphFrames allow users to phrase queries in the familiar, powerful APIs of Spark SQL and DataFrames.
Saving & loading graphs: GraphFrames fully support DataFrame data sources, allowing writing and reading graphs using many formats like Parquet, JSON, and CSV.
In GraphFrames, vertices and edges are represented as DataFrames, allowing us to store arbitrary data with each vertex and edge.
# **Programs**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/PROG1.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/PROG2.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/PROG3.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/PROG4.PNG)
# **OUTPUTS**
1.Import the dataset as a CSV file and create a data frame directly on important create a graph out of the data frame created.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/OUT1.PNG)
2.Concatenate chunks into list & convert to DataFrame
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/OUT2.PNG)
3.Remove duplicates:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out3.PNG)
4.Name Columns:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out4.PNG)
5 Output DataFrame:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out5.PNG)

6.Create vertices:

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out6.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out6.1.PNG)
7:Show some vertices
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out7.PNG)
8.Show some edges:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out8.PNG)
9.Vertex in-Degree:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out9.PNG)
10.Vertex out-Degree:
11.Apply the motif findings:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/out11.PNG)
Bonus:
1.Vertex degree
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/bonus1%20(1).PNG)
2.what are the most common destinations in the dataset from location to location.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/bonus2%20(1).PNG)
3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/bonus3.PNG)
4.Save graphs generated to a file.:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp5/documentation/bonus4pran.PNG)