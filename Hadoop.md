# Hadoop

### 1. Introduction
Hadoop is an Apache open-source framework that could distributed process large data sets using network of computers. It is designed to scale up from single server to thousands of machines, which makes it easier to work with big data. 

### 2. Modules
There are four main modules in Hadoop: Hadoop Common, Hadoop Distributed File System (HDFS), Hadoop YARN, Hadoop MapReduce.
1.  ***Hadoop Common*** has a set of libraries and utilities that supports other Hadoop Models. 
2.  ***Hadoop YARN*** is a platform that split up the job schedule and resource management into separate daemons across cluster environment. The key elements include a global ResourceManager (RM), NodeManager (NM) and per-application ApplicationMaster (AM). The ResourceManager and the NodeManager form the data-computation framework. The per-application ApplicationMaster negotiates resources from the ResourceManager and working with the NodeManager(s) to execute and monitor the tasks.
3.  The core of Apache Hadoop consists of a storage prat and a processing part, which are ***HDFS*** and ***MapReduce*** separately.
	1. ***HDFS*** is highly fault-tolerant and deployed on low-cost hardware. It stores files in redundant fashion to rescue the system from possible data losses, thus, it is a highly fault tolerance system. HDFS provides access to application data and manages how data files are divided and store across cluster.
	2. HDFS has a master-slave architecture. It consists a single NameNode, which also known as master node. The NameNode can manage file system and control clients’ authority to files. The NameNode executes the file system namespace operations like opening, closing, and renaming files and directories. It stores metadata and also mapping the data clocks to DataNodes. For example, the NameNode knows locations and number of blocks and location of replications stored in DataNodes. 
	3. HDFS has a number of DataNodes, which also known as slave nodes. DataNodes save data blocks and are responsible for processing requests from file system’s clients, e.g. read and write. DataNodes also performs the instructions from NameNode about block creation, deletion, and replication 
	4. The NameNode receives a Heartbeat from each DataNode to know that the DataNode is functioning properly. If NameNode does not receive the message from a DataNode for 2 minutes, it takes that DataNode ad dead and will replicate the data blocks to other DataNode.

4.  Hadoop MapReduce splits that vast amounts of input data into independent smaller blocks by Map tasks and processes the data blocks parallel on large clusters by Reduce tasks. The output of maps is the input of reduce tasks. The tasks are monitored and can be re-executed when failed.The Mapper and Reducer are interface of MapReduce. Mapper formats data into intermediate key-value pairs and assigns them to Reducer. Reducer reduces the intermediate values which share a key to a smaller set.
* The HDFS in Hadoop is not restricted to MapReduce jobs. It can be used for other applications. For example, [HBase database system](https://hbase.apache.org/), [Hive data warehouse system](https://hive.apache.org/), [spark streaming](https://spark.apache.org/).
----


    2.1 Hadoop Common has a set of libraries and utilities that supports other Hadoop Models. 
    2.2 Hadoop YARN is a platform that split up the job schedule and resource management into separate daemons across cluster environment. The key elements include a global ResourceManager (RM), NodeManager (NM) and per-application ApplicationMaster (AM). The ResourceManager and the NodeManager form the data-computation framework. The per-application ApplicationMaster negotiates resources from the ResourceManager and working with the NodeManager(s) to execute and monitor the tasks.

    2.3 The core of Apache Hadoop consists of a storage prat and a processing part, which is HDFS and MapReduce separately.
    * HDFS is highly fault-tolerant and deployed on low-cost hardware. It stores files in redundant fashion to rescue the system from possible data losses, thus, it is a highly fault tolerance system. HDFS provides access to application data and manages how data files are divided and store across cluster.

    * HDFS has a master-slave architecture. It consists a single NameNode, which also known as master node. The NameNode can manage file system and control clients’ authority to files. The NameNode executes the file system namespace operations like opening, closing, and renaming files and directories. It stores metadata and also mapping the data clocks to DataNodes. For example, the NameNode knows locations and number of blocks and location of replications stored in DataNodes. 
    * HDFS has a number of DataNodes, which also known as slave nodes. DataNodes save data blocks and are responsible for processing requests from file system’s clients, e.g. read and write. DataNodes also performs the instructions from NameNode about block creation, deletion, and replication 
    * The NameNode receives a Heartbeat from each DataNode to know that the DataNode is functioning properly. If NameNode does not receive the message from a DataNode for 2 minutes, it takes that DataNode ad dead and will replicate the data blocks to other DataNode.

    2.4 Hadoop MapReduce splits that vast amounts of input data into independent smaller blocks by Map tasks and processes the data blocks parallel on large clusters by Reduce tasks. The output of maps is the input of reduce tasks. The tasks are monitored and can be re-executed when failed.
    * The Mapper and Reducer are interface of MapReduce. Mapper formats data into intermediate key-value pairs and assigns them to Reducer. Reducer reduces the intermediate values which share a key to a smaller set.

    * The HDFS in Hadoop is not restricted to MapReduce jobs. It can be used for other applications. For example, [HBase database system](https://hbase.apache.org/), [Hive data warehouse system](https://hive.apache.org/), [spark streaming](https://spark.apache.org/).

### 3. Application.

Hadoop clusters can be process large amounts of data, for example, web data mining, and search log analysis. It can store and process data for e-commerce transactions. In addition, Hadoop can be used in security system to prevent terrorist.

----
#### 4. Links/References
- [Apache Hadoop](http://hadoop.apache.org/)
- [HDFS](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [MapReduce](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html)







----
Author: Ji Zhao (Team 7