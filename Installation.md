# Installation
Dependencies:

* [Install Hadoop](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)
* [Apache Spark Pre-Built for Hadoop](http://spark.apache.org/downloads.html)
* [Docker](http://www.docker.com/) (for BIDS apps)

Install the Python package:

* `pip install simtools`

[Setup Environment Variables in $HOME/.bashrc:](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/)

* `$JAVA_HOME=<local_Java_Installation_dir>`
* `$HADOOP_HOME=<local_Hadoop_Installation_dir>`
* `$SPARK_HOME=<local_Spark_Installation_dir>`

Update PATH/CLASSPATH:

* `export PATH=$PATH:$HADOOP_HOME/bin`

Ensure User has the right permissions
