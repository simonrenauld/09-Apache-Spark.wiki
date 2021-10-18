Welcome to the 09-Apache-Spark wiki cookbook


## 1.1. Apache Spark Core concepts 


**The Spark driver** is the central coordinator of a Spark application, and it interacts with a cluster manager
to figure out which machines to run the data processing logic on. For each one of those
machines, the Spark driver requests that the cluster manager launch a process called the
Spark executor. 

