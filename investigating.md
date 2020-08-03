## Spark
### 1 
```
lang=log
20/07/30 17:36:43 INFO yarn.Client: Application report for application_1525335504172_33279 (state: RUNNING)
20/07/30 17:36:44 INFO yarn.Client: Application report for application_1525335504172_33279 (state: FAILED)
20/07/30 17:36:44 INFO yarn.Client:
         client token: N/A
         diagnostics: Application application_1525335504172_33279 failed 2 times due to AM Container for appattempt_1525335504172_33279_000002 exited with  exitCode: -104
For more detailed output, check application tracking page:http://mrpl101:8088/proxy/application_1525335504172_33279/Then, click on links to logs of each attempt.
Diagnostics: Container [pid=17340,containerID=container_1525335504172_33279_02_000001] is running beyond physical memory limits. Current usage: 1.5 GB of 1.5 GB physical memory used; 3.7 GB of 3.1 GB virtual memory used. Killing container.
Dump of the process-tree for container_1525335504172_33279_02_000001 :
        |- PID PPID PGRPID SESSID CMD_NAME USER_MODE_TIME(MILLIS) SYSTEM_TIME(MILLIS) VMEM_USAGE(BYTES) RSSMEM_USAGE(PAGES) FULL_CMD_LINE
        |- 17344 17340 17340 17340 (java) 745462 48843 3837046784 395078 /usr/java/jdk1.8.0_121/bin/java -server -Xmx1024m -Djava.io.tmpdir=/cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/tmp -Dspark.yarn.app.container.log.dir=/cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001 org.apache.spark.deploy.yarn.ApplicationMaster --class midea.ai.Kafka2HiverSpeakerDataLoader --jar file:/cdhdata/aipdc/aip-rt-speaker-jar-with-dependencies.jar --arg --files --arg /cdhdata/aipdc/speaker.conf --arg --conf --arg spark.driver.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf --arg --conf --arg spark.executor.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf --arg --conf --arg hive.exec.max.dynamic.partitions=10000 --properties-file /cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/__spark_conf__/__spark_conf__.properties
        |- 17340 17338 17340 17340 (bash) 0 0 116080640 259 /bin/bash -c LD_LIBRARY_PATH="/opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/../../../CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/lib/native::/opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/lib/native" /usr/java/jdk1.8.0_121/bin/java -server -Xmx1024m -Djava.io.tmpdir=/cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/tmp -Dspark.yarn.app.container.log.dir=/cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001 org.apache.spark.deploy.yarn.ApplicationMaster --class 'midea.ai.Kafka2HiverSpeakerDataLoader' --jar file:/cdhdata/aipdc/aip-rt-speaker-jar-with-dependencies.jar --arg '--files' --arg '/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'spark.driver.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'spark.executor.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'hive.exec.max.dynamic.partitions=10000' --properties-file /cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/__spark_conf__/__spark_conf__.properties 1> /cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001/stdout 2> /cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001/stderr

Container killed on request. Exit code is 143
Container exited with a non-zero exit code 143
Failing this attempt. Failing the application.
         ApplicationMaster host: N/A
         ApplicationMaster RPC port: -1
         queue: root.users.hive
         start time: 1596078877600
         final status: FAILED
         tracking URL: http://mrpl101:8088/cluster/app/application_1525335504172_33279
         user: hive
20/07/30 17:36:44 INFO yarn.Client: Deleted staging directory hdfs://mrpl101:8020/user/hive/.sparkStaging/application_1525335504172_33279
20/07/30 17:36:44 ERROR yarn.Client: Application diagnostics message: Application application_1525335504172_33279 failed 2 times due to AM Container for appattempt_1525335504172_33279_000002 exited with  exitCode: -104
For more detailed output, check application tracking page:http://mrpl101:8088/proxy/application_1525335504172_33279/Then, click on links to logs of each attempt.
Diagnostics: Container [pid=17340,containerID=container_1525335504172_33279_02_000001] is running beyond physical memory limits. Current usage: 1.5 GB of 1.5 GB physical memory used; 3.7 GB of 3.1 GB virtual memory used. Killing container.
Dump of the process-tree for container_1525335504172_33279_02_000001 :
        |- PID PPID PGRPID SESSID CMD_NAME USER_MODE_TIME(MILLIS) SYSTEM_TIME(MILLIS) VMEM_USAGE(BYTES) RSSMEM_USAGE(PAGES) FULL_CMD_LINE
        |- 17344 17340 17340 17340 (java) 745462 48843 3837046784 395078 /usr/java/jdk1.8.0_121/bin/java -server -Xmx1024m -Djava.io.tmpdir=/cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/tmp -Dspark.yarn.app.container.log.dir=/cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001 org.apache.spark.deploy.yarn.ApplicationMaster --class midea.ai.Kafka2HiverSpeakerDataLoader --jar file:/cdhdata/aipdc/aip-rt-speaker-jar-with-dependencies.jar --arg --files --arg /cdhdata/aipdc/speaker.conf --arg --conf --arg spark.driver.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf --arg --conf --arg spark.executor.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf --arg --conf --arg hive.exec.max.dynamic.partitions=10000 --properties-file /cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/__spark_conf__/__spark_conf__.properties
        |- 17340 17338 17340 17340 (bash) 0 0 116080640 259 /bin/bash -c LD_LIBRARY_PATH="/opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/../../../CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/lib/native::/opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/lib/hadoop/lib/native" /usr/java/jdk1.8.0_121/bin/java -server -Xmx1024m -Djava.io.tmpdir=/cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/tmp -Dspark.yarn.app.container.log.dir=/cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001 org.apache.spark.deploy.yarn.ApplicationMaster --class 'midea.ai.Kafka2HiverSpeakerDataLoader' --jar file:/cdhdata/aipdc/aip-rt-speaker-jar-with-dependencies.jar --arg '--files' --arg '/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'spark.driver.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'spark.executor.extraJavaOptions=-Dconfig.file=/cdhdata/aipdc/speaker.conf' --arg '--conf' --arg 'hive.exec.max.dynamic.partitions=10000' --properties-file /cdhdata/yarn/nm/usercache/hive/appcache/application_1525335504172_33279/container_1525335504172_33279_02_000001/__spark_conf__/__spark_conf__.properties 1> /cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001/stdout 2> /cdhdata/yarn/container-logs/application_1525335504172_33279/container_1525335504172_33279_02_000001/stderr

Container killed on request. Exit code is 143
Container exited with a non-zero exit code 143
Failing this attempt. Failing the application.
Exception in thread "main" org.apache.spark.SparkException: Application application_1525335504172_33279 finished with failed status
        at org.apache.spark.deploy.yarn.Client.run(Client.scala:1171)
        at org.apache.spark.deploy.yarn.YarnClusterApplication.start(Client.scala:1608)
        at org.apache.spark.deploy.SparkSubmit.org$apache$spark$deploy$SparkSubmit$$runMain(SparkSubmit.scala:849)
        at org.apache.spark.deploy.SparkSubmit.doRunMain$1(SparkSubmit.scala:167)
        at org.apache.spark.deploy.SparkSubmit.submit(SparkSubmit.scala:195)
        at org.apache.spark.deploy.SparkSubmit.doSubmit(SparkSubmit.scala:86)
        at org.apache.spark.deploy.SparkSubmit$$anon$2.doSubmit(SparkSubmit.scala:924)
        at org.apache.spark.deploy.SparkSubmit$.main(SparkSubmit.scala:933)
        at org.apache.spark.deploy.SparkSubmit.main(SparkSubmit.scala)
20/07/30 17:36:44 INFO util.ShutdownHookManager: Shutdown hook called
20/07/30 17:36:44 INFO util.ShutdownHookManager: Deleting directory /tmp/spark-79eb7a14-689d-46ba-a8b1-4b55693f84e4
20/07/30 17:36:44 INFO util.ShutdownHookManager: Deleting directory /tmp/spark-1c384a08-6bc0-4c18-825e-07f88d926252
```

#### 原因：
Diagnostics: Container [pid=17340,containerID=container_1525335504172_33279_02_000001] is running beyond physical memory limits. Current usage: 1.5 GB of 1.5 GB physical memory used; 3.7 GB of 3.1 GB virtual memory used. Killing container.

#### 错误分析
1.5 GB：任务所占的物理内存
1.5 GB： mapreduce.map.memory.mb 参数默认设置大小
3.7 GB：程序占用的虚拟内存
3.1 GB： mapreduce.map.memory.mb 乘以 yarn.nodemanager.vmem-pmem-ratio 得到的

其中 yarn.nodemanager.vmem-pmem-ratio 是 虚拟内存和物理内存比例，在yarn-site.xml中设置，默认是2.1

很明显，container占用了2.8G的虚拟内存，但是分配给container的却只有2.1GB。所以kill掉了这个container

上面只是map中产生的报错，当然也有可能在reduce中报错，如果是reduce中，那么就是mapreduce.reduce.memory.db * yarn.nodemanager.vmem-pmem-ratio

注：
物理内存：真实的硬件设备（内存条）
虚拟内存：利用磁盘空间虚拟出的一块逻辑内存，用作虚拟内存的磁盘空间被称为交换空间（Swap Space）。（为了满足物理内存的不足而提出的策略）
linux会在物理内存不足时，使用交换分区的虚拟内存。内核会将暂时不用的内存块信息写到交换空间，这样以来，物理内存得到了释放，这块内存就可以用于其它目的，当需要用到原始的内容时，这些信息会被重新从交换空间读入物理内存。

#### 解决办法
1. 取消虚拟内存的检查（不建议）：
   在yarn-site.xml或者程序中中设置yarn.nodemanager.vmem-check-enabled为false
```
   <property>  
     <name>yarn.nodemanager.vmem-check-enabled</name>  
     <value>false</value>  
     <description>Whether virtual memory limits will be enforced for containers.</description>  
   </property>  
```
1. 除了虚拟内存超了，也有可能是物理内存超了，同样也可以设置物理内存的检查为 yarn.nodemanager.pmem-check-enabled ：false
 个人认为这种办法并不太好，如果程序有内存泄漏等问题，取消这个检查，可能会导致集群崩溃。

1. 增大mapreduce.map.memory.mb 或者 mapreduce.reduce.memory.mb （建议）
   个人觉得是一个办法，应该优先考虑这种办法，这种办法不仅仅可以解决虚拟内存，或许大多时候都是物理内存不够了，这个办法正好适用

1. 适当增大 yarn.nodemanager.vmem-pmem-ratio的大小，为物理内存增大对应的虚拟内存， 但是这个参数也不能太离谱

1. 如果任务所占用的内存太过离谱，更多考虑的应该是程序是否有内存泄漏，是否存在数据倾斜等，优先程序解决此类问题






###  2 关于Spark Streaming数据输出多次重写及其解决方案：

#### 原因：

为什么会有这个问题，因为Spark Streaming在计算的时候基于Spark Core天生会做以下事情导致Spark Streaming的结果(部分)重复输出。Task重试，慢任务推测，Stage重试，Job重试。

#### 具体解决方案：

1. 设置spark.task.maxFailures次数为1，这样就不会有Task重试了。设置spark.speculation为关闭状态，就不会有慢任务推测了，因为慢任务推测非常消耗性能，所以关闭后可以显著提高Spark Streaming处理性能。

1. Spark Streaming On Kafka的话，Job失败后可以设置Kafka的参数auto.offset.reset为largest方式。

> 最后再次强调可以通过transform和foreachRDD基于业务逻辑代码进行逻辑控制来实现数据不重复消费和输出不重复。这两个方法类似于Spark Streaming的后门，可以做任意想象的控制操作。
	

