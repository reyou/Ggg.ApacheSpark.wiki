***
http://spark.apache.org/  

 “Apache Spark is a fast and general engine for large-scale data processing.” It lives in the “big data” space along with other popular projects, such as **Hadoop**, and is **often used for data science and analytics**. In many cases,
Spark performs tasks faster and more efficiently than Hadoop’s MapReduce, both in memory and on disk.

Spark also provides API s for several popular programming languages, including **Python, Scala, and Java**, and supports streaming workloads, interactive queries, and machine-learning libraries, in addition to MapReduce-like batch processing.

***
At the most basic level, Spark requires a cluster manager for distributing work, and
access to a Hadoop-compatible data source. Out of the box, Spark includes support
for several cluster managers:  

■ Spark standalone  
■ Mesos  
■ Hadoop YARN  
■ Pseudo-distributed (running locally on your laptop or workstation)  

***
### Components and architecture for a standalone Spark cluster

![](https://res.cloudinary.com/foodception/image/upload/v1535478788/Ggg.Github/Ggg.ApacheSpark/Components_and_architecture_for_a_standalone_Spark_cluster.png)

***
http://spark.apache.org/docs/latest/running-on-mesos.html  
### Running a Spark job on Mesos

**Apache ZooKeeper** is essentially a centralized service for distributed systems to a hierarchical key-value store, which is used to provide a distributed configuration service, synchronization service, and naming registry for large distributed systems.

**Apache Mesos** is an open-source project to manage computer clusters.  

1. The **SparkContext** connects to **ZooKeeper** to determine the leading **Mesos** master.
1. The **SparkContext** registers with the leading **Mesos** master as a new framework.
1. The **SparkContext** receives resource offers from the leading **Mesos** master, with
which it can launch tasks to perform its data-processing workloads.

![](https://res.cloudinary.com/foodception/image/upload/v1535479369/Ggg.Github/Ggg.ApacheSpark/Running_a_Spark_job_on_Mesos.png)