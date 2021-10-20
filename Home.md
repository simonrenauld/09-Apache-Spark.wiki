09-Apache-Spark wiki cookbook

References: 
* https://spark.apache.org/
* https://github.com/databricks/Spark-The-Definitive-Guide
* Apache Spark 2.x Cookbook: Cloud-ready recipes for analytics and data science


Spark is a general distributed data processing engine built for speed, ease of use, and flexibility. The combination of these three properties is what makes Spark so popular and widely adopted in the industry. Spark is open source cluster-computing for real time processing and fast computation for Big Data.



## 1.1. Apache Spark Core concepts 


**The Spark driver** is the central coordinator of a Spark application, and it interacts with a cluster manager
to figure out which machines to run the data processing logic on. For each one of those
machines, the Spark driver requests that the cluster manager launch a process called the
Spark executor. 


## 1.2. Installing Apache Spark Locally 


Get download mirror : https://www.apache.org/dyn/closer.lua/spark/spark-3.1.2/spark-3.1.2-bin-hadoop2.7.tgz
and Unzip in selected folder


Download winutils.exe and put it in the Installations\Hadoop\bin
https://github.com/steveloughran/winutils/blob/master/hadoop-2.7.1/bin/winutils.exe

### Set Users Environment Variables

* set HADOOP_HOME = C:\Users\renau\Desktop\hadoop
* Set SPARK_HOME = C:\spark-3.1.2-bin-hadoop2.7

### Go in folder directory and run with cmd in Scala 
```
cd spark-3.1.2-bin-hadoop2.7
cd bin
```
### Run spark locally

For Scala
```
spark-shell
```

For Python

```
pyspark
```

<img src="https://github.com/simonrenauld/09-Apache-Spark/blob/main/pictures/pyspark.PNG" alt="alt text" width="900" height="300">


### Partitions, Transformations and Actions

For executor to perform work in parallel, Sparks break up the data into chunks(partitions). The core data structures are immutable, which meaning they cannot be changed after been created. To change it we have to perform a _transformation_ . 

#### Transformation types:

* Narrow dependencies: Each input partition will contribute to only one output partition

* Wide Dependencies:  Will have input partitions contributing to many output partitions

#### Actions: An action is a series of transformations for spark to compute

Count() is the action in here which represent 3 actions, view data, collect data, and write output
```
divisBy2 = myRange.where("number % 2 = 0")
divisBy2.count()
```

## 1.3. Access Spark UI 

<img src="https://github.com/simonrenauld/09-Apache-Spark/blob/main/pictures/SparkUI.PNG" alt="alt text" width="800" height="500">

## 1.4. Get Data for Spark Project
```
git submodule add https://github.com/databricks/Spark-The-Definitive-Guide
```
