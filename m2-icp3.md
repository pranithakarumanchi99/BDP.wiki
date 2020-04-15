Introduction:
Dataframe:
A Spark DataFrame is a distributed collection of data organized into named columns that provides operations to filter, group, or compute aggregates, and can be used with Spark SQL. DataFrames can be constructed from structured data files, existing RDDs, tables in Hive, or external databases.

SQL Context:
An SQLContext enables applications to run SQL queries programmatically while running SQL functions and returns the result as a DataFrame. Generally, in the background, SparkSQL supports two different methods for converting existing RDDs into DataFrames.

Task-1:
Import the dataset and create data frames directly on import.
Save data to file.
Check for Duplicate records in the dataset.
Apply Union operation on the dataset and order the output by CountryName alphabetically.
Use Groupby Query-based on treatment.
Input:
https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark-ICP3/source/survey.csv

1:Import the dataset and create data frames directly on import.
Used spark context to read as CSV- val dataframe = sqlContext.read.option("header", "true").option("inferSchema", "true").csv("survey.csv").

Program:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-1%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-1output.PNG)

2: Save data to file
Using dataframe.write method to write the outfile into a path
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-2%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-2output.PNG)

3:Check for Duplicate records in the dataset
Initially printed the count of the records, then dropped using dataframe dropDuplicates method and then followed by priting the duplicated count. Inference, would there are no duplicate values.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-3%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-3.1output.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-3.2output.PNG)

4:Apply Union operation on the dataset and order the output by CountryName alphabetically.
Use the original dataset to split them into two, then run the operations of the union to add them back.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-4.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-4output.PNG)

5: Use Groupby Query-based on treatment:
Used Groupby query using the data frame.

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-5.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/1-5output.PNG)


Task-2:
1.Apply the basic queries related to Joins and aggregate functions(at least 2) 2. Write a query to fetch 13th Row in the dataset.

1:Apply the basic queries related to Joins and aggregate functions(at least 2):
The data frame is available in the memory, register a temporary table and query using join conditions at the data frame level and as SQL context. Post that using group by condition to find out average age in each nation. using minimum, maximum, average by code and direct operation on a data frame.

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1.1output.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1.2output.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1.3output.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1.4output.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-1.5output.PNG)


2:Write a query to fetch 13th Row in the dataset.:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-2%20(1).PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/2-2output.PNG)

Bonus:
Read the file as a text file using a spark context. Stream this file into the filter to filter out the header and then map it against the split method and then create a row field. This would create a resilient distributed dataset (RDD) which can then further be used to show the data.

![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/Bonus1.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/bonus2.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/m-2icp3/dcumentation/bonusoutput.PNG)



