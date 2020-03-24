# **Introduction**
# **spark:** Apache Spark is an open-source distributed general-purpose cluster-computing framework. Spark provides an interface for programming entire clusters with implicit data parallelism and fault tolerance.
spark transformations:
Spark Transformation is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output. Each time it creates new RDD when we apply any transformation. Thus, the so input RDDs, cannot be changed since RDD are immutable in nature.

# **Apache Actions:**
Thus, Actions are Spark RDD operations that give non-RDD values. The values of action are stored to drivers or to the external storage system. It brings laziness of RDD into motion. Action is one of the ways of sending data from Executer to the driver. Executors are agents that are responsible for executing a task. While the driver is a JVM process that coordinates workers and execution of the task.

# **Installations**
Java,apache-spark,IntelliJ installed dependencies set.

![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/sparkversion.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/depedencies.PNG)
# **Task-1:Actions,transformations (word count):**
# **Input:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/wordcountinput.PNG)
# **Transformations:** performaing tranformations map and flatMap on input file:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/transformations.PNG)
# **Actions:** Performing actions on transformed data (foreach,saveAsTextFile)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/actions.PNG)
# **Output:**
key as word and counts as value being produced and saved into countoutput file:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/wordcountoutput.PNG)
# **Task-2 Secondary Sorting:**
Secondary sort is a technique that allows the MapReduce programmer to control the order that the values show up within a reduce function call. Input, contains the comma-separated values, where we are splitting the data bylines and applying flatMap and performing transformations and actions on the data input using MapReduce.
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/secondaryinput.PNG)
# **transformation:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/secondarytranformation.PNG)
# **Actions:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/secondaryactions.PNG)
# **Final Output:**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1spark/documentation/secondaryoutput.PNG)
